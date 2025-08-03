Glocale uses JSON as a store for translations. Each locale gets stored in it's own file and can be loaded from any source.

Entries are defined like so:

```js
{ // Simple format
    "my": "Hello!",
    "my.key": "Hello world!"
}

{ // Nested format
    "my": {
        ".": "Hello!",
        "key": "Hello world!"
    }
}
```

In nested format, you can use dot notation to access the value (e.g `my.key`). Key _parts_ cannot contain periods.

In both formats, the following accessors result in:

- `my` -> `"Hello!"`
- `my.key` -> `"Hello world!"`

`.` being a special key in the Nested format for the root value of each key.
