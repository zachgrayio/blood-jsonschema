# blood-jsonschema

Generate typed Blood records, fluent builders, untagged unions, and validating JSON encoders from a JSON Schema document with stock [Blood](https://github.com/anomalyco/blood) `0.0.28`.

## What this adds over upstream Blood

Upstream Blood's `std.json` supports `@derive(std.JsonSchema)` to emit a JSON Schema *from* Blood types, but upstream `anomalyco/blood` `0.0.28` does **not** include the inverse direction — generating Blood types and builders *from* an external JSON Schema.

`blood-jsonschema` adds a pure-Blood (`caps: []`, zero-FFI) code generator (`jsonschema.generate`):

- **Typed records & fluent builders**: turns `object` schemas with `properties` into closed Blood structs with required fields as positional `Type.builder(...)` arguments (in `properties` declaration order), optional fields defaulting to `.None`, and consuming `.with_<field>(value)` setters.
- **Untagged unions & mixed literal enums**: lowers `anyOf`, `oneOf`, and `type` arrays into Blood `enum`s with untagged JSON encoding, and lowers string/int/bool/null `enum`s into named variants (sharing a `StringBool` enum for `[true, false, "true", "false"]` so `.Bool(true)` and `.True` preserve distinct JSON wire types).
- **Local RFC 6901 `$ref` sharing**: resolves `#/...` pointers across `$defs`, `definitions`, `properties`, and array indices (with `~0`/`~1` unescaping), reusing the exact same Blood type for inline definitions and references to them.
- **Compile-time assertion lowering**: emits `fails { Invalid }` checks only when a schema actually declares enforceable constraints (`minimum`, `maximum`, `maxLength`, `pattern`, `not.pattern`, `minItems`, `maxProperties`, `propertyNames.pattern`, finite `f64`), keeping unconstrained encoders infallible.

## Supported JSON Schema keywords

| Category | Supported keywords | Generated Blood representation |
| --- | --- | --- |
| Primitives | `"string"`, `"integer"`, `"number"`, `"boolean"`, `"null"`, `{}` | `str`, `i64`, finite `f64`, `bool`, `()`, `std.json.Value` |
| Objects | `properties`, `required`, `additionalProperties`, `maxProperties`, `propertyNames.pattern` | Closed `struct` (with `properties`) or `Map<str, T>` |
| Arrays | `items`, `minItems` | `Vec<T>` |
| Combinators | `$ref` (local `#/...`), `enum`, `anyOf`, `oneOf`, `type: [...]` | Shared types, literal `enum`s, untagged sum `enum`s |
| Assertions | `minimum`, `maximum`, `maxLength`, `pattern`, `not.pattern` | `Invalid { field }` checks inside `to_value()` |

## Quick start (Blood 0.0.28)

Install with `blood pkg add` or declare in `package.blood`:

```sh
blood pkg add github:zachgrayio/blood-jsonschema@v0.1.0 --name jsonschema
```

```blood
Package {
    name: "example"
    toolchain: "0.0.28"
    deps: [
        Dep { name: "jsonschema", source: .Git { url: "https://github.com/zachgrayio/blood-jsonschema.git", tag: "v0.1.0" } }
    ]
}
```

Save as `example.blood`, then run `blood pkg lock` and `blood test --frozen`:

```blood
namespace example

test "generate typed builders from JSON Schema" {
    let schema = std.json.Value.parse(r#"{
        "type": "object",
        "required": ["name"],
        "properties": {
            "name": { "type": "string", "maxLength": 64 },
            "limit": { "type": "integer", "minimum": 0 },
            "enabled": { "enum": [true, false, "true", "false"] }
        }
    }"#)?

    let code = jsonschema.generate(schema, "sample.model", "Item")?
    assert code.contains("pub struct Item")
    assert code.contains("pub fn Item.builder(r#name: str) -> Item")
    assert code.contains("pub fn Item.with_limit")
}
```

In a consuming project that includes the generated `sample.model` module:

```blood
let item = sample.model.Item.builder("debug")
    .with_limit(2)
    .with_enabled(.Bool(false))
let json = item.to_value()?.encode()
```

Use `blood map --sig` on the generated module to inspect all emitted types and methods. The generated file depends only on `std` unless the schema uses `pattern` / `not.pattern`, in which case add Blood's official `regex` package to the consumer.

## API overview

| Symbol | Purpose |
| --- | --- |
| `generate(schema: std.json.Value, module: str, root: str) -> str` | Lower a parsed JSON Schema into a complete Blood module (`fails { Error }`). |
| `Error { pub message: str }` | Returned on malformed/cyclic/external references, unsupported types, or invalid identifiers. |

## Scope & limits

- Code generator for reviewed schema inputs — not a general runtime validator, JSON decoder, remote `$ref` fetcher, or full implementation of all JSON Schema drafts.
- Cycles, missing local targets, external URLs, and nesting deeper than 128 levels fail generation.
- `oneOf` exclusivity is not revalidated at runtime; `default` and `format` are treated as annotations; unsupported assertion keywords are ignored.
- Regex `pattern` assertions use Blood's official `regex` dialect.

## Development

```sh
blood pkg fetch
blood check --frozen
blood lint --frozen
blood test --frozen
```

## Origin

Independent MIT-licensed package extracted from the [downstream Blood library](https://github.com/zachgrayio/blood/tree/e0c94ebfd7fcc82690bed354ce370fa3d154cda5/pkg/jsonschema) to run on stock Blood `0.0.28`.
