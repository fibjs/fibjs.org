# Module performance
Provides the performance timeline API: a monotonic clock plus named marks and measures for measuring and instrumenting application timings

Main capabilities:

- **Clock**: `now` reads the monotonic high-resolution clock;
- **Marks**: `mark` records a named timestamp and `clearMarks` removes them;
- **Measures**: `measure` computes a duration; `clearMeasures` is a compatibility no-op;
- **Timeline queries**: `getEntries`, `getEntriesByType` and `getEntriesByName` read the marks;
- **Observation**: `PerformanceObserver` receives marks and measures as they are recorded;
- **Resource timing**: `markResourceTiming` is a compatibility stub that records nothing.

The [module](module.md) is available as `require('[perf_hooks](perf_hooks.md)').performance` and as the [global](global.md) `performance`;
both names refer to the same [object](../../object/ifs/object.md).

Concepts:

- **Monotonic clock**: `now()` returns the milliseconds elapsed since the fibjs runtime started,
  as a floating-point number with sub-millisecond resolution. It never goes backwards and has no
  relation to the wall clock (use Date for calendar time); only a difference between two readings
  is meaningful.
- **Entry [types](types.md)**: only `mark` and `measure` entries are ever produced; there is no navigation,
  resource, paint or user-timing buffer, and an observer registered for another type never fires.
- **Marks**: a mark is a named timestamp that can carry an arbitrary `detail` and whose
  `startTime` can be overridden. Marks are keyed by name, so marking the same name again replaces
  the previous entry.
- **Measures**: a measure is a computed duration derived from two mark names, from explicit
  numbers, or from `start` plus `duration`. Measures are **not stored** in the timeline:
  `getEntries`/`getEntriesByType`/`getEntriesByName` only ever return marks and `clearMeasures`
  does nothing; a measure reaches the program exclusively through a [PerformanceObserver](../../object/ifs/PerformanceObserver.md).
- **Observers vs polling**: `getEntries*` is a snapshot of the marks recorded so far, while an
  observer is notified about new entries. Records are queued synchronously, so `takeRecords()`
  can drain them before the callback runs; the callback itself runs when the current fiber yields.
- **Profiling**: this [module](module.md) only records user-defined marks and measures. For CPU profiling use
  the `--prof` family of CLI options; for heap inspection use the [v8](v8.md) [module](module.md).

Import:

```JavaScript
const {
    performance,
    PerformanceObserver
} = require('perf_hooks');
// the same objects are available as the globals `performance` and `PerformanceObserver`
```

Example 1 — time a synchronous section with marks:

```JavaScript
const {
    performance
} = require('perf_hooks');

performance.clearMarks();
performance.mark('section-start');
let sum = 0;
for (let i = 0; i < 100000; i++)
    sum += i;
performance.mark('section-end', {
    detail: sum
});
performance.measure('section', 'section-start', 'section-end');

const entry = performance.getEntriesByName('section-end')[0];
console.log(entry.entryType, entry.duration, entry.detail); // mark 0 4999950000
console.log(performance.getEntriesByType('measure').length); // 0, measures are not stored
```

Example 2 — compute a measure from explicit timestamps and observe it:

```JavaScript
const {
    performance,
    PerformanceObserver
} = require('perf_hooks');

performance.clearMarks();
const observer = new PerformanceObserver(() => {});
observer.observe({
    entryTypes: ['measure']
});

performance.measure('startup', {
    start: 0,
    duration: 12.5,
    detail: {
        phase: 'boot'
    }
});

const measure = observer.takeRecords()[0];
console.log(measure.name, measure.entryType); // startup measure
console.log(measure.startTime, measure.duration); // 0 12.5
console.log(measure.detail.phase); // boot
observer.disconnect();
```

Example 3 — receive entries in the observer callback:

```JavaScript
const {
    performance,
    PerformanceObserver
} = require('perf_hooks');

(async () => {
    performance.clearMarks();
    let names = [];
    const observer = new PerformanceObserver((list) => {
        names = list.getEntries().map((entry) => entry.name);
    });
    observer.observe({
        entryTypes: ['mark', 'measure']
    });

    performance.mark('request-start');
    performance.measure('request', 'request-start', 'request-start');

    // the callback runs when the current fiber yields
    await new Promise((resolve) => setTimeout(resolve, 0));
    console.log(names.join(', ')); // request-start, request
    observer.disconnect();
})();
```

Notes:

- The timeline is per isolate: marks recorded inside a worker are not visible to the main isolate.
- getEntries returns the marks in an unspecified order; sort the array when a stable order is
  needed.
- A missing mark in measure fails with Error [ERR_INVALID_STATE] and messages such as
  "startMark 'x' not found".

## Static Methods
        
### clearMarks
**Clears all marks, or a single named mark**

```JavaScript
static performance.clearMarks(String name = "");
```

Parameters:
* name: String, the mark name; if empty, clears all marks

Clears the mark timeline; the same names can be marked again afterwards, and clearing a name
that does not exist is a no-op. Measures already delivered to observers are unaffected, but a
measure that references a cleared mark can no longer be created.

--------------------------
### clearMeasures
**Compatibility no-op**

```JavaScript
static performance.clearMeasures(String name = "");
```

Parameters:
* name: String, the measure name; ignored

Measures are not retained in the timeline, so there is nothing to remove and the call
always returns undefined. It exists so code written against the member keeps working;
observer delivery is not affected.

--------------------------
### mark
**Records a named timestamp in the performance timeline**

```JavaScript
static performance.mark(String name,
    (Number startTime, Variant detail) options = {});
```

Parameters:
* name: String, the mark name
* options: (Number startTime, Variant detail), the additional options

options supports the following options:

```JavaScript
// fragment: options
({
    "startTime": 0, // the timestamp to record in ms; defaults to performance.now()
    "detail": null // any value attached to the mark; defaults to undefined
});
```

Marking a name that already exists replaces the previous entry, so the timeline holds at most
one mark per name. The mark is observable through getEntries/getEntriesByType/getEntriesByName
and is delivered to observers registered for the `mark` entry type. `startTime` must be a
number: a string or boolean fails with TypeError [20005], while null is treated as absent.

Example — mark a phase with a custom offset and detail:

```JavaScript
const {
    performance
} = require('perf_hooks');

performance.clearMarks();
performance.mark('cache-warm', {
    startTime: 42.5,
    detail: {
        entries: 3
    }
});

const mark = performance.getEntriesByName('cache-warm')[0];
console.log(mark.entryType, mark.startTime, mark.duration); // mark 42.5 0
console.log(mark.detail.entries); // 3
```

--------------------------
### measure
**Creates a measure from options, or between two mark names**

```JavaScript
static performance.measure(String name,
    Object options = {});
```

Parameters:
* name: String, the measure name
* options: Object, the additional options, or the start mark name in the string overload

options supports the following options:

```JavaScript
// fragment: options
({
    "start": 0, // a mark name or a timestamp in ms; defaults to 0
    "end": null, // a mark name or a timestamp in ms; defaults to performance.now()
    "duration": null, // the duration in ms; when given, end must be omitted
    "detail": null // any value attached to the measure; defaults to undefined
});
```

The second overload, measure(name, startMark, endMark), takes mark names directly: an empty
startMark means timestamp 0 and an empty endMark means the current time. Both overloads
compute duration as end - start; a negative duration is accepted. A string start or
end that names a missing mark fails with Error [ERR_INVALID_STATE] and "startMark 'x' not found" or
"endMark 'x' not found"; `duration` together with `end` fails with "end must not be specified
when duration is specified"; a start or end that is neither string nor number fails with
"start must be a string or number" or "end must be a string or number". Combining a
mark-name `start` with `duration` is a known deviation: the end is computed before the mark
is resolved, so the recorded duration is `duration - mark.startTime`; use `end` with a mark
name, or a numeric `start`, instead.

Measures are not stored in the timeline: they are delivered only to [PerformanceObserver](../../object/ifs/PerformanceObserver.md)
instances registered for `measure` and never appear in getEntries/getEntriesByType/
getEntriesByName.

Example — measure a span between two marks with an explicit detail:

```JavaScript
const {
    performance,
    PerformanceObserver
} = require('perf_hooks');

performance.clearMarks();
performance.mark('begin', {
    startTime: 10
});
performance.mark('end', {
    startTime: 15
});
const observer = new PerformanceObserver(() => {});
observer.observe({
    type: 'measure'
});

performance.measure('slice', {
    start: 'begin',
    end: 'end',
    detail: 'fast'
});

const measure = observer.takeRecords()[0];
console.log(measure.name, measure.startTime, measure.duration); // slice 10 5
console.log(measure.detail); // fast
observer.disconnect();
```

--------------------------
**Creates a measure between two mark names**

```JavaScript
static performance.measure(String name,
    String startMark = "",
    String endMark = "");
```

Parameters:
* name: String, the measure name
* startMark: String, the start mark name; if empty, uses timestamp 0
* endMark: String, the end mark name; if empty, uses the current time

Calls measure(name, startMark, endMark) with mark names: both marks must exist in the timeline
or the call fails with Error [ERR_INVALID_STATE]. An empty startMark is interpreted as timestamp 0 and an
empty endMark as the current time, mirroring the first overload; see the options overload for
the full duration rules and error messages.

--------------------------
### getEntries
**Returns a snapshot of the marks in the timeline**

```JavaScript
static PerformanceEntry performance.getEntries();
```

Returns:
* [PerformanceEntry](../../object/ifs/PerformanceEntry.md), returns all performance entries

The result is a new array with one [PerformanceMark](../../object/ifs/PerformanceMark.md) per name; measures are never included, so
only clearing the marks empties it. The underlying collection is unordered: sort the array
when a stable order is needed. The entries are the same objects that observers receive.

Example — list the current marks in a stable order:

```JavaScript
const {
    performance
} = require('perf_hooks');

performance.clearMarks();
performance.mark('a');
performance.mark('b');
console.log(performance.getEntries().map((entry) => entry.name).sort().join(', ')); // a, b
```

--------------------------
### getEntriesByType
**Returns the marks matching an entry type**

```JavaScript
static PerformanceEntry performance.getEntriesByType(String type);
```

Parameters:
* type: String, the entry type

Returns:
* [PerformanceEntry](../../object/ifs/PerformanceEntry.md), returns all performance entries

The only type that can match is `mark`, because measures are not retained: `measure` or any
unknown type returns an empty array without raising an error.

Example — `mark` matches while `measure` is always empty:

```JavaScript
const {
    performance
} = require('perf_hooks');

performance.clearMarks();
performance.mark('tick');
console.log(performance.getEntriesByType('mark').length); // 1
console.log(performance.getEntriesByType('measure').length); // 0
```

--------------------------
### getEntriesByName
**Returns the marks matching a name and an optional entry type**

```JavaScript
static PerformanceEntry performance.getEntriesByName(String name,
    String type = "");
```

Parameters:
* name: String, the entry name
* type: String, the entry type

Returns:
* [PerformanceEntry](../../object/ifs/PerformanceEntry.md), returns all performance entries

Filters the timeline by name; when type is given it must match too. Mark names are unique in
the timeline, so the result holds at most one entry.

Example — look a mark up by name, with and without a type filter:

```JavaScript
const {
    performance
} = require('perf_hooks');

performance.clearMarks();
performance.mark('load', {
    startTime: 3
});

console.log(performance.getEntriesByName('load').length); // 1
console.log(performance.getEntriesByName('load', 'mark').length); // 1
console.log(performance.getEntriesByName('load', 'measure').length); // 0
```

--------------------------
### markResourceTiming
**Compatibility stub of the resource timing hook**

```JavaScript
static performance.markResourceTiming(Object timingInfo,
    String requestedUrl,
    String initiatorType,
    Value global,
    String cacheState,
    Object bodyInfo,
    Integer responseStatus);
```

Parameters:
* timingInfo: Object, the timing information [object](../../object/ifs/object.md)
* requestedUrl: String, the requested URL
* initiatorType: String, the initiator type
* global: Value, the [global](global.md) [object](../../object/ifs/object.md); any value is accepted and ignored
* cacheState: String, the cache state
* bodyInfo: Object, the request body information
* responseStatus: Integer, the response status code

Accepts the markResourceTiming(timingInfo, requestedUrl, initiatorType, [global](global.md),
cacheState, bodyInfo, responseStatus) call and does nothing: no resource entry is created and
observers registered for `resource` never fire. The arguments are still type-checked, so all
seven must be supplied.

Example — the call is accepted and records nothing:

```JavaScript
const {
    performance
} = require('perf_hooks');

const before = performance.getEntries().length;
performance.markResourceTiming({}, 'https://example.com/', 'fetch', global, 'local', {}, 200);
console.log(performance.getEntries().length - before); // 0
```

--------------------------
### now
**Reads the monotonic high-resolution clock**

```JavaScript
static Number performance.now();
```

Returns:
* Number, returns the current [process](process.md) time

Returns the milliseconds elapsed since the fibjs runtime started as a floating-point number
with sub-millisecond resolution. The reading is monotonic and unrelated to the wall clock: use
Date for calendar time and compare two readings to measure a duration. The first reading of a
[process](process.md) is a small positive number, not an epoch timestamp.

Example — measure an interval between two readings:

```JavaScript
const {
    performance
} = require('perf_hooks');

const start = performance.now();
const end = performance.now();
console.log(typeof start, end >= start); // number true
```

## Static Properties
        
### timeOrigin
**Number, The Unix time, in milliseconds, at which the runtime started**

```JavaScript
static readonly Number performance.timeOrigin;
```

The origin the `now()` readings are relative to: `Date.now() - now()` at
any moment approximates this value, and `timeOrigin + now()` is the current
wall-clock time in milliseconds. The value is fixed once the runtime
started, so reading it twice returns the same number; it is not affected by
marks, measures or observers.

Node.js and the Web expose the same member on the [global](global.md) `performance`
[object](../../object/ifs/object.md).

