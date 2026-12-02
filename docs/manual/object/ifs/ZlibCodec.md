# Object ZlibCodec
ZlibCodec is the base class of the [zlib](../../module/ifs/zlib.md) codec classes; build

one through [Gzip](Gzip.md), [Gunzip](Gunzip.md), [Deflate](Deflate.md), [Inflate](Inflate.md), [DeflateRaw](DeflateRaw.md), [InflateRaw](InflateRaw.md) or [Unzip](Unzip.md)

The codec classes are synchronous state machines kept for the npm ecosystem (minizlib and
tar use them): they [process](../../module/ifs/process.md) one chunk at a time with an explicit [zlib](../../module/ifs/zlib.md) flush flag and are
not streams. New code that moves data between fibjs streams should prefer the stream
factories (`zlib.createGzip(to)` and friends) or the one-shot functions. ZlibCodec itself
is abstract: it has no public constructor, and every example below obtains an instance
from a concrete subclass.

Concepts:
- **State machine**: `_processChunk(chunk, flushFlag)` feeds one chunk and returns the
  bytes produced so far; the flush flag selects Z_NO_FLUSH (buffer), Z_SYNC_FLUSH (emit
  the pending output) or Z_FINISH (end the stream). A call may return an empty [Buffer](Buffer.md).
  When the stream ends the codec resets itself, so the same instance can [process](../../module/ifs/process.md) a new
  message without an explicit `reset`.
- **Constructor parameters**: `level` (default Z_DEFAULT_COMPRESSION, -1), `windowBits`
  (default per class: gzip 31, [zlib](../../module/ifs/zlib.md) 15, raw -15, unzip 47), `memLevel` (1 to 9, default 8)
  and `strategy` (default Z_DEFAULT_STRATEGY, 0) are passed to [zlib](../../module/ifs/zlib.md) unchanged. A `level`
  outside -1..9 is rejected with a RangeError whose code is `ERR_OUT_OF_RANGE`, and an
  option of the wrong type throws ERR_INVALID_ARG_TYPE; an invalid `windowBits`,
  `memLevel` or `strategy` leaves the codec closed and the first use throws
  ERR_ZLIB_BINDING_CLOSED.
  `params(level, strategy)` changes the parameters of a deflating codec after creation.
- **Close semantics**: `close` releases the [zlib](../../module/ifs/zlib.md) state and is idempotent; afterwards
  `_processChunk` and `params` throw ERR_ZLIB_BINDING_CLOSED while `reset` becomes a
  no-op. The `_handle` property is a compatibility shim whose `close()` method does
  nothing.
- **No events**: the class inherits [EventEmitter](EventEmitter.md) for API compatibility, but no codec
  emits events: there are no 'data'/'end'/'error' events,
  no pipe and no readable side.

Obtained from:
- `new [zlib.Gzip](../../module/ifs/zlib.md#Gzip)(opts)` — compress to the gzip container;
- `new [zlib.Gunzip](../../module/ifs/zlib.md#Gunzip)(opts)` — decompress gzip data;
- `new [zlib.Deflate](../../module/ifs/zlib.md#Deflate)(opts)` / `new [zlib.Inflate](../../module/ifs/zlib.md#Inflate)(opts)` — the [zlib](../../module/ifs/zlib.md) format;
- `new [zlib.DeflateRaw](../../module/ifs/zlib.md#DeflateRaw)(opts)` / `new [zlib.InflateRaw](../../module/ifs/zlib.md#InflateRaw)(opts)` — raw deflate;
- `new [zlib.Unzip](../../module/ifs/zlib.md#Unzip)(opts)` — decompress gzip or [zlib](../../module/ifs/zlib.md) data with format detection.

Example 1 — a codec pair compresses and decompresses in memory:

```JavaScript
const zlib = require('zlib');
const C = zlib.constants;

const gzip = new zlib.Gzip(); // no options: default level
const packed = gzip._processChunk('hello, world', C.Z_FINISH);

const gunzip = new zlib.Gunzip();
console.log(gunzip._processChunk(packed, C.Z_FINISH).toString()); // hello, world
```

Example 2 — chunked processing with explicit flush flags:

```JavaScript
const zlib = require('zlib');
const C = zlib.constants;

const gzip = new zlib.Gzip();
// Z_NO_FLUSH absorbs the first chunk; Z_SYNC_FLUSH would emit it immediately.
const first = gzip._processChunk('hello, ', C.Z_NO_FLUSH);
const last = gzip._processChunk('world', C.Z_FINISH);
const packed = Buffer.concat([first, last]);

console.log(zlib.gunzip(packed).toString()); // hello, world
```

Example 3 — one instance handles several messages:

```JavaScript
const zlib = require('zlib');
const C = zlib.constants;

const gzip = new zlib.Gzip();
// Z_FINISH resets the codec, so a second message can follow without reset().
const first = gzip._processChunk('first', C.Z_FINISH);
const second = gzip._processChunk('second', C.Z_FINISH);

console.log(zlib.gunzip(first).toString(), zlib.gunzip(second).toString());
// first second
```

## Inheritance
```dot
digraph {
    node [fontname="Helvetica,sans-Serif", fontsize=10, shape="record", style="filled", fillcolor="white"];

    object [tooltip="object", URL="object.md", label="{object|toString()\ltoJSON()\l}"];
    EventEmitter [tooltip="EventEmitter", URL="EventEmitter.md", label="{EventEmitter|new EventEmitter()\l|EventEmitter\l|addAbortListener()\lonce()\lon()\l|defaultMaxListeners\l|on()\laddListener()\laddEventListener()\lprependListener()\lonce()\lprependOnceListener()\loff()\lremoveListener()\lremoveEventListener()\lremoveAllListeners()\lsetMaxListeners()\lgetMaxListeners()\llisteners()\lrawListeners()\llistenerCount()\leventNames()\lemit()\l}"];
    ZlibCodec [tooltip="ZlibCodec", fillcolor="lightgray", id="me", label="{ZlibCodec|_handle\l|_processChunk()\lclose()\lreset()\lparams()\l}"];
    BrotliCompress [tooltip="BrotliCompress", URL="BrotliCompress.md", label="{BrotliCompress}"];
    BrotliDecompress [tooltip="BrotliDecompress", URL="BrotliDecompress.md", label="{BrotliDecompress}"];
    Deflate [tooltip="Deflate", URL="Deflate.md", label="{Deflate}"];
    DeflateRaw [tooltip="DeflateRaw", URL="DeflateRaw.md", label="{DeflateRaw}"];
    Gunzip [tooltip="Gunzip", URL="Gunzip.md", label="{Gunzip}"];
    Gzip [tooltip="Gzip", URL="Gzip.md", label="{Gzip}"];
    Inflate [tooltip="Inflate", URL="Inflate.md", label="{Inflate}"];
    InflateRaw [tooltip="InflateRaw", URL="InflateRaw.md", label="{InflateRaw}"];
    Unzip [tooltip="Unzip", URL="Unzip.md", label="{Unzip}"];
    ZstdCompress [tooltip="ZstdCompress", URL="ZstdCompress.md", label="{ZstdCompress}"];
    ZstdDecompress [tooltip="ZstdDecompress", URL="ZstdDecompress.md", label="{ZstdDecompress}"];

    object -> EventEmitter [dir=back];
    EventEmitter -> ZlibCodec [dir=back];
    ZlibCodec -> BrotliCompress [dir=back];
    ZlibCodec -> BrotliDecompress [dir=back];
    ZlibCodec -> Deflate [dir=back];
    ZlibCodec -> DeflateRaw [dir=back];
    ZlibCodec -> Gunzip [dir=back];
    ZlibCodec -> Gzip [dir=back];
    ZlibCodec -> Inflate [dir=back];
    ZlibCodec -> InflateRaw [dir=back];
    ZlibCodec -> Unzip [dir=back];
    ZlibCodec -> ZstdCompress [dir=back];
    ZlibCodec -> ZstdDecompress [dir=back];
}
```

## Static Methods
        
### addAbortListener
**Registers a one-shot abort handler on an [AbortSignal](AbortSignal.md)**

```JavaScript
static Object ZlibCodec.addAbortListener(EventEmitter signal,
    Function(Object ev) func);
```

Parameters:
* signal: [EventEmitter](EventEmitter.md), the [AbortSignal](AbortSignal.md) [object](object.md) to listen to
* func: Function(Object ev), the handler for the abort event

Returns:
* Object, returns a Disposable [object](object.md) containing a `[Symbol.dispose]` method

The handler is called at most once when the signal is aborted, and it is removed from the
signal afterwards. If the signal is already aborted the handler is invoked synchronously.
The returned [object](object.md) has a `[Symbol.dispose]()` method that removes the handler, so it can be
released before the abort happens.

Example — abort handling with automatic cleanup:

```JavaScript
const events = require('events');

const controller = new AbortController();
const disposable = events.addAbortListener(controller.signal,
    () => console.log('aborted'));

controller.abort(); // aborted
disposable[Symbol.dispose](); // safe to call after the listener fired
console.log(controller.signal.listenerCount('abort')); // 0
```

--------------------------
### once
**Creates a Promise resolved by the next occurrence of an event**

```JavaScript
static Object ZlibCodec.once(EventEmitter emitter,
    Value ev,
    Object options = {});
```

Parameters:
* emitter: [EventEmitter](EventEmitter.md), the event emitter [object](object.md) to listen to
* ev: Value, the event name to listen for
* options: Object, optional parameter [object](object.md)

Returns:
* Object, returns a Promise that resolves with the array of event parameters

The Promise resolves with the array of the emit arguments when the event fires; it rejects
when `error` is emitted while waiting, unless the waited event is `error` itself, or when
the signal option aborts. The temporary listeners are removed when the Promise settles.

options supports the following option:

```JavaScript
// fragment: options
({
    "signal": null // AbortSignal; aborting rejects the Promise with an AbortError
});
```

Example — awaiting the next occurrence of an event:

```JavaScript
const EventEmitter = require('events');

(async () => {
    const emitter = new EventEmitter();
    const waiting = EventEmitter.once(emitter, 'ready');

    emitter.emit('ready', 200, 'ok');
    console.log(JSON.stringify(await waiting)); // [200,"ok"]
})();
```

--------------------------
### on
**Creates an async iterator that yields event occurrences**

```JavaScript
static Object ZlibCodec.on(EventEmitter emitter,
    Value ev,
    Object options = {});
```

Parameters:
* emitter: [EventEmitter](EventEmitter.md), the event emitter [object](object.md) to listen to
* ev: Value, the event name to listen for
* options: Object, optional parameter [object](object.md)

Returns:
* Object, returns an AsyncIterator [object](object.md)

Each next() resolves with `{ value: [args...], done: false }` when the event fires and with
`{ done: true }` after an event named in the `close` option fires or the signal aborts; an
`error` event rejects the pending call. The listeners are registered when the iterator is
created and removed when the iteration ends or the signal aborts.

options supports the following options:

```JavaScript
// fragment: options
({
    "signal": null, // AbortSignal; aborting rejects pending and future next() calls
    "close": [] // event names; the first one to fire ends the iteration
});
```

Example — iterating the occurrences of an event:

```JavaScript
const EventEmitter = require('events');

(async () => {
    const emitter = new EventEmitter();
    const iterator = EventEmitter.on(emitter, 'data', {
        close: ['end']
    });

    emitter.emit('data', 1);
    emitter.emit('data', 2);
    emitter.emit('end');

    for await (const args of iterator)
    console.log(JSON.stringify(args)); // [1] then [2]
})();
```

## Static Properties
        
### defaultMaxListeners
**Integer, The [process](../../module/ifs/process.md)-wide default listener limit reported by getMaxListeners()**

```JavaScript
static Integer ZlibCodec.defaultMaxListeners;
```

Defaults to 10. Assigning a value changes getMaxListeners() for every emitter that never
called setMaxListeners(); an emitter with an explicit limit keeps it. The limit is
informational: fibjs never warns when the number of listeners exceeds it.

## Properties
        
### _handle
**Value, A compatibility handle [object](object.md)**

```JavaScript
Value ZlibCodec._handle;
```

`_handle` returns a plain [object](object.md)
that only carries a no-op `close()` method, and the property can be read or
overwritten without affecting the codec; it exists so packages that probe
`_handle.close` keep working.

## Methods
        
### _processChunk
**Processes one chunk of data synchronously and returns the bytes produced so far**

```JavaScript
Buffer ZlibCodec._processChunk(Buffer | String chunk,
    Integer flushFlag);
```

Parameters:
* chunk: [Buffer](Buffer.md) | String, the data to [process](../../module/ifs/process.md)
* flushFlag: Integer, flush flag, see [zlib.constants](../../module/ifs/zlib.md#constants).Z_NO_FLUSH and others

Returns:
* [Buffer](Buffer.md), returns the processed data

`chunk` may be a [Buffer](Buffer.md) or a string; a string is encoded as utf8. `flushFlag` is one
of the [zlib](../../module/ifs/zlib.md) flush flags from `zlib.constants`: Z_NO_FLUSH buffers the input and the
return value may then be an empty [Buffer](Buffer.md); Z_SYNC_FLUSH emits everything produced so
far and keeps the stream decodable; Z_FINISH ends the message, writes the trailer and
resets the codec, which can then [process](../../module/ifs/process.md) a new message. Both arguments are required.
Corrupt input, or an out-of-range flush flag on a deflating codec, throws an Error
with `code` `Z_DATA_ERROR` or `Z_STREAM_ERROR`; after `close` the error is
ERR_ZLIB_BINDING_CLOSED. No callback form is provided.

Example — two writes and a finish through a [Gzip](Gzip.md) codec:

```JavaScript
const zlib = require('zlib');
const C = zlib.constants;

const gzip = new zlib.Gzip();
const part1 = gzip._processChunk(Buffer.from('hello '), C.Z_NO_FLUSH);
const part2 = gzip._processChunk(Buffer.from('world'), C.Z_FINISH);

console.log(zlib.gunzip(Buffer.concat([part1, part2])).toString());
// hello world
```

--------------------------
### close
**Closes the codec and releases its [zlib](../../module/ifs/zlib.md) state**

```JavaScript
ZlibCodec.close();
```

`close` is idempotent. Afterwards `_processChunk` and `params` throw
ERR_ZLIB_BINDING_CLOSED ("[zlib](../../module/ifs/zlib.md) binding closed") and `reset` does nothing. A codec
that was left closed by an invalid constructor option can still be closed. No callback
is accepted and no 'close' event is emitted.

Example — the codec rejects work after close:

```JavaScript
const zlib = require('zlib');
const C = zlib.constants;

const gzip = new zlib.Gzip();
gzip.close();
try {
    gzip._processChunk('hello', C.Z_FINISH);
} catch (e) {
    console.log(e.code, e.number); // ERR_ZLIB_BINDING_CLOSED ERR_INVALID_STATE
}
```

--------------------------
### reset
**Resets the codec state so that it starts a new stream**

```JavaScript
ZlibCodec.reset();
```

For a deflating codec the compression state and dictionary are discarded; for an
inflating codec the decoder is rewound. `reset` is rarely needed because a codec
resets itself when Z_FINISH reaches the end of the stream; after `close` it is a
no-op, and it never throws.

Example — reuse a [Deflate](Deflate.md) codec for two messages:

```JavaScript
const zlib = require('zlib');
const C = zlib.constants;

const deflate = new zlib.Deflate();
const first = deflate._processChunk('first', C.Z_FINISH);
deflate.reset();
const second = deflate._processChunk('second', C.Z_FINISH);

console.log(zlib.inflate(first).toString(), zlib.inflate(second).toString());
// first second
```

--------------------------
### params
**Dynamically updates the compression parameters of a deflating codec**

```JavaScript
ZlibCodec.params(Integer level,
    Integer strategy);
```

Parameters:
* level: Integer, compression level
* strategy: Integer, compression strategy

Only `Gzip`, `Deflate` and `DeflateRaw` accept this call; an inflating codec
(`Gunzip`, `Inflate`, `InflateRaw`, `Unzip`) throws the invalid-call error [20009],
and a closed codec throws ERR_ZLIB_BINDING_CLOSED. `level` and `strategy` are passed
to [zlib](../../module/ifs/zlib.md)'s deflateParams, which can only apply them between blocks and does not
recover output that was pending, so call `params` before feeding data or between
messages. The return value of the underlying call is ignored: an invalid level or
strategy is silently discarded.

Example — switching a [Gzip](Gzip.md) codec to level 1 changes the next message:

```JavaScript
const zlib = require('zlib');
const C = zlib.constants;

const gzip = new zlib.Gzip();
const first = gzip._processChunk('hello', C.Z_FINISH); // XFL byte 0 (default)
gzip.params(zlib.BEST_SPEED, C.Z_DEFAULT_STRATEGY);
const second = gzip._processChunk('hello', C.Z_FINISH); // XFL byte 4 (fastest)

console.log(first[8], second[8]); // 0 4
console.log(zlib.gunzip(first).toString(), zlib.gunzip(second).toString());
// hello hello
```

--------------------------
### on
**Appends an event handler to the emitter**

```JavaScript
Object ZlibCodec.on(Value ev,
    Function(...args) func);
```

Parameters:
* ev: Value, the event name to bind
* func: Function(...args), the event handler function, called with the emit arguments

Returns:
* Object, returns the event [object](object.md) itself for chaining

The listener is called with the arguments of emit() and `this` set to the emitter; the
emitter itself is returned so registrations can be chained. The same function may be
registered several times for one event and each copy is called. See the class documentation
for the dispatch order.

--------------------------
**Appends several event handlers to the emitter**

```JavaScript
Object ZlibCodec.on(EventMap map);
```

Parameters:
* map: [EventMap](../../object/ifs/EventMap.md), the event mapping; [object](object.md) property names are used as event names

Returns:
* Object, returns the event [object](object.md) itself for chaining

Every enumerable property of the map whose value is a function is registered under its
property name. Properties are processed in order; a value that is not a function makes the
call fail with an invalid-type error while entries processed before it stay registered.

Example — registering several handlers at once:

```JavaScript
const EventEmitter = require('events');

const emitter = new EventEmitter();
emitter.on({
    connect: () => console.log('connect'),
    close: () => console.log('close')
});

emitter.emit('connect'); // connect
emitter.emit('close'); // close
```

--------------------------
### addListener
**Appends an event handler to the emitter**

```JavaScript
Object ZlibCodec.addListener(Value ev,
    Function(...args) func);
```

Parameters:
* ev: Value, the event name to bind
* func: Function(...args), the event handler function

Returns:
* Object, returns the event [object](object.md) itself for chaining

Alias of on(ev, func).

--------------------------
**Appends several event handlers to the emitter**

```JavaScript
Object ZlibCodec.addListener(EventMap map);
```

Parameters:
* map: [EventMap](../../object/ifs/EventMap.md), the event mapping; [object](object.md) property names are used as event names

Returns:
* Object, returns the event [object](object.md) itself for chaining

Alias of on(map).

--------------------------
### addEventListener
**Appends an event handler to the emitter with an options [object](object.md)**

```JavaScript
Object ZlibCodec.addEventListener(Value ev,
    Function(...args) func,
    Object options = {});
```

Parameters:
* ev: Value, the event name to bind
* func: Function(...args), the event handler function, called with the emit arguments
* options: Object, the options of the event handler

Returns:
* Object, returns the event [object](object.md) itself for chaining

Web-style alias of on(); the only supported option is `once`, which registers a one-shot
handler exactly like once(). The listener receives the plain emit arguments and not an [Event](Event.md)
[object](object.md); see the [DOMEvent](DOMEvent.md) class for the DOM-style event [object](object.md) used by [AbortSignal](AbortSignal.md) and
fetch-style APIs.

options supports the following option:

```JavaScript
// fragment: options
({
    "once": false // when true, the handler is removed before its single invocation
});
```

Example — a one-shot DOM-style registration:

```JavaScript
const EventEmitter = require('events');

const emitter = new EventEmitter();
emitter.addEventListener('ping', () => console.log('ping'), {
    once: true
});

emitter.emit('ping'); // ping
console.log(emitter.emit('ping')); // false
console.log(emitter.listenerCount('ping')); // 0
```

--------------------------
### prependListener
**Inserts an event handler at the front of the queue**

```JavaScript
Object ZlibCodec.prependListener(Value ev,
    Function(...args) func);
```

Parameters:
* ev: Value, the event name to bind
* func: Function(...args), the event handler function

Returns:
* Object, returns the event [object](object.md) itself for chaining

The listener is called before the listeners registered with on()/addListener() the next time
the event is emitted. When several prependListener() calls are made, the last one registered
is called first, because every call inserts at the same position.

Example — insertion at the front of the queue:

```JavaScript
const EventEmitter = require('events');

const emitter = new EventEmitter();
emitter.on('order', () => console.log('on'));
emitter.prependListener('order', () => console.log('prepend'));

emitter.emit('order'); // prepend, then on
```

--------------------------
**Inserts several event handlers at the front of the queue**

```JavaScript
Object ZlibCodec.prependListener(EventMap map);
```

Parameters:
* map: [EventMap](../../object/ifs/EventMap.md), the event mapping; [object](object.md) property names are used as event names

Returns:
* Object, returns the event [object](object.md) itself for chaining

Map form of prependListener(); every function property is inserted at the front, so the
properties of the map are called in reverse order.

--------------------------
### once
**Appends a one-shot event handler to the emitter**

```JavaScript
Object ZlibCodec.once(Value ev,
    Function(...args) func);
```

Parameters:
* ev: Value, the event name to bind
* func: Function(...args), the event handler function

Returns:
* Object, returns the event [object](object.md) itself for chaining

The handler is wrapped and removes itself from the queue before it is called, so it runs at
most once. off() removes it when passed the original function, listeners() returns the
original function, and rawListeners() returns the internal wrapper whose `_func` property
holds the original. See Example 2 in the class documentation.

--------------------------
**Appends several one-shot event handlers to the emitter**

```JavaScript
Object ZlibCodec.once(EventMap map);
```

Parameters:
* map: [EventMap](../../object/ifs/EventMap.md), the event mapping; [object](object.md) property names are used as event names

Returns:
* Object, returns the event [object](object.md) itself for chaining

Map form of once(); every function property is registered as a one-shot listener under its
property name.

--------------------------
### prependOnceListener
**Inserts a one-shot event handler at the front of the queue**

```JavaScript
Object ZlibCodec.prependOnceListener(Value ev,
    Function(...args) func);
```

Parameters:
* ev: Value, the event name to bind
* func: Function(...args), the event handler function

Returns:
* Object, returns the event [object](object.md) itself for chaining

Combines prependListener() and once(): the handler is called first and only once, and it is
removed before its invocation.

--------------------------
**Inserts several one-shot event handlers at the front of the queue**

```JavaScript
Object ZlibCodec.prependOnceListener(EventMap map);
```

Parameters:
* map: [EventMap](../../object/ifs/EventMap.md), the event mapping; [object](object.md) property names are used as event names

Returns:
* Object, returns the event [object](object.md) itself for chaining

Map form of prependOnceListener(); every function property is inserted as a one-shot
listener, and the properties of the map are called in reverse order.

--------------------------
### off
**Removes an event handler from the emitter**

```JavaScript
Object ZlibCodec.off(Value ev,
    Function(...args) func);
```

Parameters:
* ev: Value, the event name to unbind
* func: Function(...args), the event handler function

Returns:
* Object, returns the event [object](object.md) itself for chaining

The first matching listener is removed; when the same function was registered several times
only one copy is removed per call, so repeat the call to remove the others. A once() wrapper
is matched by its original function as well. Removing a listener emits the `removeListener`
meta event after the removal.

--------------------------
**Removes all event handlers of one event**

```JavaScript
Object ZlibCodec.off(Value ev);
```

Parameters:
* ev: Value, the event name to unbind

Returns:
* Object, returns the event [object](object.md) itself for chaining

Every listener of the event is removed and `removeListener` is emitted once per removed
listener. The call succeeds when the event has no listener.

Example — removing every listener of one event:

```JavaScript
const EventEmitter = require('events');

const emitter = new EventEmitter();
emitter.on('data', () => console.log('first'));
emitter.on('data', () => console.log('second'));

emitter.off('data');
console.log(emitter.emit('data')); // false
```

--------------------------
**Removes several event handlers from the emitter**

```JavaScript
Object ZlibCodec.off(EventMap map);
```

Parameters:
* map: [EventMap](../../object/ifs/EventMap.md), the event mapping; [object](object.md) property names are used as event names

Returns:
* Object, returns the event [object](object.md) itself for chaining

Every enumerable property of the map whose value is a function names an event from which
that function is removed (one copy per event). A value that is not a function makes the call
fail with an invalid-type error.

--------------------------
### removeListener
**Removes an event handler from the emitter**

```JavaScript
Object ZlibCodec.removeListener(Value ev,
    Function(...args) func);
```

Parameters:
* ev: Value, the event name to unbind
* func: Function(...args), the event handler function

Returns:
* Object, returns the event [object](object.md) itself for chaining

Alias of off(ev, func).

--------------------------
**Removes all event handlers of one event**

```JavaScript
Object ZlibCodec.removeListener(Value ev);
```

Parameters:
* ev: Value, the event name to unbind

Returns:
* Object, returns the event [object](object.md) itself for chaining

Alias of off(ev).

--------------------------
**Removes several event handlers from the emitter**

```JavaScript
Object ZlibCodec.removeListener(EventMap map);
```

Parameters:
* map: [EventMap](../../object/ifs/EventMap.md), the event mapping; [object](object.md) property names are used as event names

Returns:
* Object, returns the event [object](object.md) itself for chaining

Alias of off(map).

--------------------------
### removeEventListener
**Removes an event handler with an options [object](object.md)**

```JavaScript
Object ZlibCodec.removeEventListener(Value ev,
    Function(...args) func,
    Object options = {});
```

Parameters:
* ev: Value, the event name to unbind
* func: Function(...args), the event handler function
* options: Object, the options of the event handler, ignored

Returns:
* Object, returns the event [object](object.md) itself for chaining

Web-style alias of off(ev, func); the options [object](object.md) is accepted and ignored, and a once()
wrapper is matched by its original function like off().

--------------------------
### removeAllListeners
**Removes all listeners of one event**

```JavaScript
Object ZlibCodec.removeAllListeners(Value ev);
```

Parameters:
* ev: Value, the event name to remove

Returns:
* Object, returns the event [object](object.md) itself for chaining

Equivalent to off(ev): every listener of the event is removed, including once() wrappers
matched by their original function, and `removeListener` is emitted once per removal.

--------------------------
**Removes all listeners of the given events, or of the whole emitter**

```JavaScript
Object ZlibCodec.removeAllListeners(Array evs = []);
```

Parameters:
* evs: Array, the event names to remove

Returns:
* Object, returns the event [object](object.md) itself for chaining

An empty array — including the no-argument call, because the parameter defaults to [] —
clears every string-keyed event; symbol-keyed listeners are left in place. A non-empty array clears each named event as
removeAllListeners(ev) does.

Example — clearing selected events and the whole emitter:

```JavaScript
const EventEmitter = require('events');

const emitter = new EventEmitter();
emitter.on('a', () => {});
emitter.on('b', () => {});
emitter.on('c', () => {});

emitter.removeAllListeners(['a', 'b']);
console.log(emitter.listenerCount('a'), emitter.listenerCount('c')); // 0 1

emitter.removeAllListeners();
console.log(emitter.eventNames().length); // 0
```

--------------------------
### setMaxListeners
**Stores the listener limit of the emitter**

```JavaScript
EventEmitter ZlibCodec.setMaxListeners(Integer n,
    Value event = undefined);
```

Parameters:
* n: Integer, the listener limit
* event: Value, the event name reported with the limit; the limit stays emitter-wide

Returns:
* [EventEmitter](EventEmitter.md), returns the current emitter [object](object.md)

The limit is emitter-wide and is also enforced: adding a listener past it emits a
`MaxListenersExceededWarning` through `process.emitWarning`, once per event name, which
is how Node makes a leaking emitter visible. A negative value throws a RangeError
(`ERR_OUT_OF_RANGE`); `0` disables the warning and `Infinity` never reaches it.

The second argument is the event name Node accepts for diagnostics; like Node, the limit
it stores is still emitter-wide, so every `getMaxListeners(name)` returns the same value.

Example — a limit that actually warns:

```JavaScript
const events = require('events');

const emitter = new events.EventEmitter();
emitter.setMaxListeners(1);
process.on('warning', (w) => console.log(w.name));
emitter.on('x', () => {});
emitter.on('x', () => {}); // MaxListenersExceededWarning
```

--------------------------
### getMaxListeners
**Returns the listener limit of the emitter**

```JavaScript
Integer ZlibCodec.getMaxListeners(Value event = undefined);
```

Parameters:
* event: Value, the event name Node accepts; the answer is the same for every name

Returns:
* Integer, returns the default limit

Returns the value set by setMaxListeners(), or the [process](../../module/ifs/process.md)-wide defaultMaxListeners (10)
when no explicit value was set. The optional event name is accepted for Node
compatibility and does not change the answer.

--------------------------
### listeners
**Returns a copy of the listener array of an event**

```JavaScript
Array ZlibCodec.listeners(Value ev);
```

Parameters:
* ev: Value, the event name to query

Returns:
* Array, returns the listener array of the specified event

One-shot wrappers are unwrapped, so the result contains the functions passed to
on()/once() and can be passed to off(); an unknown event produces an empty array.

Example — once() listeners are returned unwrapped:

```JavaScript
const EventEmitter = require('events');

const emitter = new EventEmitter();

function onTick() {
    console.log('tick');
}

emitter.once('tick', onTick);
console.log(emitter.listeners('tick')[0] === onTick); // true
console.log(emitter.rawListeners('tick')[0] === onTick); // false
```

--------------------------
### rawListeners
**Returns the internal listener array of an event**

```JavaScript
Array ZlibCodec.rawListeners(Value ev);
```

Parameters:
* ev: Value, the event name to query

Returns:
* Array, returns the listener array of the specified event

The array is not unwrapped: a listener registered with once() appears as the internal
wrapper function whose `_func` property holds the original function. An unknown event
produces an empty array.

--------------------------
### listenerCount
**Returns the number of listeners of an event**

```JavaScript
Integer ZlibCodec.listenerCount(Value ev);
```

Parameters:
* ev: Value, the event name to query

Returns:
* Integer, returns the number of listeners of the specified event

One-shot listeners count as one and an unknown event returns 0.

--------------------------
**Returns the number of listeners of an event on another [object](object.md)**

```JavaScript
Integer ZlibCodec.listenerCount(Value o,
    Value ev);
```

Parameters:
* o: Value, the [object](object.md) to query
* ev: Value, the event name to query

Returns:
* Integer, returns the number of listeners of the specified event

Counts without requiring the target to be an [EventEmitter](EventEmitter.md): any [object](object.md) with registered
events can be queried. The call is normally written as
`EventEmitter.listenerCount(target, 'data')`.

Example — counting the listeners of another [object](object.md):

```JavaScript
const EventEmitter = require('events');

const emitter = new EventEmitter();
emitter.on('data', () => {});
emitter.on('data', () => {});

console.log(EventEmitter.listenerCount(emitter, 'data')); // 2
```

--------------------------
### eventNames
**Returns the names of the events with at least one listener**

```JavaScript
Array ZlibCodec.eventNames();
```

Returns:
* Array, returns the array of event names

Only string-keyed events are reported; symbol-keyed events are omitted and numeric event
names are returned as numbers.

--------------------------
### emit
**Emits an event and returns whether a listener was called**

```JavaScript
Boolean ZlibCodec.emit(Value ev,
    ...args);
```

Parameters:
* ev: Value, event name
* args: ..., event parameters, which are passed to the event handler

Returns:
* Boolean, returns whether the event had a listener to respond to it

Listeners are called as described by the dispatch model in the class documentation: the
first one runs synchronously on the current fiber, the remaining ones run in parallel
fibers, and the call returns after all of them finish; an exception raised by a listener is
thrown back to the caller. Emitting `error` with no listener throws instead of returning
false: an Error argument is thrown as-is and any other value is wrapped in
`Error("Unhandled error. (...)")`. [Event](Event.md) names are strings or symbols; `emit()` does not
match a listener registered with a numeric name.

--------------------------
### toString
**Returns the string form of the [object](object.md)**

```JavaScript
String ZlibCodec.toString();
```

Returns:
* String, returns the string form of the [object](object.md)

The base implementation reports an error: a native [object](object.md) has no implicit
text form, and only the classes whose value can be written as a string
override the member. [Buffer](Buffer.md) returns its content decoded with the given
[encoding](../../module/ifs/encoding.md), [HttpCookie](HttpCookie.md) returns "name=value", and so on; an override commonly
accepts optional arguments ([Buffer.toString](Buffer.md#toString) takes [encoding](../../module/ifs/encoding.md), start and
end) that are not part of this declaration.

Calling the member on a class that does not override it throws
"<Class>: the [object](object.md) can not be converted to string.", which is the
behavior to rely on when probing whether a value has a string form. See
toJSON for the serialization hook.

--------------------------
### toJSON
**Returns the JSON representation of the [object](object.md)**

```JavaScript
Value ZlibCodec.toJSON(String key = "");
```

Parameters:
* key: String, the property name of the value being serialized

Returns:
* Value, returns the JSON-serializable value

JSON.stringify(value) calls value.toJSON(key) when the member exists and
serializes the returned value in its place; the key argument carries the
property name of the value inside its parent [object](object.md) (an empty string at
the top level) and may be used to build a keyed form. The base
implementation returns a plain [object](object.md) holding the readable properties of
the instance, so a native [object](object.md) serializes without per-class code; a
class with a portable shape such as [Buffer](Buffer.md) overrides it, and a JavaScript
class may override it in the same way.

The member is normally reached through JSON.stringify rather than called
directly; calling it returns the same value JSON.stringify would
serialize.

