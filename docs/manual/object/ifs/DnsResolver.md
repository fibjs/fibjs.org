# Object DnsResolver
An independent DNS resolver with its own c-ares channel

A Resolver owns a c-ares channel, its own timeout/tries/maxTimeout settings and
its own server list. Module-level `[dns.resolve](../../module/ifs/dns.md#resolve)*` calls use a default resolver;
every `new [dns.Resolver](../../module/ifs/dns.md#Resolver)()` is isolated from it.

The promise form is available as `dns.promises.Resolver`.

Example 1 — an isolated resolver with custom servers:

```JavaScript
const dns = require('dns');

const resolver = new dns.Resolver();
resolver.setServers(['127.0.0.1']);
console.log(resolver.getServers());
```

Example 2 — a query with its own timeout:

```JavaScript
const dns = require('dns');

const resolver = new dns.Resolver({
    timeout: 2000,
    tries: 2
});
resolver.resolve4('localhost', (err, addresses) => {
    console.log(err, addresses);
});
```

Example 3 — cancel outstanding queries:

```JavaScript
const dns = require('dns');

const resolver = new dns.Resolver();
resolver.cancel();
```

## Inheritance
```dot
digraph {
    node [fontname="Helvetica,sans-Serif", fontsize=10, shape="record", style="filled", fillcolor="white"];

    object [tooltip="object", URL="object.md", label="{object|toString()\ltoJSON()\l}"];
    DnsResolver [tooltip="DnsResolver", fillcolor="lightgray", id="me", label="{DnsResolver|new DnsResolver()\l|resolve()\lresolve4()\lresolve6()\lresolveAny()\lresolveCaa()\lresolveCname()\lresolveMx()\lresolveNaptr()\lresolveNs()\lresolvePtr()\lresolveSoa()\lresolveSrv()\lresolveTlsa()\lresolveTxt()\lreverse()\lcancel()\lsetLocalAddress()\lgetServers()\lsetServers()\l}"];

    object -> DnsResolver [dir=back];
}
```

## Constructors

### DnsResolver
**Creates a resolver with its own timeout, retries and channel**

```JavaScript
new DnsResolver([object Object], [object Object], [object Object] options = {});
```

Parameters:
* options: (Number timeout, Number tries, Number maxTimeout), timeout, tries and maxTimeout for the channel

`timeout` is the per-query timeout in milliseconds (or -1 for the c-ares
default), `tries` is the number of tries per name server and `maxTimeout`
is the maximum retry timeout (0 disables it). All three must be integers;
out-of-range values throw `ERR_OUT_OF_RANGE`. The constructor creates the
c-ares channel immediately.

Example — a resolver with a timeout:

```JavaScript
const dns = require('dns');

const resolver = new dns.Resolver({
    timeout: 1000
});
console.log(resolver.getServers());
```

## Methods

### resolve
**Resolves a host name to the records of the requested type**

```JavaScript
Variant DnsResolver.resolve(String name,
    String rrtype = "A") async;
```

Parameters:
* name: String, the host name to query
* rrtype: String, the record type, A by default

Returns:
* Variant, the record array, or the SOA [object](object.md)

Same record [types](../../module/ifs/types.md) and output shapes as the [module](../../module/ifs/module.md)-level `dns.resolve`,
but the query uses this resolver's channel and server list.

Example — an A query:

```JavaScript
// requires: network
const dns = require('dns');

new dns.Resolver().resolve('example.com', 'A', (err, addresses) => {
    if (err) throw err;
    console.log(addresses);
});
```

--------------------------
### resolve4
**Resolves the IPv4 addresses through this resolver**

```JavaScript
NArray DnsResolver.resolve4(String name,
    [object Object] options = {}) async;
```

Parameters:
* name: String, the host name to query
* options: (Boolean ttl), ttl selects `{address, ttl}` objects

Returns:
* NArray, the A records

Returns A records as strings, or `{address, ttl}` objects with the `ttl`
option. The resolver's own servers are used.

Example — the A records:

```JavaScript
// requires: network
const dns = require('dns');

console.log(new dns.Resolver().resolve4('example.com'));
```

--------------------------
### resolve6
**Resolves the IPv6 addresses through this resolver**

```JavaScript
NArray DnsResolver.resolve6(String name,
    [object Object] options = {}) async;
```

Parameters:
* name: String, the host name to query
* options: (Boolean ttl), ttl selects `{address, ttl}` objects

Returns:
* NArray, the AAAA records

Returns AAAA records as strings, or `{address, ttl}` objects with the
`ttl` option.

Example — the AAAA records:

```JavaScript
// requires: network
const dns = require('dns');

console.log(new dns.Resolver().resolve6('example.com'));
```

--------------------------
### resolveAny
**Resolves every record type through this resolver**

```JavaScript
NArray DnsResolver.resolveAny(String name) async;
```

Parameters:
* name: String, the host name to query

Returns:
* NArray, the mixed record array

Sends an ANY query and returns the mixed record array with a `type` field
on each item.

Groups are returned in Node's order: CNAME or A, AAAA, MX, NS, TXT, SRV,
PTR, NAPTR, SOA, TLSA, CAA. When the answer contains a CNAME the A group
is omitted, because the address belongs to the CNAME target.

Example — the ANY result:

```JavaScript
// requires: network
const dns = require('dns');

console.log(new dns.Resolver().resolveAny('example.com'));
```

--------------------------
### resolveCaa
**Resolves the CAA records through this resolver**

```JavaScript
NArray DnsResolver.resolveCaa(String name) async;
```

Parameters:
* name: String, the host name to query

Returns:
* NArray, the CAA records

Each item has a numeric `critical` field and the tag as a property.

Example — the CAA records:

```JavaScript
// requires: network
const dns = require('dns');

console.log(new dns.Resolver().resolveCaa('example.com'));
```

--------------------------
### resolveCname
**Resolves the CNAME records through this resolver**

```JavaScript
String DnsResolver.resolveCname(String name) async;
```

Parameters:
* name: String, the host name to query

Returns:
* String, the canonical names

Returns the canonical names as an array of strings.

Example — the canonical name:

```JavaScript
// requires: network
const dns = require('dns');

console.log(new dns.Resolver().resolveCname('www.example.com'));
```

--------------------------
### resolveMx
**Resolves the MX records through this resolver**

```JavaScript
NArray DnsResolver.resolveMx(String name) async;
```

Parameters:
* name: String, the host name to query

Returns:
* NArray, the MX records

Each item has `exchange` and `priority` fields.

Example — the mail exchangers:

```JavaScript
// requires: network
const dns = require('dns');

console.log(new dns.Resolver().resolveMx('example.com'));
```

--------------------------
### resolveNaptr
**Resolves the NAPTR records through this resolver**

```JavaScript
NArray DnsResolver.resolveNaptr(String name) async;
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

console.log(new dns.Resolver().resolveNaptr('example.com'));
```

--------------------------
### resolveNs
**Resolves the NS records through this resolver**

```JavaScript
String DnsResolver.resolveNs(String name) async;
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

console.log(new dns.Resolver().resolveNs('example.com'));
```

--------------------------
### resolvePtr
**Resolves the PTR records through this resolver**

```JavaScript
String DnsResolver.resolvePtr(String name) async;
```

Parameters:
* name: String, the host name to query

Returns:
* String, the pointer names

Returns the pointer names as an array of strings.

Example — the pointer records:

```JavaScript
// requires: network
const dns = require('dns');

console.log(new dns.Resolver().resolvePtr('1.0.0.127.in-addr.arpa'));
```

--------------------------
### resolveSoa
**Resolves the SOA record through this resolver**

```JavaScript
Variant DnsResolver.resolveSoa(String name) async;
```

Parameters:
* name: String, the host name to query

Returns:
* Variant, the SOA record [object](object.md)

Returns one [object](object.md) with `nsname`, `hostmaster`, `serial`, `refresh`,
`retry`, `expire` and `minttl` fields. The counter fields are Numbers.

Example — the start of authority:

```JavaScript
// requires: network
const dns = require('dns');

console.log(new dns.Resolver().resolveSoa('example.com').nsname);
```

--------------------------
### resolveSrv
**Resolves the SRV records through this resolver**

```JavaScript
NArray DnsResolver.resolveSrv(String name) async;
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

console.log(new dns.Resolver().resolveSrv('_http._tcp.example.com'));
```

--------------------------
### resolveTlsa
**Resolves the TLSA records through this resolver**

```JavaScript
NArray DnsResolver.resolveTlsa(String name) async;
```

Parameters:
* name: String, the host name to query

Returns:
* NArray, the TLSA records

Each item has numeric `certUsage`, `selector` and `match` fields and a
`data` ArrayBuffer.

Example — the certificate associations:

```JavaScript
// requires: network
const dns = require('dns');

console.log(new dns.Resolver().resolveTlsa('_443._tcp.example.com'));
```

--------------------------
### resolveTxt
**Resolves the TXT records through this resolver**

```JavaScript
NArray DnsResolver.resolveTxt(String name) async;
```

Parameters:
* name: String, the host name to query

Returns:
* NArray, the text records

Returns one array of strings per TXT record.

Example — the text records:

```JavaScript
// requires: network
const dns = require('dns');

console.log(new dns.Resolver().resolveTxt('example.com'));
```

--------------------------
### reverse
**Resolves an IP address to host names through this resolver**

```JavaScript
String DnsResolver.reverse(String ip) async;
```

Parameters:
* ip: String, the IPv4 or IPv6 address to reverse

Returns:
* String, the host names

The argument must be an IPv4 or IPv6 literal; an invalid literal reports
`EINVAL` with syscall `getHostByAddr`, matching Node. The query uses this
resolver's servers.

Example — reverse resolution:

```JavaScript
// requires: network
const dns = require('dns');

console.log(new dns.Resolver().reverse('8.8.8.8'));
```

--------------------------
### cancel
**Cancels all outstanding queries of this resolver**

```JavaScript
DnsResolver.cancel();
```

The callbacks of the cancelled queries receive an ECANCELLED error. The
resolver itself stays usable for new queries.

Example — cancel outstanding work:

```JavaScript
const dns = require('dns');

const resolver = new dns.Resolver();
resolver.cancel();
```

--------------------------
### setLocalAddress
**Sets the local addresses used for outgoing queries**

```JavaScript
DnsResolver.setLocalAddress(String ipv4,
    String ipv6 = "");
```

Parameters:
* ipv4: String, the IPv4 or IPv6 local address
* ipv6: String, the address of the other family

The first address may be IPv4 or IPv6; when the second is present it must
be the other family. When it is omitted the other family is reset to any.
Both arguments must be valid IP literals.

Example — bind to a local IPv4 address:

```JavaScript
const dns = require('dns');

const resolver = new dns.Resolver();
resolver.setLocalAddress('127.0.0.1');
```

--------------------------
### getServers
**Reads the DNS servers of this resolver**

```JavaScript
String DnsResolver.getServers();
```

Returns:
* String, the server list

Returns the servers in Node.js notation, with the port omitted when it is
53 and IPv6 addresses bracketed when a port is present.

Example — read the servers:

```JavaScript
const dns = require('dns');

console.log(new dns.Resolver().getServers());
```

--------------------------
### setServers
**Replaces the DNS servers of this resolver**

```JavaScript
DnsResolver.setServers(Array servers);
```

Parameters:
* servers: Array, the DNS server list

Accepts the same server strings as the [module](../../module/ifs/module.md)-level `dns.setServers`:
`8.8.8.8`, `8.8.8.8:5353`, `[2001:4860:4860::8888]` and
`[2001:4860:4860::8888]:5353`. Invalid input throws a TypeError and leaves
the previous list untouched. Changing the list while a query is still
pending throws `ERR_DNS_SET_SERVERS_FAILED` ("There are pending queries."),
again leaving the previous list in place.

Example — set a custom server:

```JavaScript
const dns = require('dns');

const resolver = new dns.Resolver();
resolver.setServers(['8.8.8.8']);
console.log(resolver.getServers());
```

--------------------------
### toString
**Returns the string form of the [object](object.md)**

```JavaScript
String DnsResolver.toString();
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
Value DnsResolver.toJSON(String key = "");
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

