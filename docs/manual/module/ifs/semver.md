# Module semver
Semantic Versioning 2.0.0 parsing, comparison and range matching

The [module](module.md) implements the algorithm of the `semver` package used by npm: a version is
`major.minor.patch` with an optional prerelease and build metadata, and a range combines
comparators with `||`. Version precedence ignores build metadata; prerelease identifiers are
compared numerically when both are numeric and a version without a prerelease outranks one
with it. Ranges understand exact versions, `>`, `>=`, `<`, `<=`, `=`, hyphen ranges
(`1.2.3 - 2.0.0`), tilde (`~1.2`), caret (`^1.2.3`), x-ranges (`1.x`, `1.2.*`) and `*`.

Concepts:

- **Version**: `major.minor.patch`, each a non-negative integer no larger than
`9007199254740991`; a leading `v` is accepted. The optional prerelease follows `-` and the
optional build metadata follows `+`.
- **Options**: every function takes a `SemVerOptions` [object](../../object/ifs/object.md), or the boolean shorthand
node-semver accepts (`true` means `{ loose: true }`, `false` means the default). `loose` accepts leading zeros
and a prerelease without the hyphen (`1.2.3beta`), `includePrerelease` lets prereleases
match ranges that would otherwise exclude them, and `rtl` makes `coerce` scan from the
right. Omitted fields use their defaults.
- **Ranges**: an empty string, `*` and `x` match any version. A comparator set is the
conjunction of its comparators and `||` is disjunction. By default a prerelease only
satisfies a range when a comparator with the same major, minor and patch also carries a
prerelease.
- **Return values**: `parse` returns an [object](../../object/ifs/object.md) with `version`, `raw`, `major`, `minor`,
`patch`, `prerelease` and `build` (or `null`), `valid`/`validRange`/`clean` return a string
or `null`, and the comparison helpers throw a TypeError for an invalid version.

Import:

```JavaScript
const semver = require('semver');
```

Example 1 — parse and compare versions:

```JavaScript
const semver = require('semver');

const v = semver.parse('v1.2.3-beta.1+build.7');
console.log(v.major, v.minor, v.patch); // 1 2 3
console.log(v.prerelease); // [ 'beta', 1 ]
console.log(semver.compare('1.2.3', '1.2.3-beta')); // 1
console.log(semver.rcompare('1.2.3', '1.2.3-beta')); // -1
```

Example 2 — match ranges:

```JavaScript
const semver = require('semver');

console.log(semver.satisfies('1.5.0', '^1.2.3')); // true
console.log(semver.satisfies('2.0.0', '^1.2.3')); // false
console.log(semver.validRange('~1.2.3 || >=2')); // >=1.2.3 <1.3.0-0||>=2.0.0
console.log(semver.maxSatisfying(['1.2.3', '1.2.9', '1.3.0'], '~1.2.3')); // 1.2.9
```

Example 3 — ranges intersect and versions sort:

```JavaScript
const semver = require('semver');

console.log(semver.intersects('>=1.0.0 <2.0.0', '>=1.5.0')); // true
console.log(semver.intersects('^1.0.0', '^2.0.0')); // false
console.log(semver.sort(['1.10.0', '1.2.0', '1.2.0-beta']));
// [ '1.2.0-beta', '1.2.0', '1.10.0' ]
```

## Static Methods
        
### parse
**Parses a version string into its components**

```JavaScript
static (String version, String raw, Long major, Long minor, Long patch, String | Long prerelease[], String build[]) semver.parse(String version,
    Object | Boolean options = {});
```

Parameters:
* version: String, the version string to parse
* options: Object | Boolean, the options [object](../../object/ifs/object.md); `loose` relaxes the syntax

Returns:
* (String version, String raw, Long major, Long minor, Long patch, String|Long prerelease[], String build[]), the parsed [object](../../object/ifs/object.md), or `null` when the version is invalid

Returns `null` instead of throwing when the input is not a valid version, which makes
the function suitable for validating untrusted input. The returned [object](../../object/ifs/object.md) carries the
formatted `version` (build metadata omitted, as in every comparison), the original
`raw` string, the numeric `major`, `minor` and `patch`, and the `prerelease` and
`build` identifier arrays. A prerelease identifier that is a number below
`9007199254740991` is stored as a number, every other identifier as a string.

--------------------------
### valid
**Returns the normalized form of a version string**

```JavaScript
static String semver.valid(String version,
    Object | Boolean options = {});
```

Parameters:
* version: String, the version string to validate
* options: Object | Boolean, the options [object](../../object/ifs/object.md); `loose` relaxes the syntax

Returns:
* String, the normalized version, or `null` when the version is invalid

`valid` is `parse` reduced to the formatted version: `"v1.2.3+build"` becomes
`"1.2.3"` and an invalid version becomes `null`. Build metadata is never part of the
result because it does not take part in precedence.

--------------------------
### clean
**Strips surrounding whitespace, a leading `=`/`v` and build metadata**

```JavaScript
static String semver.clean(String version,
    Object | Boolean options = {});
```

Parameters:
* version: String, the string to clean
* options: Object | Boolean, the options [object](../../object/ifs/object.md); `loose` relaxes the syntax

Returns:
* String, the cleaned version, or `null` when the input is not a version

Trims the string, removes every leading `=` and `v`, parses the result and returns its
normalized version. Range operators such as `>`, `~` and `^` are not stripped, so those
inputs return `null` instead of a version.

--------------------------
### compare
**Compares two versions by precedence**

```JavaScript
static Integer semver.compare(String version1,
    String version2,
    Object | Boolean options = {});
```

Parameters:
* version1: String, the left version
* version2: String, the right version
* options: Object | Boolean, the options [object](../../object/ifs/object.md); `loose` relaxes the syntax

Returns:
* Integer, -1, 0 or 1

Returns `-1` when the first version has lower precedence, `1` when it has higher
precedence and `0` when they are equivalent. Build metadata is ignored, a version
without a prerelease outranks one with the same main version and prerelease, and
numeric prerelease identifiers compare numerically while mixed identifiers compare as
strings. An invalid version throws a TypeError.

--------------------------
### compareLoose
**Compares two versions using the loose syntax**

```JavaScript
static Integer semver.compareLoose(String version1,
    String version2);
```

Parameters:
* version1: String, the left version
* version2: String, the right version

Returns:
* Integer, -1, 0 or 1

Shorthand for `compare(version1, version2, { "loose": true })`; it accepts leading
zeros and a prerelease written without the hyphen. An invalid version throws a
TypeError.

--------------------------
### compareBuild
**Compares two versions including their build metadata**

```JavaScript
static Integer semver.compareBuild(String version1,
    String version2,
    Object | Boolean options = {});
```

Parameters:
* version1: String, the left version
* version2: String, the right version
* options: Object | Boolean, the options [object](../../object/ifs/object.md); `loose` relaxes the syntax

Returns:
* Integer, -1, 0 or 1

Like `compare`, but an equal precedence falls back to comparing the build identifier
arrays, which is what `sort` and `rsort` use. An invalid version throws a TypeError.

--------------------------
### rcompare
**Compares two versions in reverse order**

```JavaScript
static Integer semver.rcompare(String version1,
    String version2,
    Object | Boolean options = {});
```

Parameters:
* version1: String, the left version
* version2: String, the right version
* options: Object | Boolean, the options [object](../../object/ifs/object.md); `loose` relaxes the syntax

Returns:
* Integer, -1, 0 or 1

Equivalent to `compare(version2, version1)`; useful directly as a sort comparator
when the newest version must come first. An invalid version throws a TypeError.

--------------------------
### sort
**Sorts version strings in ascending precedence order**

```JavaScript
static String semver.sort(String list[],
    Object | Boolean options = {});
```

Parameters:
* list[]: String, the array of version strings to sort
* options: Object | Boolean, the options [object](../../object/ifs/object.md); `loose` relaxes the syntax

Returns:
* String, a new sorted array

Returns a new array with the same values sorted by `compareBuild`; build metadata
breaks ties and the input array is left untouched. Every element must be a valid
version or the call throws a TypeError.

--------------------------
### rsort
**Sorts version strings in descending precedence order**

```JavaScript
static String semver.rsort(String list[],
    Object | Boolean options = {});
```

Parameters:
* list[]: String, the array of version strings to sort
* options: Object | Boolean, the options [object](../../object/ifs/object.md); `loose` relaxes the syntax

Returns:
* String, a new sorted array

Returns a new array with the same values sorted by the reverse of `compareBuild`, so
the newest version comes first. Every element must be a valid version or the call
throws a TypeError.

--------------------------
### gt
**Tests whether the first version has higher precedence**

```JavaScript
static Boolean semver.gt(String version1,
    String version2,
    Object | Boolean options = {});
```

Parameters:
* version1: String, the left version
* version2: String, the right version
* options: Object | Boolean, the options [object](../../object/ifs/object.md); `loose` relaxes the syntax

Returns:
* Boolean, whether the first version is greater

Returns `true` when `compare(version1, version2)` is greater than zero. An invalid
version throws a TypeError.

--------------------------
### gte
**Tests whether the first version has higher or equal precedence**

```JavaScript
static Boolean semver.gte(String version1,
    String version2,
    Object | Boolean options = {});
```

Parameters:
* version1: String, the left version
* version2: String, the right version
* options: Object | Boolean, the options [object](../../object/ifs/object.md); `loose` relaxes the syntax

Returns:
* Boolean, whether the first version is greater than or equal

Returns `true` when `compare(version1, version2)` is zero or greater. An invalid
version throws a TypeError.

--------------------------
### lt
**Tests whether the first version has lower precedence**

```JavaScript
static Boolean semver.lt(String version1,
    String version2,
    Object | Boolean options = {});
```

Parameters:
* version1: String, the left version
* version2: String, the right version
* options: Object | Boolean, the options [object](../../object/ifs/object.md); `loose` relaxes the syntax

Returns:
* Boolean, whether the first version is less

Returns `true` when `compare(version1, version2)` is less than zero. An invalid
version throws a TypeError.

--------------------------
### lte
**Tests whether the first version has lower or equal precedence**

```JavaScript
static Boolean semver.lte(String version1,
    String version2,
    Object | Boolean options = {});
```

Parameters:
* version1: String, the left version
* version2: String, the right version
* options: Object | Boolean, the options [object](../../object/ifs/object.md); `loose` relaxes the syntax

Returns:
* Boolean, whether the first version is less than or equal

Returns `true` when `compare(version1, version2)` is zero or less. An invalid version
throws a TypeError.

--------------------------
### eq
**Tests whether two versions have equal precedence**

```JavaScript
static Boolean semver.eq(String version1,
    String version2,
    Object | Boolean options = {});
```

Parameters:
* version1: String, the left version
* version2: String, the right version
* options: Object | Boolean, the options [object](../../object/ifs/object.md); `loose` relaxes the syntax

Returns:
* Boolean, whether the two versions are equivalent

Build metadata and the spelling of the main version do not matter, so `"v1.2.3"` and
`"1.2.3+other"` are equal. An invalid version throws a TypeError.

--------------------------
### neq
**Tests whether two versions have different precedence**

```JavaScript
static Boolean semver.neq(String version1,
    String version2,
    Object | Boolean options = {});
```

Parameters:
* version1: String, the left version
* version2: String, the right version
* options: Object | Boolean, the options [object](../../object/ifs/object.md); `loose` relaxes the syntax

Returns:
* Boolean, whether the two versions are not equivalent

The negation of `eq`; build metadata does not make versions different. An invalid
version throws a TypeError.

--------------------------
### cmp
**Compares two versions with an explicit operator**

```JavaScript
static Boolean semver.cmp(String version1,
    String op,
    String version2,
    Object | Boolean options = {});
```

Parameters:
* version1: String, the left version
* op: String, one of `=`, `==`, `!=`, `>`, `>=`, `<`, `<=`, `===`, `!==`
* version2: String, the right version
* options: Object | Boolean, the options [object](../../object/ifs/object.md); `loose` relaxes the syntax

Returns:
* Boolean, the result of the comparison

Accepts the operators `=`, `==`, `!=`, `>`, `>=`, `<` and `<=`; `===` and `!==`
compare the raw strings instead of their precedence. Any other operator throws a
TypeError, as does an invalid version.

--------------------------
### validRange
**Returns the canonical form of a range**

```JavaScript
static String semver.validRange(String range,
    Object | Boolean options = {});
```

Parameters:
* range: String, the range string to validate
* options: Object | Boolean, the options [object](../../object/ifs/object.md); `loose` and `includePrerelease` affect expansion

Returns:
* String, the canonical range, or `null` when the range is invalid

Parses the range and returns its normalized comparator form, or `null` when the range
is invalid. An empty range and `*` become `"*"`, whitespace around operators is
removed and every comparator set is joined with `||` without spaces. In loose mode
comparators that do not parse are discarded.

--------------------------
### satisfies
**Tests whether a version satisfies a range**

```JavaScript
static Boolean semver.satisfies(String version,
    String range,
    Object | Boolean options = {});
```

Parameters:
* version: String, the version to [test](test.md)
* range: String, the range to [test](test.md) against
* options: Object | Boolean, the options [object](../../object/ifs/object.md); `loose` and `includePrerelease` change the matching

Returns:
* Boolean, whether the version satisfies the range

Returns `false` for an invalid version or an invalid range instead of throwing. A
prerelease version only matches when a comparator with the same major, minor and patch
also carries a prerelease, unless `includePrerelease` is set.

--------------------------
### maxSatisfying
**Returns the highest version of a list that satisfies a range**

```JavaScript
static String semver.maxSatisfying(String versions[],
    String range,
    Object | Boolean options = {});
```

Parameters:
* versions[]: String, the candidate version strings
* range: String, the range every candidate is tested against
* options: Object | Boolean, the options [object](../../object/ifs/object.md); `loose` and `includePrerelease` change the matching

Returns:
* String, the highest matching value, or `null`

Returns one of the input values, preserving its spelling, or `null` when no value
matches or the range is invalid. Versions that are not valid are ignored.

--------------------------
### minSatisfying
**Returns the lowest version of a list that satisfies a range**

```JavaScript
static String semver.minSatisfying(String versions[],
    String range,
    Object | Boolean options = {});
```

Parameters:
* versions[]: String, the candidate version strings
* range: String, the range every candidate is tested against
* options: Object | Boolean, the options [object](../../object/ifs/object.md); `loose` and `includePrerelease` change the matching

Returns:
* String, the lowest matching value, or `null`

Returns one of the input values, preserving its spelling, or `null` when no value
matches or the range is invalid. Versions that are not valid are ignored.

--------------------------
### minVersion
**Returns the lowest version that can satisfy a range**

```JavaScript
static (String version, String raw, Long major, Long minor, Long patch, String | Long prerelease[], String build[]) semver.minVersion(String range,
    Object | Boolean options = {});
```

Parameters:
* range: String, the range to inspect
* options: Object | Boolean, the options [object](../../object/ifs/object.md); `loose` and `includePrerelease` affect expansion

Returns:
* (String version, String raw, Long major, Long minor, Long patch, String|Long prerelease[], String build[]), the minimum version [object](../../object/ifs/object.md), or `null`

Returns a parsed [object](../../object/ifs/object.md) (with the same shape as `parse`) for the smallest possible
version, or `null` when an empty intersection makes the range impossible. An invalid
range throws a TypeError.

--------------------------
### gtr
**Tests whether a version is greater than every version of a range**

```JavaScript
static Boolean semver.gtr(String version,
    String range,
    Object | Boolean options = {});
```

Parameters:
* version: String, the version to [test](test.md)
* range: String, the range to compare against
* options: Object | Boolean, the options [object](../../object/ifs/object.md); `loose` and `includePrerelease` change the matching

Returns:
* Boolean, whether the version is above the whole range

Returns `false` when the version satisfies the range or when the comparison is
inconclusive. An invalid version or range throws a TypeError.

--------------------------
### ltr
**Tests whether a version is less than every version of a range**

```JavaScript
static Boolean semver.ltr(String version,
    String range,
    Object | Boolean options = {});
```

Parameters:
* version: String, the version to [test](test.md)
* range: String, the range to compare against
* options: Object | Boolean, the options [object](../../object/ifs/object.md); `loose` and `includePrerelease` change the matching

Returns:
* Boolean, whether the version is below the whole range

Returns `false` when the version satisfies the range or when the comparison is
inconclusive. An invalid version or range throws a TypeError.

--------------------------
### outside
**Tests whether a version lies outside a range in the given direction**

```JavaScript
static Boolean semver.outside(String version,
    String range,
    String hilo,
    Object | Boolean options = {});
```

Parameters:
* version: String, the version to [test](test.md)
* range: String, the range to compare against
* hilo: String, `>` for above, `<` for below
* options: Object | Boolean, the options [object](../../object/ifs/object.md); `loose` and `includePrerelease` change the matching

Returns:
* Boolean, whether the version is outside the range in that direction

The general form of `gtr` and `ltr`: `hilo` is `">"` for a version above the range or
`"<"` for one below it. Any other value throws a TypeError, as does an invalid version
or range.

--------------------------
### intersects
**Tests whether two ranges have at least one version in common**

```JavaScript
static Boolean semver.intersects(String range1,
    String range2,
    Object | Boolean options = {});
```

Parameters:
* range1: String, the first range
* range2: String, the second range
* options: Object | Boolean, the options [object](../../object/ifs/object.md); `loose` and `includePrerelease` affect expansion

Returns:
* Boolean, whether the ranges intersect

Both ranges are expanded into comparator sets; the call returns `true` when some set
of the first range is compatible with some set of the second. An invalid range throws
a TypeError.

--------------------------
### prerelease
**Returns the prerelease identifiers of a version**

```JavaScript
static Array semver.prerelease(String version,
    Object | Boolean options = {});
```

Parameters:
* version: String, the version to inspect
* options: Object | Boolean, the options [object](../../object/ifs/object.md); `loose` relaxes the syntax

Returns:
* Array, the prerelease identifiers, or `null`

Returns the identifier array (`[ 'beta', 1 ]` for `1.2.3-beta.1`) or `null` when the
version has no prerelease or is invalid. The array is a copy, so changing it does not
affect anything else.

--------------------------
### major
**Returns the major number of a version**

```JavaScript
static Long semver.major(String version,
    Object | Boolean options = {});
```

Parameters:
* version: String, the version to inspect
* options: Object | Boolean, the options [object](../../object/ifs/object.md); `loose` relaxes the syntax

Returns:
* Long, the major number

Parses the version and returns its major component. An invalid version throws a
TypeError.

--------------------------
### minor
**Returns the minor number of a version**

```JavaScript
static Long semver.minor(String version,
    Object | Boolean options = {});
```

Parameters:
* version: String, the version to inspect
* options: Object | Boolean, the options [object](../../object/ifs/object.md); `loose` relaxes the syntax

Returns:
* Long, the minor number

Parses the version and returns its minor component. An invalid version throws a
TypeError.

--------------------------
### patch
**Returns the patch number of a version**

```JavaScript
static Long semver.patch(String version,
    Object | Boolean options = {});
```

Parameters:
* version: String, the version to inspect
* options: Object | Boolean, the options [object](../../object/ifs/object.md); `loose` relaxes the syntax

Returns:
* Long, the patch number

Parses the version and returns its patch component. An invalid version throws a
TypeError.

--------------------------
### inc
**Increments a version**

```JavaScript
static String semver.inc(String version,
    String release,
    Object | Boolean options = {},
    String identifier = "",
    Integer | Boolean identifierBase = 0);
```

Parameters:
* version: String, the version to increment
* release: String, the release name
* options: Object | Boolean, the options [object](../../object/ifs/object.md); `loose` relaxes the syntax
* identifier: String, an optional prerelease identifier
* identifierBase: Integer | Boolean, the starting number, or `false` to omit it

Returns:
* String, the incremented version, or `null`

Accepts the release names `major`, `minor`, `patch`, `premajor`, `preminor`,
`prepatch`, `prerelease` and `release`. The `pre*` names drop the existing
prerelease and enter a new one; `release` removes the prerelease of a version and
throws when the version has none. `identifier` prefixes the new prerelease (for
example `dev` yields `1.2.4-dev.0`), and `identifierBase` chooses the starting number
(`0` or `1`) or `false` omits the number entirely. Returns `null` for an invalid
version or release name.

--------------------------
### diff
**Returns the kind of difference between two versions**

```JavaScript
static String semver.diff(String version1,
    String version2);
```

Parameters:
* version1: String, the first version
* version2: String, the second version

Returns:
* String, the kind of difference, or `null`

Returns `major`, `minor`, `patch`, `prerelease` or one of their `pre`-prefixed forms,
or `null` when the versions have equal precedence. An invalid version throws a
TypeError.

--------------------------
### coerce
**Coerces a string into a version**

```JavaScript
static (String version, String raw, Long major, Long minor, Long patch, String | Long prerelease[], String build[]) semver.coerce(String | Number version,
    Object | Boolean options = {});
```

Parameters:
* version: String | Number, the string or number to coerce
* options: Object | Boolean, the options [object](../../object/ifs/object.md); `rtl` scans from the right

Returns:
* (String version, String raw, Long major, Long minor, Long patch, String|Long prerelease[], String build[]), the coerced version [object](../../object/ifs/object.md), or `null`

Scans the string for the first (or, with `rtl`, the last) sequence of one to three
numbers and builds a version from it, filling missing minor and patch numbers with
zero. The first number must not be preceded by another digit. Returns `null` when no
number sequence exists.

## Static Properties
        
### SEMVER_SPEC_VERSION
**String, The Semantic Versioning specification implemented by this [module](module.md)**

```JavaScript
static readonly String semver.SEMVER_SPEC_VERSION;
```

Always `"2.0.0"`; it names the semver.org specification, not the version of the
algorithm or of the fibjs binary.

