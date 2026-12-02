# Object HandlerMap
A plain-[object](../../object/ifs/object.md) dictionary of handler forms, keyed by route pattern

HandlerMap is the typed form of the routing maps accepted by `mq.Routing`,
`mq.Handler`, `Chain.append`, `mq.invoke` and the server constructors. It is a
regular JavaScript [object](../../object/ifs/object.md) dictionary (not an ES `Map`); keys are match patterns
and values are handlers.

A value may be a [Handler](../../object/ifs/Handler.md) [object](../../object/ifs/object.md), an array of handler forms (converted to a
[Chain](../../object/ifs/Chain.md)), a nested HandlerMap (converted to a nested [Routing](../../object/ifs/Routing.md)), a handler function
or a [path](../../module/ifs/path.md)/address string. JavaScript handler functions consume the message and
their return value is ignored.

Example 1 — a routing map with two handlers:

```JavaScript
const mq = require('mq');

const app = new mq.Routing({
    '/a': (req) => {},
    '/b': (req) => {}
});
console.log(app.isRouting()); // true
```

Example 2 — nested maps and handler arrays:

```JavaScript
const mq = require('mq');

const app = new mq.Routing({
    '/api': {
        '/users': [
            (req) => {},
            (req) => {}
        ]
    }
});
console.log(app.isRouting()); // true
```

## Value Type

```JavaScript
Handler | Array | HandlerMap | String | Function(Value req, ...params) => void
```

