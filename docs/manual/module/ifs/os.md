# Module os
The os [module](module.md) reports the operating system the [process](process.md) runs on: platform and kernel identity, CPU and memory resources, user and network information, plus fibjs time helpers

Main capabilities:

- **Identity**: `platform`, `arch`, `type`, `release`, `hostname`, `endianness`, `EOL`,
  `timezone`;
- **Resources**: `cpus`, `cpuNumbers`, `loadavg`, `totalmem`, `freemem`;
- **Paths and user**: `homedir`, `tmpdir`, `userInfo`;
- **Network**: `networkInterfaces`;
- **Time helpers**: `time`, `dateAdd`;
- **System integration**: `constants` and `Service`.

Concepts:

- **Portable versus platform-dependent values**: `platform` returns 'linux', 'darwin',
  'win32', 'freebsd', 'android' or 'ios'; `arch` returns 'x64', 'ia32', 'arm', 'arm64',
  'mips', 'mips64', 'ppc64', 'riscv64' or 'loong64'. `type` and `release` come from the
  kernel (Linux, Darwin, Windows_NT, FreeBSD), so their text is not portable, while
  `endianness` ('LE'/'BE') and `EOL` ('\n'/'\r\n') are. `loadavg` is all zeros on
  Windows. Branch on `platform`/`arch`, never on the text of `type`/`release`.
- **CPU and load shapes**: `cpus` returns one [object](../../object/ifs/object.md) per logical CPU, re-read on every
  call, with `model`, `speed` in MHz and `times` (`user`, `nice`, `sys`, `idle`, `irq`)
  in milliseconds since boot. `cpuNumbers` is the same count, cached after the first
  call, and is an extension of the runtime. `loadavg` is the 1, 5 and 15 minute run-queue average,
  where a value of 1.0 means one runnable task on average.
- **Memory units**: `totalmem` and `freemem` are bytes of physical memory, and `freemem`
  is the memory the operating system reports as available, so on Linux it includes
  reclaimable cache and can be much larger than the truly unused pages.
- **Network interface shape**: `networkInterfaces` maps an interface name to an array of
  address records: `address`, `netmask`, `family` ('IPv4' or 'IPv6'), `mac` (lowercase
  [hex](hex.md), all zeros for the loopback interface), `internal` and, on IPv6 records,
  `scopeid`. A `cidr` field is not provided.
- **User information and encodings**: `userInfo` returns `uid`, `gid`, `username`,
  `homedir` and `shell`; on Windows uid/gid are -1 and shell is null, and on systems
  without a passwd entry the call throws. `options.encoding` selects the text [encoding](encoding.md) of
  the string fields, with 'buffer' returning [Buffer](../../object/ifs/Buffer.md) values and any other supported
  [encoding](encoding.md) (such as '[base64](base64.md)') [encoding](encoding.md) the strings.
- **Extensions**: `time`, `dateAdd`, `timezone`, `cpuNumbers` and `Service` are additions of
  this [module](module.md). `time` parses a date string and `dateAdd` shifts a date
  by a calendar part with month-end clamping: 2000-01-31 plus one month is 2000-02-29.
  `timezone` is the local UTC offset in hundredths of an hour (UTC+8 is 800), unlike
  Date#getTimezoneOffset, which counts minutes west of UTC.
- **Not provided**: `getPriority`/`setPriority` do not exist, and there is no other
  priority API in this release; `availableParallelism`, `machine`, `version`, `devNull`
  and `uptime` are provided.

Import:

```JavaScript
const os = require('os');
```

Example 1 — report the platform and CPU identity:

```JavaScript
const os = require('os');

console.log(os.platform(), os.arch(), os.type(), os.release());
console.log(os.endianness(), JSON.stringify(os.EOL), os.cpuNumbers());
console.log(os.hostname());
```

Example 2 — inspect memory and load:

```JavaScript
const os = require('os');

const mib = (bytes) => Math.round(bytes / 1024 / 1024);
console.log('total', mib(os.totalmem()), 'MiB, free', mib(os.freemem()), 'MiB');
console.log('load', os.loadavg().map((v) => v.toFixed(2)).join(' '));

const cpu = os.cpus()[0];
console.log(cpu.model, cpu.speed, 'MHz', Object.keys(cpu.times).join(','));
```

Example 3 — summarize the effective user and the network interfaces:

```JavaScript
const os = require('os');

const user = os.userInfo();
console.log(user.username, user.uid, user.gid, user.homedir, user.shell);
console.log(os.tmpdir());

const interfaces = os.networkInterfaces();
Object.keys(interfaces).forEach((name) => {
    const addresses = interfaces[name].map((i) => i.family + ' ' + i.address);
    console.log(name, addresses.join(', '));
});
```

Example 4 — parse and shift dates with the fibjs time helpers:

```JavaScript
const os = require('os');

const start = os.time('2000-1-31T10:10:10');
const february = os.dateAdd(start, 1, 'month'); // 2000 is a leap year
console.log(february.getFullYear(), february.getMonth() + 1, february.getDate());
// 2000 2 29

console.log(isNaN(os.time('2000-1-32').getTime())); // true
```

Notes:

- Every function is read-only and reflects the machine at call time, except `cpuNumbers`
  (cached) and `platform`/`arch` (fixed at build time); nothing here changes the system.
- `os.arch()` matches `process.arch` and `os.platform()` matches `process.platform`.
- `networkInterfaces`, `cpus` and `userInfo` can return empty results or throw on systems
  without the corresponding kernel interface (containers, iOS).

## Objects
        
### Service
**Reference to the [Service](../../object/ifs/Service.md) class for system service management**

```JavaScript
Service os.Service;
```

The property holds the [Service](../../object/ifs/Service.md) constructor itself, so `new [os.Service](os.md#Service)(name, worker)`
creates a service that can be installed and controlled by the platform service
manager; see the [Service](../../object/ifs/Service.md) class.

--------------------------
### constants
**The [constants](constants.md) [object](../../object/ifs/object.md) of the os [module](module.md), see [os_constants](os_constants.md)**

```JavaScript
os_constants os.constants;
```

It groups the platform [constants](constants.md) used by the low-level APIs: `errno` (error codes),
`signals` (signal numbers), `priority` ([process](process.md) priorities) and `dlopen` (library
loading flags), plus libuv's `UV_UDP_REUSEADDR`. The sub-objects group the [constants](constants.md), while
their entries follow the platform and the bundled libuv.

## Static Methods
        
### hostname
**Queries the hostname of the current runtime environment**

```JavaScript
static String os.hostname();
```

Returns:
* String, returns the hostname

The value comes from the operating system and is not fully qualified on most systems.

--------------------------
### endianness
**Queries the byte order of the current CPU**

```JavaScript
static String os.endianness();
```

Returns:
* String, returns the byte order

The result is 'LE' for little-endian architectures (x64, arm64) or 'BE' for
big-endian ones; it describes the build target, not the memory of a
particular buffer.

--------------------------
### type
**Queries the operating system name of the current runtime environment**

```JavaScript
static String os.type();
```

Returns:
* String, returns the system name

The string is the kernel name from uname: 'Linux', 'Darwin', 'Windows_NT' or
'FreeBSD'. Use `platform` when a lowercase switchable name is needed, because the
text of `type` is platform specific.

--------------------------
### release
**Queries the operating system version of the current runtime environment**

```JavaScript
static String os.release();
```

Returns:
* String, returns the version information

The value is the kernel release (for example '5.15.0-139-generic' on Linux) or the
Windows version, and its format varies by system; use it for display and diagnostics,
never to parse a version number.

--------------------------
### machine
**Queries the machine hardware name of the current system**

```JavaScript
static String os.machine();
```

Returns:
* String, returns the machine hardware name

The value is the `machine` field of uname: 'x86_64', 'aarch64', 'arm64' or
'riscv64'. It describes the running kernel, which can differ from `arch` (the
build target of this binary) when a 32-bit binary runs on a 64-bit kernel.

Example — report the kernel machine and this build's target together:

```JavaScript
const os = require('os');

console.log(os.machine()); // x86_64
console.log(os.arch()); // x64
```

--------------------------
### version
**Queries the operating system version string of the current system**

```JavaScript
static String os.version();
```

Returns:
* String, returns the kernel version string

The value is the `version` field of uname, the kernel build string (for example
'#149~20.04.1-Ubuntu SMP Wed Apr 16 08:29:56 UTC 2025' on Linux); its format
varies by system and it is meant for display and diagnostics only. `release`
reports the kernel release, which is the version number callers usually parse.

Example — report release and version separately:

```JavaScript
const os = require('os');

console.log(os.release()); // 5.15.0-139-generic
console.log(os.version()); // #149~20.04.1-Ubuntu SMP ...
```

--------------------------
### uptime
**Queries how long the system has been running, in seconds**

```JavaScript
static Long os.uptime();
```

Returns:
* Long, returns the system uptime in seconds

This is the *system* uptime, the same value `process.uptime` reports in fibjs; it is
not the age of the current [process](process.md). Node.js reports the [process](process.md) age from
`process.uptime` and the system uptime here, so a program that wants the fibjs
behaviour should read `os.uptime` explicitly.

Example — report the system uptime in whole days:

```JavaScript
const os = require('os');

console.log(Math.floor(os.uptime() / 86400));
```

--------------------------
### availableParallelism
**Queries how many tasks the runtime may run in parallel**

```JavaScript
static Integer os.availableParallelism();
```

Returns:
* Integer, returns the number of tasks that can run in parallel

The value respects the CPU affinity mask and any cgroup quota, so inside a
container it reports the CPU allowance rather than the machine's CPU count. Use it
instead of `cpus().length` when sizing a worker pool.

`cpuNumbers` (a fibjs extension) reports the number of logical CPUs of the machine
and is cached after the first call, so the two can differ; `cpus().length` matches
`cpuNumbers`.

Example — size a worker pool:

```JavaScript
const os = require('os');

console.log(os.availableParallelism()); // 32
console.log(os.cpuNumbers()); // 32
```

--------------------------
### homedir
**Queries the home directory of the current user**

```JavaScript
static String os.homedir();
```

Returns:
* String, returns the directory string

The value follows $HOME on POSIX and USERPROFILE on Windows, falling back to the
passwd entry; on iOS it is the application documents directory. The string does not
end with a [path](path.md) separator.

--------------------------
### arch
**Queries the CPU architecture of the runtime environment**

```JavaScript
static String os.arch();
```

Returns:
* String, returns the CPU architecture name

This is the build target of the running binary and matches `process.arch`; see the
[module](module.md) Concepts for the possible values ('x64', 'ia32', 'arm', 'arm64', 'mips',
'mips64', 'ppc64', 'riscv64', 'loong64').

--------------------------
### loadavg
**Queries the 1-minute, 5-minute and 15-minute average load of the runtime environment**

```JavaScript
static Number os.loadavg();
```

Returns:
* Number, returns an array containing three load values

The result is an array of three numbers describing the run queue of the whole system,
not just this [process](process.md); on Windows the implementation returns [0, 0, 0] because the
kernel does not provide the value.

--------------------------
### totalmem
**Queries the total memory of the runtime environment, in bytes**

```JavaScript
static Long os.totalmem();
```

Returns:
* Long, returns the memory value

The value is the physical memory installed in the machine, not a limit of the current
container or cgroup; see `freemem` for the available part and
[process.memoryUsage](process.md#memoryUsage) for this [process](process.md).

--------------------------
### freemem
**Queries the available memory of the runtime environment, in bytes**

```JavaScript
static Long os.freemem();
```

Returns:
* Long, returns the memory value

The value is what the operating system reports as free (on Linux the MemAvailable
estimate), so it includes reclaimable cache.

--------------------------
### cpus
**Queries the number and parameters of CPUs in the current runtime environment**

```JavaScript
static (String model, Number speed, (Number user, Number nice, Number sys, Number idle, Number irq) times) os.cpus();
```

Returns:
* (String model, Number speed, (Number user, Number nice, Number sys, Number idle, Number irq) times), returns an array containing cpu parameters, each item corresponding to one cpu

One [object](../../object/ifs/object.md) per logical CPU is returned on every call, each with `model`, `speed` in
MHz and `times`; the times are absolute counters in milliseconds since boot (`user`,
`nice`, `sys`, `idle`, `irq`), so sample the array twice to compute a usage ratio.

Example — summarize the first logical CPU:

```JavaScript
const os = require('os');

const cpu = os.cpus()[0];
console.log(cpu.model, cpu.speed, 'MHz');
console.log(cpu.times.user, cpu.times.idle); // milliseconds since boot
```

--------------------------
### cpuNumbers
**Queries the number of CPUs in the current runtime environment**

```JavaScript
static Integer os.cpuNumbers();
```

Returns:
* Integer, returns the number of CPUs

The number of logical CPUs is counted once and then cached for the lifetime of the
[process](process.md). Use `cpus().length` when a parallelism hint is needed.

--------------------------
### tmpdir
**Queries the temporary file directory of the current runtime environment**

```JavaScript
static String os.tmpdir();
```

Returns:
* String, returns the temporary file directory

The directory is resolved from the environment on every call: TMPDIR, TMP, TEMP or
TEMPDIR, then the platform fallback (/tmp on POSIX, GetTempPath on Windows); the
returned [path](path.md) does not end with a separator. The directory is suitable for
[fs.mkdtemp](fs.md#mkdtemp).

--------------------------
### userInfo
**Returns information about the currently effective user**

```JavaScript
static (Integer uid, Integer gid, String | Buffer username, String | Buffer homedir, Variant shell) os.userInfo(Object options = {});
```

Parameters:
* options: Object, character [encoding](encoding.md) used to interpret the result strings; 'buffer' returns Buffers

Returns:
* (Integer uid, Integer gid, String|[Buffer](../../object/ifs/Buffer.md) username, String|[Buffer](../../object/ifs/Buffer.md) homedir, Variant shell), information about the currently effective user

The [object](../../object/ifs/object.md) has `uid` and `gid` numbers plus `username`, `homedir` and `shell`
strings; on Windows uid/gid are -1 and shell is null, and on systems without a passwd
entry the call throws. `encoding` selects the text encoding of the string fields:
'buffer' returns [Buffer](../../object/ifs/Buffer.md) values and any other supported [encoding](encoding.md) (such as '[base64](base64.md)')
encodes them, as in the [encoding](encoding.md) options below.

Example — print the effective user:

```JavaScript
const os = require('os');

const user = os.userInfo();
console.log(user.username, user.uid, user.gid);
console.log(user.homedir, user.shell); // shell is null on Windows
```

--------------------------
### networkInterfaces
**Queries the network information of the current runtime environment**

```JavaScript
static ValueMap os.networkInterfaces();
```

Returns:
* [ValueMap](../../object/ifs/ValueMap.md), returns the network interface information

The result maps every interface name to its address records; see the [module](module.md) Concepts
for the fields. Interfaces with several addresses (IPv4 and IPv6, or several aliases)
contribute one record each, grouped in the order the kernel reports them.
A `cidr` field is not provided.

Example — list the addresses of every interface:

```JavaScript
const os = require('os');

const interfaces = os.networkInterfaces();
Object.keys(interfaces).forEach((name) => {
    interfaces[name].forEach((i) => console.log(name, i.family, i.address, i.internal));
});
```

--------------------------
### platform
**Queries the current platform name**

```JavaScript
static String os.platform();
```

Returns:
* String, returns the platform name

Possible results are 'linux', 'win32', 'darwin', 'freebsd', 'android' and 'ios'; the
value is fixed at build time and matches `process.platform`.

--------------------------
### time
**Parses a time string or queries the current time of the runtime environment**

```JavaScript
static Date os.time(String tmString = "");
```

Parameters:
* tmString: String, time string; if omitted, queries the current time

Returns:
* Date, returns a javascript Date [object](../../object/ifs/object.md)

Without an argument the current time is returned; otherwise tmString is parsed with
the fibjs date parser, which accepts the same forms as the Date constructor (`1998-4-14`,
`4/14/1998 1:12:12.123 pm`, `Tue Apr 14 1998 09:46:05 GMT+0800` and so on). An
unparsable value yields a Date whose getTime() is NaN instead of throwing. This is a
fibjs extension.

Example — parse a date string and detect an invalid one:

```JavaScript
const os = require('os');

console.log(os.time('1998-4-14').getFullYear()); // 1998
console.log(isNaN(os.time('2000-1-32').getTime())); // true, invalid date
```

--------------------------
### dateAdd
**Time calculation function; calculates the time according to part**

```JavaScript
static Date os.dateAdd(Date d,
    Integer num,
    String part);
```

Parameters:
* d: Date, specifies the Date [object](../../object/ifs/object.md) used for the calculation
* num: Integer, specifies the value of the operation
* part: String, specifies the time part of the operation; accepted values are: "year", "month", "day", "hour", "minute", "second"

Returns:
* Date, returns a javascript Date [object](../../object/ifs/object.md)

The date is shifted by num units of part; the accepted parts are 'year', 'month',
'day', 'hour', 'minute' and 'second', and any other value throws Error 20004
("Invalid date part: ..."). A month or day shift clamps to the end of the target
month (2000-01-31 plus one month is 2000-02-29, 2000-02-29 plus one month is
2000-03-31), so the result is always a valid date. This is a fibjs extension.

Example — add calendar parts and let month ends clamp:

```JavaScript
const os = require('os');

const jan31 = os.time('2000-1-31T10:10:10');
const february = os.dateAdd(jan31, 1, 'month'); // 2000 is a leap year
console.log(february.getFullYear(), february.getMonth() + 1, february.getDate());
// 2000 2 29
```

## Static Properties
        
### devNull
**String, Queries the [path](path.md) of the null device of the current system**

```JavaScript
static readonly String os.devNull;
```

The value is '/dev/null' on POSIX systems and '\\\\?\\nul' on Windows; writing to it
discards the data and reading from it reports end of file.

Example — discard a stream through the platform null device:

```JavaScript
const os = require('os');
const fs = require('fs');

const fd = fs.openSync(os.devNull, 'w');
fs.writeSync(fd, 'discarded');
fs.closeSync(fd);
```

--------------------------
### timezone
**Integer, Queries the current time zone of the runtime environment**

```JavaScript
static readonly Integer os.timezone;
```

The value is the local offset from UTC in hundredths of an hour: UTC+8 reports 800
and UTC-5 reports -500. It is an extension; Date#getTimezoneOffset reports minutes west of UTC instead (-480 for UTC+8).

--------------------------
### EOL
**String, Queries the line ending of the current runtime environment, posix:'\n'; windows:'\r\n'**

```JavaScript
static readonly String os.EOL;
```

The value is '\n' on POSIX systems and '\r\n' on Windows; use it for
text files and protocols that require the platform separator.

