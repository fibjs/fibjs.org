# Object WASIHost
The WASI preview1 host: binds a WebAssembly instance to the guest system-call ABI

A WASI host is the host side of a wasm [module](../../module/ifs/module.md) that imports `wasi_snapshot_preview1`. It holds the
guest arguments, the environment and the preopened directories, exposes the syscall methods that
the wasm [module](../../module/ifs/module.md) imports, and knows the instance memory through `start()` or `initialize()`.
Instantiate the wasm [module](../../module/ifs/module.md) with `getImportObject()`; the [module](../../module/ifs/module.md) then calls back into this [object](object.md)
for every file, clock, random and [process](../../module/ifs/process.md) operation. The class is exported by the [wasi](../../module/ifs/wasi.md) [module](../../module/ifs/module.md) as
`WASI`.

Concepts:

- **Construction**: the options [object](object.md) accepts `version` (`'preview1'`, the default, or `'unstable'`
  for the legacy `wasi_unstable` namespace), `args` (the guest argv, an empty array by default),
  `env` (the guest environment, an empty [object](object.md) by default; entries whose value is `undefined`
  are dropped), `preopens` (a map from guest [path](../../module/ifs/path.md) to host [path](../../module/ifs/path.md), empty by default), `sockets`
  (an array of `{ address, port }` listeners that are exposed as preopened socket descriptors
  after the directory preopens) and the `stdin`/`stdout`/`stderr` descriptors that back guest
  descriptors 0/1/2 (0/1/2 by default). `returnOnExit` (true by default) selects what
  `proc_exit` does: when true the exit unwinds back to `start()` as an `ERR_WASI_EXIT` error and
  `start()` returns the guest exit code; when false the host calls `process.exit(code)`, matching
  uvwasi, so the current [process](../../module/ifs/process.md) terminates with the guest status.
  Invalid option [types](../../module/ifs/types.md) throw a `TypeError`, matching the Node.js constructor.
- **Binding**: `start(instance)` is the command model, requires `_start`, rejects an `_initialize`
  export and returns the guest exit code; `initialize(instance)` is the reactor model, rejects
  `_start` and calls `_initialize` when present. Both go through `finalizeBindings()`, which may be
  called only once per host (a second call throws an already-started error) and accepts a
  `{ memory }` override for embedders. The memory must be a `WebAssembly.Memory` [object](object.md).
- **Syscalls**: every method mirrors one import of the preview1 ABI and takes the raw wasm
  parameters. Pointers are guest-memory offsets, not host pointers; the iovec list passed to
  `fd_read`/`fd_write` is an array of `{ buf, buf_len }` records. The return value is 0 on success
  or one of the WASI `errno` values (`8` BADF, `21` FAULT, `28` INVAL, `29` IO, `31` ISDIR,
  `42` NOBUFS, `44` NOENT, `52` NOSYS, `61` OVERFLOW, `76` NOTCAPABLE); the methods do not throw
  for guest errors. Out-of-range guest pointers report `61` and a too-small output buffer reports
  `42`, matching uvwasi.
- **Rights**: each descriptor carries the `rights_base`/`rights_inheriting` masks granted by
  `path_open` (intersected with what the opened file type supports). A syscall that needs a right
  the descriptor does not have returns `76` instead of touching the host, and `path_open` only
  succeeds when the directory's inheriting rights cover the request. This mirrors uvwasi and is
  what [wasi](../../module/ifs/wasi.md)-libc expects.
- **Blocking and fibers**: a syscall that waits blocks only the calling fiber. The host starts the
  uv request, suspends the fiber and resumes it when the request completes, so [timers](../../module/ifs/timers.md), sockets and
  other fibers continue to run during a `poll_oneoff` or a slow read. Unlike most fibjs objects the
  host is lock free (`FIBER_FREE`): it does not take the per-[object](object.md) reentrancy lock, so a fiber
  blocked in one syscall does not stop other fibers from calling other syscalls on the same
  instance. A wasm instance is single threaded and calls its imports from one fiber at a time, so
  concurrency only arises when host code shares one `WASIHost` between fibers.

  What the host guarantees to such host code: the descriptor table is only mutated from the JS
  thread, and every descriptor carries an id, so a call that was suspended resolves its descriptor
  by id on completion instead of trusting the guest fd number. Closing a descriptor that another
  fiber is using is therefore safe: a second `fd_close` reports `8` (BADF) instead of closing the
  same host file twice, a pending `path_open` whose placeholder is closed returns `8` and closes
  the host file, and `fd_renumber` moves the descriptor without confusing in-flight calls.
  Sockets are guarded by a per-socket mutex, uv completions are one-shot (a close racing a
  connection handoff settles each waiting fiber exactly once), and closing a listener wakes the
  fibers parked in `sock_accept` with `8`. The host does not serialize concurrent syscalls on the
  *same* descriptor, so host code that shares an instance must not read and seek one descriptor
  from two fibers at the same time; a wasm guest never does.
- **Scope**: wasm imports are called as plain functions, so each syscall method is bound to the
  host instance in the constructor and stored as an own property of the instance.
  `getImportObject()` and the `wasiImport` property therefore return the host itself:
  `wasiImport === [wasi](../../module/ifs/wasi.md)`, and the value stays recognizable by `instanceof` and `getInstance()`.
  This differs from Node, where `wasiImport` is a separate wrapper [object](object.md).

Import:

```JavaScript
const {
    WASI
} = require('wasi');
```

Example 1 — build the import [object](object.md) and print the ABI key:

```JavaScript
const {
    WASI
} = require('wasi');

const wasi = new WASI({
    version: 'preview1',
    args: ['app'],
    env: {
        LANG: 'C'
    }
});
const imports = wasi.getImportObject();
console.log(Object.keys(imports)); // [ 'wasi_snapshot_preview1' ]
```

Example 2 — construct and inspect a syscall method:

```JavaScript
const {
    WASI
} = require('wasi');

const wasi = new WASI({
    version: 'preview1'
});
console.log(typeof wasi.fd_read); // function
console.log(typeof wasi.poll_oneoff); // function
```

Notes:

- Guest descriptors 0, 1 and 2 are backed by the `stdin`/`stdout`/`stderr` options (host
  descriptor numbers); their `fd_fdstat_get` rights follow the host file type, like uvwasi (a [tty](../../module/ifs/tty.md)
  gets the [tty](../../module/ifs/tty.md) set, a regular file gets the regular-file set, a pipe or socket gets the socket
  set).
- Preopened directories are virtual descriptors: the host [path](../../module/ifs/path.md) is stored and directory scans are
  driven from it, so no host descriptor is consumed per preopen. Sockets from the `sockets` option
  are real libuv TCP listeners; accepted connections become guest socket descriptors and are
  driven by a host-side queue so `sock_accept` can suspend without dropping connections.
- `fd_read` and `fd_write` copy the guest iovecs into a host buffer, perform the operation on the
  uv worker and copy the result back into guest memory after the fiber resumes.
- `poll_oneoff` probes descriptor readiness with a non-blocking host `poll()`; regular files and
  directories are always ready, and a hung-up pipe reports the HANGUP event flag. If nothing is
  ready, the fiber suspends on `uv_poll` handles (one per host descriptor, watching only the
  subscribed direction) and/or a `uv_timer` for the earliest clock subscription. A clock timeout
  reports one clock event; ready descriptors win over a concurrent timeout.
- Two behaviors are deliberately more permissive than Node/uvwasi: `fd_renumber` may target a
  free descriptor (the preview1 specification allows it while uvwasi returns BADF), and
  `path_open` can open a directory read-only (uvwasi rejects it with INVAL on macOS).
- The host follows the preview1 specification and current uvwasi where Node 23.x still differs:
  an absolute guest [path](../../module/ifs/path.md) or a `..` that escapes the preopen reports NOTCAPABLE (`76`) instead of
  opening it or reporting NOENT, an embedded NUL reports INVAL (`28`), and guest pointer range
  failures report OVERFLOW (`61`) instead of INVAL. `fd_fdstat_get` reports the WASI
  `fs_flags` the guest set (APPEND `1`, DSYNC `2`, NONBLOCK `4`, RSYNC `8`, SYNC `16`);
  uvwasi copies the raw host `fcntl(F_GETFL)` bits there, which leaks host flags into the guest
  ABI.
- `version` is required, like Node: it selects the import namespace and cannot be guessed.
  Preopen host paths are resolved at construction; a missing [path](../../module/ifs/path.md) or a non-directory throws
  `ERR_WASI_PREOPEN` (Node reports the uvwasi error code instead).
- A syscall invoked before `start()`/`initialize()`/`finalizeBindings()` binds a memory throws
  `ERR_WASI_NOT_STARTED` (`wasi.start() has not been called`), matching Node.
- The socket syscalls validate like uvwasi: the flag arguments first (NOTSUP/INVAL), then BADF,
  then the socket rights (NOTCAPABLE), then the descriptor kind (NOTSOCK). A non-socket
  descriptor therefore reports NOTCAPABLE rather than NOTSOCK.

## Inheritance
```dot
digraph {
    node [fontname="Helvetica,sans-Serif", fontsize=10, shape="record", style="filled", fillcolor="white"];

    object [tooltip="object", URL="object.md", label="{object|toString()\ltoJSON()\l}"];
    WASIHost [tooltip="WASIHost", fillcolor="lightgray", id="me", label="{WASIHost|new WASIHost()\l|wasiImport\l|getImportObject()\lstart()\linitialize()\lfinalizeBindings()\lregisterAsImport()\lunregisterAsImport()\lfd_read()\lfd_write()\lpoll_oneoff()\largs_sizes_get()\largs_get()\lenviron_sizes_get()\lenviron_get()\lclock_res_get()\lclock_time_get()\lrandom_get()\lsched_yield()\lproc_exit()\lproc_raise()\lfd_close()\lfd_fdstat_get()\lfd_filestat_get()\lfd_prestat_get()\lfd_prestat_dir_name()\lpath_open()\lpath_filestat_get()\lfd_seek()\lfd_tell()\lfd_pread()\lfd_pwrite()\lfd_readdir()\lpath_create_directory()\lpath_remove_directory()\lpath_unlink_file()\lpath_rename()\lpath_link()\lpath_readlink()\lpath_symlink()\lfd_filestat_set_size()\lfd_sync()\lfd_datasync()\lfd_advise()\lfd_allocate()\lfd_fdstat_set_flags()\lfd_fdstat_set_rights()\lfd_filestat_set_times()\lpath_filestat_set_times()\lfd_renumber()\lsock_accept()\lsock_recv()\lsock_send()\lsock_shutdown()\l}"];

    object -> WASIHost [dir=back];
}
```

## Constructors
        
### WASIHost
**Creates a WASI preview1 host from an options [object](object.md)**

```JavaScript
new WASIHost((required String version, Value args[], ValueMap env, StringMap preopens, (String address, required Integer port) sockets[], Integer stdin, Integer stdout, Integer stderr, Boolean returnOnExit) options);
```

Parameters:
* options: (required String version, Value args[], [ValueMap](../../object/ifs/ValueMap.md) env, [StringMap](../../object/ifs/StringMap.md) preopens, (String address, required Integer port) sockets[], Integer stdin, Integer stdout, Integer stderr, Boolean returnOnExit), the version, argument vector, environment, preopened directories, sockets and stdio descriptors

`version` is required and selects the import namespace: `'preview1'` (`wasi_snapshot_preview1`)
or `'unstable'` (the legacy `wasi_unstable`), matching Node. `args` is the guest argument
vector (without the program name), `env` is the guest environment, `preopens` maps guest paths
to host paths, `sockets` lists the TCP listeners to expose as preopened socket descriptors and
`stdin`/`stdout`/`stderr` select the host descriptors behind guest 0/1/2. Every preopen must
resolve to an existing directory; the host paths are canonicalised at construction. Wrong
option [types](../../module/ifs/types.md) throw `TypeError`, an unsupported version throws `ERR_INVALID_ARG_VALUE`, a
missing or non-directory preopen throws `ERR_WASI_PREOPEN`, and a listener that cannot bind
throws `ERR_WASI_SOCKET`.

## Properties
        
### wasiImport
**Object, The import [object](object.md), the host instance itself**

```JavaScript
readonly Object WASIHost.wasiImport;
```

Read-only alias of `getImportObject()['wasi_snapshot_preview1']`. The value is the host
instance: the syscall methods are bound own properties, so calling `wasi.fd_read` works even
though wasm calls them without a receiver. `wasiImport === [wasi](../../module/ifs/wasi.md)` and `instanceof` hold;
Node.js uses a separate wrapper here, which is the only shape difference.

## Methods
        
### getImportObject
**Returns the import [object](object.md) to pass to WebAssembly.instantiate**

```JavaScript
Object WASIHost.getImportObject();
```

Returns:
* Object, the import [object](object.md) keyed by the ABI name

The result has one key, `wasi_snapshot_preview1` (or `wasi_unstable` for the legacy version),
whose value is this host instance. Its syscall methods are bound to the instance in the
constructor, so wasm can call them as plain functions; the same instance is exposed as the
`wasiImport` property (`wasiImport === [wasi](../../module/ifs/wasi.md)`).

--------------------------
### start
**Binds a command-style instance and runs its `_start` export**

```JavaScript
Integer WASIHost.start(Value instance);
```

Parameters:
* instance: Value, the instance to bind: a `WebAssembly.Instance`, or the exports returned by

Returns:
* Integer, the guest exit code

The instance must export `memory` and `_start`, and must not export `_initialize` (use
`initialize()` for reactors). The call runs synchronously in the current fiber; syscalls that
need the host may suspend and resume the fiber without blocking other fibers. The return value
is the guest exit code, 0 when `_start` returns normally. Binding twice throws
`ERR_WASI_ALREADY_STARTED`.

--------------------------
### initialize
**Binds a reactor-style instance and runs its `_initialize` export**

```JavaScript
WASIHost.initialize(Value instance);
```

Parameters:
* instance: Value, the instance to bind: a `WebAssembly.Instance`, or the exports returned by

The instance must export `memory` and must not export `_start`; `_initialize` is optional in
the reactor model and is called when present. The instance stays alive after the call, so its
exported functions can call the syscalls later through the import [object](object.md). Binding twice throws
`ERR_WASI_ALREADY_STARTED`.

--------------------------
### finalizeBindings
**Binds an existing instance for compatibility with embedders**

```JavaScript
WASIHost.finalizeBindings(Value instance,
    Object options = {});
```

Parameters:
* instance: Value, the instance to bind: a `WebAssembly.Instance`, or the exports returned by
* options: Object, optional `{ memory }` override

This is the hook Node.js uses when the import [object](object.md) is linked after instantiation. It
captures `options.memory` when supplied, otherwise `instance.exports.memory` (which must be a
`WebAssembly.Memory`), and does not call any export. A host can be bound only once; later calls
throw `ERR_WASI_ALREADY_STARTED`.

--------------------------
### registerAsImport
**Registers this host as the import namespace for `.wasm` modules**

```JavaScript
WASIHost.registerAsImport();
```

`require('./app.wasm')` compiles a wasm binary and instantiates it with the
namespaces its imports ask for. Calling `registerAsImport()` stores this host
in the isolate-wide [registry](../../module/ifs/registry.md) under the host ABI namespace
(`wasi_snapshot_preview1`, or `wasi_unstable` for the legacy version), so a
command [module](../../module/ifs/module.md) can be loaded without any extra glue:

```JavaScript
const {
    WASI
} = require('wasi');
const wasi = new WASI({
    version: 'preview1',
    args: ['app']
});
wasi.registerAsImport();
const app = require('./app.wasm'); // instance exports
wasi.start(app); // binds the instance behind them
```

Registration is per isolate (workers have their own [registry](../../module/ifs/registry.md)) and lasts
until `unregisterAsImport()` or the end of the isolate. A registered
namespace takes precedence over [module](../../module/ifs/module.md) resolution; namespaces that are not
registered are resolved with `require(name)` from the directory of the wasm
file, so `import_module("./helper.js")` works too.

--------------------------
### unregisterAsImport
**Removes a namespace registered by `registerAsImport()`**

```JavaScript
WASIHost.unregisterAsImport();
```

The [registry](../../module/ifs/registry.md) entry is only removed when it still holds this host, so
unregistering an old host cannot drop a newer registration.

--------------------------
### fd_read
**Implements the WASI `fd_read` syscall**

```JavaScript
Integer WASIHost.fd_read(Integer fd,
    Integer iovs,
    Integer iovs_len,
    Integer nread) async;
```

Parameters:
* fd: Integer, the guest descriptor to read from
* iovs: Integer, the guest address of the iovec array
* iovs_len: Integer, the number of iovec records
* nread: Integer, the guest address that receives the byte count

Returns:
* Integer, 0 on success, or a WASI errno value

Reads from the descriptor into the guest iovec list, which is an array of 8-byte records
(`buf`, `buf_len` as little-endian u32). The host copies a contiguous range, performs the read
on the uv worker and writes the number of bytes read to the `nread` guest address. The
descriptor is validated against the open table and a bad descriptor returns BADF instead of
throwing.

--------------------------
### fd_write
**Implements the WASI `fd_write` syscall**

```JavaScript
Integer WASIHost.fd_write(Integer fd,
    Integer iovs,
    Integer iovs_len,
    Integer nwritten) async;
```

Parameters:
* fd: Integer, the guest descriptor to write to
* iovs: Integer, the guest address of the iovec array
* iovs_len: Integer, the number of iovec records
* nwritten: Integer, the guest address that receives the byte count

Returns:
* Integer, 0 on success, or a WASI errno value

Gathers the bytes described by the guest iovec list and writes them to the descriptor. The
iovec records are `{ buf, buf_len }` pairs of little-endian u32 values; the host bounds-checks
every record against the instance memory, copies the payload to a staging buffer, writes it on
the uv worker and stores the byte count at `nwritten`. A descriptor that is not open returns
BADF.

--------------------------
### poll_oneoff
**Implements the WASI `poll_oneoff` syscall**

```JavaScript
Integer WASIHost.poll_oneoff(Integer in_ptr,
    Integer out_ptr,
    Integer nsubscriptions,
    Integer nevents) async;
```

Parameters:
* in_ptr: Integer, the guest address of the subscription array
* out_ptr: Integer, the guest address of the event array
* nsubscriptions: Integer, the number of subscriptions
* nevents: Integer, the guest address that receives the event count

Returns:
* Integer, 0 on success, or a WASI errno value

Parses the 48-byte subscriptions. Clock subscriptions are served by a uv timer; descriptor
subscriptions are probed with a non-blocking host `poll()` (regular files and directories are
always ready) and their events carry the HANGUP flag for a closed pipe. Ready descriptor events
are written immediately; otherwise the fiber suspends on `uv_poll` and the earliest clock
timer, and the ready descriptors are collected when it wakes up. A descriptor subscription
without POLL_FD_READWRITE plus FD_READ/FD_WRITE reports NOTCAPABLE; an unknown descriptor is
reported as a BADF event. Sockets are watched through their uv handle, which carries the host
descriptor on POSIX and the socket handle on Windows (`uv_poll_init_socket`), so a socket
subscription blocks on both platforms and a closed peer reports the HANGUP flag. Files, pipes
and the [console](../../module/ifs/console.md) cannot be observed on Windows, so those subscriptions are reported ready
without waiting.

--------------------------
### args_sizes_get
**Implements the WASI `args_sizes_get` syscall**

```JavaScript
Integer WASIHost.args_sizes_get(Integer argc,
    Integer argv_buf_size);
```

Parameters:
* argc: Integer, the guest address that receives the argument count
* argv_buf_size: Integer, the guest address that receives the buffer size in bytes

Returns:
* Integer, 0 on success, or a WASI errno value

Writes the argument count and the size of the buffer needed to store the arguments with their
NUL terminators. The guest allocates `argv` and the buffer from these two values before
calling `args_get`. The arguments come from the `args` option of the constructor.

--------------------------
### args_get
**Implements the WASI `args_get` syscall**

```JavaScript
Integer WASIHost.args_get(Integer argv,
    Integer argv_buf);
```

Parameters:
* argv: Integer, the guest address of the pointer array
* argv_buf: Integer, the guest address of the string buffer

Returns:
* Integer, 0 on success, or a WASI errno value

Writes the argument vector and the argument bytes. `argv` receives one u32 pointer per
argument, each pointing into the buffer at `argv_buf`; the strings are NUL separated and each
one is preceded by its pointer. The host bounds-checks both guest ranges before writing.

--------------------------
### environ_sizes_get
**Implements the WASI `environ_sizes_get` syscall**

```JavaScript
Integer WASIHost.environ_sizes_get(Integer environ_count,
    Integer environ_buf_size);
```

Parameters:
* environ_count: Integer, the guest address that receives the variable count
* environ_buf_size: Integer, the guest address that receives the buffer size in bytes

Returns:
* Integer, 0 on success, or a WASI errno value

Writes the environment variable count and the size of the buffer needed to store the
`key=value` strings with their NUL terminators. The environment comes from the `env` option
of the constructor.

--------------------------
### environ_get
**Implements the WASI `environ_get` syscall**

```JavaScript
Integer WASIHost.environ_get(Integer environ,
    Integer environ_buf);
```

Parameters:
* environ: Integer, the guest address of the pointer array
* environ_buf: Integer, the guest address of the string buffer

Returns:
* Integer, 0 on success, or a WASI errno value

Writes the environment vector and the `key=value` strings. `environ` receives one u32 pointer
per variable, each pointing into `environ_buf`; entries are NUL separated. The host
bounds-checks both guest ranges before writing.

--------------------------
### clock_res_get
**Implements the WASI `clock_res_get` syscall**

```JavaScript
Integer WASIHost.clock_res_get(Integer clock_id,
    Integer resolution);
```

Parameters:
* clock_id: Integer, the WASI clock identifier
* resolution: Integer, the guest address that receives the resolution in nanoseconds

Returns:
* Integer, 0 on success, or a WASI errno value

Writes the resolution of the requested clock in nanoseconds. The realtime and monotonic
clocks are supported; the [process](../../module/ifs/process.md) and thread CPU clocks fall back to the monotonic
resolution on platforms without a separate source.

--------------------------
### clock_time_get
**Implements the WASI `clock_time_get` syscall**

```JavaScript
Integer WASIHost.clock_time_get(Integer clock_id,
    UInt64 precision,
    Integer time);
```

Parameters:
* clock_id: Integer, the WASI clock identifier
* precision: UInt64, the requested precision in nanoseconds (ignored)
* time: Integer, the guest address that receives the timestamp in nanoseconds

Returns:
* Integer, 0 on success, or a WASI errno value

Writes the current time of the requested clock in nanoseconds. The precision argument is
accepted for compatibility and ignored; the realtime clock uses the system wall clock and the
others use the monotonic high-resolution timer.

--------------------------
### random_get
**Implements the WASI `random_get` syscall**

```JavaScript
Integer WASIHost.random_get(Integer buf,
    Integer buf_len);
```

Parameters:
* buf: Integer, the guest address of the buffer
* buf_len: Integer, the number of bytes to generate

Returns:
* Integer, 0 on success, or a WASI errno value

Fills the guest buffer with random bytes from the host entropy source. The whole range is
bounds-checked before any byte is written, so a bad pointer returns FAULT without touching
memory.

--------------------------
### sched_yield
**Implements the WASI `sched_yield` syscall**

```JavaScript
Integer WASIHost.sched_yield();
```

Returns:
* Integer, 0 on success, or a WASI errno value

Yields the calling fiber so that other fibers of the isolate can run. In fibjs this is a
cooperative suspension of the current fiber, not an operating-system thread yield.

--------------------------
### proc_exit
**Implements the WASI `proc_exit` syscall**

```JavaScript
WASIHost.proc_exit(Integer code);
```

Parameters:
* code: Integer, the guest exit code

Terminates the guest by unwinding `_start` with the given exit code. The host records the code
and throws a JavaScript exception to leave the wasm frames; `start()` catches it and returns
the recorded code instead of reporting a trap.

--------------------------
### proc_raise
**Implements the WASI `proc_raise` syscall**

```JavaScript
Integer WASIHost.proc_raise(Integer sig);
```

Parameters:
* sig: Integer, the WASI signal number (`1` HUP ... `30` SYS)

Returns:
* Integer, 0 on success, or a WASI errno value

Sends a signal to the host [process](../../module/ifs/process.md), mirroring uvwasi: the WASI signal number is translated to
the host signal and delivered with `uv_kill(getpid(), sig)`, so a guest `raise()` follows the
host disposition (a fatal signal terminates the [process](../../module/ifs/process.md), a blocked or ignored one does not).
Signals the host has no mapping for return `52` (NOSYS). Unlike `proc_exit`, this syscall does
not unwind the guest.

--------------------------
### fd_close
**Implements the WASI `fd_close` syscall**

```JavaScript
Integer WASIHost.fd_close(Integer fd) async;
```

Parameters:
* fd: Integer, the guest descriptor to close

Returns:
* Integer, 0 on success, or a WASI errno value

Releases the descriptor. A file opened by `path_open` closes its host descriptor and is
removed from the table; the standard descriptors and the preopened directories remain valid
and closing them only removes the guest entry, matching the preview1 table semantics.

--------------------------
### fd_fdstat_get
**Implements the WASI `fd_fdstat_get` syscall**

```JavaScript
Integer WASIHost.fd_fdstat_get(Integer fd,
    Integer buf) async;
```

Parameters:
* fd: Integer, the guest descriptor
* buf: Integer, the guest address that receives the `fdstat` record

Returns:
* Integer, 0 on success, or a WASI errno value

Writes the 24-byte `fdstat` record: the file type, the descriptor flags and the base and
inheriting rights. The record is built from the host `fstat` result plus the rights and flags
recorded when the descriptor was opened.

--------------------------
### fd_filestat_get
**Implements the WASI `fd_filestat_get` syscall**

```JavaScript
Integer WASIHost.fd_filestat_get(Integer fd,
    Integer buf) async;
```

Parameters:
* fd: Integer, the guest descriptor
* buf: Integer, the guest address that receives the `filestat` record

Returns:
* Integer, 0 on success, or a WASI errno value

Writes the 64-byte `filestat` record for the descriptor: device, inode, file type, link
count, size and the access, modification and change timestamps. The values come from the host
`fstat` call on the underlying descriptor.

--------------------------
### fd_prestat_get
**Implements the WASI `fd_prestat_get` syscall**

```JavaScript
Integer WASIHost.fd_prestat_get(Integer fd,
    Integer buf);
```

Parameters:
* fd: Integer, the guest descriptor
* buf: Integer, the guest address that receives the prestat record

Returns:
* Integer, 0 on success, or a WASI errno value

Writes the 8-byte prestat record for a preopened directory: the tag (always `dir`) and the
length of the guest [path](../../module/ifs/path.md) returned by `fd_prestat_dir_name`. A missing descriptor returns BADF
(`8`) and an existing descriptor that is not a preopen returns INVAL (`28`), matching uvwasi;
`fd_prestat_dir_name` uses BADF for both cases.

--------------------------
### fd_prestat_dir_name
**Implements the WASI `fd_prestat_dir_name` syscall**

```JavaScript
Integer WASIHost.fd_prestat_dir_name(Integer fd,
    Integer path,
    Integer path_len);
```

Parameters:
* fd: Integer, the preopened descriptor
* path: Integer, the guest address of the output buffer
* path_len: Integer, the output buffer length

Returns:
* Integer, 0 on success, or a WASI errno value

Writes the guest name of a preopened directory. The name is not NUL-terminated and a buffer
smaller than the name reports NOBUFS (42), matching uvwasi.

--------------------------
### path_open
**Implements the WASI `path_open` syscall**

```JavaScript
Integer WASIHost.path_open(Integer fd,
    Integer dirflags,
    Integer path,
    Integer path_len,
    Integer oflags,
    UInt64 rights_base,
    UInt64 rights_inheriting,
    Integer fdflags,
    Integer opened_fd) async;
```

Parameters:
* fd: Integer, the directory descriptor
* dirflags: Integer, the lookup flags (symlink follow)
* path: Integer, the guest address of the [path](../../module/ifs/path.md) bytes
* path_len: Integer, the [path](../../module/ifs/path.md) length in bytes
* oflags: Integer, the open flags
* rights_base: UInt64, the requested base rights
* rights_inheriting: UInt64, the requested inheriting rights
* fdflags: Integer, the descriptor flags
* opened_fd: Integer, the guest address that receives the new descriptor

Returns:
* Integer, 0 on success, or a WASI errno value

Resolves the guest [path](../../module/ifs/path.md) below a directory descriptor and opens it with the requested flags
and rights. The `oflags` bits map to create/exclusive/truncate/directory, `fdflags` maps to
append and the sync modes, and the new descriptor is written to `opened_fd`. Access is
confined to the preopened directory tree. Like uvwasi, the directory must hold PATH_OPEN plus
the rights implied by the flags, and its inheriting rights must cover the requested base and
inheriting masks (otherwise NOTCAPABLE); the granted rights are intersected with the maximum
the opened file type supports. `O_DIRECTORY` on an entry that is not a directory reports
NOTDIR; the check runs after the open, because not every platform can ask the host to open a
directory only (uvwasi does the same).

--------------------------
### path_filestat_get
**Implements the WASI `path_filestat_get` syscall**

```JavaScript
Integer WASIHost.path_filestat_get(Integer fd,
    Integer flags,
    Integer path,
    Integer path_len,
    Integer buf) async;
```

Parameters:
* fd: Integer, the directory descriptor
* flags: Integer, the lookup flags
* path: Integer, the guest address of the [path](../../module/ifs/path.md) bytes
* path_len: Integer, the [path](../../module/ifs/path.md) length in bytes
* buf: Integer, the guest address that receives the `filestat` record

Returns:
* Integer, 0 on success, or a WASI errno value

Writes the 64-byte `filestat` record for a [path](../../module/ifs/path.md) below a directory descriptor. The lookup
flags select whether a symbolic link is followed; without the follow bit the host `lstat`
result describes the link itself.

--------------------------
### fd_seek
**Implements the WASI `fd_seek` syscall**

```JavaScript
Integer WASIHost.fd_seek(Integer fd,
    Int64 offset,
    Integer whence,
    Integer newoffset) async;
```

Parameters:
* fd: Integer, the guest descriptor
* offset: Int64, the signed byte offset
* whence: Integer, the seek origin
* newoffset: Integer, the guest address that receives the new position

Returns:
* Integer, 0 on success, or a WASI errno value

Moves the file position of a regular file. `whence` is 0 (set), 1 (current) or 2 (end); the
end form stats the file first, the other two update the tracked position directly. The new
position is written to `newoffset`.

--------------------------
### fd_tell
**Implements the WASI `fd_tell` syscall**

```JavaScript
Integer WASIHost.fd_tell(Integer fd,
    Integer offset);
```

Parameters:
* fd: Integer, the guest descriptor
* offset: Integer, the guest address that receives the position

Returns:
* Integer, 0 on success, or a WASI errno value

Writes the current file position of a regular file. Standard streams and directories are not
seekable and return SPIPE, matching the preview1 behavior on pipes and terminals.

--------------------------
### fd_pread
**Implements the WASI `fd_pread` syscall**

```JavaScript
Integer WASIHost.fd_pread(Integer fd,
    Integer iovs,
    Integer iovs_len,
    Int64 offset,
    Integer nread) async;
```

Parameters:
* fd: Integer, the guest descriptor
* iovs: Integer, the guest address of the iovec array
* iovs_len: Integer, the number of iovec records
* offset: Int64, the absolute byte offset
* nread: Integer, the guest address that receives the byte count

Returns:
* Integer, 0 on success, or a WASI errno value

Reads from the descriptor at the given absolute offset without changing the file position.
The iovec list is validated and copied exactly like `fd_read`; the byte count is written to
`nread`.

--------------------------
### fd_pwrite
**Implements the WASI `fd_pwrite` syscall**

```JavaScript
Integer WASIHost.fd_pwrite(Integer fd,
    Integer iovs,
    Integer iovs_len,
    Int64 offset,
    Integer nwritten) async;
```

Parameters:
* fd: Integer, the guest descriptor
* iovs: Integer, the guest address of the iovec array
* iovs_len: Integer, the number of iovec records
* offset: Int64, the absolute byte offset
* nwritten: Integer, the guest address that receives the byte count

Returns:
* Integer, 0 on success, or a WASI errno value

Writes to the descriptor at the given absolute offset without changing the file position.
The iovec payload is gathered into a staging buffer first, then written on the uv worker; the
byte count is written to `nwritten`.

--------------------------
### fd_readdir
**Implements the WASI `fd_readdir` syscall**

```JavaScript
Integer WASIHost.fd_readdir(Integer fd,
    Integer buf,
    Integer buf_len,
    UInt64 cookie,
    Integer bufused) async;
```

Parameters:
* fd: Integer, the directory descriptor
* buf: Integer, the guest address of the output buffer
* buf_len: Integer, the buffer length in bytes
* cookie: UInt64, the directory cookie to start from
* bufused: Integer, the guest address that receives the bytes written

Returns:
* Integer, 0 on success, or a WASI errno value

Writes directory entries as 24-byte records (`d_next`, `d_ino`, `d_namlen`, `d_type`)
followed by the name bytes. `cookie` selects the starting entry and `bufused` receives the
number of bytes written; the caller repeats the call with the last `d_next` while the buffer
was full.

--------------------------
### path_create_directory
**Implements the WASI `path_create_directory` syscall**

```JavaScript
Integer WASIHost.path_create_directory(Integer fd,
    Integer path,
    Integer path_len) async;
```

Parameters:
* fd: Integer, the directory descriptor
* path: Integer, the guest address of the [path](../../module/ifs/path.md) bytes
* path_len: Integer, the [path](../../module/ifs/path.md) length in bytes

Returns:
* Integer, 0 on success, or a WASI errno value

Creates a directory below the descriptor. The [path](../../module/ifs/path.md) is resolved inside the preopened tree and
the host `mkdir` is performed on the uv worker.

--------------------------
### path_remove_directory
**Implements the WASI `path_remove_directory` syscall**

```JavaScript
Integer WASIHost.path_remove_directory(Integer fd,
    Integer path,
    Integer path_len) async;
```

Parameters:
* fd: Integer, the directory descriptor
* path: Integer, the guest address of the [path](../../module/ifs/path.md) bytes
* path_len: Integer, the [path](../../module/ifs/path.md) length in bytes

Returns:
* Integer, 0 on success, or a WASI errno value

Removes an empty directory below the descriptor. A non-empty directory returns NOTEMPTY and
a [path](../../module/ifs/path.md) that leaves the preopen returns NOTCAPABLE.

--------------------------
### path_unlink_file
**Implements the WASI `path_unlink_file` syscall**

```JavaScript
Integer WASIHost.path_unlink_file(Integer fd,
    Integer path,
    Integer path_len) async;
```

Parameters:
* fd: Integer, the directory descriptor
* path: Integer, the guest address of the [path](../../module/ifs/path.md) bytes
* path_len: Integer, the [path](../../module/ifs/path.md) length in bytes

Returns:
* Integer, 0 on success, or a WASI errno value

Removes a file below the descriptor. A directory returns ISDIR; symbolic links are removed
themselves, not their targets.

--------------------------
### path_rename
**Implements the WASI `path_rename` syscall**

```JavaScript
Integer WASIHost.path_rename(Integer fd,
    Integer old_path,
    Integer old_path_len,
    Integer new_fd,
    Integer new_path,
    Integer new_path_len) async;
```

Parameters:
* fd: Integer, the source directory descriptor
* old_path: Integer, the guest address of the source [path](../../module/ifs/path.md) bytes
* old_path_len: Integer, the source [path](../../module/ifs/path.md) length in bytes
* new_fd: Integer, the target directory descriptor
* new_path: Integer, the guest address of the target [path](../../module/ifs/path.md) bytes
* new_path_len: Integer, the target [path](../../module/ifs/path.md) length in bytes

Returns:
* Integer, 0 on success, or a WASI errno value

Renames a [path](../../module/ifs/path.md) inside one preopened tree to a [path](../../module/ifs/path.md) inside another. Both paths are resolved
before the host rename runs; the call does not allow either side to escape its descriptor.

--------------------------
### path_link
**Implements the WASI `path_link` syscall**

```JavaScript
Integer WASIHost.path_link(Integer old_fd,
    Integer old_flags,
    Integer old_path,
    Integer old_path_len,
    Integer new_fd,
    Integer new_path,
    Integer new_path_len) async;
```

Parameters:
* old_fd: Integer, the source directory descriptor
* old_flags: Integer, the lookup flags
* old_path: Integer, the guest address of the source [path](../../module/ifs/path.md) bytes
* old_path_len: Integer, the source [path](../../module/ifs/path.md) length in bytes
* new_fd: Integer, the target directory descriptor
* new_path: Integer, the guest address of the target [path](../../module/ifs/path.md) bytes
* new_path_len: Integer, the target [path](../../module/ifs/path.md) length in bytes

Returns:
* Integer, 0 on success, or a WASI errno value

Creates a hard link between two paths. The source lookup flags are accepted for
compatibility; both paths are resolved inside their preopened trees before the host link
runs.

--------------------------
### path_readlink
**Implements the WASI `path_readlink` syscall**

```JavaScript
Integer WASIHost.path_readlink(Integer fd,
    Integer path,
    Integer path_len,
    Integer buf,
    Integer buf_len,
    Integer bufused) async;
```

Parameters:
* fd: Integer, the directory descriptor
* path: Integer, the guest address of the link [path](../../module/ifs/path.md)
* path_len: Integer, the [path](../../module/ifs/path.md) length in bytes
* buf: Integer, the guest address of the output buffer
* buf_len: Integer, the output buffer length
* bufused: Integer, the guest address that receives the target length

Returns:
* Integer, 0 on success, or a WASI errno value

Reads a symbolic link below a directory descriptor into the guest buffer. When the target does
not fit, the call reports NOBUFS (42) instead of truncating, matching uvwasi; on success the
target is NUL-terminated and `bufused` excludes the terminator. A [path](../../module/ifs/path.md) that is not a symbolic
link reports INVAL (28) on every platform, including Windows, where libuv has no errno for it.
A descriptor without PATH_READLINK reports NOTCAPABLE.

--------------------------
### path_symlink
**Implements the WASI `path_symlink` syscall**

```JavaScript
Integer WASIHost.path_symlink(Integer old_path,
    Integer old_path_len,
    Integer fd,
    Integer new_path,
    Integer new_path_len) async;
```

Parameters:
* old_path: Integer, the guest address of the link target bytes
* old_path_len: Integer, the link target length in bytes
* fd: Integer, the directory descriptor for the new link
* new_path: Integer, the guest address of the new link [path](../../module/ifs/path.md) bytes
* new_path_len: Integer, the new link [path](../../module/ifs/path.md) length in bytes

Returns:
* Integer, 0 on success, or a WASI errno value

Creates a symbolic link. The link target is the raw `old_path` string and is not resolved;
the new link [path](../../module/ifs/path.md) is resolved inside the preopened tree of `fd`.

--------------------------
### fd_filestat_set_size
**Implements the WASI `fd_filestat_set_size` syscall**

```JavaScript
Integer WASIHost.fd_filestat_set_size(Integer fd,
    Int64 size) async;
```

Parameters:
* fd: Integer, the guest descriptor
* size: Int64, the new file size in bytes

Returns:
* Integer, 0 on success, or a WASI errno value

Truncates or extends a regular file to the given size. The host `ftruncate` runs on the uv
worker and the descriptor rights are not enforced in this milestone.

--------------------------
### fd_sync
**Implements the WASI `fd_sync` syscall**

```JavaScript
Integer WASIHost.fd_sync(Integer fd) async;
```

Parameters:
* fd: Integer, the guest descriptor

Returns:
* Integer, 0 on success, or a WASI errno value

Flushes the file data and metadata to the storage device. Standard streams and preopened
directories have no host descriptor to flush and return success.

--------------------------
### fd_datasync
**Implements the WASI `fd_datasync` syscall**

```JavaScript
Integer WASIHost.fd_datasync(Integer fd) async;
```

Parameters:
* fd: Integer, the guest descriptor

Returns:
* Integer, 0 on success, or a WASI errno value

Flushes the file data to the storage device without forcing a metadata update. The call is
the data-only counterpart of `fd_sync` and uses the host `fdatasync`.

--------------------------
### fd_advise
**Implements the WASI `fd_advise` syscall**

```JavaScript
Integer WASIHost.fd_advise(Integer fd,
    Int64 offset,
    Int64 len,
    Integer advice);
```

Parameters:
* fd: Integer, the guest descriptor
* offset: Int64, the range offset
* len: Int64, the range length
* advice: Integer, the advice value

Returns:
* Integer, 0 on success, or a WASI errno value

Supplies a usage hint (`normal`, `sequential`, `random`, `willneed`, `dontneed`,
`noreuse`) for a range of a file. The advice value is validated before the rights check and
the call is a no-op otherwise; a directory reports BADF. A descriptor without FD_ADVISE
reports NOTCAPABLE.

--------------------------
### fd_allocate
**Implements the WASI `fd_allocate` syscall**

```JavaScript
Integer WASIHost.fd_allocate(Integer fd,
    Int64 offset,
    Int64 len);
```

Parameters:
* fd: Integer, the descriptor to allocate for
* offset: Int64, the start of the range
* len: Int64, the number of bytes to add

Returns:
* Integer, 0 on success, or a WASI errno value

Grows the file to `offset + len` when it is shorter, like uvwasi's `fstat` + `ftruncate`
fallback: macOS has no `posix_fallocate`, and Windows exposes the same pair, so the file is not
physically reserved anywhere. A range that already fits is left untouched. Directories report
ISDIR, a descriptor without FD_ALLOCATE reports NOTCAPABLE.

--------------------------
### fd_fdstat_set_flags
**Implements the WASI `fd_fdstat_set_flags` syscall**

```JavaScript
Integer WASIHost.fd_fdstat_set_flags(Integer fd,
    Integer flags);
```

Parameters:
* fd: Integer, the descriptor to update
* flags: Integer, the new descriptor flags

Returns:
* Integer, 0 on success, or a WASI errno value

Stores the descriptor flags and, on POSIX, applies them to the host descriptor with `fcntl`
(append, sync modes, non-blocking) like uvwasi. A descriptor without FD_FDSTAT_SET_FLAGS
reports NOTCAPABLE. Windows has no `fcntl`, so the call reports NOSYS there without looking
at the descriptor or its rights, exactly like uvwasi.

--------------------------
### fd_fdstat_set_rights
**Implements the WASI `fd_fdstat_set_rights` syscall**

```JavaScript
Integer WASIHost.fd_fdstat_set_rights(Integer fd,
    UInt64 rights_base,
    UInt64 rights_inheriting);
```

Parameters:
* fd: Integer, the guest descriptor
* rights_base: UInt64, the new base rights
* rights_inheriting: UInt64, the new inheriting rights

Returns:
* Integer, 0 on success, or a WASI errno value

Reduces the rights of a descriptor. WASI only allows dropping rights: a requested right that
the descriptor does not already have returns NOTCAPABLE.

--------------------------
### fd_filestat_set_times
**Implements the WASI `fd_filestat_set_times` syscall**

```JavaScript
Integer WASIHost.fd_filestat_set_times(Integer fd,
    UInt64 atim,
    UInt64 mtim,
    Integer flags) async;
```

Parameters:
* fd: Integer, the descriptor to update
* atim: UInt64, the access time in nanoseconds (when SET_ATIM is set)
* mtim: UInt64, the modification time in nanoseconds (when SET_MTIM is set)
* flags: Integer, the fstflags mask

Returns:
* Integer, 0 on success, or a WASI errno value

Updates the access and modification times. `fst_flags` accepts SET_ATIM/SET_MTIM and their
NOW variants; conflicting or unknown bits report INVAL before the rights check, like uvwasi.
Omitted times keep the current value, read with `fstat`.

--------------------------
### path_filestat_set_times
**Implements the WASI `path_filestat_set_times` syscall**

```JavaScript
Integer WASIHost.path_filestat_set_times(Integer fd,
    Integer flags,
    Integer path,
    Integer path_len,
    UInt64 atim,
    UInt64 mtim,
    Integer fst_flags) async;
```

Parameters:
* fd: Integer, the directory descriptor
* flags: Integer, the lookup flags
* path: Integer, the guest address of the [path](../../module/ifs/path.md) bytes
* path_len: Integer, the [path](../../module/ifs/path.md) length in bytes
* atim: UInt64, the access time in nanoseconds
* mtim: UInt64, the modification time in nanoseconds
* fst_flags: Integer, the timestamp update flags

Returns:
* Integer, 0 on success, or a WASI errno value

Updates the access and modification times of a [path](../../module/ifs/path.md) below a directory descriptor. The
lookup flags select whether a symbolic link is followed; the timestamp flags have the same
meaning as in `fd_filestat_set_times`.

--------------------------
### fd_renumber
**Implements the WASI `fd_renumber` syscall**

```JavaScript
Integer WASIHost.fd_renumber(Integer from,
    Integer to) async;
```

Parameters:
* from: Integer, the descriptor to move
* to: Integer, the new descriptor number

Returns:
* Integer, 0 on success, or a WASI errno value

Moves the source descriptor to the target number, closing the previous target when it exists.
Unlike uvwasi, the target may be free; the preview1 specification allows renumbering onto an
unopened descriptor and [wasi](../../module/ifs/wasi.md)-libc's `dup2` relies on it.

--------------------------
### sock_accept
**Implements the WASI `sock_accept` syscall**

```JavaScript
Integer WASIHost.sock_accept(Integer fd,
    Integer flags,
    Integer fd_out) async;
```

Parameters:
* fd: Integer, the listener descriptor
* flags: Integer, the accept flags (only NONBLOCK is supported)
* fd_out: Integer, the guest address that receives the new descriptor

Returns:
* Integer, 0 on success, or a WASI errno value

Accepts a pending connection on a preopened listener. The listener is created from the
`sockets` constructor option (each entry `{ address, port }`), and the new connection is
inserted as a socket descriptor with the socket rights. The call suspends the fiber until a
connection arrives; with FDFLAG_NONBLOCK it returns EAGAIN instead. A non-listener descriptor
reports NOTSOCK and a descriptor without the socket rights reports NOTCAPABLE.

--------------------------
### sock_recv
**Implements the WASI `sock_recv` syscall**

```JavaScript
Integer WASIHost.sock_recv(Integer fd,
    Integer ri_data,
    Integer ri_data_len,
    Integer ri_flags,
    Integer ro_datalen,
    Integer ro_flags) async;
```

Parameters:
* fd: Integer, the socket descriptor
* ri_data: Integer, the guest address of the iovec array
* ri_data_len: Integer, the number of iovec records (only the first is used)
* ri_flags: Integer, the receive flags
* ro_datalen: Integer, the guest address that receives the byte count
* ro_flags: Integer, the guest address that receives the receive flags

Returns:
* Integer, 0 on success, or a WASI errno value

Reads stream bytes into the first iovec of the guest array, like uvwasi. Non-zero `ri_flags`
report NOTSUP. The fiber suspends until data arrives; a zero-length read reports EAGAIN.
`ro_datalen` receives the byte count and `ro_flags` is written as 0.

--------------------------
### sock_send
**Implements the WASI `sock_send` syscall**

```JavaScript
Integer WASIHost.sock_send(Integer fd,
    Integer si_data,
    Integer si_data_len,
    Integer si_flags,
    Integer so_datalen) async;
```

Parameters:
* fd: Integer, the socket descriptor
* si_data: Integer, the guest address of the iovec array
* si_data_len: Integer, the number of iovec records
* si_flags: Integer, the send flags
* so_datalen: Integer, the guest address that receives the byte count

Returns:
* Integer, 0 on success, or a WASI errno value

Sends the guest iovecs through the socket. Like uvwasi, the write is non-blocking
(`uv_try_write`) and may be partial; `so_datalen` receives the number of bytes queued.
Non-zero `si_flags` report INVAL.

--------------------------
### sock_shutdown
**Implements the WASI `sock_shutdown` syscall**

```JavaScript
Integer WASIHost.sock_shutdown(Integer fd,
    Integer how) async;
```

Parameters:
* fd: Integer, the socket descriptor
* how: Integer, the shutdown flags (0 or SHUT_WR)

Returns:
* Integer, 0 on success, or a WASI errno value

Shuts down the write direction of a socket and suspends the fiber until libuv completes the
shutdown. `how == 0` is a successful no-op; `SHUT_WR` performs the shutdown. Any other bit,
including `SHUT_RD`, reports NOTSUP before the descriptor is resolved, matching uvwasi.

--------------------------
### toString
**Returns the string form of the [object](object.md)**

```JavaScript
String WASIHost.toString();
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
Value WASIHost.toJSON(String key = "");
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

