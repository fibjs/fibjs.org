# Object X509CertificateRequest
An X.509 certificate request (CSR): a subject and a public key signed by the

matching private key, ready to be turned into a certificate

A CSR proves possession of a private key and asks an issuer to certify the public key. It
is created by [crypto.createCertificateRequest](../../module/ifs/crypto.md#createCertificateRequest), either from an options [object](object.md) (key material
plus subject) or by parsing an existing PEM/DER request. [Sign](Sign.md) it with
[crypto.generateX509Certificate](../../module/ifs/crypto.md#generateX509Certificate)({ csr: req, ... }): the subject and public key are copied
from the request, while the issuer certificate, serial, validity and extensions come from
the generator options. The request itself is not a certificate and has no chain.

Concepts:

- **Signing request**: a CSR carries the subject DN, the public key and attributes, and is
  signed by the matching private key so that the issuer can verify that the requester owns
  the key. checkPrivateKey performs that check; it is the only verification member here.
- **Subject and extensions**: subject is the DN requested by the applicant; subjectAltName
  and infoAccess expose extensions when a parsed request carries them. Requests created by
  fibjs contain no extensions, so those members are undefined for them, and the generator
  does not copy request extensions unless they are listed in `extensions`.
- **Issuing**: generateX509Certificate signs the request with the issuer private key (which
  may differ from the request key), copies the subject and public key, and applies the
  explicit extensions. The result is a regular [X509Certificate](X509Certificate.md); verify it with the issuer
  public key to confirm the signature.
- **PEM and DER**: createCertificateRequest parses PEM text, PEM bytes and DER bytes.
- **Notes**: this class and
  [crypto.createCertificateRequest](../../module/ifs/crypto.md#createCertificateRequest) are extensions.

Obtained from:
- `crypto.createCertificateRequest({ key, subject, hashAlgorithm })` — create a request
  from key material;
- `crypto.createCertificateRequest(pemOrDer)` — parse an existing PEM or DER request from a
  string or a [Buffer](Buffer.md).
  The class is not exported as crypto.X509CertificateRequest, so the factory above is the
  only way to obtain an instance.

Example 1 — create a request and inspect it:

```JavaScript
const crypto = require('crypto');

const {
    privateKey,
    publicKey
} = crypto.generateKeyPair('ec', {
    namedCurve: 'prime256v1'
});
const req = crypto.createCertificateRequest({
    key: privateKey,
    subject: {
        C: 'CN',
        O: 'Example',
        CN: 'example.com'
    }
});

console.log(req.subject.includes('CN=example.com')); // true
console.log(req.publicKey.type, req.publicKey.asymmetricKeyType); // public ec
console.log(req.toString().startsWith('-----BEGIN CERTIFICATE REQUEST-----')); // true
console.log(req.subjectAltName); // undefined
console.log(req.checkPrivateKey(privateKey)); // true
try {
    req.checkPrivateKey(publicKey);
} catch (e) {
    console.log(e.name, e.number); // ERR_INVALID_STATE
}

// The PEM round-trips through the parser and the DER body matches
const parsed = crypto.createCertificateRequest(req.toString());
console.log(parsed.subject === req.subject); // true
console.log(parsed.raw.equals(req.raw)); // true
```

Example 2 — sign the request and verify the certificate:

```JavaScript
const crypto = require('crypto');

const caKeys = crypto.generateKeyPair('ec', {
    namedCurve: 'prime256v1'
});
const caCert = crypto.generateX509Certificate({
    subject: [{
        name: 'CN',
        value: 'Demo CA'
    }],
    publicKey: caKeys.publicKey,
    serialNumber: 1n,
    notBefore: new Date(),
    notAfter: new Date(Date.now() + 86400000),
    signature: {
        digest: 'sha256',
        key: caKeys.privateKey
    },
    extensions: [{
            type: 'basicConstraints',
            critical: true,
            ca: true
        },
        {
            type: 'keyUsage',
            critical: true,
            usages: ['keyCertSign', 'crlSign']
        },
    ],
});

const leafKeys = crypto.generateKeyPair('ec', {
    namedCurve: 'prime256v1'
});
const req = crypto.createCertificateRequest({
    key: leafKeys.privateKey,
    subject: {
        CN: 'shop.example.com'
    }
});
const cert = crypto.generateX509Certificate({
    csr: req,
    extensions: [{
            type: 'keyUsage',
            critical: true,
            usages: ['digitalSignature', 'keyEncipherment']
        },
        {
            type: 'extendedKeyUsage',
            usages: ['serverAuth']
        },
    ],
    serialNumber: 2n,
    notBefore: new Date(),
    notAfter: new Date(Date.now() + 7 * 86400000),
    signature: {
        digest: 'sha256',
        key: caKeys.privateKey
    },
    issuer: caCert,
});

console.log(cert.subject.includes('CN=shop.example.com')); // true
console.log(cert.issuer.includes('CN=Demo CA')); // true
console.log(cert.ca, cert.pathlen); // false -1
console.log(cert.keyUsage); // [ 'digitalSignature', 'keyEncipherment' ]
console.log(cert.checkIssued(caCert)); // true
console.log(cert.verify(caKeys.publicKey)); // true
console.log(cert.checkPrivateKey(leafKeys.privateKey)); // true
```

## Inheritance
```dot
digraph {
    node [fontname="Helvetica,sans-Serif", fontsize=10, shape="record", style="filled", fillcolor="white"];

    object [tooltip="object", URL="object.md", label="{object|toString()\ltoJSON()\l}"];
    X509CertificateRequest [tooltip="X509CertificateRequest", fillcolor="lightgray", id="me", label="{X509CertificateRequest|subject\lsubjectName\lversion\lsignature\lsignatureAlgorithm\lsignatureAlgorithmOid\lextensions\ltbs\lpublicKey\lsubjectAltName\linfoAccess\lraw\l|checkPrivateKey()\l}"];

    object -> X509CertificateRequest [dir=back];
}
```

## Properties
        
### subject
**String, The subject distinguished name of the request**

```JavaScript
readonly String X509CertificateRequest.subject;
```

One RDN per line in RFC 2253 form, for example `C=CN\nO=Example\nCN=example.com`, in
the order the entries were passed to createCertificateRequest. A request created
without a subject is valid and returns an empty string.

--------------------------
### subjectName
**([Buffer](Buffer.md) raw, (String oid, String value) rdns[][]), The subject distinguished name as raw DER and decoded RDNs**

```JavaScript
readonly(Buffer raw, (String oid, String value) rdns[][]) X509CertificateRequest.subjectName;
```

The same shape as [X509Certificate](X509Certificate.md)#subjectName: `raw` is the complete DER-encoded
Name and `rdns` groups the attributes of each relative distinguished name. A valid
empty name has an empty `rdns` array.

--------------------------
### version
**Integer, The PKCS#10 request version**

```JavaScript
readonly Integer X509CertificateRequest.version;
```

X.509 CSR version 1, encoded as 0 in PKCS#10 and reported as `1` here, matching
[X509Certificate](X509Certificate.md)#version.

--------------------------
### signature
**((String oid, [Buffer](Buffer.md) parameters) algorithm, [Buffer](Buffer.md) value), The request signature and its algorithm**

```JavaScript
readonly((String oid, Buffer parameters) algorithm, Buffer value) X509CertificateRequest.signature;
```

The same shape as [X509Certificate](X509Certificate.md)#signature: the algorithm OID, optional DER
parameters and the signature octets. Reading this member does not verify the
signature; use checkPrivateKey for key possession.

--------------------------
### signatureAlgorithm
**String, The signature algorithm name reported by OpenSSL**

```JavaScript
readonly String X509CertificateRequest.signatureAlgorithm;
```

This is the long OpenSSL name for the algorithm that signed the request, for
example `sha256WithRSAEncryption` or `ecdsa-with-SHA256`. It is undefined when
OpenSSL does not recognize the OID; signatureAlgorithmOid is always available.

--------------------------
### signatureAlgorithmOid
**String, The signature algorithm OID in dotted-decimal form**

```JavaScript
readonly String X509CertificateRequest.signatureAlgorithmOid;
```

The canonical dotted-decimal OID of the algorithm that signed the request, for
example `1.2.840.113549.1.1.11` for RSA with SHA-256. Unlike signatureAlgorithm it
does not depend on OpenSSL having a short or long name for the algorithm.

--------------------------
### extensions
**(String oid, Boolean critical, [Buffer](Buffer.md) value), The extensions requested by the CSR**

```JavaScript
readonly(String oid, Boolean critical, Buffer value) X509CertificateRequest.extensions;
```

Each entry exposes the extension OID, its critical flag and the raw extnValue
bytes, in the order they appear in the request. A request created by fibjs has no
extensions, so this is an empty array.

--------------------------
### tbs
**[Buffer](Buffer.md), The DER-encoded CertificationRequestInfo covered by the signature**

```JavaScript
readonly Buffer X509CertificateRequest.tbs;
```

Unlike raw, which contains the complete PKCS#10 request, this member contains only
the CertificationRequestInfo: the exact bytes the signature covers. It is copied
from the request [encoding](../../module/ifs/encoding.md), not reconstructed from decoded fields.

--------------------------
### publicKey
**[KeyObject](KeyObject.md), The public key carried by the request**

```JavaScript
readonly KeyObject X509CertificateRequest.publicKey;
```

Returned as a public [KeyObject](KeyObject.md) (type 'public', asymmetricKeyType reports the algorithm),
the key that generateX509Certificate copies into the certificate when `csr` is used.
Export it with [KeyObject.export](KeyObject.md#export), for example as SPKI PEM, to compare it with a
certificate or hand it to another tool.

--------------------------
### subjectAltName
**String, The subject alternative names of the request**

```JavaScript
readonly String X509CertificateRequest.subjectAltName;
```

The same comma-separated OpenSSL text as [X509Certificate](X509Certificate.md)#subjectAltName (`DNS:name`,
`IP Address:...`, `email:...`). Requests created by [crypto.createCertificateRequest](../../module/ifs/crypto.md#createCertificateRequest)
never carry the extension, so this is undefined for them; a request parsed from another
tool may expose it. generateX509Certificate does not copy it unless the caller adds a
subjectAltName extension explicitly.

--------------------------
### infoAccess
**String, The authority information access extension of the request**

```JavaScript
readonly String X509CertificateRequest.infoAccess;
```

One entry per line in the form `<method> - <location>`, the same format as
[X509Certificate](X509Certificate.md)#infoAccess. Undefined for requests created by fibjs, which add no
extensions, and not copied into the certificate unless the caller lists it explicitly.

--------------------------
### raw
**[Buffer](Buffer.md), The DER [encoding](../../module/ifs/encoding.md) of the request**

```JavaScript
readonly Buffer X509CertificateRequest.raw;
```

A [Buffer](Buffer.md) with the raw PKCS#10 request, suitable for sending to a CA or storing. The
parser accepts PEM and DER; the same bytes round-trip through
createCertificateRequest.

## Methods
        
### checkPrivateKey
**Checks whether a private key matches the request**

```JavaScript
Boolean X509CertificateRequest.checkPrivateKey(KeyObject privateKey);
```

Parameters:
* privateKey: [KeyObject](KeyObject.md), the private key to check

Returns:
* Boolean, returns true when the key matches, false otherwise

Returns true when privateKey is the private half of the public key in the request,
false for another private key. The argument must be a private [KeyObject](KeyObject.md): a public or
secret [KeyObject](KeyObject.md) throws Error [ERR_INVALID_STATE] with the message "key must be a private
[KeyObject](KeyObject.md).", and a value that is not a [KeyObject](KeyObject.md) fails the argument type check with a
TypeError [20005] ([X509Certificate](X509Certificate.md)#checkPrivateKey raises TypeError [20004] instead).
A CA uses this check to confirm that the applicant owns the key before issuing.

Example: prove the request owns a private key:

```JavaScript
const crypto = require('crypto');

const {
    privateKey,
    publicKey
} = crypto.generateKeyPair('ec', {
    namedCurve: 'prime256v1'
});
const other = crypto.generateKeyPair('ec', {
    namedCurve: 'prime256v1'
});
const req = crypto.createCertificateRequest({
    key: privateKey,
    subject: {
        CN: 'example.com'
    }
});

console.log(req.checkPrivateKey(privateKey)); // true
console.log(req.checkPrivateKey(other.privateKey)); // false
try {
    req.checkPrivateKey(publicKey);
} catch (e) {
    console.log(e.name, e.number); // ERR_INVALID_STATE
}
```

--------------------------
### toString
**Returns the string form of the [object](object.md)**

```JavaScript
String X509CertificateRequest.toString();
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
Value X509CertificateRequest.toJSON(String key = "");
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

