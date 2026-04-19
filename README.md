# nixcfg-gleam

gleam driver for [nixcfg](https://github.com/mushrowan/nixcfg): a
builder DSL that emits JSON Schema with `x-nixcfg-*` extensions,
consumable by the nixcfg nix library as typed NixOS module options.

## install

```sh
gleam add nixcfg
```

(hex-published once rowan ships a `0.1` release; git dep via
`nixcfg = { git = "https://github.com/mushrowan/nixcfg-gleam" }` until then)

## usage

```gleam
import gleam/io
import gleam/json
import nixcfg

pub fn main() {
  nixcfg.new("myapp", "my service configuration")
  |> nixcfg.prop(
    "data_dir",
    nixcfg.string()
      |> nixcfg.default(json.string("/var/lib/myapp"))
      |> nixcfg.description("data directory"),
  )
  |> nixcfg.prop("listen_port", nixcfg.u16() |> nixcfg.port())
  |> nixcfg.prop(
    "api_token",
    nixcfg.string()
      |> nixcfg.secret()
      |> nixcfg.description("API authentication token"),
  )
  |> nixcfg.to_json
  |> io.println
}
```

### constructors

| function | produces |
|---|---|
| `string()` | `types.str` |
| `boolean()` | `types.bool` |
| `integer()` | `types.int` (signed, no bounds) |
| `unsigned()` | `types.ints.unsigned` |
| `u8()` / `u16()` / `u32()` | bounded unsigned |
| `i8()` / `i16()` / `i32()` | bounded signed |
| `enum_of([...])` | `types.enum [...]` |
| `list_of(item)` | `types.listOf item` |
| `nullable(inner)` | `types.nullOr inner` |
| `raw(value)` | escape hatch: pass through a raw JSON fragment |

### modifiers

all take a `PropBuilder` and return `PropBuilder`, so they pipe cleanly:

| modifier | effect |
|---|---|
| `default(value)` | set default |
| `description(text)` | set description |
| `example(value)` | set `examples[0]` |
| `pattern(regex)` | constrain strings by regex (`types.strMatching`) |
| `min_length(n)` / `max_length(n)` | constrain string length |
| `secret()` | `x-nixcfg-secret` |
| `port()` | `x-nixcfg-port` |
| `path()` | `x-nixcfg-path` |
| `skip()` | `x-nixcfg-skip` |
| `override_description(text)` | `x-nixcfg-description` |
| `override_example(value)` | `x-nixcfg-example` |

## demo + drift check

the `example_mycel` module is a full demo that lives alongside the
library (hidden from published docs via `internal_modules`). run it
to regenerate the checked-in `schema.json`:

```sh
gleam run --module example_mycel > schema.json
```

`nix flake check` diffs `schema.json` against the module's output, so
struct changes without a regen fail CI.

## tests

```sh
gleam test
```

13 unit tests cover all types, annotations, validation constraints,
and required-list filtering.

## development

```sh
nix develop          # devshell with gleam + erlang + rebar3
nix flake check      # build, tests, schema drift check, formatting
gleam run --module example_mycel > schema.json  # refresh drift reference
```

## related

- [nixcfg](https://github.com/mushrowan/nixcfg) — the nix library and
  schema spec
- [nixcfg-rs](https://github.com/mushrowan/nixcfg-rs) — rust driver

## license

dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE),
at your option.
