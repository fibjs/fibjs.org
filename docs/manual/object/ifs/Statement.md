# Object Statement
Statement is a prepared statement created by [DbConnection.prepare](DbConnection.md#prepare)(): it can be

executed repeatedly and can stream a result set row by row

The same Statement supports four execution modes:
- `get(...args)` returns the first row, or undefined when there is no result;
- `all(...args)` materializes the whole result set into an array;
- `run(...args)` discards rows and returns the `{ changes, lastInsertRowid }` counters;
- `iterate(...args)` returns an iterator that keeps only one row in memory.

Each mode also has a positional-row variant: `rawGet`, `rawAll` and `rawIterate`
return arrays of values ordered by the result columns instead of objects keyed by
column name. Duplicate column names (for example `select a.id, b.id` in a join)
are preserved, which makes the raw forms suitable for ORM result mapping. The
[object](object.md) forms remain the default and keep returning one value per unique name.

Preparing lifts the per-execution parsing cost, and binding values instead of quoting
them into the SQL text keeps parameters correct and safe. A Statement belongs to the
connection that created it and stays usable until close() or until the connection is
closed.

Concepts:

- **Lifecycle**: `prepare` compiles or stages the SQL; each get/all/run opens a cursor,
  consumes the result and releases it before returning, so the statement is immediately
  reusable. `iterate` keeps the cursor open until the iterator ends or return() is
  called.
- **One cursor per connection**: while a Statement iterator is open, the owning
  connection rejects execute, prepare, iterate and transaction control with error number
  20028. Prefer `for (const row of stmt.iterate(...))`: the engine calls the iterator's
  return() when the loop ends, breaks or throws, which releases the cursor. Calling
  next() manually means calling return() yourself on every early exit.
- **Parameters**: `?` placeholders are bound from left to right; named `:name` and
  `?NNN` placeholders are bound by position as well, not by name. Missing arguments bind
  NULL, extra arguments are ignored. Buffers bind as BLOBs, Date as a SQL timestamp
  string and null as NULL.
- **Lifecycle errors**: using a statement after its close(), or after the connection was
  closed, fails with error number 20027.

Obtained from:
- `conn.prepare(sql)` — compiles one statement on the connection and returns it;
- `conn.iterate(sql, ...args)` — convenience that prepares and immediately opens the
  row iterator.

Example 1 — prepare once and execute in get/all/run modes:

```JavaScript
const db = require('db');
const conn = db.openSQLite(':memory:');
conn.execute('CREATE TABLE user (id INTEGER PRIMARY KEY, name TEXT)');

const insert = conn.prepare('INSERT INTO user (name) VALUES (?)');
console.log(Number(insert.run('alice').lastInsertRowid)); // 1
insert.run('bob');

const select = conn.prepare('SELECT name FROM user WHERE id = ?');
console.log(select.get(1).name); // alice
console.log(select.all().length); // 2

select.close();
insert.close();
conn.close();
```

Example 2 — stream a result set with for...of:

```JavaScript
const db = require('db');
const conn = db.openSQLite(':memory:');
conn.execute('CREATE TABLE log (v INTEGER)');
for (let i = 0; i < 10; i++)
    conn.execute('INSERT INTO log VALUES (?)', i);

let sum = 0;
for (const row of conn.prepare('SELECT v FROM log ORDER BY v').iterate()) {
    sum += row.v; // only one row is held in memory at a time
}
console.log(sum); // 45

conn.close();
```

## Inheritance
```dot
digraph {
    node [fontname="Helvetica,sans-Serif", fontsize=10, shape="record", style="filled", fillcolor="white"];

    object [tooltip="object", URL="object.md", label="{object|toString()\ltoJSON()\l}"];
    Statement [tooltip="Statement", fillcolor="lightgray", id="me", label="{Statement|sourceSQL\l|get()\lrawGet()\lall()\lrawAll()\lrun()\literate()\lrawIterate()\lcolumns()\lclose()\l}"];

    object -> Statement [dir=back];
}
```

## Properties
        
### sourceSQL
**String, The original SQL of the current statement**

```JavaScript
readonly String Statement.sourceSQL;
```

Returns exactly the SQL string that was passed to prepare, without the bound
parameters, and keeps working after close(). It is useful to log or compare
statements; the placeholders are still `?` in the returned text.

## Methods
        
### get
**Executes the statement and returns the first row, or undefined if there is no result**

```JavaScript
Variant Statement.get(...args) async;
```

Parameters:
* args: ..., the bound parameters

Returns:
* Variant, returns the first row [object](object.md), or undefined if there is no result

Opens a cursor, reads at most one row and releases it before returning, so the
statement is immediately reusable and the connection is free for other statements.
A query with no matching row returns undefined, and so does a statement without a
result set such as INSERT; use run or all to obtain the counters of a non-query.
Missing arguments bind NULL and extra arguments are ignored. Engine errors are
reported while the statement opens or fetches (for example ERR_INVALID_STATE on [SQLite](SQLite.md)),
and a statement closed by close() or by closing its connection fails with 20027.

Example — reuse one statement with different parameters:

```JavaScript
const db = require('db');
const conn = db.openSQLite(':memory:');
conn.execute('CREATE TABLE t (v TEXT)');
conn.execute("INSERT INTO t VALUES ('a')");

const stmt = conn.prepare('SELECT * FROM t WHERE v = ?');
console.log(stmt.get('a').v); // a
console.log(stmt.get('z')); // undefined
console.log(stmt.get('a').v); // a, the cursor was released and reuse is safe

stmt.close();
conn.close();
```

--------------------------
### rawGet
**Executes the statement and returns the first row as a positional array**

```JavaScript
Variant Statement.rawGet(...args) async;
```

Parameters:
* args: ..., the bound parameters

Returns:
* Variant, returns the first row as an array, or undefined if there is no result

Same execution and cursor semantics as get(), but the row is an array whose
items follow the result column order rather than an [object](object.md) keyed by column
name. Columns with the same name are all preserved, so a join such as
`select a.id, b.id` yields `[a.id, b.id]` instead of a single `id` property.
A query with no matching row, and a statement without a result set, return
undefined. Values keep the same engine conversion as get() (Buffers for
BLOBs, BigInt for 64-bit integers when the engine reports one).

Example — read duplicate join columns by position:

```JavaScript
const stmt = conn.prepare('select a.id, b.id from a join b on b.aid = a.id');
const row = stmt.rawGet();
console.log(row[0], row[1]);
```

--------------------------
### all
**Executes the statement and returns all rows (materialized at once)**

```JavaScript
NArray Statement.all(...args) async;
```

Parameters:
* args: ..., the bound parameters

Returns:
* NArray, returns an array of all row objects

Reads the complete result set before returning and releases the cursor, so the
statement can be reused immediately. A query with no matching rows returns an empty
array. A statement without a result set (INSERT/UPDATE/DELETE/DDL) returns an array
with no rows plus the `affected` and `insertId` properties, mirroring the shape of
execute results. Prefer iterate for large result sets: all keeps every row in memory
at once.

--------------------------
### rawAll
**Executes the statement and returns all rows as positional arrays**

```JavaScript
NArray Statement.rawAll(...args) async;
```

Parameters:
* args: ..., the bound parameters

Returns:
* NArray, returns an array of positional row arrays

Same execution and cursor semantics as all(), but each row is an array of
values in result column order. Duplicate column names are preserved, which
is what ORMs and other positional consumers need. A query with no matching
rows returns an empty array; a statement without a result set returns an
array with no rows plus the `affected` and `insertId` properties, mirroring
all(). Prefer rawIterate for large result sets.

Example — read all rows by position:

```JavaScript
const stmt = conn.prepare('select 1 as x, 2 as y, 3 as x');
console.log(stmt.rawAll()); // [[1, 2, 3]]
```

--------------------------
### run
**Executes a statement that returns no result set**

```JavaScript
(UInt64 changes, Int64 lastInsertRowid) Statement.run(...args) async;
```

Parameters:
* args: ..., the bound parameters

Returns:
* (UInt64 changes, Int64 lastInsertRowid), returns a { changes, lastInsertRowid } [object](object.md)

Runs the statement and discards any result rows (a SELECT is drained row by row so
the cursor is released), then returns an [object](object.md) with the `changes` and
`lastInsertRowid` counters. Both are BigInt carrying the raw 64-bit engine values,
so counters beyond 2^53 keep their precision; convert with Number() when a plain
number is enough and remember that JSON.stringify throws on BigInt values. Engines
that do not report a generated key (mssql) leave `lastInsertRowid` at 0.

Example — insert and read the counters:

```JavaScript
const db = require('db');
const conn = db.openSQLite(':memory:');
conn.execute('CREATE TABLE t (id INTEGER PRIMARY KEY AUTOINCREMENT, v TEXT)');

const stmt = conn.prepare('INSERT INTO t (v) VALUES (?)');
const result = stmt.run('first');
console.log(Number(result.changes)); // 1
console.log(Number(result.lastInsertRowid)); // 1

stmt.close();
conn.close();
```

--------------------------
### iterate
**Executes the statement and returns an iterator for row-by-row reads**

```JavaScript
Iterator Statement.iterate(...args) async;
```

Parameters:
* args: ..., the bound parameters

Returns:
* [Iterator](Iterator.md), returns a row iterator that produces row objects one by one with bounded memory

Traversing with for...of is recommended: the engine calls the iterator's return()
when the loop ends, breaks or throws, releasing the cursor automatically and making
the connection immediately reusable. While the cursor is open the connection
rejects other statements with error number 20028. Calling next()/return() manually
is dangerous: the cursor stays open until the results are exhausted, and if return()
is forgotten on break or exception it occupies the connection. A statement without a
result set yields an iterator that is already done.

Example — stream a result set and stop early:

```JavaScript
const db = require('db');
const conn = db.openSQLite(':memory:');
conn.execute('CREATE TABLE t (v INTEGER)');
for (let i = 0; i < 5; i++)
    conn.execute('INSERT INTO t VALUES (?)', i);

const stmt = conn.prepare('SELECT v FROM t ORDER BY v');
for (const row of stmt.iterate()) {
    if (row.v === 2)
        break; // breaking calls return() and releases the cursor
    console.log(row.v); // 0, then 1
}
console.log(stmt.all().length); // 5, the connection is reusable again
stmt.close();
conn.close();
```

--------------------------
### rawIterate
**Executes the statement and returns an iterator of positional arrays**

```JavaScript
Iterator Statement.rawIterate(...args) async;
```

Parameters:
* args: ..., the bound parameters

Returns:
* [Iterator](Iterator.md), returns a row iterator that produces positional arrays

Same cursor semantics as iterate(), but every `value` yielded by the
iterator is an array ordered by result column instead of an [object](object.md). Break
from the for...of loop or call return() to release the cursor; while the
iterator is open the connection rejects other statements with error number
20028, exactly like iterate().

Example — stream duplicate join columns by position:

```JavaScript
for (const row of conn.prepare('select a.id, b.id from a join b').rawIterate()) {
    console.log(row[0], row[1]);
    break;
}
```

--------------------------
### columns
**Returns the result column metadata**

```JavaScript
(String name, String type) Statement.columns() async;
```

Returns:
* (String name, String type), returns an array of column metadata; each item contains name/type

Returns one [object](object.md) per result column with the properties `name` and `type`; on
[SQLite](SQLite.md) the type is the declared type of the column and an empty string for computed
columns such as aggregates. On [MySQL](MySQL.md) and ODBC the method is not implemented and
fails with error number 20009 ("requires server-side prepared statements"), because
those engines do not send result metadata at prepare time. Reading the metadata does
not execute the statement; after close the call fails with 20027.

Example — inspect the column metadata of a query:

```JavaScript
const db = require('db');
const conn = db.openSQLite(':memory:');
conn.execute('CREATE TABLE user (id INTEGER PRIMARY KEY, name TEXT)');

const stmt = conn.prepare('SELECT id, name, COUNT(*) AS n FROM user');
stmt.columns().forEach((col) => console.log(col.name, col.type));
// id INTEGER / name TEXT / n (computed columns have an empty type)

stmt.close();
conn.close();
```

--------------------------
### close
**Actively closes and releases the underlying handle; it is released automatically after the iteration ends and can be called repeatedly**

```JavaScript
Statement.close() async;
```

Finalizes the engine-side statement resources (for [SQLite](SQLite.md) the compiled statement)
and detaches it from the connection. Other members of the closed statement either
fail with error number 20027 or, for iterators created before the close, report
"done". Closing the connection closes all of its statements as well; close() itself
is idempotent.

--------------------------
### toString
**Returns the string form of the [object](object.md)**

```JavaScript
String Statement.toString();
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
Value Statement.toJSON(String key = "");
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

