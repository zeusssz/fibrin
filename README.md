# Fibrin

Offline Blood source obfuscator targeting Blood `0.0.23`.

See [`info/PROJECT_OVERVIEW.md`](info/PROJECT_OVERVIEW.md) for the architecture,
transformation coverage, CLI, and limitations. VM hardening details and the
validation boundary are in [`info/VM-HARDENING-NOTES.md`](info/VM-HARDENING-NOTES.md).

The project root contains the package entry points (`cli.blood`, `main.blood`,
and `frontend.blood`); implementation modules live under `modules/`:

- `modules/ast/` — AST representation and construction.
- `modules/semantic/` — symbol and type analysis.
- `modules/control_flow/` — CFG analysis and rewriting support.
- `modules/transforms/` — source transformation passes and planning.
- `modules/source/` — token-preserving source compaction.
- `modules/vm/` — VM compiler, bytecode encoding, ISA, and runtime emitter.

These files retain the `fibrin` Blood namespace where needed to preserve the
existing private cross-file APIs. The current VM shares a bytecode blob and
runtime per namespace; it is not yet a single whole-project VM with VM-level
`CALL`/`RET` frames.

Build and test with the pinned compiler:

```sh
blood check
blood test
blood lint
blood build fibrin.main -o fibrin
```

For release builds, Fibrin obtains a fresh 64-bit seed from the local operating
system random service by default and prints it in the build summary. This makes
separate builds of the same source receive different names, string material,
bytecode layouts, interpreter variants, and opaque-guard formulas. To reproduce a specific build,
pass the printed value explicitly:

```sh
fibrin obfuscate input.blood -o output.blood --preset hardened --seed 123456789
```

An explicit seed keeps output deterministic for debugging and reproducible
releases. The seed is diversification input, not a cryptographic key. String literals use a shared per-namespace ChaCha20
runtime decoder with per-segment nonces. The scalar key-expansion routine is
eligible for VM virtualization, so VM-enabled presets put its seed/digest mix
inside the encoded VM program. The generated program still contains everything
needed to decode its strings; this raises static recovery cost but is not a
confidentiality boundary. Hardened mode virtualizes every function that passes
its VM preflight by default; there is no implicit function-count ceiling. It
also inlines supported private helper calls (including tuple and fixed-array
literal arguments), folds resolved `u64` and `i64` constants, lowers exhaustive matches
on unit enums to scalar tags, and applies source CFG/branch rewrites to functions reserved out of
the VM. Static text in interpolated strings—including escaped-dollar-only
literals and text surrounding dynamic expressions—is encoded into per-segment
decoders. No function-count or minimum-complexity virtualization cap is
applied; unsupported semantic forms are reported with specific reasons. These
increase analysis cost; they do
not keep embedded secrets safe from an analyst who controls the generated
program. See [`info/VM-HARDENING-NOTES.md`](info/VM-HARDENING-NOTES.md)
for the threat model and validation requirements.

Aggressive and hardened modes add input-dependent opaque guards to native fallback functions. Guards use bounded modular permutations and are skipped for functions reserved for VM lifting. They are control-flow obfuscation, not cryptographic integrity checks. Pass `--no-opaque` to disable them or `--opaque` to enable them in other presets.
