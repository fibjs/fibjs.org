# Object Digest
Streaming message-digest (hash) [object](object.md), also used for HMAC

A Digest computes a fixed-length fingerprint of a byte stream. [crypto.createHash](../../module/ifs/crypto.md#createHash)
returns an unkeyed digest of a chosen algorithm (for example 'sha256'), while
[crypto.createHmac](../../module/ifs/crypto.md#createHmac) returns the same class computing a keyed digest; for short data
the one-shot [crypto.hash](../../module/ifs/crypto.md#hash) function is usually simpler.

Concepts:
- **Streaming vs one-shot**: feed the [object](object.md) with any number of update() calls and
  finish with digest(). update() returns the [object](object.md), so calls can be chained;
  digest() is a terminal operation that returns the fingerprint.
- **Node stream compatibility**: createHash/createHmac return the same [object](object.md),
  which is also a Node Transform-compatible [object](object.md): `source.pipe(hash)` and
  `hash.write(chunk)` feed it natively, `hash.end()` finalizes it,
  `hash.read()` returns the digest in chunks (honouring setEncoding), and
  `hash.pipe(destination)` forwards the finalized digest. This is the shape
  packages such as electron-builder's hashFile expect from node:[crypto](../../module/ifs/crypto.md).
- **One-shot rule**: after digest() the [object](object.md) is finalized. Any further update(),
  digest() or size access throws "digest has been called". Create a new [object](object.md) to compute another value.
- **Encodings**: update() decodes string data with its codec argument; digest()
  encodes the result with the requested codec. Next to the [Buffer](Buffer.md) encodings ('[hex](../../module/ifs/hex.md)',
  '[base64](../../module/ifs/base64.md)', 'utf8', ...) fibjs accepts '[base32](../../module/ifs/base32.md)', '[base58](../../module/ifs/base58.md)' and the iconv character
  sets.
- **Algorithms and size**: names come from [crypto.getHashes](../../module/ifs/crypto.md#getHashes) and are matched
  case-insensitively ('sha256', 'SHA-256' and 'sha-256' all work). `size` reports
  the output length in bytes, including the default length of XOF algorithms such
  as shake128. HMAC binds the message to a secret key; compare tags with
  [crypto.timingSafeEqual](../../module/ifs/crypto.md#timingSafeEqual) instead of ==.

Obtained from:
- `crypto.createHash(algorithm)` — unkeyed digest;
- `crypto.createHmac(algorithm, key)` — keyed digest (HMAC);
- `crypto.hash(algorithm, data[, options])` — one-shot digest for short data (there
  is no one-shot HMAC helper; use createHmac).

Example 1 — streaming SHA-512 with chunked updates:

```JavaScript
const crypto = require('crypto');

// update() returns the object, so calls can be chained.
const digest = crypto.createHash('sha512').update('hello').update('world');
console.log(digest.digest('hex'));
// 1594244d52f2d8c12b142bb61f47bc2eaf503d6d9ca8480cae9fcf112f66e496
// 7dc5e8fa98285e36db8af1b8ffa8b84cb15e0fbcf836c3deb803c13f37659a60
console.log(crypto.createHash('sha256').size); // 32
```

Example 2 — digest() is terminal:

```JavaScript
const crypto = require('crypto');

const digest = crypto.createHash('sha256').update('abc');
console.log(digest.digest('hex').slice(0, 8)); // ba7816bf

try {
    digest.update('def');
} catch (e) {
    console.log(e.message); // digest has been called
}
```

Example 3 — HMAC and alternate encodings:

```JavaScript
const crypto = require('crypto');

// An HMAC mixes in a secret key, so only key holders can recompute the tag.
const tag = crypto.createHmac('sha256', 'key')
    .update('The quick brown fox jumps over the lazy dog')
    .digest('hex');
console.log(tag);
// f7bc83f430538424b13298e6aa6fb143ef4d59a14946175997479dbc2d1a3cd8

// A secret KeyObject gives the same tag as the raw bytes.
const same = crypto.createHmac('sha256', crypto.createSecretKey('key'))
    .update('The quick brown fox jumps over the lazy dog')
    .digest('hex') === tag;
console.log(same); // true

// fibjs also accepts base32 and base58 output encodings.
console.log(crypto.createHash('sha256').update('abc').digest('base32'));
// xj4bnp4pahh6uqkbidpf3lrceoyagyndsylxvhfucd7wd4qacwwq
```

## Inheritance
```dot
digraph {
    node [fontname="Helvetica,sans-Serif", fontsize=10, shape="record", style="filled", fillcolor="white"];

    object [tooltip="object", URL="object.md", label="{object|toString()\ltoJSON()\l}"];
    EventEmitter [tooltip="EventEmitter", URL="EventEmitter.md", label="{EventEmitter|new EventEmitter()\l|EventEmitter\l|addAbortListener()\lonce()\lon()\l|defaultMaxListeners\l|on()\laddListener()\laddEventListener()\lprependListener()\lonce()\lprependOnceListener()\loff()\lremoveListener()\lremoveEventListener()\lremoveAllListeners()\lsetMaxListeners()\lgetMaxListeners()\llisteners()\lrawListeners()\llistenerCount()\leventNames()\lemit()\l}"];
    Digest [tooltip="Digest", fillcolor="lightgray", id="me", label="{Digest|size\lwritable\lreadable\l_readableState\l_writableState\l|update()\ldigest()\lwrite()\lend()\lread()\lsetEncoding()\lpipe()\ldestroy()\l}"];

    object -> EventEmitter [dir=back];
    EventEmitter -> Digest [dir=back];
}
```

## Static Methods
        
### addAbortListener
**Registers a one-shot abort handler on an [AbortSignal](AbortSignal.md)**

```JavaScript
static Object Digest.addAbortListener(EventEmitter signal,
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
static Object Digest.once(EventEmitter emitter,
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
static Object Digest.on(EventEmitter emitter,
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
static Integer Digest.defaultMaxListeners;
```

Defaults to 10. Assigning a value changes getMaxListeners() for every emitter that never
called setMaxListeners(); an emitter with an explicit limit keeps it. The limit is
informational: fibjs never warns when the number of listeners exceeds it.

## Properties
        
### size
**Integer, Queries the digest size in bytes of the current message digest algorithm**

```JavaScript
readonly Integer Digest.size;
```

Returns:
* returns the digest size in bytes

For example 32 for sha256, 64 for sha512 and 16 for the default shake128 output.
Accessing it after digest() throws "digest has been called". Read-only.

--------------------------
### writable
**Boolean, Queries whether the digest still accepts writes**

```JavaScript
readonly Boolean Digest.writable;
```

False after end() or digest(); Node stream destinations use it to decide
whether pipe should keep writing. Read-only.

--------------------------
### readable
**Boolean, Queries whether the finalized digest is still readable**

```JavaScript
readonly Boolean Digest.readable;
```

True until read() or a flowing 'data' listener consumes the fingerprint,
like the readable side of a Node Transform; false after digest() or
destroy(). Read-only.

--------------------------
### _readableState
**Object, Minimal Node stream state view**

```JavaScript
readonly Object Digest._readableState;
```

stream/promises.pipeline uses the presence of `_readableState` and
`_writableState` to tell a stream from an options [object](object.md); `ended` mirrors
whether the digest has been consumed.

--------------------------
### _writableState
**Object, Minimal Node writable state view; present so pipeline treats this**

```JavaScript
readonly Object Digest._writableState;
```

[object](object.md) as a stream destination

## Methods
        
### update
**Updates the digest information with the given data**

```JavaScript
Digest Digest.update(Buffer | String data,
    String codec = "utf8");
```

Parameters:
* data: [Buffer](Buffer.md) | String, the data block
* codec: String, the [encoding](../../module/ifs/encoding.md) format; allowed values are: "buffer", "[hex](../../module/ifs/hex.md)", "[base32](../../module/ifs/base32.md)", "[base58](../../module/ifs/base58.md)", "[base64](../../module/ifs/base64.md)", "utf8", or a character set supported by the iconv [module](../../module/ifs/module.md)

Returns:
* Digest, returns the message digest [object](object.md) itself

data may be a [Buffer](Buffer.md) or a string decoded with codec (default "utf8"); a [Buffer](Buffer.md)
ignores codec. Returns the Digest itself, so update().update().digest() chains.
It may be called any number of times before digest(); an unknown codec throws
"[encoding](../../module/ifs/encoding.md): Unknown charset" and calling it after digest() throws "digest has
been called". The HMAC form returned by [crypto.createHmac](../../module/ifs/crypto.md#createHmac) behaves identically.

--------------------------
### digest
**Computes and returns the digest**

```JavaScript
Value Digest.digest(String codec = "buffer");
```

Parameters:
* codec: String, the [encoding](../../module/ifs/encoding.md) format; allowed values are: "buffer", "[hex](../../module/ifs/hex.md)", "[base32](../../module/ifs/base32.md)", "[base58](../../module/ifs/base58.md)", "[base64](../../module/ifs/base64.md)", "utf8", or a character set supported by the iconv [module](../../module/ifs/module.md)

Returns:
* Value, returns the digest representation in the specified [encoding](../../module/ifs/encoding.md)

The result is a [Buffer](Buffer.md) by default or a string in codec; next to the [Buffer](Buffer.md)
encodings, '[base32](../../module/ifs/base32.md)', '[base58](../../module/ifs/base58.md)' and the iconv character sets are accepted. It may
be called only once: a second digest(), a later update() or a size access throws
"digest has been called", so create a fresh [object](object.md) to hash more data. For HMAC
digests the result is the authentication tag, which should be compared with
[crypto.timingSafeEqual](../../module/ifs/crypto.md#timingSafeEqual).

Example: the same digest in three encodings:

```JavaScript
const crypto = require('crypto');

console.log(crypto.createHash('sha256').update('abc').digest('hex'));
// ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad
console.log(crypto.createHash('sha256').update('abc').digest('base64'));
// ungWv48Bz+pBQUDeXa4iI7ADYaOWF3qctBD/YfIAFa0=
console.log(crypto.createHash('sha256').update('abc').digest('base32'));
// xj4bnp4pahh6uqkbidpf3lrceoyagyndsylxvhfucd7wd4qacwwq
```

--------------------------
### write
**Writes data into the digest, for Node stream compatibility**

```JavaScript
Boolean Digest.write(Buffer | String data,
    String encoding = "utf8");
```

Parameters:
* data: [Buffer](Buffer.md) | String, the data block
* encoding: String, the [encoding](../../module/ifs/encoding.md) used to decode a string data

Returns:
* Boolean, true; a Digest never reports back pressure

Equivalent to update(data, codec) for a string and update(data) for a
[Buffer](Buffer.md), but returns the boolean a Node stream destination expects instead
of the Digest itself. `source.pipe(hash)` reaches this method. Writing after
end() or digest() throws. The call is synchronous.

--------------------------
### end
**Finalizes the digest for a Node stream destination**

```JavaScript
Digest Digest.end();
```

Returns:
* Digest, returns the current [object](object.md)

The equivalent of Node's hash.end(): the fingerprint is computed now and
becomes available through read() (and digest() still works). Emits
'finish'; calling it twice is a no-op. The call is synchronous.

--------------------------
**Finalizes the digest after writing a last block**

```JavaScript
Digest Digest.end(Buffer | String data,
    String encoding = "utf8");
```

Parameters:
* data: [Buffer](Buffer.md) | String, the last data block
* encoding: String, the [encoding](../../module/ifs/encoding.md) used to decode a string data

Returns:
* Digest, returns the current [object](object.md)

Writes data like write(), then behaves as end(). This is the overload a
pipe uses when it closes its destination with a trailing chunk.

--------------------------
### read
**Reads the finalized digest, for Node stream compatibility**

```JavaScript
Variant Digest.read(Integer size = -1);
```

Parameters:
* size: Integer, maximum bytes, or characters with an [encoding](../../module/ifs/encoding.md); negative means all remaining

Returns:
* Variant, the digest chunk, or null when it is not ready or already consumed

Returns null until end() (or digest()) has finalized the message. With no
size or a negative size it returns all remaining data; size == 0 returns
null; a positive size reads at most that many bytes, or characters when
setEncoding was called, so repeated calls consume the fingerprint in
chunks. The result is a [Buffer](Buffer.md) by default, or a string when setEncoding was
called (for example '[hex](../../module/ifs/hex.md)' or '[base64](../../module/ifs/base64.md)'). Once every byte has been read,
further calls return null, like reading a consumed Node stream.

--------------------------
### setEncoding
**Sets the [encoding](../../module/ifs/encoding.md) used by read, for Node stream compatibility**

```JavaScript
Digest Digest.setEncoding(String encoding);
```

Parameters:
* encoding: String, the output [encoding](../../module/ifs/encoding.md)

Returns:
* Digest, returns the current [object](object.md)

Node packages call `hash.setEncoding('[hex](../../module/ifs/hex.md)')` before `hash.read()`. Only
read is affected; digest(codec) keeps taking its codec argument. Returns
the [object](object.md) so the call chains.

--------------------------
### pipe
**Pipes the finalized digest into a destination, like a Node Transform**

```JavaScript
Value Digest.pipe(Value destination,
    Object options = {});
```

Parameters:
* destination: Value, the destination stream [object](object.md)
* options: Object, pipe options; `end: false` leaves the destination open

Returns:
* Value, returns the destination

Establishes a flowing pipe: when end() finalizes the digest, the fingerprint
is emitted as 'data' and the destination is ended. The usual direction of a
hash is the opposite one (`source.pipe(hash)`), but this makes
`pipeline(source, hash, destination)` and `hash.pipe(destination)` work.

--------------------------
### destroy
**Destroys the stream view of the digest**

```JavaScript
Digest Digest.destroy(Value err = undefined);
```

Parameters:
* err: Value, optional error [object](object.md)

Returns:
* Digest, returns the current [object](object.md)

The digest remains readable when it was already finalized. An err is
emitted as the 'error' event, and 'close' is emitted like a Node stream.

--------------------------
### on
**Appends an event handler to the emitter**

```JavaScript
Object Digest.on(Value ev,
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
Object Digest.on(EventMap map);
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
Object Digest.addListener(Value ev,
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
Object Digest.addListener(EventMap map);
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
Object Digest.addEventListener(Value ev,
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
Object Digest.prependListener(Value ev,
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
Object Digest.prependListener(EventMap map);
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
Object Digest.once(Value ev,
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
Object Digest.once(EventMap map);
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
Object Digest.prependOnceListener(Value ev,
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
Object Digest.prependOnceListener(EventMap map);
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
Object Digest.off(Value ev,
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
Object Digest.off(Value ev);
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
Object Digest.off(EventMap map);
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
Object Digest.removeListener(Value ev,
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
Object Digest.removeListener(Value ev);
```

Parameters:
* ev: Value, the event name to unbind

Returns:
* Object, returns the event [object](object.md) itself for chaining

Alias of off(ev).

--------------------------
**Removes several event handlers from the emitter**

```JavaScript
Object Digest.removeListener(EventMap map);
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
Object Digest.removeEventListener(Value ev,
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
Object Digest.removeAllListeners(Value ev);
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
Object Digest.removeAllListeners(Array evs = []);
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
EventEmitter Digest.setMaxListeners(Integer n,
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
Integer Digest.getMaxListeners(Value event = undefined);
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
Array Digest.listeners(Value ev);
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
Array Digest.rawListeners(Value ev);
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
Integer Digest.listenerCount(Value ev);
```

Parameters:
* ev: Value, the event name to query

Returns:
* Integer, returns the number of listeners of the specified event

One-shot listeners count as one and an unknown event returns 0.

--------------------------
**Returns the number of listeners of an event on another [object](object.md)**

```JavaScript
Integer Digest.listenerCount(Value o,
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
Array Digest.eventNames();
```

Returns:
* Array, returns the array of event names

Only string-keyed events are reported; symbol-keyed events are omitted and numeric event
names are returned as numbers.

--------------------------
### emit
**Emits an event and returns whether a listener was called**

```JavaScript
Boolean Digest.emit(Value ev,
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
String Digest.toString();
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
Value Digest.toJSON(String key = "");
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

