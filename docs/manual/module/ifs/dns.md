# Module dns
Resolves host names through the system resolver and through DNS servers

The [module](module.md) has two families of entry points. `lookup` and `lookupService` use
the system resolver: the hosts file, NSS and the configured DNS servers are
consulted, and options such as `family`, `hints`, `all` and `order` are
supported; no record type or TTL is exposed. `resolve`, the `resolve*` family
and `reverse` query DNS servers directly through c-ares: they support A, AAAA,
ANY, CAA, CNAME, MX, NAPTR, NS, PTR, SOA, SRV, TLSA and TXT records, expose
TTLs for A/AAAA, and can be pointed at custom servers with `setServers` or
`new [dns.Resolver](dns.md#Resolver)()`.

Errors follow Node.js: `code`, `errno` (libuv errors only), `syscall` and
`hostname` are present, `ENOTFOUND` is reported when a name does not resolve,
and `ENODATA` when the name exists but has no record of the requested type.

Import:

```JavaScript
const dns = require('dns');
```

Example 1 — the system resolver, with an IP literal and all addresses:

```JavaScript
const dns = require('dns');

console.log(dns.lookup('localhost', {
    family: 4
})); // 127.0.0.1
console.log(dns.lookup('127.0.0.1')); // 127.0.0.1
console.log(JSON.stringify(dns.lookup('127.0.0.1', {
    all: true
})));
// [{"address":"127.0.0.1","family":4}]
```

Example 2 — callbacks, promises and the error fields:

```JavaScript
const dns = require('dns');

dns.lookup('127.0.0.1', {
    family: 4
}, (err, address, family) => {
    if (err) throw err;
    console.log(address, family); // 127.0.0.1 4
});

dns.promises.lookup('127.0.0.1').then((result) => {
    console.log(result.address, result.family); // 127.0.0.1 4
});

try {
    dns.lookup('999.999.999.999');
} catch (err) {
    console.log(err.code, err.syscall); // ENOTFOUND getaddrinfo
}
```

Example 3 — a DNS record query (requires network access):

```JavaScript
// requires: network
const dns = require('dns');

dns.resolve4('example.com', (err, addresses) => {
    if (err) throw err;
    console.log(addresses);
});
```

## Objects
        
### Resolver
**The Resolver class for an independent DNS channel**

```JavaScript
DnsResolver dns.Resolver;
```

A Resolver owns its own c-ares channel and server list; it is the class
behind `dns.Resolver` and `dns.promises.Resolver`.

## Static Methods
        
### resolve
**Resolves a host name to the records of the requested type**

```JavaScript
static Variant dns.resolve(String name,
    String rrtype = "A") async;
```

Parameters:
* name: String, the host name to query
* rrtype: String, the record type, A by default

Returns:
* Variant, the record array, or the SOA [object](../../object/ifs/object.md)

`rrtype` accepts `A`, `AAAA`, `ANY`, `CAA`, `CNAME`, `MX`, `NAPTR`, `NS`,
`PTR`, `SOA`, `SRV`, `TLSA` and `TXT`; the default is `A`. An unknown type
throws a TypeError before any query starts. Arrays are returned for every
type except `SOA`, which is a single [object](../../object/ifs/object.md) with `nsname`, `hostmaster`,
`serial`, `refresh`, `retry`, `expire` and `minttl`.

The lookup queries DNS servers directly (it does not read the hosts file);
`ENOTFOUND` means the name does not resolve and `ENODATA` means the name
exists but has no record of that type.

Example — an A query and the SOA [object](../../object/ifs/object.md):

```JavaScript
// requires: network
const dns = require('dns');

dns.resolve('example.com', (err, addresses) => {
    if (err) throw err;
    console.log(addresses);
});
console.log(dns.resolveSoa('example.com').nsname);
```

--------------------------
### lookup
**Resolves a host name to its first address, or to every address when all is set**

```JavaScript
static (Variant address, Integer family) dns.lookup(String hostname,
    (String | Integer family, Boolean all, Integer hints, Boolean verbatim, String order) options = {}) async;
```

Parameters:
* hostname: String, the host name or IP literal to resolve
* options: (String|Integer family, Boolean all, Integer hints, Boolean verbatim, String order), the lookup options: family, all, hints, verbatim and order

Returns:
* (Variant address, Integer family), the first address or the address array

Uses the system resolver. `family` restricts the result (0 any, 4, 6,
'IPv4' or 'IPv6'), `hints` takes the getaddrinfo flags `ADDRCONFIG`, `ALL`
and `V4MAPPED`, and `order` selects `verbatim`, `ipv4first` or `ipv6first`
(the deprecated `verbatim` boolean is also accepted). With `all` the
result is an array of `{address, family}` objects; otherwise one address
is returned. An IP literal is returned without a DNS query.

The callback receives `(err, address, family)`; with `all` it receives
`(err, addresses)`. The promise form returns `{address, family}`, or the
address array with `all`. An empty host name is rejected with
`ERR_INVALID_ARG_VALUE`.

Example — one address, all addresses and a literal:

```JavaScript
const dns = require('dns');

console.log(dns.lookup('127.0.0.1')); // 127.0.0.1
console.log(JSON.stringify(dns.lookup('127.0.0.1', {
    all: true
})));
// [{"address":"127.0.0.1","family":4}]
```

--------------------------
**Resolves a host name with a numeric address family**

```JavaScript
static (Variant address, Integer family) dns.lookup(String hostname,
    Integer family) async;
```

Parameters:
* hostname: String, the host name or IP literal to resolve
* family: Integer, 0 for any family, 4 for IPv4 or 6 for IPv6

Returns:
* (Variant address, Integer family), the first address and its family

This is the legacy `dns.lookup(host, family, callback)` form; the family
must be 0, 4 or 6 and everything else behaves like the options overload.

Example — the numeric family form:

```JavaScript
const dns = require('dns');

dns.lookup('127.0.0.1', 4, (err, address, family) => {
    if (err) throw err;
    console.log(address, family); // 127.0.0.1 4
});
```

--------------------------
### resolve4
**Resolves the IPv4 addresses of a name**

```JavaScript
static NArray dns.resolve4(String name,
    (Boolean ttl) options = {}) async;
```

Parameters:
* name: String, the host name to query
* options: (Boolean ttl), ttl selects `{address, ttl}` objects instead of strings

Returns:
* NArray, the A records

Returns the A records as an array of strings, or as `{address, ttl}`
objects when `ttl` is true. The lookup queries DNS servers directly and
does not consult the hosts file.

Example — the addresses and their TTLs:

```JavaScript
// requires: network
const dns = require('dns');

console.log(dns.resolve4('example.com'));
console.log(dns.resolve4('example.com', {
    ttl: true
}));
```

--------------------------
### resolve6
**Resolves the IPv6 addresses of a name**

```JavaScript
static NArray dns.resolve6(String name,
    (Boolean ttl) options = {}) async;
```

Parameters:
* name: String, the host name to query
* options: (Boolean ttl), ttl selects `{address, ttl}` objects instead of strings

Returns:
* NArray, the AAAA records

Returns the AAAA records as an array of strings, or as `{address, ttl}`
objects when `ttl` is true. The lookup queries DNS servers directly and
does not consult the hosts file.

Example — the AAAA records:

```JavaScript
// requires: network
const dns = require('dns');

console.log(dns.resolve6('example.com'));
console.log(dns.resolve6('example.com', {
    ttl: true
}));
```

--------------------------
### resolveAny
**Resolves every record type of a name in one query**

```JavaScript
static NArray dns.resolveAny(String name) async;
```

Parameters:
* name: String, the host name to query

Returns:
* NArray, the mixed record array

Sends an ANY query and merges the answer records into one array. Each item
carries a `type` field; A/AAAA items have `address` and `ttl`, MX items
have `exchange` and `priority`, SRV items have `name`, `port`, `priority`
and `weight`, TXT items have `entries`, and SOA is returned as one [object](../../object/ifs/object.md).

Groups are returned in Node's order: CNAME or A, AAAA, MX, NS, TXT, SRV,
PTR, NAPTR, SOA, TLSA, CAA. When the answer contains a CNAME the A group
is omitted, because the address belongs to the CNAME target.

Example — the mixed ANY result:

```JavaScript
// requires: network
const dns = require('dns');

dns.resolveAny('example.com', (err, records) => {
    if (err) throw err;
    console.log(records.map((record) => record.type));
});
```

--------------------------
### resolveCaa
**Resolves the CAA records of a name**

```JavaScript
static NArray dns.resolveCaa(String name) async;
```

Parameters:
* name: String, the host name to query

Returns:
* NArray, the CAA records

Each item has a numeric `critical` field and the tag as a property, for
example `{ critical: 0, issue: 'letsencrypt.org' }`. The lookup uses the
DNS servers configured for the resolver.

Example — the CAA records:

```JavaScript
// requires: network
const dns = require('dns');

console.log(dns.resolveCaa('example.com'));
```

--------------------------
### resolveCname
**Resolves the CNAME records of a name**

```JavaScript
static String dns.resolveCname(String name) async;
```

Parameters:
* name: String, the host name to query

Returns:
* String, the canonical names

Returns the canonical names as an array of strings. A name without a CNAME
record reports `ENODATA`.

Example — the canonical name:

```JavaScript
// requires: network
const dns = require('dns');

console.log(dns.resolveCname('www.example.com'));
```

--------------------------
### resolveMx
**Resolves the MX records of a name**

```JavaScript
static NArray dns.resolveMx(String name) async;
```

Parameters:
* name: String, the host name to query

Returns:
* NArray, the MX records

Each item has `exchange` and `priority` fields. The records are returned in
the order the DNS server sent them.

Example — the mail exchangers:

```JavaScript
// requires: network
const dns = require('dns');

console.log(dns.resolveMx('example.com'));
```

--------------------------
### resolveNaptr
**Resolves the NAPTR records of a name**

```JavaScript
static NArray dns.resolveNaptr(String name) async;
```

Parameters:
* name: String, the host name to query

Returns:
* NArray, the NAPTR records

Each item has `flags`, `service`, `regexp`, `replacement`, `order` and
`preference` fields.

Example — the NAPTR records:

```JavaScript
// requires: network
const dns = require('dns');

console.log(dns.resolveNaptr('example.com'));
```

--------------------------
### resolveNs
**Resolves the NS records of a name**

```JavaScript
static String dns.resolveNs(String name) async;
```

Parameters:
* name: String, the host name to query

Returns:
* String, the name servers

Returns the authoritative name servers as an array of strings.

Example — the name servers:

```JavaScript
// requires: network
const dns = require('dns');

console.log(dns.resolveNs('example.com'));
```

--------------------------
### resolvePtr
**Resolves the PTR records of a name**

```JavaScript
static String dns.resolvePtr(String name) async;
```

Parameters:
* name: String, the host name to query

Returns:
* String, the pointer names

Returns the pointer names as an array of strings. This queries the name
exactly as given; use `reverse` to turn an IP address into a name.

Example — the pointer records:

```JavaScript
// requires: network
const dns = require('dns');

console.log(dns.resolvePtr('1.0.0.127.in-addr.arpa'));
```

--------------------------
### resolveSoa
**Resolves the SOA record of a name**

```JavaScript
static Variant dns.resolveSoa(String name) async;
```

Parameters:
* name: String, the host name to query

Returns:
* Variant, the SOA record [object](../../object/ifs/object.md)

Returns one [object](../../object/ifs/object.md) with `nsname`, `hostmaster`, `serial`, `refresh`,
`retry`, `expire` and `minttl` fields. Unlike the other resolve methods
the result is not an array; the counter fields are Numbers.

Example — the start of authority:

```JavaScript
// requires: network
const dns = require('dns');

const soa = dns.resolveSoa('example.com');
console.log(soa.nsname, soa.serial);
```

--------------------------
### resolveSrv
**Resolves the SRV records of a name**

```JavaScript
static NArray dns.resolveSrv(String name) async;
```

Parameters:
* name: String, the host name to query

Returns:
* NArray, the SRV records

Each item has `name`, `port`, `priority` and `weight` fields.

Example — the service records:

```JavaScript
// requires: network
const dns = require('dns');

console.log(dns.resolveSrv('_http._tcp.example.com'));
```

--------------------------
### resolveTlsa
**Resolves the TLSA records of a name**

```JavaScript
static NArray dns.resolveTlsa(String name) async;
```

Parameters:
* name: String, the host name to query

Returns:
* NArray, the TLSA records

Each item has numeric `certUsage`, `selector` and `match` fields and a
`data` ArrayBuffer with the certificate association data. TLSA support
follows the Node.js v25 API.

Example — the certificate associations:

```JavaScript
// requires: network
const dns = require('dns');

console.log(dns.resolveTlsa('_443._tcp.example.com'));
```

--------------------------
### resolveTxt
**Resolves the TXT records of a name**

```JavaScript
static NArray dns.resolveTxt(String name) async;
```

Parameters:
* name: String, the host name to query

Returns:
* NArray, the text records

Returns one array of strings per TXT record. Each inner array contains the
character-string chunks of that record, exactly as Node.js reports them.

Example — the text records:

```JavaScript
// requires: network
const dns = require('dns');

console.log(dns.resolveTxt('example.com'));
```

--------------------------
### reverse
**Resolves an IP address to its host names**

```JavaScript
static String dns.reverse(String ip) async;
```

Parameters:
* ip: String, the IPv4 or IPv6 address to reverse

Returns:
* String, the host names

Sends a PTR query for the reverse name of the address and returns the
aliases reported by the server. The argument must be an IPv4 or IPv6
literal; an invalid literal reports `EINVAL` with syscall
`getHostByAddr`, matching Node.

Example — reverse resolution:

```JavaScript
// requires: network
const dns = require('dns');

console.log(dns.reverse('8.8.8.8'));
```

--------------------------
### lookupService
**Resolves an IP address and port to a host name and service**

```JavaScript
static (String hostname, String service) dns.lookupService(String address,
    Number port) async;
```

Parameters:
* address: String, the IPv4 or IPv6 address
* port: Number, the port number

Returns:
* (String hostname, String service), the host name and the service name

The address must be an IP literal and the port must be between 0 and
65535. The reverse lookup uses `getnameinfo` with `NI_NAMEREQD`, so a
missing PTR record is an error. The callback receives
`(err, hostname, service)` and the promise form returns
`{hostname, service}`.

Example — a service lookup:

```JavaScript
const dns = require('dns');

dns.lookupService('127.0.0.1', 80, (err, hostname, service) => {
    if (err) throw err;
    console.log(hostname, service);
});
```

--------------------------
### getServers
**Reads the DNS servers of the default resolver**

```JavaScript
static String dns.getServers();
```

Returns:
* String, the server list

Returns the configured servers in Node.js notation: `8.8.8.8`,
`8.8.8.8:5353`, `[2001:4860:4860::8888]` and
`[2001:4860:4860::8888]:5353`. The port is omitted when it is 53.

Example — read the system servers:

```JavaScript
const dns = require('dns');

console.log(dns.getServers());
```

--------------------------
### setServers
**Replaces the DNS servers of the default resolver**

```JavaScript
static dns.setServers(String servers[]);
```

Parameters:
* servers[]: String, the DNS server list

Accepts an array of server strings. Each item is an IPv4 or IPv6 literal,
optionally followed by a port (`8.8.8.8:5353`); an IPv6 address with a
port must be bracketed. Invalid input throws a TypeError and leaves the
previous servers untouched. The call installs a fresh default resolver, so
in-flight `resolve*`/`reverse` queries keep using the old channel and are
not interrupted. The change only affects `resolve*` and `reverse`;
`lookup` always uses the system resolver.

Example — point the resolver at a custom server:

```JavaScript
const dns = require('dns');

dns.setServers(['8.8.8.8', '8.8.4.4']);
console.log(dns.getServers());
```

--------------------------
### getDefaultResultOrder
**Reads the default result order used by lookup**

```JavaScript
static String dns.getDefaultResultOrder();
```

Returns:
* String, the current default order

The value is `verbatim` by default; `ipv4first` and `ipv6first` are the
other accepted values. The setting is scoped to the current isolate.

Example — read the order:

```JavaScript
const dns = require('dns');

console.log(dns.getDefaultResultOrder()); // verbatim
```

--------------------------
### setDefaultResultOrder
**Sets the default result order used by lookup**

```JavaScript
static dns.setDefaultResultOrder(String order);
```

Parameters:
* order: String, the default order

Only `verbatim`, `ipv4first` and `ipv6first` are accepted; anything else
throws a TypeError. The setting is scoped to the current isolate and does
not change the order of `resolve*` records.

Example — prefer IPv4 addresses:

```JavaScript
const dns = require('dns');

dns.setDefaultResultOrder('ipv4first');
console.log(dns.getDefaultResultOrder()); // ipv4first
```

## Static Properties
        
### ADDRCONFIG
**Integer, The getaddrinfo flag that restricts results to configured families**

```JavaScript
static readonly Integer dns.ADDRCONFIG;
```

Pass the value in the `hints` option of `lookup`. The numeric value is the
platform getaddrinfo value.

--------------------------
### ALL
**Integer, The getaddrinfo flag that returns both address families**

```JavaScript
static readonly Integer dns.ALL;
```

Pass the value in the `hints` option of `lookup` together with `V4MAPPED`
to receive IPv4 addresses mapped into IPv6 form.

--------------------------
### V4MAPPED
**Integer, The getaddrinfo flag that maps IPv4 addresses into IPv6 form**

```JavaScript
static readonly Integer dns.V4MAPPED;
```

Pass the value in the `hints` option of `lookup`. The platform may report
the flag as zero when it does not support it.

## Constants
        
### NODATA
**No record of the requested type was found**

```JavaScript
const dns.NODATA = "ENODATA";
```

--------------------------
### FORMERR
**The DNS server reported a format error**

```JavaScript
const dns.FORMERR = "EFORMERR";
```

--------------------------
### SERVFAIL
**The DNS server reported a server failure**

```JavaScript
const dns.SERVFAIL = "ESERVFAIL";
```

--------------------------
### NOTFOUND
**The name does not resolve**

```JavaScript
const dns.NOTFOUND = "ENOTFOUND";
```

--------------------------
### NOTIMP
**The DNS server does not implement the query**

```JavaScript
const dns.NOTIMP = "ENOTIMP";
```

--------------------------
### REFUSED
**The DNS server refused the query**

```JavaScript
const dns.REFUSED = "EREFUSED";
```

--------------------------
### BADQUERY
**The query is malformed**

```JavaScript
const dns.BADQUERY = "EBADQUERY";
```

--------------------------
### BADNAME
**The name is malformed**

```JavaScript
const dns.BADNAME = "EBADNAME";
```

--------------------------
### BADFAMILY
**The address family is not supported**

```JavaScript
const dns.BADFAMILY = "EBADFAMILY";
```

--------------------------
### BADRESP
**The response is malformed**

```JavaScript
const dns.BADRESP = "EBADRESP";
```

--------------------------
### CONNREFUSED
**The connection was refused**

```JavaScript
const dns.CONNREFUSED = "ECONNREFUSED";
```

--------------------------
### TIMEOUT
**The query timed out**

```JavaScript
const dns.TIMEOUT = "ETIMEOUT";
```

--------------------------
### EOF
**The connection closed unexpectedly**

```JavaScript
const dns.EOF = "EOF";
```

--------------------------
### FILE
**A file operation failed**

```JavaScript
const dns.FILE = "EFILE";
```

--------------------------
### NOMEM
**Memory allocation failed**

```JavaScript
const dns.NOMEM = "ENOMEM";
```

--------------------------
### DESTRUCTION
**The channel was destroyed**

```JavaScript
const dns.DESTRUCTION = "EDESTRUCTION";
```

--------------------------
### BADSTR
**A string argument is invalid**

```JavaScript
const dns.BADSTR = "EBADSTR";
```

--------------------------
### BADFLAGS
**A flags argument is invalid**

```JavaScript
const dns.BADFLAGS = "EBADFLAGS";
```

--------------------------
### NONAME
**A name argument is invalid**

```JavaScript
const dns.NONAME = "ENONAME";
```

--------------------------
### BADHINTS
**The hints argument is invalid**

```JavaScript
const dns.BADHINTS = "EBADHINTS";
```

--------------------------
### NOTINITIALIZED
**The library was not initialized**

```JavaScript
const dns.NOTINITIALIZED = "ENOTINITIALIZED";
```

--------------------------
### LOADIPHLPAPI
**Loading the Windows IP helper API failed**

```JavaScript
const dns.LOADIPHLPAPI = "ELOADIPHLPAPI";
```

--------------------------
### ADDRGETNETWORKPARAMS
**Reading the network parameters failed**

```JavaScript
const dns.ADDRGETNETWORKPARAMS = "EADDRGETNETWORKPARAMS";
```

--------------------------
### CANCELLED
**The query was cancelled**

```JavaScript
const dns.CANCELLED = "ECANCELLED";
```

