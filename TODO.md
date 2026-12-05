# TODO

## Publish

- [ ] Create `github.com/ant-src/toml` and push `master`.
- [ ] Run the toml-test conformance suite (`github.com/toml-lang/toml-test`) through a small decoder
      script, and fix what it finds.
- [ ] Tag `v0.1.0` once CI passes. Until there is a tag, `ant add github.com/ant-src/toml` fails.

## When Ant changes land

Each item undoes a workaround for a gap written up in `proposals/` or `private/bugs/` of the
workspace.

- [ ] **Internal files** (`proposals/internal.md`). Split `toml.ant` into `toml.ant`, the API, and
      `internal/` files for the parser, the decoder and the writer.
- [ ] **The inference skip rule** (`private/bugs/skip-rule-only-for-names.md`). In `toValue`, return
      `Reflect.to(…)` directly instead of binding it to `let r` first (six places).
- [ ] **An expected type for `==`** (`proposals/equality.md`). Drop the annotated `let want` and
      `let back` bindings in `toml_test.ant` that exist only to type a literal or a `Result.ok`.
- [ ] **Number literals at a written type** (`proposals/number-literals.md`). Write the defaults in
      `toml_test.ant` as `replicas: uint16 = 1` and `ratio: float32 = 0.5`.
- [ ] **Field annotations** (`proposals/annotations.md`). Add `Toml.Key` for a key that is not an
      Ant name, such as `max-connections`.

`String.slice` (`private/bugs/string-slice-whole-string.md`) needs nothing here: the parser scans
`text.chars()` and never slices the text.

## The package itself

- [ ] **Key names for a whole document:** `decode(…, keys: Toml.Kebab)` maps `maxConnections` to
      `max-connections`, and `encode` writes it back. This works today, with no language change.
- [ ] **Line and column in decode errors,** as `Json.decode` gives. `decode` walks the parsed tree,
      which keeps no positions.
- [ ] **Check the type before reading the text,** so that a type with no TOML form panics whatever
      the text, as `Json.decode` does. `Set[Reflect.ErasedType]` works, so a walk can stop at
      cycles.
- [ ] **A cyclic value in `encode`** recurses until the call depth runs out. Panic with "cyclic
      value", as `Json.stringify` does, testing the boxes on the path with `Reflect.same`.
- [ ] **Speed:** about 0.7 MB/s, mostly one method call per character (`p.peek()`). Fine for config
      files, so it waits for a real need.
- [ ] **TOML 1.1.**
