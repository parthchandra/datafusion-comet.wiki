# Spark 4 Collation Support in Comet

## Executive Summary

Apache Spark 4.0 introduces string collation via the `COLLATE` property on `STRING` types,
enabling locale-aware comparisons, sorting, and grouping using ICU4J. DataFusion Comet
currently falls back to Spark for all operations involving non-default collations because
neither Arrow-rs, DataFusion, nor Comet's native layer carry collation metadata or implement
collation-aware comparison/hashing.

This proposal defines a multi-phase plan to bring native collation support to the
Comet/DataFusion/Arrow stack, using ICU4X (the `icu` crate) in Rust for parity with Spark's
ICU4J implementation.

---

## Background: ICU Libraries and Rust/Java Compatibility

### How Spark implements collation

Apache Spark uses the ICU4J (International Components for Unicode for Java) library,
particularly in Spark SQL. Starting in Spark 4.0.0, ICU is used for string collation and
case mapping, providing better Unicode handling than the default JVM settings. The spark-sql
module is listed as a user of the ICU4J library in Maven repositories.

Compatibility between `unicode-rs` (specifically the `unicode-collation` crate) and Java
depends on whether both are using the same version of the
[Unicode Collation Algorithm (UCA)](http://www.unicode.org/reports/tr10/). [1, 2]

### Compatibility overview

- **Standards Alignment**: Both Java's `java.text.Collator` and the
  [unicode-collation](https://crates.io/crates/unicode-collation) crate aim for UCA
  compliance. However, Java's built-in collation can sometimes be outdated or slightly
  divergent from the latest [Common Locale Data Repository (CLDR)](https://cldr.unicode.org/)
  rules used by modern Rust crates.
- **Recommendation for Parity**: For exact parity between Rust and Java, use
  [ICU4X (the icu crate)](https://crates.io/crates/icu) in Rust and
  [ICU4J](https://unicode-org.github.io/icu/userguide/icu4j/why-use-icu4j.html) in Java.
  These libraries are maintained by the
  [Unicode Consortium](https://www.diplomacy.edu/actor/unicode-consortium/) and share the
  same underlying logic and data sources. [3, 4, 5, 6]

### Locale name comparison

The formats for locale names differ significantly between standard Java and modern
Unicode-based libraries:

| Feature | Java (`java.util.Locale`) | Rust (`icu` / `unic-locale`) |
|---------|---------------------------|------------------------------|
| Format | Underscores (e.g., `en_US`, `ja_JP`) | BCP 47 hyphens (e.g., `en-US`, `ja-JP`) |
| Standards | Historically based on ISO 639/3166 | Based on Unicode LDML and BCP 47 |
| Extensions | Supports `-u-` extensions in newer versions (Java 7+) | Full native support for `-u-` extensions (e.g., `de-u-co-phonebk`) |

[7, 8, 9, 10, 11, 12, 13, 14]

### Key differences between Rust crates

1. **Tailoring**: The `unicode-collation` crate has historically had
   [minimal support for "tailoring"](https://github.com/theodore-s-beers/feruca) (specific
   language tweaks), whereas Java has extensive built-in support for most standard locales.

2. **Identifier Translation**: You may need to translate identifiers (e.g., converting
   `en_US` to `en-US`) when moving data between systems, as Java and Rust identifiers often
   do not match perfectly.

3. **Stability**: The `unicode-collation` crate was
   [yanked](https://users.rust-lang.org/t/comparing-utf-8-characters/37662) in the past;
   [ICU4X](https://github.com/unicode-org/icu4x) is now the industry-standard Rust
   implementation for production environments. [3, 9, 15, 16, 17]

### Achieving identical sorting between Rust and Java

Standard Java (`java.text.Collator`) and the older Rust `unicode-collation` crate often use
different versions of the Unicode Collation Algorithm (UCA) and
[CLDR locale data](https://cldr.unicode.org/), leading to subtle sorting discrepancies. [18]

- **Solution**: Use ICU4X on the Rust side and ICU4J on the Java side. These libraries are
  maintained by the same group and share identical collation rules and locale tailorings.
- **Recommendation**: Avoid the `unicode-collation` crate, as it was
  [yanked](https://users.rust-lang.org/t/comparing-utf-8-characters/37662) and is no longer
  actively maintained. [19, 20, 21]

### Transferring sort keys

Sort keys (opaque byte sequences representing a string's collation weight) allow for
extremely fast comparisons but are highly sensitive to library versions:

- **Compatibility**: Sort keys from ICU4X and ICU4J are not guaranteed to be identical
  byte-for-byte by default. ICU4X was designed from scratch to be modular and
  high-performance, and its internal key generation logic may differ from the older ICU4J
  implementation.
- **Version Sensitivity**: Even within the same library, sort keys are
  [not stable across major versions](https://unicode-org.github.io/icu/userguide/collation/api.html)
  because the underlying data (Unicode/CLDR) changes.
- **Best Practice**: Do not store sort keys in a database to be shared between Rust and Java.
  Instead, transfer the original strings and generate the sort keys locally in each
  environment using the same ICU version to ensure consistency. [22, 23, 24, 25]

### Summary of parity between approaches

| Feature | Standard Java vs. `unicode-collation` | ICU4J (Java) vs. ICU4X (Rust) |
|---------|---------------------------------------|-------------------------------|
| Sort Order | Inconsistent (different data versions) | Identical (shared standards) |
| Sort Keys | Not compatible | Generally not byte-compatible |
| Locale Names | Mismatched (`en_US` vs `en-US`) | Unified (BCP 47) |

### References

[1] Unicode Collation Algorithm (UCA): http://www.unicode.org/reports/tr10/

[2] Wikipedia - Unicode Collation Algorithm: https://en.wikipedia.org/wiki/Unicode_collation_algorithm

[3] Reddit - ICU vs rust_icu: https://www.reddit.com/r/rust/comments/q4xaig/icu_vs_rust_icu/

[4] IBM - Locale-sensitive UCA-based collation: https://www.ibm.com/docs/en/db2/12.1.x?topic=database-locale-sensitive-uca-based-collation

[5] ICU4J - Why Use ICU4J: https://unicode-org.github.io/icu/userguide/icu4j/why-use-icu4j.html

[6] ICU - Collation: https://unicode-org.github.io/icu/userguide/collation/
[7] StackOverflow - Best practice for locales: https://stackoverflow.com/questions/61030257/what-is-the-best-practice-for-locales-and-multiple-language-support

[8] ICU - Locale: https://unicode-org.github.io/icu/userguide/locale/

[9] Unicode LDML / BCP 47: https://www.unicode.org/reports/tr35/proposed.html

[10] docs.rs - rust_icu_ucol: https://docs.rs/rust_icu_ucol

[11] Oracle - Java Locale: https://www.oracle.com/technical-resources/articles/javase/locale.html

[12] docs.rs - icu locale: https://docs.rs/icu/latest/icu/locale/index.html

[13] Oracle - Java 8 internationalization enhancements: https://docs.oracle.com/javase/8/docs/technotes/guides/intl/enhancements.8.html

[14] crates.io - unic-locale: https://crates.io/crates/unic-locale

[15] users.rust-lang.org - unicode-collation yanked: https://users.rust-lang.org/t/comparing-utf-8-characters/37662

[16] GitHub - feruca (unicode-collation successor): https://github.com/theodore-s-beers/feruca

[17] GitHub - feruca: https://github.com/theodore-s-beers/feruca

[18] ICU4J - Why Use ICU4J: https://unicode-org.github.io/icu/userguide/icu4j/why-use-icu4j.html

[19] users.rust-lang.org - unicode-collation yanked: https://users.rust-lang.org/t/comparing-utf-8-characters/37662

[20] Reddit - ICU vs rust_icu: https://www.reddit.com/r/rust/comments/q4xaig/icu_vs_rust_icu/

[21] ICU - Collation: https://unicode-org.github.io/icu/userguide/collation/

[22] GitHub - ICU4X sort key discussion: https://github.com/unicode-org/icu4x/issues/2689

[23] Reddit - ICU4X 1.0 announcement: https://www.reddit.com/r/programming/comments/xrmine/the_unicode_consortium_announces_icu4x_10_its_new/

[24] ICU - Collation API: https://unicode-org.github.io/icu/userguide/collation/api.html


---

## What is a Collation Sequence?

A collation sequence defines the rules for comparing and ordering strings. Different collations
produce different results for the same set of strings because they encode different linguistic
conventions about what "equal" and "less than" mean.

### Examples

Consider the strings `"resume"`, `"Resume"`, and `"résumé"`:

**UTF8_BINARY** (byte-level comparison, Spark's default):
```
ORDER BY word COLLATE UTF8_BINARY:  "Resume" < "resume" < "résumé"
```
Each byte is compared literally. Uppercase `R` (0x52) sorts before lowercase `r` (0x72),
and the accented `é` (0xC3 0xA9 in UTF-8) sorts after all ASCII characters.

**UTF8_LCASE** (case-insensitive, accent-sensitive):
```
ORDER BY word COLLATE UTF8_LCASE:  "resume" = "Resume" < "résumé"
```
`"resume"` and `"Resume"` are considered equal (grouped together in GROUP BY).
`"résumé"` is distinct because accents still matter.

**en_US_CI_AI** (case-insensitive, accent-insensitive):
```
ORDER BY word COLLATE en_US_CI_AI:  "resume" = "Resume" = "résumé"
```
All three are considered equal. A `SELECT DISTINCT` with this collation returns one row.

### Why this matters for query engines

Collation affects every operation that compares strings:
- **GROUP BY**: `"resume"` and `"résumé"` land in the same group under AI collations
- **JOIN**: A join on `name` matches `"Müller"` with `"muller"` under CI+AI
- **ORDER BY**: German `"ä"` sorts as `"ae"` in phonebook ordering (`de_DE_phonebook`)
  but after `"z"` in dictionary ordering (`de_DE`)
- **DISTINCT / UNION**: Deduplication depends on what the collation considers equal
- **Hashing**: Strings that are "equal" under a collation must hash to the same value,
  otherwise hash joins and aggregates produce incorrect results

---

## Current State

### What works today
- Default collation (`UTF8_BINARY`) executes natively through Comet without issues.
- Collation detection: `CometTypeShim.isStringCollationType()` and
  `hasNonDefaultStringCollation()` correctly identify non-default collations.

### What falls back to Spark
All operations on non-default collated strings fall back:
- **Hash Aggregates** (GROUP BY) - `operators.scala`
- **Hash Joins / Sort-Merge Joins** - `operators.scala`
- **Sort / ORDER BY** - `QueryPlanSerde.scala` (`supportedScalarSortElementType`)
- **Shuffle** (hash and range partitioning) - `CometShuffleExchangeExec.scala`
- **Array operations** (intersect, etc.) - `arrays.scala`

### Operators requiring collation support

The following is a complete inventory of physical operators and aggregate functions that
require collation-aware behavior. This is derived from the existing fallback checks in
Comet, the Spark `listagg-collations.sql` test suite, and issue
[#4051](https://github.com/apache/datafusion-comet/issues/4051).

#### Joins (all types with string keys)

All join operators are affected when join keys include collated strings, because equality
semantics on join keys depend on collation ([#4051](https://github.com/apache/datafusion-comet/issues/4051)).
Under `UTF8_LCASE`, `"Resume"` and `"resume"` must match as a join hit.

| Operator | Collation requirement | Current fallback |
|----------|----------------------|------------------|
| `BroadcastHashJoinExec` | Collation-aware hash + equality on join keys | `operators.scala:1770` |
| `ShuffledHashJoinExec` | Collation-aware hash + equality on join keys | `operators.scala:1770` |
| `SortMergeJoinExec` | Collation-aware ordering + equality on join keys | `operators.scala:2152` |
| `BroadcastNestedLoopJoinExec` | Collation-aware comparison in join condition | No explicit check (condition expressions handle it) |

#### Aggregates

| Operator | Collation requirement | Current fallback |
|----------|----------------------|------------------|
| `HashAggregateExec` (GROUP BY) | Collation-aware hash + equality on grouping keys | `operators.scala:1392` |
| `DISTINCT` (inside aggregates) | Collation-aware deduplication of values | Falls back via shuffle |
| `LISTAGG DISTINCT` | Collation-aware deduplication before concatenation; `'a'` and `'A'` are one value under `UTF8_LCASE` | Falls back via hash shuffle |
| `LISTAGG ... WITHIN GROUP (ORDER BY col COLLATE ...)` | Collation-aware ordering of aggregate output | Falls back via range shuffle |

#### Sort and Shuffle

| Operator | Collation requirement | Current fallback |
|----------|----------------------|------------------|
| `SortExec` / ORDER BY | Collation-aware string ordering | `QueryPlanSerde.scala:811` |
| Hash partitioning (shuffle) | Collation-aware hash so equal strings land in same partition | `CometShuffleExchangeExec.scala:346,543` |
| Range partitioning (shuffle) | Collation-aware ordering for range boundaries | `CometShuffleExchangeExec.scala:429,558` |

#### Window functions

Window functions that use `PARTITION BY` or `ORDER BY` on collated strings inherit the
same requirements as hash aggregate (for partitioning) and sort (for ordering).

| Operator | Collation requirement |
|----------|----------------------|
| `WindowExec` with string PARTITION BY | Collation-aware hash + equality |
| `WindowExec` with string ORDER BY | Collation-aware ordering |

#### COLLATE expression and CAST

The `listagg-collations.sql` test also exercises `CAST(col AS STRING COLLATE UTF8_LCASE)`,
which annotates the output with a collation. This does not perform comparison itself but
changes the collation metadata on the result, affecting downstream operators. Comet must
propagate this metadata correctly through the native plan.

| Expression | Requirement |
|------------|-------------|
| `COLLATE` | Annotate output column with collation metadata |
| `CAST(... AS STRING COLLATE X)` | Annotate output + potentially normalize string representation |

### Key architectural gaps
| Layer | Gap |
|-------|-----|
| Protobuf wire format | `DataType` message has no collation field |
| Arrow schema in native | No collation metadata stored on string fields |
| Comparators | Byte-level only; no ICU-aware comparison |
| Hash functions | Byte-level only; no collation-aware hashing |
| Sort operations | `SortField` has no collation parameter |
| Expression evaluation | String functions (LOWER, UPPER, LIKE) ignore collation |

---

## Design Principles

1. **ICU4X for parity**: Use the `icu` crate (ICU4X) which shares the same Unicode/CLDR data
   as ICU4J. This is the only path to deterministic parity with Spark.
2. **Locale name canonicalization**: Translate Spark's POSIX-style identifiers
   (e.g., `en_US_CI_AI`) to BCP 47 (e.g., `en-US` with `-u-ks-level1`) at the serde boundary.
3. **Incremental enablement**: Each phase removes specific fallbacks while preserving
   correctness. Operations remain on Spark until their native path is validated.
4. **Collation as metadata, not type**: Collation is carried as metadata on string fields/columns
   (similar to timezone on timestamps), not as a new Arrow DataType variant.
5. **Sort-key materialization for performance**: For repeated comparisons (sort, join), materialize
   ICU sort keys (byte arrays) and compare those, rather than calling the collator per comparison.

---

## Short-Term Strategy: Comet-Only Implementation

Phases 1-4 require **no changes to DataFusion or Arrow-rs**. The implementation works entirely
within Comet's codebase by leveraging existing extension points:

- **Arrow Field metadata** (`HashMap<String, String>`) already exists and survives IPC
  round-trips. No new Arrow types or API changes needed to carry collation identifiers.
- **Custom PhysicalExpr** implementations in `native/spark-expr/` let Comet define
  collation-aware comparisons without modifying DataFusion's expression evaluation.
- **Sort-key materialization** sidesteps DataFusion's lack of native collation in `SortExec`,
  `HashJoinExec`, and `AggregateExec`: Comet's planner injects projections that transform
  collated string columns into their binary sort-key representation *before* feeding them to
  standard DataFusion operators. The operators then perform byte-level comparison/hashing on
  these keys, which produces correct collation-aware results.

### How sort-key materialization works

For each operator that requires collation-aware comparison or hashing (sort, join, aggregate,
shuffle), the Comet planner:

1. Detects collation metadata on the relevant string columns
2. Inserts a projection that materializes sort keys as `BinaryArray` columns
3. Rewrites the operator to reference the materialized key columns
4. Appends a projection that drops the key columns from the output

This is analogous to Spark's own internal approach where it normalizes strings (via ICU4J)
before hashing or comparing.

### Memory and compute overhead

The sort-key materialization approach trades memory for implementation simplicity:

| Overhead | Description | Magnitude |
|----------|-------------|-----------|
| **Memory** | Each collated string column participating in a sort/join/aggregate produces an additional `BinaryArray` of sort keys. ICU sort keys are typically 1.5-3x the byte length of the source string (more for complex locales with many tailoring rules). For a 1 GB string column, expect 1.5-3 GB of additional memory for the materialized keys. | ~2x per collated column per operator |
| **Compute** | Sort key generation requires one pass over the column calling `Collator::get_sort_key_utf8()` per value. This is O(n * avg_string_length) and is the dominant cost. For UTF8_LCASE, the fast path (lowercase + byte compare) avoids full key generation. | ~10-50 us per string (locale-dependent) |
| **Pipeline breaks** | Materialization requires a full column to be available before the operator executes, preventing streaming/row-at-a-time execution for collated columns. This is already the case for sort and hash-based operators, so no new pipeline breaks are introduced. | None (matches existing behavior) |
| **Duplication** | If the same collated column is used in multiple operators (e.g., ORDER BY + GROUP BY in a subquery), sort keys may be materialized multiple times. A caching layer could mitigate this but adds complexity. | Up to Nx for N operators on same column |

**When overhead is zero**: The default `UTF8_BINARY` path has no overhead. Collation metadata
is checked once per batch; if absent, no projections are injected and DataFusion operators
execute exactly as they do today.

**When Phase 5 upstream work eliminates overhead**: Once DataFusion natively supports pluggable
hash/equality functions on its operators, Comet can call the ICU4X collator inline during
comparison without materializing intermediate sort-key columns. This eliminates the ~2x memory
amplification and the extra projection passes. The upstream work in Phase 5 is the path to
removing this overhead while keeping the implementation correct and maintainable.

---

## Architecture Overview

```
Spark JVM                        Native (Rust)
-----------                      -------------
StringType(collationId=42)
       |
       v
QueryPlanSerde.serializeDataType
       |  writes CollationInfo to proto
       v
[Protobuf wire] -------->  Deserialize into CometCollation
                                   |
                                   v
                            Arrow Field metadata:
                            {"spark.collation": "en_US_CI"}
                                   |
                                   v
                            CollationRegistry (cached Collator instances)
                                   |
                     +-------------+-------------+
                     |             |             |
                     v             v             v
               Sort keys     Hash function   Comparison
              (materialize)  (collation-     (collator.compare)
                              aware hash)
```

---

## Phase 1: Metadata Plumbing (Foundation)

**Goal**: Pass collation information from Spark through protobuf to the native layer and store
it in Arrow schema metadata. No behavioral changes yet - operations still fall back.

### 1.1 Protobuf Schema Extension

**File**: `native/proto/src/proto/types.proto`

```protobuf
message DataType {
  // existing fields...
  DataTypeInfo type_info = 2;

  // NEW: collation identifier for STRING types
  // Empty string or absent means UTF8_BINARY (default)
  optional string collation = 3;
}
```

Using a string (the Spark collation name like `"en_US_CI"` or `"UTF8_LCASE"`) rather than a
numeric ID avoids coupling to Spark's internal collation ID scheme which may change across
versions.

### 1.2 JVM Serialization

**File**: `spark/src/main/scala/org/apache/comet/serde/QueryPlanSerde.scala`

Update `serializeDataType` to emit the collation name when the type is a collated StringType:

```scala
case st: StringType if isStringCollationType(st) =>
  builder.setTypeId(DataTypeId.STRING)
  builder.setCollation(CollationFactory.fetchCollation(st.collationId).collationName)
```

### 1.3 Rust Deserialization and Arrow Metadata

**File**: `native/proto/src/lib.rs` (or equivalent serde module)

Deserialize the collation string and attach it to the Arrow `Field` as metadata:

```rust
if let Some(collation) = proto_type.collation {
    if !collation.is_empty() {
        field = field.with_metadata(HashMap::from([
            ("spark.collation".to_string(), collation),
        ]));
    }
}
```

### 1.4 Collation Registry (Rust)

**New file**: `native/spark-expr/src/collation.rs`

```rust
pub struct CollationRegistry {
    collators: HashMap<String, CachedCollator>,
}

pub struct CachedCollator {
    pub spark_name: String,       // e.g., "en_US_CI"
    pub bcp47_locale: Locale,     // e.g., en-US
    pub strength: Strength,       // Primary (AI), Secondary (CI), Tertiary (default)
    pub collator: Collator,       // icu_collator::Collator
}
```

Translation rules:
- `UTF8_BINARY` -> no collation (byte comparison)
- `UTF8_LCASE` -> root locale with `Strength::Secondary` (case-insensitive)
- `en_US` -> `en-US` locale, `Strength::Tertiary`
- `en_US_CI` -> `en-US`, `Strength::Secondary`
- `en_US_CI_AI` -> `en-US`, `Strength::Primary`

### 1.5 Dependencies

Add to `native/spark-expr/Cargo.toml`:
```toml
icu_collator = "2"
icu_locale_core = "2"
```

(ICU4X components are already transitive deps via DataFusion's `unicode_expressions` feature;
promoting them to direct deps pins the version.)

### Deliverables
- Collation flows from Spark -> proto -> Rust -> Arrow Field metadata
- `CollationRegistry` can instantiate collators from Spark collation names
- All existing fallbacks remain in place (no behavioral change)
- Unit tests: round-trip serialization, locale name translation

---

## Phase 2: Collation-Aware Comparison and Sort

**Goal**: Enable native ORDER BY and filter operations on collated strings.

### 2.1 Collation-Aware PhysicalExpr for Comparisons

**File**: `native/spark-expr/src/comparison.rs` (or new `collation_cmp.rs`)

Implement a `CollatedCompare` expression that wraps two string columns and uses the
`CollationRegistry` to compare values:

```rust
pub struct CollatedCompare {
    left: Arc<dyn PhysicalExpr>,
    right: Arc<dyn PhysicalExpr>,
    op: Operator,  // Eq, Lt, Gt, etc.
    collation: String,
}
```

For `UTF8_LCASE`, optimize by lowercasing both sides and doing byte comparison (matching Spark's
behavior exactly - Spark uses `ICU4J Normalizer2` + `CaseMap.toLowercase` for LCASE).

### 2.2 Collation-Aware Sort

**File**: `native/core/src/execution/planner.rs`

When building `SortExpr` for a string column with collation metadata:
1. Materialize sort keys using `icu_collator::Collator::get_sort_key_utf8()`
2. Sort by the materialized byte keys (standard byte comparison on sort keys)

Sort key materialization approach:
```rust
fn materialize_sort_keys(array: &StringArray, collator: &Collator) -> BinaryArray {
    let mut builder = BinaryBuilder::new();
    for val in array.iter() {
        match val {
            Some(s) => {
                let key = collator.get_sort_key_utf8(s);
                builder.append_value(key.as_bytes());
            }
            None => builder.append_null(),
        }
    }
    builder.finish()
}
```

### 2.3 Update Fallback Logic

**File**: `spark/src/main/scala/org/apache/comet/serde/QueryPlanSerde.scala`

Remove the collation check from `supportedScalarSortElementType`:
```scala
case _: StringType => true  // collation handled natively now
```

### 2.4 Planner Integration

In the native planner, when constructing sort expressions, check the Arrow Field metadata for
collation. If present, wrap the sort expression with sort-key materialization.

### Deliverables
- Native ORDER BY works for all Spark collations
- Filter expressions (=, <, >, LIKE) work with collation
- `CometCollationSuite` tests for ORDER BY pass natively
- Fallback removed for: sort, range partitioning, comparison filters

---

## Phase 3: Collation-Aware Hashing

**Goal**: Enable native GROUP BY, DISTINCT, and hash joins on collated strings.

### 3.1 Collation-Aware Hash Function

The core challenge: strings that are "equal" under a collation must produce the same hash value.

**Strategy**: Hash the sort key (collation weight bytes), not the raw string.

```rust
fn collation_aware_hash(value: &str, collator: &Collator, hasher: &mut impl Hasher) {
    let sort_key = collator.get_sort_key_utf8(value);
    hasher.write(sort_key.as_bytes());
}
```

For `UTF8_LCASE`, hash the lowercased form (faster than full sort key generation).

### 3.2 Hash Aggregate Support

**File**: `native/core/src/execution/planner.rs`

When building `HashAggregateExec`, if any grouping expression has collation metadata:
- Use collation-aware hash for partitioning
- Use collation-aware equality for group matching

This requires modifying how Comet creates the grouping expressions to wrap string columns
with a `CollatedHashExpr` that overrides the default hash behavior.

### 3.3 Hash Join Support

**File**: `native/core/src/execution/planner.rs`

For `HashJoinExec` with collated join keys:
- Hash probe uses collation-aware hash
- Equality check uses collation-aware comparison

### 3.4 Shuffle Partitioning

**File**: `native/core/src/execution/shuffle/` and JVM side `CometShuffleExchangeExec.scala`

Hash partitioning must use collation-aware hashing so that rows with "equal" strings
(under collation) land in the same partition. This requires:
- Passing collation metadata to the shuffle writer
- Using the same collation-aware hash Spark would use (important for exchange compatibility)

**Critical**: The native hash must match Spark's `CollationAwareHasher` output exactly,
otherwise shuffle exchanges between Spark and Comet stages will produce incorrect results.

### 3.5 Update Fallback Logic

Remove fallback checks in:
- `operators.scala` - hash aggregate grouping check
- `operators.scala` - hash join / sort-merge join key check
- `CometShuffleExchangeExec.scala` - hash/range partitioning checks

### Deliverables
- Native GROUP BY on collated strings
- Native DISTINCT on collated strings
- Native hash joins on collated string keys
- Shuffle partitioning matches Spark's collation-aware hashing
- All `CometCollationSuite` hash-related tests pass natively

---

## Phase 4: Collation-Aware String Functions

**Goal**: Enable native execution of string functions that depend on collation semantics.

### 4.1 Complete Inventory of Affected Functions

Every string function in Comet falls into one of three categories based on how collation
affects its behavior:

#### Category A: Collation-sensitive (comparison/search/matching)

These functions compare, search, or match string content. Their results change depending
on the collation sequence. For example, `CONTAINS('résumé', 'resume')` returns `false`
under `UTF8_BINARY` but `true` under `en_US_CI_AI`.

| Function | How collation affects it | Comet implementation |
|----------|------------------------|---------------------|
| `LIKE` | Pattern matching with wildcards; CI collations fold case before matching | `native/spark-expr` via proto `BinaryExpr like` |
| `RLIKE` | Regex matching; CI collations require case-insensitive regex flags | `native/spark-expr/src/predicate_funcs/rlike.rs` |
| `CONTAINS` | Substring search; AI collation matches `"resume"` inside `"résumé"` | `native/spark-expr/src/string_funcs/contains.rs` |
| `STARTSWITH` | Prefix match; `"Resume".startsWith("resume")` is true under CI | `QueryPlanSerde.scala` |
| `ENDSWITH` | Suffix match; same sensitivity as STARTSWITH | `QueryPlanSerde.scala` |
| `INSTR` | Position of substring; collation-aware search changes the returned index | Delegated to DataFusion `instr` |
| `REPLACE` | Find-and-replace; what constitutes a "match" depends on collation | Delegated to DataFusion `replace` |
| `REGEXP_REPLACE` | Regex replacement; CI collations require case-insensitive matching | `serde/strings.scala` (CometRegExpReplace) |
| `SPLIT` | Splits by regex delimiter; delimiter matching is collation-sensitive | `native/spark-expr/src/string_funcs/split.rs` |
| `TRANSLATE` | Character-level mapping; which characters "match" depends on collation | Delegated to DataFusion `translate` |
| `SUBSTRING_INDEX` | Finds Nth occurrence of delimiter; search is collation-sensitive | Not yet implemented |
| `LEVENSHTEIN` | Edit distance; under CI collation `"A"`->`"a"` is distance 0 | Not yet implemented |

#### Category B: Locale-sensitive (case/normalization)

These functions transform strings based on linguistic rules that vary by locale. The output
of `UPPER('straße')` is `"STRASSE"` under German locale rules but byte-level uppercasing
would produce `"STRAßE"` (incorrect).

| Function | How locale affects it | Comet implementation |
|----------|----------------------|---------------------|
| `UPPER` | Locale-specific uppercase mapping (Turkish `i` -> `I` vs `I`) | `serde/strings.scala` (CometUpper) |
| `LOWER` | Locale-specific lowercase mapping (Turkish `I` -> `i` vs `i`) | `serde/strings.scala` (CometLower) |
| `INITCAP` | Word-boundary detection + locale-aware capitalization | `serde/strings.scala` (CometInitCap) |

#### Category C: Collation-independent (positional/structural)

These functions operate on character positions or byte structure. Their behavior is the same
regardless of collation. They still propagate collation metadata on their output (the result
of `SUBSTRING(collated_col, 1, 3)` inherits the collation of `collated_col`).

| Function | Why collation-independent | Comet implementation |
|----------|--------------------------|---------------------|
| `SUBSTRING` | Extracts by character position, no comparison | `native/spark-expr/src/string_funcs/substring.rs` |
| `LEFT` / `RIGHT` | Positional extraction from ends | `serde/strings.scala` |
| `LPAD` / `RPAD` | Structural padding to target length | `serde/strings.scala` |
| `TRIM` / `LTRIM` / `RTRIM` / `BTRIM` | Removes specific characters (byte match) | Delegated to DataFusion |
| `CONCAT` / `CONCAT_WS` | Structural concatenation, no comparison | `serde/strings.scala` |
| `REPEAT` | Structural repetition | `serde/strings.scala` |
| `REVERSE` | Reverses character order | `serde/collectionOperations.scala` |
| `LENGTH` / `BIT_LENGTH` / `OCTET_LENGTH` | Measurement, no comparison | Delegated to DataFusion |
| `ASCII` / `CHR` | Character code lookup/construction | Delegated to DataFusion |
| `SPACE` | Generates space characters | Delegated to DataFusion |
| `GET_JSON_OBJECT` | JSON path extraction (structural) | `native/spark-expr/src/string_funcs/get_json_object.rs` |
| `JSON_ARRAY_LENGTH` | Counts elements in JSON array string, no comparison | Not yet implemented |
| `URL_ENCODE` / `URL_DECODE` | Percent-encoding of bytes, no linguistic comparison | Not yet implemented |
| `SOUNDEX` | Phonetic code generation (fixed algorithm, no collation) | Not yet implemented |

#### Category D: Comparison operators on string operands

These are not "string functions" per se, but they apply string comparison and are therefore
collation-sensitive when their operands are collated strings:

| Operator | Spark SQL | Proto definition |
|----------|-----------|-----------------|
| Equality | `=` | `BinaryExpr eq` |
| Not equal | `!=` / `<>` | `BinaryExpr neq` |
| Greater than | `>` | `BinaryExpr gt` |
| Greater or equal | `>=` | `BinaryExpr gt_eq` |
| Less than | `<` | `BinaryExpr lt` |
| Less or equal | `<=` | `BinaryExpr lt_eq` |
| Null-safe equal | `<=>` | `BinaryExpr eqNullSafe` |
| In list | `IN (...)` | `In in` |

#### Category E: Array operations involving element comparison

These array functions compare elements for equality, ordering, or membership. When the
array element type is a collated string, these operations must use collation-aware
comparison. Currently only `ARRAY_INTERSECT` has an explicit collation fallback; the
others will produce incorrect results on collated strings silently.

| Function | How collation affects it | Comet implementation |
|----------|------------------------|---------------------|
| `ARRAY_INTERSECT` | Element equality determines membership; explicit collation fallback exists | `serde/arrays.scala` (CometArrayIntersect) |
| `ARRAY_EXCEPT` | Element equality for set difference | `serde/arrays.scala` (CometArrayExcept) |
| `ARRAY_UNION` | Element equality for deduplication | `serde/arrays.scala` (CometArrayUnion) |
| `ARRAY_CONTAINS` | Searches array for matching element | `serde/arrays.scala` (CometArrayContains) |
| `ARRAYS_OVERLAP` | Checks if two arrays share any equal elements | `serde/arrays.scala` (CometArraysOverlap) |
| `ARRAY_REMOVE` | Removes elements equal to target | `serde/arrays.scala` (CometArrayRemove) |
| `ARRAY_POSITION` | Finds position of matching element | `serde/arrays.scala` (CometArrayPosition) |
| `SORT_ARRAY` | Orders elements; collation determines sort order | `serde/arrays.scala` (CometSortArray) |
| `ARRAY_DISTINCT` | Deduplicates by equality | Not yet implemented |

### 4.2 Implementation Strategy

For each affected function, create a collation-aware variant that:
1. Reads collation from the input column's field metadata
2. Uses `icu_collator` or `icu_casemap` for the operation
3. Falls back to byte-level operation for `UTF8_BINARY`

**Example - collation-aware CONTAINS**:
```rust
fn collated_contains(haystack: &str, needle: &str, collator: &Collator) -> bool {
    // Use ICU StringSearch for locale-aware substring matching
    let searcher = StringSearcher::new(haystack, needle, collator);
    searcher.next().is_some()
}
```

**Example - collation-aware RLIKE/SPLIT**:
For regex-based functions under CI collations, prepend `(?i)` to the pattern to enable
case-insensitive matching. Under AI collations, the input string must be normalized
(accent-stripped) before regex application, since regex engines do not natively understand
Unicode equivalences.

### 4.3 UTF8_LCASE Fast Path

`UTF8_LCASE` is by far the most common non-default collation. Optimize it:
- `LOWER`/`UPPER`: Use `icu_casemap::CaseMapper`
- `CONTAINS`/`STARTSWITH`/`ENDSWITH`: Lowercase both sides, then byte compare
- `LIKE`: Lowercase both pattern and input, then standard LIKE
- `INSTR`/`REPLACE`/`SUBSTRING_INDEX`: Lowercase both, find position in lowered form
- `RLIKE`/`SPLIT`/`REGEXP_REPLACE`: Add `(?i)` flag to regex pattern

### 4.4 Regex Functions Under Collation

Regex-based functions (`RLIKE`, `REGEXP_REPLACE`, `SPLIT`) require special handling:

- **CI (case-insensitive)**: Inject `(?i)` flag into the regex pattern. This matches Spark's
  behavior where `CollationSupport` wraps the pattern with case-insensitive mode.
- **AI (accent-insensitive)**: Strip accents (NFD normalize then remove combining marks) from
  the input before applying the regex. The regex pattern itself is matched against the
  normalized form.
- **Locale-specific**: Full locale collation cannot be applied to regex matching. Spark
  documents this as a limitation - locale-specific collations affect only the string
  comparison operators, not regex semantics.

### Deliverables
- All string functions work correctly with collation
- UTF8_LCASE fast path avoids full ICU collation overhead
- Regex functions handle CI/AI modifiers correctly
- Expression-level fallbacks in `arrays.scala` etc. removed

---

## Phase 5: DataFusion Upstream Contributions

**Goal**: Contribute collation primitives to upstream DataFusion and Arrow-rs so the broader
ecosystem benefits and Comet's maintenance burden is reduced. This is also the path to
eliminating the memory/compute overhead of sort-key materialization described in the
"Short-Term Strategy" section above.

### 5.1 Arrow-rs Changes

**Proposal**: Add collation metadata support to `Field`:
- Standardize a metadata key (e.g., `"ARROW:extension:collation"`) for collation identifiers
- Add helper methods: `Field::collation() -> Option<&str>`
- Update comparison kernels to optionally accept a comparator function

This aligns with the Arrow specification's extension type mechanism.

### 5.2 DataFusion Changes

**Proposal**: Make DataFusion "collation-aware":
- Add `Collation` to `SortExpr` (optional collation override)
- Add a `CollationProvider` trait that engines can implement
- Update `HashJoinExec` and `AggregateExec` to accept custom hash/eq functions via a
  pluggable `HashFunction` trait, allowing collation-aware hashing inline without
  materializing intermediate sort-key columns
- Add `SessionConfig` for default collation

Once DataFusion accepts pluggable hash/eq, Comet can invoke the ICU4X collator directly
during hash table probes and sort comparisons. This eliminates the ~2x memory amplification
from sort-key materialization (no extra `BinaryArray` per collated column) and removes the
additional projection passes, yielding both lower memory usage and fewer CPU cycles.

### 5.3 Contribution Strategy

1. Start with an Arrow-rs RFC for collation metadata on fields
2. Propose DataFusion trait-based collation support (pluggable, not ICU-specific)
3. Comet implements the traits using ICU4X
4. Upstream accepts the abstraction; Comet provides the concrete implementation

This avoids forcing ICU as a hard dependency on DataFusion while enabling collation support.

---

## Phase 6: Validation and Completeness

**Goal**: Ensure full parity with Spark's collation behavior across all edge cases.

### 6.1 Fuzz Testing

- Generate random strings with Unicode characters from various scripts
- Compare Spark's sort/group/filter results with Comet's native results
- Cover: combining characters, ligatures, surrogate pairs, zero-width joiners

### 6.2 Golden File Tests

Mirror Spark's "golden file" approach for locale tables:
- Pin ICU4X data version in Cargo.toml
- Generate expected sort orders for each supported locale
- CI validates that native results match golden files

### 6.3 Version Compatibility

- Document which ICU/CLDR version Comet uses
- Ensure Comet's ICU4X CLDR version matches Spark's ICU4J CLDR version
- Add CI check that compares CLDR versions between the two

### 6.4 Performance Benchmarks

- Benchmark sort-key materialization overhead
- Benchmark collation-aware hash vs byte-level hash
- Ensure collation operations don't regress UTF8_BINARY performance (zero overhead when unused)

---

## Implementation Timeline

| Phase | Scope | Estimated Effort | Dependencies |
|-------|-------|-----------------|--------------|
| Phase 1 | Metadata plumbing | 2-3 weeks | None |
| Phase 2 | Sort & comparison | 3-4 weeks | Phase 1 |
| Phase 3 | Hashing (group/join/shuffle) | 4-5 weeks | Phase 1 |
| Phase 4 | String functions | 3-4 weeks | Phase 1 |
| Phase 5 | Upstream contributions | 4-6 weeks | Phases 2-4 (in parallel) |
| Phase 6 | Validation | 2-3 weeks | Phases 2-4 |

Phases 2, 3, and 4 can proceed in parallel after Phase 1 is complete.
Phase 5 can begin after Phase 2 demonstrates the approach works.

---

## Key Files to Modify

### Protobuf / Serde
- `native/proto/src/proto/types.proto` - Add collation field
- `spark/src/main/scala/org/apache/comet/serde/QueryPlanSerde.scala` - Serialize collation
- `native/proto/src/lib.rs` - Deserialize collation

### Type System
- `common/src/main/scala/org/apache/spark/sql/comet/util/Utils.scala` - `toArrowType` with metadata
- `common/src/main/spark-4.x/org/apache/comet/shims/CometTypeShim.scala` - Extract collation name

### Native Core
- `native/spark-expr/src/collation.rs` (new) - CollationRegistry, locale translation
- `native/core/src/execution/planner.rs` - Sort/join/aggregate planner updates
- `native/core/src/execution/expressions/comparison.rs` - Collated comparisons
- `native/core/src/execution/shuffle/` - Collation-aware partitioning

### Fallback Removal
- `spark/src/main/scala/org/apache/spark/sql/comet/operators.scala` - Remove hash agg/join checks
- `spark/src/main/scala/org/apache/spark/sql/comet/execution/shuffle/CometShuffleExchangeExec.scala` - Remove shuffle checks
- `spark/src/main/scala/org/apache/comet/serde/QueryPlanSerde.scala` - Remove sort type check
- `spark/src/main/scala/org/apache/comet/serde/arrays.scala` - Remove array op checks

### Tests
- `spark/src/test/spark-4.1/org/apache/spark/sql/CometCollationSuite.scala` - Convert to native assertions

---

## Risks and Mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| ICU4X sort keys differ from ICU4J | Incorrect shuffle exchange | Don't share sort keys across JVM/native boundary; only use for intra-native sort. Shuffle hash must be validated against Spark's output. |
| ICU4X CLDR version mismatch with Spark's ICU4J | Subtle ordering differences | Pin CLDR versions; add CI check comparing ordering of a test corpus |
| Performance regression for UTF8_BINARY | Slower default path | Zero-cost abstraction: check collation metadata only once per batch, skip all collation logic when absent |
| Arrow-rs upstream rejects collation metadata | Comet carries its own metadata convention | Use Arrow extension type metadata (`ARROW:extension:*`) which is explicitly designed for this |
| Large binary size from ICU4X data | Increased native library size | Use `icu_datagen` to bake only required locales; start with a subset matching Spark's supported locales |

---

## Open Questions

1. **Sort-key stability across ICU4X versions**: Should we pin ICU4X to a specific version
   and only upgrade in lockstep with Spark's ICU4J upgrades?

2. **Shuffle hash compatibility**: Does Comet need to produce the exact same partition
   assignment as Spark for collated shuffle exchanges? (Yes, if there can be a mix of Spark
   and Comet stages in one query plan separated by a shuffle boundary.)

3. **DataFusion upstream appetite**: Has there been any discussion in the DataFusion community
   about collation support? Should we propose an RFC before starting implementation?

4. **Subset of locales**: Should Phase 2/3 initially support only `UTF8_LCASE` (the most common
   non-default collation) and gate full locale support behind a config flag?

5. **Arrow IPC collation preservation**: When Arrow batches are serialized (e.g., for spill to
   disk), does Field metadata survive round-trip through IPC? (It should, since metadata is
   part of the Arrow schema spec.)
