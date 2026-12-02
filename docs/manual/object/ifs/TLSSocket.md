# Object TLSSocket
An encrypted stream endpoint: the TLS counterpart of a [Socket](Socket.md), reading and writing through an established TLS session

A TLSSocket wraps an underlying transport stream (normally a [net.Socket](../../module/ifs/net.md#Socket)) and encrypts both
directions. It extends [Stream](Stream.md), not [Socket](Socket.md), so it uses read/write/close and the stream events
instead of recv/send/family/bind/listen, while the address helpers are forwarded to the
underlying socket. It plays two roles:

- **client**: [tls.connect](../../module/ifs/tls.md#connect)(...) returns one, or create it explicitly and call connect();
- **server**: [TLSServer](TLSServer.md) and [TLSHandler](TLSHandler.md) create one per connection and call accept() on it before
  invoking the handler with it.

Concepts:

- **Handshake**: connect and accept perform the TLS handshake before returning (or before the
  'connect' event in the listener form). The server_name argument of connect is both the SNI
  value and the certificate verification name; when it is empty, SNI is omitted and the peer
  certificate is only checked against the CA chain, not against a host name.
- **Blocking and events**: without a listener, connect()/accept() block the fiber and throw on
  failure; a verification failure carries the X509 code in err.code and the checked name in
  err.args.servername. With a connectListener, connect() returns immediately and emits
  'connect' or 'error' (the error event carries the same Error). Register 'data'/'end'/'close'
  before calling connect() to consume the stream in flowing mode.
- **Verification**: the context owns the trust store and the verification flags; see the [tls](../../module/ifs/tls.md)
  [module](../../module/ifs/module.md) concepts for ca/cert/key, rejectUnverified and SNI. getPeerX509Certificate() parses the
  certificate received from the peer, getX509Certificate() the local one (undefined when none
  was sent).
- **ALPN and versions**: alpnProtocol reports the negotiated application protocol, or undefined
  when ALPN did not run, and getProtocol() the negotiated TLS version.
- **Address information**: remoteAddress/remotePort and localAddress/localPort are forwarded to
  the underlying socket; they throw an invalid-call error before the handshake and after close.
- **Sessions**: there is no session [object](object.md) and no isSessionReused(); every TLSSocket performs a
  full handshake.
- **Shape**: the class extends [Stream](Stream.md) rather than [net.Socket](../../module/ifs/net.md#Socket), so send/recv, family
  and bind/listen do not exist; getX509Certificate()/getPeerX509Certificate() return the
  peer certificates; alpnProtocol is undefined before the protocol is negotiated; and
  getProtocol() already reports the context default before the handshake.

Obtained from:
- `new [tls.TLSSocket](../../module/ifs/tls.md#TLSSocket)()` / `new [tls.TLSSocket](../../module/ifs/tls.md#TLSSocket)(context)` / `new [tls.TLSSocket](../../module/ifs/tls.md#TLSSocket)(options, isServer)` —
  an unconnected socket that wraps a stream with connect() or accept();
- `tls.connect(...)` — a connected client socket;
- a [TLSServer](TLSServer.md) or [TLSHandler](TLSHandler.md) listener — the accepted server-side socket.

Example 1 — a blocking client over an explicit TLSSocket:

```JavaScript
const tls = require('tls');
const net = require('net');
const crypto = require('crypto');

const pk = crypto.generateKeyPair('ec', {
    namedCurve: 'secp256r1'
});
const cert = crypto.generateX509Certificate({
    subject: {
        CN: 'localhost'
    },
    publicKey: pk.privateKey,
    serialNumber: 1,
    notBefore: new Date(Date.now() - 1000),
    notAfter: new Date(Date.now() + 1 * 86400000),
    signature: {
        digest: 'sha256',
        key: pk.privateKey
    }
});
const ctx = tls.createSecureContext({
    ca: cert
});

const server = tls.createServer({
    key: pk.privateKey,
    cert
}, (conn) => {
    conn.write(conn.read());
    conn.close();
});
server.listen(0, '127.0.0.1');

// the explicit form: an unconnected TLSSocket that wraps an existing stream
const raw = net.connect(server.address().port, '127.0.0.1');
const socket = new tls.TLSSocket(ctx);
socket.connect(raw, 'localhost');
socket.write('explicit');
console.log(socket.read().toString()); // explicit
console.log(socket.remotePort === server.address().port); // true
console.log(socket.getProtocol()); // TLSv1.3

socket.close();
server.stop();
```

Example 2 — the event-driven form with data and close events:

```JavaScript
const tls = require('tls');
const net = require('net');
const crypto = require('crypto');

const pk = crypto.generateKeyPair('ec', {
    namedCurve: 'secp256r1'
});
const cert = crypto.generateX509Certificate({
    subject: {
        CN: 'localhost'
    },
    publicKey: pk.privateKey,
    serialNumber: 2,
    notBefore: new Date(Date.now() - 1000),
    notAfter: new Date(Date.now() + 1 * 86400000),
    signature: {
        digest: 'sha256',
        key: pk.privateKey
    }
});

const server = tls.createServer({
    key: pk.privateKey,
    cert
}, (conn) => {
    conn.write('welcome');
    conn.close();
});
server.listen(0, '127.0.0.1');

// register the listeners before connect: the data event puts the stream into
// flowing mode, and close stops the server when the peer is gone
const socket = new tls.TLSSocket(tls.createSecureContext({
    ca: cert
}));
const chunks = [];
socket.on('data', (data) => chunks.push(data.toString()));
socket.on('close', () => {
    console.log(chunks.join('')); // welcome
    server.stop();
});
socket.connect(net.connect(server.address().port, '127.0.0.1'), 'localhost');
```

Note: the convenience [tls.connect](../../module/ifs/tls.md#connect)() forms support blocking read() and the 'connect'/'error'
events, but their flowing 'data' mode is not started; create the socket explicitly and call
connect() (as in Example 2) when event-driven reads are needed.

## Inheritance
```dot
digraph {
    node [fontname="Helvetica,sans-Serif", fontsize=10, shape="record", style="filled", fillcolor="white"];

    object [tooltip="object", URL="object.md", label="{object|toString()\ltoJSON()\l}"];
    EventEmitter [tooltip="EventEmitter", URL="EventEmitter.md", label="{EventEmitter|new EventEmitter()\l|EventEmitter\l|addAbortListener()\lonce()\lon()\l|defaultMaxListeners\l|on()\laddListener()\laddEventListener()\lprependListener()\lonce()\lprependOnceListener()\loff()\lremoveListener()\lremoveEventListener()\lremoveAllListeners()\lsetMaxListeners()\lgetMaxListeners()\llisteners()\lrawListeners()\llistenerCount()\leventNames()\lemit()\l}"];
    Stream [tooltip="Stream", URL="Stream.md", label="{Stream|fd\lwritable\lreadable\l_readableState\l_writableState\l|read()\lreadBuffer()\lreadAll()\lsetEncoding()\lwriteBuffer()\lwrite()\lresume()\lpause()\lpipe()\lunpipe()\lend()\lflush()\lclose()\lcopyTo()\lgetReader()\lref()\lunref()\ldestroy()\l|event data\levent close\levent error\l}"];
    TLSSocket [tooltip="TLSSocket", fillcolor="lightgray", id="me", label="{TLSSocket|new TLSSocket()\l|stream\lsecureContext\lremoteAddress\lremotePort\llocalAddress\llocalPort\lalpnProtocol\l|connect()\laccept()\lgetProtocol()\lgetX509Certificate()\lgetPeerX509Certificate()\l}"];

    object -> EventEmitter [dir=back];
    EventEmitter -> Stream [dir=back];
    Stream -> TLSSocket [dir=back];
}
```

## Constructors
        
### TLSSocket
**Creates a TLSSocket with the default [SecureContext](SecureContext.md)**

```JavaScript
new TLSSocket();
```

The socket is not connected yet: wrap a stream with connect() (client) or accept() (server).
The default context is a client context, so a socket that has to answer a handshake should
be given a server context instead.

--------------------------
**Creates a TLSSocket with the given [SecureContext](SecureContext.md)**

```JavaScript
new TLSSocket(SecureContext context);
```

Parameters:
* context: [SecureContext](SecureContext.md), specifies the secure context used to create TLSSocket

The context is used for the handshake as it is; a server-side socket (one that will call
accept()) needs a context with a certificate and key, normally created with isServer true.
The socket is still unconnected.

--------------------------
**Creates a TLSSocket from the options of [tls.createSecureContext](../../module/ifs/tls.md#createSecureContext)**

```JavaScript
new TLSSocket(Object options,
    Boolean isServer = false);
```

Parameters:
* options: Object, the options needed to create a secure context with [tls.createSecureContext](../../module/ifs/tls.md#createSecureContext)
* isServer: Boolean, whether it is in server mode

The options are validated and converted into a context immediately, so invalid PEM material
throws ERR_INVALID_STATE here and not at handshake time. isServer selects the context defaults
(rejectUnauthorized false, SNI callback installed) and does not perform any handshake:
connect() or accept() still has to run. new [tls.TLSSocket](../../module/ifs/tls.md#TLSSocket)({key, cert}) is a client socket
that presents a client certificate, while new [tls.TLSSocket](../../module/ifs/tls.md#TLSSocket)({key, cert}, true) is a server
socket that can accept(). Only the TLS keys of the options [object](object.md) are read.

## Static Methods
        
### addAbortListener
**Registers a one-shot abort handler on an [AbortSignal](AbortSignal.md)**

```JavaScript
static Object TLSSocket.addAbortListener(EventEmitter signal,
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
static Object TLSSocket.once(EventEmitter emitter,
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
static Object TLSSocket.on(EventEmitter emitter,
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
static Integer TLSSocket.defaultMaxListeners;
```

Defaults to 10. Assigning a value changes getMaxListeners() for every emitter that never
called setMaxListeners(); an emitter with an explicit limit keeps it. The limit is
informational: fibjs never warns when the number of listeners exceeds it.

## Properties
        
### stream
**[Stream](Stream.md), The transport stream under the TLS session**

```JavaScript
readonly Stream TLSSocket.stream;
```

The stream passed to connect() or accept(), normally a [net.Socket](../../module/ifs/net.md#Socket); the socket is attached
during the handshake, so read the property only after it completed. A fresh unconnected
TLSSocket has no transport yet. The address properties below are forwarded to this stream,
and the memory is owned by the TLSSocket while the session lives.

--------------------------
### secureContext
**[SecureContext](SecureContext.md), The [SecureContext](SecureContext.md) used by this connection**

```JavaScript
readonly SecureContext TLSSocket.secureContext;
```

The context owns the certificates, the trust store, the verification flags and the ALPN
list of the session; it is the [object](object.md) passed to the constructor, the one built from its
options, or the default [tls.secureContext](../../module/ifs/tls.md#secureContext) when neither was given.

--------------------------
### remoteAddress
**String, The peer address of the connection**

```JavaScript
readonly String TLSSocket.remoteAddress;
```

Forwarded to the underlying socket: for a client it is the server address, for a server
socket the client address, and for a unix socket the peer [path](../../module/ifs/path.md). It throws an invalid-call
error before the handshake and after close.

--------------------------
### remotePort
**Integer, The peer port of the connection**

```JavaScript
readonly Integer TLSSocket.remotePort;
```

Forwarded to the underlying socket; on the client side it equals the port the connection
was made to. It throws an invalid-call error before the handshake and after close.

--------------------------
### localAddress
**String, The local address of the connection**

```JavaScript
readonly String TLSSocket.localAddress;
```

Forwarded to the underlying socket, so it is the address of the interface the connection
uses. It throws an invalid-call error before the handshake and after close.

--------------------------
### localPort
**Integer, The local port of the connection**

```JavaScript
readonly Integer TLSSocket.localPort;
```

Forwarded to the underlying socket; on the server side it is the listening port the client
connected to. It throws an invalid-call error before the handshake and after close.

--------------------------
### alpnProtocol
**String, The ALPN protocol negotiated by the handshake**

```JavaScript
readonly String TLSSocket.alpnProtocol;
```

undefined when ALPN was not used or no offered protocol matched. The offered list comes from the alpnProtocols option of [tls.createSecureContext](../../module/ifs/tls.md#createSecureContext).

--------------------------
### fd
**Integer, Queries the file descriptor value of the [Stream](Stream.md)**

```JavaScript
readonly Integer TLSSocket.fd;
```

Only streams backed by an operating-system handle implement it:
[FileStream](FileStream.md) (and the streams returned by [fs.openFile](../../module/ifs/fs.md#openFile), [fs.createReadStream](../../module/ifs/fs.md#createReadStream)
and [fs.createWriteStream](../../module/ifs/fs.md#createWriteStream)) reports the file descriptor, [net.Socket](../../module/ifs/net.md#Socket) and
TLSSocket the socket descriptor and the [process](../../module/ifs/process.md) standard streams 0/1/2.
Streams without a handle ([MemoryStream](MemoryStream.md), [RangeStream](RangeStream.md), [BufferedStream](BufferedStream.md)) throw
[20009] when the property is read.

--------------------------
### writable
**Boolean, Queries whether the stream is writable**

```JavaScript
readonly Boolean TLSSocket.writable;
```

This reports whether the stream has not
ended, not whether the device accepts writes. It stays true after end()
and close() and turns false only when the flowing read loop reaches the
end of the stream or destroy() is called. Test the results of write()
and end() and watch the events instead of relying on this flag.

--------------------------
### readable
**Boolean, Queries whether the stream is readable**

```JavaScript
readonly Boolean TLSSocket.readable;
```

Compatibility flag with the same caveats as `writable`: true until the
flowing read loop reaches the end of the stream or destroy() is called.
It does not track pause(), close(), or pull-mode reads that reached the
end of the stream.

--------------------------
### _readableState
**Object, Queries the readable state [object](object.md) of the stream**

```JavaScript
readonly Object TLSSocket._readableState;
```

A minimal compatibility view: an [object](object.md) with one `ended` property that
mirrors the internal ended flag, which becomes true when the flowing read
loop finishes or the stream is destroyed.

--------------------------
### _writableState
**Object, Queries the writable state [object](object.md) of the stream**

```JavaScript
readonly Object TLSSocket._writableState;
```

Compatibility stub: it returns an empty [object](object.md). Use the return value of write() and the `drain` event for
back pressure instead.

## Methods
        
### connect
**Establishes a client-side TLS session on an existing stream and waits for it**

```JavaScript
TLSSocket.connect(Stream socket,
    String server_name = "") async;
```

Parameters:
* socket: [Stream](Stream.md), the given underlying connection
* server_name: String, the server name, used to verify the server certificate

socket is the transport, normally a connected [net.Socket](../../module/ifs/net.md#Socket). server_name is sent as the SNI
value and verified against the peer certificate; when it is empty, SNI is omitted and only
the CA chain is checked. The call blocks the fiber and throws on failure; a verification
failure carries the X509 code in err.code (for example HOSTNAME_MISMATCH or
DEPTH_ZERO_SELF_SIGNED_CERT) and the checked name in err.args.servername. The TLSSocket
takes over the stream, which must not be used directly afterwards. This is the form that
also starts the flowing 'data' mode, so register a 'data' listener before connecting.

--------------------------
**Establishes a client-side TLS session and reports the outcome through events**

```JavaScript
TLSSocket.connect(Stream socket,
    Function(Object ev) connectListener) async;
```

Parameters:
* socket: [Stream](Stream.md), the given underlying connection
* connectListener: Function(Object ev), specifies the once connect event listener

A convenience form of the three-argument connect(): it returns immediately and emits
'connect' on success or 'error' with the failure Error. No server name is sent, so the peer
certificate is only checked against the CA chain.

--------------------------
**Establishes a client-side TLS session with an explicit server name, non-blocking**

```JavaScript
TLSSocket.connect(Stream socket,
    String server_name,
    Function(Object ev) connectListener) async;
```

Parameters:
* socket: [Stream](Stream.md), the given underlying connection
* server_name: String, the server name, used to verify the server certificate
* connectListener: Function(Object ev), specifies the once connect event listener

A convenience form of the three-argument connect(): it returns immediately and emits
'connect' or 'error'; server_name is sent as SNI and verified against the peer certificate.

--------------------------
### accept
**Establishes a server-side TLS session on a raw accepted stream and waits for it**

```JavaScript
TLSSocket.accept(Stream socket) async;
```

Parameters:
* socket: [Stream](Stream.md), the given underlying connection

The counterpart of connect(): socket is a raw connection accepted by a TCP server and the
handshake runs in server mode with the context given to the constructor. It blocks the
fiber until the handshake completes; a failed handshake throws (for example when the client
rejects the server certificate, the server side reports an OpenSSL error such as "peer did
not return a certificate"). [TLSServer](TLSServer.md) and [TLSHandler](TLSHandler.md) call it automatically.

Example — accepting a handshake for each raw connection of a TCP server:

```JavaScript
const tls = require('tls');
const net = require('net');
const crypto = require('crypto');

const pk = crypto.generateKeyPair('ec', {
    namedCurve: 'secp256r1'
});
const cert = crypto.generateX509Certificate({
    subject: {
        CN: 'localhost'
    },
    publicKey: pk.privateKey,
    serialNumber: 3,
    notBefore: new Date(Date.now() - 1000),
    notAfter: new Date(Date.now() + 1 * 86400000),
    signature: {
        digest: 'sha256',
        key: pk.privateKey
    }
});
const serverCtx = tls.createSecureContext({
    key: pk.privateKey,
    cert
}, true);

// server mode: the handler receives the raw connection and performs the
// handshake on it with accept(), then echoes what the client sent
const server = net.createServer((conn) => {
    const socket = new tls.TLSSocket(serverCtx);
    socket.accept(conn);
    console.log(socket.remoteAddress); // 127.0.0.1
    socket.write(socket.read());
    socket.close();
});
server.listen(0, '127.0.0.1');

const client = tls.connect(server.address().port, 'localhost', {
    ca: cert
});
client.write('server-mode');
console.log(client.read().toString()); // server-mode

client.close();
server.stop();
```

--------------------------
### getProtocol
**The TLS version in use on this connection**

```JavaScript
String TLSSocket.getProtocol();
```

Returns:
* String, returns the [tls](../../module/ifs/tls.md)/ssl protocol version

The value is a string such as 'TLSv1.3' or 'TLSv1.2'. Before the handshake it reports the
version of the underlying context (the default).

--------------------------
### getX509Certificate
**The local certificate presented by this connection**

```JavaScript
X509Certificate TLSSocket.getX509Certificate();
```

Returns:
* [X509Certificate](X509Certificate.md), returns the local certificate

Returns undefined when the socket has no local certificate, which is the usual client case;
a server socket returns its configured leaf certificate.

--------------------------
### getPeerX509Certificate
**The peer certificate received during the handshake**

```JavaScript
X509Certificate TLSSocket.getPeerX509Certificate();
```

Returns:
* [X509Certificate](X509Certificate.md), returns the peer certificate

Returns undefined before the handshake or when the peer sent no certificate (for example a
client that did not present one). The [X509Certificate](X509Certificate.md) exposes subject, issuer, validFrom
and validTo.

Example — reading the subject of the certificate served by a local server:

```JavaScript
const tls = require('tls');
const crypto = require('crypto');

const pk = crypto.generateKeyPair('ec', {
    namedCurve: 'secp256r1'
});
const cert = crypto.generateX509Certificate({
    subject: {
        CN: 'localhost'
    },
    publicKey: pk.privateKey,
    serialNumber: 4,
    notBefore: new Date(Date.now() - 1000),
    notAfter: new Date(Date.now() + 1 * 86400000),
    signature: {
        digest: 'sha256',
        key: pk.privateKey
    }
});

const server = tls.createServer({
    key: pk.privateKey,
    cert
}, (conn) => {
    conn.write(conn.read());
    conn.close();
});
server.listen(0, '127.0.0.1');

const client = tls.connect(server.address().port, 'localhost', {
    ca: cert
});
// the certificate the server presented, parsed as an X509Certificate object
console.log(client.getPeerX509Certificate().subject); // CN=localhost
console.log(client.getPeerX509Certificate().issuer); // CN=localhost
// the local certificate is undefined because this client has none
console.log(client.getX509Certificate()); // undefined
client.write('cert');
console.log(client.read().toString()); // cert

client.close();
server.stop();
```

--------------------------
### read
**Reads data of the specified size from the stream**

```JavaScript
Variant TLSSocket.read(Integer bytes = -1) async;
```

Parameters:
* bytes: Integer, the amount of data to read; by default one chunk sized by the device

Returns:
* Variant, the data read from the stream; a string when an [encoding](../../module/ifs/encoding.md) is set,

In pull mode (no data/readable listener and no resume) the call asks the
device for one chunk: file and socket streams wait until `bytes` bytes are
available or the stream ends, while [MemoryStream](MemoryStream.md) returns the bytes it holds
(fewer than `bytes` is possible) without blocking. In flowing mode the data
has already been read ahead, so the call returns from the internal queue:
with `bytes` <= 0 all buffered data is merged into one [Buffer](Buffer.md), with
`bytes` > 0 exactly `bytes` are required, otherwise null. The result is a
[Buffer](Buffer.md), or a string when setEncoding was called; null is returned at the
end of the stream, on a broken connection or when a flowing read cannot be
satisfied. read(0) returns null. The call styles are `stm.read(4)`,
`stm.read(4, (err, data) => {})` and `await stm.read(4)`.

Example — read by size until the stream ends:

```JavaScript
const io = require('io');

const stm = new io.MemoryStream();
stm.write(Buffer.from('0123456789'));
stm.rewind();

console.log(stm.read(4).toString()); // 0123
console.log(stm.read(4).toString()); // 4567
console.log(stm.read(4).toString()); // 89: the stream ends first
console.log(stm.read()); // null at the end of the stream
```

--------------------------
### readBuffer
**Reads data of the specified size from the stream, returned as a [Buffer](Buffer.md)**

```JavaScript
Buffer TLSSocket.readBuffer(Integer bytes = -1) async;
```

Parameters:
* bytes: Integer, the amount of data to read; by default one chunk sized by the device

Returns:
* [Buffer](Buffer.md), returns the [Buffer](Buffer.md) data read from the stream; null when there is no data to read

Identical to `read` except that the result is always a [Buffer](Buffer.md): setEncoding
and the text decoder do not apply. Use it when the consumer needs binary
data regardless of the stream [encoding](../../module/ifs/encoding.md).

--------------------------
### readAll
**Reads all remaining data from the stream**

```JavaScript
Buffer TLSSocket.readAll() async;
```

Returns:
* [Buffer](Buffer.md), the data read from the stream; null when nothing was read or the

Reads until the end of the stream and returns everything in one [Buffer](Buffer.md), or
null when no byte could be read (an empty stream is already at its end).
setEncoding is ignored. For a live socket the call waits until the peer
closes the connection; in flowing mode the read loop is already consuming
the device, so collect the `data` chunks instead.

Example — read a whole stream and detect its end:

```JavaScript
const io = require('io');

const stm = new io.MemoryStream();
stm.write(Buffer.from('all at once'));
stm.rewind();
stm.setEncoding('utf8'); // readAll ignores the encoding

const all = stm.readAll();
console.log(Buffer.isBuffer(all), all.toString()); // true all at once
console.log(stm.readAll()); // null: the stream is at its end
```

--------------------------
### setEncoding
**Sets the [encoding](../../module/ifs/encoding.md) of the stream; subsequent read() calls return strings**

```JavaScript
Stream TLSSocket.setEncoding(String encoding);
```

Parameters:
* encoding: String, the [encoding](../../module/ifs/encoding.md) to use, such as 'utf8', 'ascii', 'latin1' or 'utf16le'

Returns:
* [Stream](Stream.md), returns the current stream [object](object.md)

Installs a streaming decoder used by `read` and by the `data` event, so
incomplete multi-byte sequences that straddle two chunks decode correctly.
`readBuffer`, `readAll` and [StreamReader](StreamReader.md) keep returning Buffers. The
decoder understands the text labels 'utf8', 'ascii', 'latin1' and
'utf16le' (and their aliases); other names, including '[hex](../../module/ifs/hex.md)', '[base64](../../module/ifs/base64.md)' and
'ucs2', are accepted here but decode to empty strings, and null or a
non-string throws [20005]. Returns the stream itself for chaining.

Example — switch to text reads, then back to binary:

```JavaScript
const io = require('io');

const stm = new io.MemoryStream();
stm.write(Buffer.from('hello'));
stm.rewind();
stm.setEncoding('utf8');

console.log(stm.read()); // hello: read returns a string
stm.rewind();
console.log(stm.readBuffer().toString()); // hello: readBuffer stays binary
```

--------------------------
### writeBuffer
**Writes the given binary data to the stream**

```JavaScript
TLSSocket.writeBuffer(Buffer data) async;
```

Parameters:
* data: [Buffer](Buffer.md), the [Buffer](Buffer.md) data to write

Queues the buffer and returns undefined (unlike `write`, no back-pressure
flag is reported); the direct call waits for the chunk to be written. The
string overload encodes the text as utf8, with no [encoding](../../module/ifs/encoding.md) argument.

--------------------------
**Writes the given binary data to the stream; a string data is encoded as utf8**

```JavaScript
TLSSocket.writeBuffer(String data) async;
```

Parameters:
* data: String, the [Buffer](Buffer.md) data to write

String form of `writeBuffer`: the text is encoded with utf8 and queued as
binary data.

--------------------------
### write
**Writes the given data to the stream**

```JavaScript
Boolean TLSSocket.write(Buffer data) async;
```

Parameters:
* data: [Buffer](Buffer.md), the data to write

Returns:
* Boolean, false when the caller should wait for the 'drain' event before

Queues the data and reports back pressure: returns
false when the queued bytes reach the write high-water mark (16384 bytes)
and the caller should wait for the 'drain' event before writing more;
returns true while the queue has room. Writes are queued in FIFO order and
flushed one at a time. The direct call returns as soon as the chunk is
queued, a trailing callback receives the flag as its second argument, and
`await stm.write(data)` resolves to it. The [encoding](../../module/ifs/encoding.md) argument of the
[Buffer](Buffer.md) overload is ignored.

Example — stop writing when the queue is full and wait for drain:

```JavaScript
const io = require('io');
const coroutine = require('coroutine');

const stm = new io.MemoryStream();
const full = stm.write(Buffer.alloc(16384)); // false: wait for 'drain'
let drained = false;
stm.on('drain', () => {
    drained = true;
});
coroutine.sleep(20);

console.log(full, drained, stm.write('more')); // false true true
```

--------------------------
**Writes the given data to the stream**

```JavaScript
Boolean TLSSocket.write(Buffer data,
    String encoding) async;
```

Parameters:
* data: [Buffer](Buffer.md), the data to write
* encoding: String, the [encoding](../../module/ifs/encoding.md); this parameter is ignored because data is of type [Buffer](Buffer.md)

Returns:
* Boolean, false when the caller should wait for the 'drain' event before

[Buffer](Buffer.md) overload: the [encoding](../../module/ifs/encoding.md) argument is
accepted and ignored, because [Buffer](Buffer.md) data is already binary.

--------------------------
**Writes the given string to the stream**

```JavaScript
Boolean TLSSocket.write(String data,
    String encoding = "utf8") async;
```

Parameters:
* data: String, the string data to write
* encoding: String, the [encoding](../../module/ifs/encoding.md) of the string, default is "utf8"

Returns:
* Boolean, false when the caller should wait for the 'drain' event before

Encodes the text with the given [encoding](../../module/ifs/encoding.md) (utf8 by default) and applies the
same queue and back-pressure rules as the [Buffer](Buffer.md) overload.

--------------------------
### resume
**Switches the stream to flowing read mode**

```JavaScript
Stream TLSSocket.resume();
```

Returns:
* [Stream](Stream.md), returns the current stream [object](object.md)

Starts the internal read loop: chunks are emitted through the `data`
event, or buffered and announced through `readable`. The switch is
permanent — pause() stops delivery, but the stream never returns to pull
mode. Registering a data/readable listener starts the loop as well, so
resume is only needed to restart delivery after pause. Returns the stream
itself.

--------------------------
### pause
**Pauses the automatic read mode of the stream**

```JavaScript
Stream TLSSocket.pause();
```

Returns:
* [Stream](Stream.md), returns the current stream [object](object.md)

Stops the flowing read loop after the current chunk: no further `data` or
`readable` events are delivered until resume(). Data already buffered is
kept. It has no effect in pull mode (before resume or a data/readable
listener) and does not undo flowing mode. Returns the stream itself.

--------------------------
### pipe
**Pipes stream data to the destination stream**

```JavaScript
Value TLSSocket.pipe(Value destination,
    Object options = {});
```

Parameters:
* destination: Value, the destination stream [object](object.md): a native [Stream](Stream.md) or a node:stream compatible [object](object.md)
* options: Object, pipe options, optional; only `end` is read (default true,

Returns:
* Value, returns the destination stream [object](object.md), supporting chained calls

[Event](Event.md)-driven copy with back pressure: every `data` chunk of the source is
written to the destination; when write() reports a full queue the source
is paused until the destination emits `drain`. At the end of the source
the destination is ended (unless options.end is false); a source error is
re-emitted on the destination, and a source close that is not an end
destroys the destination. The destination receives a `pipe` event with the
source as its argument. Only the `end` option is read; the other pipe options are ignored. Returns the destination for chaining, while the
copy itself continues in the background — wait for the destination
`finish`/`close` before reading its result. See copyTo for a bounded
synchronous copy.

The destination may be a native [Stream](Stream.md) (a [MemoryStream](MemoryStream.md), a socket, ...) or
a stream of the `node:stream` compatibility layer. Those are pure-JS
objects without a native instance, so the parameter stays untyped on
purpose: the destination only needs the write()/on()/emit() face the copy
uses.

Example — pipe one stream into another:

```JavaScript
const io = require('io');
const coroutine = require('coroutine');

const src = new io.MemoryStream();
src.write(Buffer.from('piped data'));
src.rewind();

const dst = new io.MemoryStream();
const returned = src.pipe(dst);
coroutine.sleep(20);
dst.rewind();

console.log(returned === dst); // true: pipe returns the destination
console.log(dst.readAll().toString()); // piped data
```

--------------------------
### unpipe
**Removes all pipe destinations, or only the specified destination**

```JavaScript
TLSSocket.unpipe(Stream destination = NULL);
```

Parameters:
* destination: [Stream](Stream.md), the specific writable destination to unpipe

Compatibility no-op in fibjs: a piped copy stops by itself when the source
ends/errors/closes or the destination closes, and there is no way to
detach one destination from an active pipe. The argument is accepted and
ignored, and no `unpipe` event is emitted.

--------------------------
### end
**Ends the stream operation**

```JavaScript
Stream TLSSocket.end() async;
```

Returns:
* [Stream](Stream.md), returns the current stream [object](object.md)

Flushes the queued writes so far and closes the write side, emitting
`finish`; when the read side has ended as well the stream closes and emits
`close`. The callback form receives null as its error argument, and
`await stm.end()` resolves once the stream has been ended. Writing after
end is not meaningful, because the stream is being closed. The end(data)
and end(data, [encoding](../../module/ifs/encoding.md)) overloads write one last chunk, utf8 encoded by
default, before the same shutdown. Returns the stream itself, so calls can
be chained.

Example — end a write stream and observe its events:

```JavaScript
const fs = require('fs');
const os = require('os');
const path = require('path');

const dir = fs.mkdtempSync(path.join(os.tmpdir(), 'fibjs-end-'));
const file = path.join(dir, 'out.txt');

const stm = fs.createWriteStream(file);
const events = [];
stm.on('finish', () => events.push('finish'));
stm.on('close', () => events.push('close'));
stm.end('final data');

console.log(events.join(',')); // finish,close
console.log(fs.readFile(file, 'utf8')); // final data
fs.rmSync(dir, {
    recursive: true,
    force: true
});
```

--------------------------
**Writes the given file buffer to the stream and ends the stream operation**

```JavaScript
Stream TLSSocket.end(Buffer data) async;
```

Parameters:
* data: [Buffer](Buffer.md), the file buffer data to write

Returns:
* [Stream](Stream.md), returns the current stream [object](object.md)

Writes the buffer as the final chunk and then ends the stream, with the
same events and return value as `end()`.

--------------------------
**Writes the given file buffer to the stream and ends the stream operation**

```JavaScript
Stream TLSSocket.end(Buffer data,
    String encoding) async;
```

Parameters:
* data: [Buffer](Buffer.md), the file buffer data to write
* encoding: String, the [encoding](../../module/ifs/encoding.md); this parameter is ignored because data is of type [Buffer](Buffer.md)

Returns:
* [Stream](Stream.md), returns the current stream [object](object.md)

[Buffer](Buffer.md) overload: the [encoding](../../module/ifs/encoding.md) argument is
accepted and ignored.

--------------------------
**Writes the given string to the stream and ends the stream operation**

```JavaScript
Stream TLSSocket.end(String data,
    String encoding = "utf8") async;
```

Parameters:
* data: String, the string data to write
* encoding: String, the [encoding](../../module/ifs/encoding.md) of the string, default is "utf8"

Returns:
* [Stream](Stream.md), returns the current stream [object](object.md)

Encodes the text with the given [encoding](../../module/ifs/encoding.md) (utf8 by default), writes it as
the final chunk and then ends the stream.

--------------------------
### flush
**Writes the file buffer content to the physical device**

```JavaScript
TLSSocket.flush() async;
```

Compatibility call: [MemoryStream](MemoryStream.md) and [Socket](Socket.md) return immediately, and for a
[FileStream](FileStream.md) the implementation only checks that the handle is still open
(the underlying fflush is disabled), so it does not force data to disk.
Buffered transports such as the [process](../../module/ifs/process.md) standard streams wait for their
queued writes to be handed to the device. On a file stream whose handle is
already closed it throws [20009] with "[FileStream](FileStream.md): file is closed.".

--------------------------
### close
**Closes the current stream [object](object.md)**

```JavaScript
TLSSocket.close() async;
```

Releases the operating-system handle or the transport. A successful call
does not emit 'close' by itself: the event comes from the auto-close after
the read flow ends, from destroy() or from the runtime. Reading or writing
a stream backed by a closed handle throws [20009]; [MemoryStream](MemoryStream.md) and
[Socket](Socket.md) tolerate a second close(), while a [FileStream](FileStream.md) rejects later
operations.

--------------------------
### copyTo
**Copies stream data to the destination stream**

```JavaScript
Long TLSSocket.copyTo(Stream stm,
    Long bytes = -1) async;
```

Parameters:
* stm: [Stream](Stream.md), the destination stream [object](object.md)
* bytes: Long, the number of bytes to copy

Returns:
* Long, returns the number of bytes copied

Copies at most `bytes` bytes (all remaining data by default) and returns
the number of bytes actually copied; a count of 0 copies nothing. The copy
runs in the current fiber and waits for the source to end when `bytes` is
-1, which makes it a simple way to move a whole stream. The destination is
not closed at the end (call end/close yourself), and a closed source or
destination throws [20009]. Use pipe or stream.pipeline for the event-driven form.

Example — copy the first four bytes into another stream:

```JavaScript
const io = require('io');

const src = new io.MemoryStream();
src.write(Buffer.from('0123456789'));
src.rewind();

const dst = new io.MemoryStream();
console.log(src.copyTo(dst, 4)); // 4
dst.rewind();
console.log(dst.readAll().toString()); // 0123
```

--------------------------
### getReader
**Gets a reader for the stream, compatible with ReadableStreamDefaultReader**

```JavaScript
StreamReader TLSSocket.getReader();
```

Returns:
* [StreamReader](StreamReader.md), returns a [StreamReader](StreamReader.md) [object](object.md)

Returns a new [StreamReader](StreamReader.md) that pulls chunks with read(). Each call creates
an independent reader; fibjs does not enforce the single-reader lock of
the Web Streams API, so coordinate access yourself. Creating a reader does
not switch the stream to flowing mode. See [StreamReader](StreamReader.md) for the reader
lifecycle.

Example — pull the chunks of a stream with a reader:

```JavaScript
const io = require('io');

(async () => {
    const stm = new io.MemoryStream();
    stm.write(Buffer.from('chunk'));
    stm.rewind();

    const reader = stm.getReader();
    console.log((await reader.read()).value.toString()); // chunk
    console.log((await reader.read()).done); // true
})();
```

--------------------------
### ref
**Keeps the fibjs [process](../../module/ifs/process.md) alive, preventing it from exiting while the [object](object.md) is bound**

```JavaScript
Stream TLSSocket.ref();
```

Returns:
* [Stream](Stream.md), returns the current [object](object.md)

The runtime references the isolate while a stream reader is active; unref
(or pause) allows the [process](../../module/ifs/process.md) to exit even when the stream has pending
work. Returns the stream itself for chaining.

--------------------------
### unref
**Allows the fibjs [process](../../module/ifs/process.md) to exit while the [object](object.md) is bound**

```JavaScript
Stream TLSSocket.unref();
```

Returns:
* [Stream](Stream.md), returns the current [object](object.md)

Counterpart of ref: drops the [process](../../module/ifs/process.md)-liveness reference held by the
stream. The data flow is not stopped; it just no longer prevents the
[process](../../module/ifs/process.md) from exiting. Returns the stream itself for chaining.

--------------------------
### destroy
**Destroys the stream. Optionally emits the 'error' event and emits the 'close' event.**

```JavaScript
Stream TLSSocket.destroy(Value err = undefined) async;
```

Parameters:
* err: Value, optional error [object](object.md), emitted as the 'error' event

Returns:
* [Stream](Stream.md), returns the current [object](object.md)

Marks the stream unusable, emits 'error' with the supplied value when err
is not null/undefined, then closes the stream and emits 'close'. It is
idempotent: destroying an already destroyed stream is a no-op. Concrete
classes react differently afterwards — [MemoryStream](MemoryStream.md) keeps buffered data
readable, a [FileStream](FileStream.md) rejects later operations with [20009] — so do not
use a destroyed stream.

Example — destroy with an error and watch the events:

```JavaScript
const io = require('io');
const coroutine = require('coroutine');

const stm = new io.MemoryStream();
stm.write(Buffer.from('data'));
stm.rewind();
stm.on('error', (err) => console.log('error:', err.message)); // error: broken
stm.on('close', () => console.log('closed')); // closed

stm.destroy(new Error('broken'));
coroutine.sleep(20);
```

--------------------------
### on
**Appends an event handler to the emitter**

```JavaScript
Object TLSSocket.on(Value ev,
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
Object TLSSocket.on(EventMap map);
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
Object TLSSocket.addListener(Value ev,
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
Object TLSSocket.addListener(EventMap map);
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
Object TLSSocket.addEventListener(Value ev,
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
Object TLSSocket.prependListener(Value ev,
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
Object TLSSocket.prependListener(EventMap map);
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
Object TLSSocket.once(Value ev,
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
Object TLSSocket.once(EventMap map);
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
Object TLSSocket.prependOnceListener(Value ev,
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
Object TLSSocket.prependOnceListener(EventMap map);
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
Object TLSSocket.off(Value ev,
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
Object TLSSocket.off(Value ev);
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
Object TLSSocket.off(EventMap map);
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
Object TLSSocket.removeListener(Value ev,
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
Object TLSSocket.removeListener(Value ev);
```

Parameters:
* ev: Value, the event name to unbind

Returns:
* Object, returns the event [object](object.md) itself for chaining

Alias of off(ev).

--------------------------
**Removes several event handlers from the emitter**

```JavaScript
Object TLSSocket.removeListener(EventMap map);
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
Object TLSSocket.removeEventListener(Value ev,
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
Object TLSSocket.removeAllListeners(Value ev);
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
Object TLSSocket.removeAllListeners(Array evs = []);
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
EventEmitter TLSSocket.setMaxListeners(Integer n,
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
Integer TLSSocket.getMaxListeners(Value event = undefined);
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
Array TLSSocket.listeners(Value ev);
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
Array TLSSocket.rawListeners(Value ev);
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
Integer TLSSocket.listenerCount(Value ev);
```

Parameters:
* ev: Value, the event name to query

Returns:
* Integer, returns the number of listeners of the specified event

One-shot listeners count as one and an unknown event returns 0.

--------------------------
**Returns the number of listeners of an event on another [object](object.md)**

```JavaScript
Integer TLSSocket.listenerCount(Value o,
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
Array TLSSocket.eventNames();
```

Returns:
* Array, returns the array of event names

Only string-keyed events are reported; symbol-keyed events are omitted and numeric event
names are returned as numbers.

--------------------------
### emit
**Emits an event and returns whether a listener was called**

```JavaScript
Boolean TLSSocket.emit(Value ev,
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
String TLSSocket.toString();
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
Value TLSSocket.toJSON(String key = "");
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

## Events
        
### data
**Queries and binds the stream data event, equivalent to on("data", func);**

```JavaScript
event TLSSocket.data(Buffer data);
```

Parameters:
* data: [Buffer](Buffer.md), the data read

Emitted for every chunk once the stream is in flowing mode; attaching this
listener switches the stream to that mode. The payload is a [Buffer](Buffer.md), or a
string when setEncoding was called (the parameter is declared as [Buffer](Buffer.md) for
the binary case). A `readable` workflow consumes the same data through
read() and emits no data events.

--------------------------
### close
**Queries and binds the stream close event, equivalent to on("close", func);**

```JavaScript
event TLSSocket.close();
```

Emitted once after the stream has been closed: at the end of a flowing
read (auto destroy), after destroy(), or when the runtime closes the
stream. A plain close() call releases the handle without emitting it.

--------------------------
### error
**Queries and binds the stream error event, equivalent to on("error", func);**

```JavaScript
event TLSSocket.error(Integer code);
```

Parameters:
* code: Integer, the error value, usually an Error [object](object.md)

Emitted when a read or write fails and by destroy(err). The payload is the
error value, usually an Error [object](object.md) with `number` and `description`; the
declared Integer parameter name is historical (destroy(err) emits exactly
the value it was given, even a non-Error one).

