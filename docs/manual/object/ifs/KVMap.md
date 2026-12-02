# Object KVMap
A plain-[object](../../object/ifs/object.md) dictionary of string or [Buffer](../../object/ifs/Buffer.md) values, keyed by name

KVMap is the typed form of the batch key/value maps accepted by
`[LevelDB](../../object/ifs/LevelDB.md)#mset`, `[Redis](../../object/ifs/Redis.md)#mset/msetNX`, `[RedisHash](../../object/ifs/RedisHash.md)#mset` and
`[RedisSortedSet](../../object/ifs/RedisSortedSet.md)#add`. It is a regular JavaScript [object](../../object/ifs/object.md) dictionary (not an ES
`Map`); the property names are keys, fields or members.

Values may be strings or Buffers. The command layer converts every value
through its JavaScript string form, so a [Buffer](../../object/ifs/Buffer.md) is rendered as UTF-8 text and
a number is rejected; use the single-key set APIs when binary bytes must
round-trip exactly.

Example 1 — store a string and a [Buffer](../../object/ifs/Buffer.md) in one batch:

```JavaScript
const db = require('db');
const fs = require('fs');
const os = require('os');
const path = require('path');

const dir = fs.mkdtempSync(path.join(os.tmpdir(), 'leveldb-map-'));
const store = db.openLevelDB(dir);
store.mset({
    text: 'hello',
    bin: Buffer.from('world')
});

console.log(store.get('text').toString(), store.get('bin').toString()); // hello world
store.close();
fs.rm(dir, {
    recursive: true
});
```

Example 2 — a plain key/value [object](../../object/ifs/object.md):

```JavaScript
const kvs = {
    first: 'alice',
    last: Buffer.from('smith')
};
console.log(Object.keys(kvs).length); // 2
```

## Value Type

```JavaScript
String | Buffer
```

