# Hades-Core

**English** · [Português (Brasil)](README.pt-BR.md)

On-disk contracts shared by the Hades tools (work root, journal, agent registry, profile, JSON format).

## Crates

- `crates/hades-core`: lib without gpui (work root, journal, agent registry, profile, `--json` format).
  - `jsonfmt`: `stringify`/`json_compact` (compact `JSON.stringify`), `json_indent` and `py_dumps`.
  - `jsfmt`: `to_fixed` (`Number#toFixed`) and `to_js_string` (`Number#toString`).
  - `limits`: read-only usage limits (`amostras_de`, `ler_amostras`, `dentro_da_retencao`, `atuais`, `retention_days`); writing them stays in Moirai.
- `crates/hades-parity`: TS × Rust parity runner; regular cases, `keep = ["iso"]` and `kind = "cross"` roundtrip. See `crates/hades-parity/README.md`.

## Status

F0, under construction. Only the workspace skeleton exists; nothing from the tool has been ported yet.

## Errors on stderr

`hades_core::errors` renders the block from the TS `human-errors` catalog: `Por quê` (why), `O que fazer` (what to do), `Saiba mais` (learn more) and `(código: …)` (code). The catalog is embedded in the binary (`crates/hades-core/data/human-errors.json`); nothing is read from the skill at runtime.

In a tool, at the point where it now prints only the first line of the error:

```rust
use hades_core::errors::{render_cli, render_error};

// message + explicit code (or None for the exit class code)
eprintln!("{}", render_cli("sem permissão", Some("cli_unknown_command"), "caronte"));
// HadesError already carries the message and the code
eprintln!("{}", render_error(&err, "caronte"));
```

`prefix` is the tool name. To regenerate the catalog after changing the TS: `bun scripts/gen-human-errors.ts` and publish again.

## Configuration defaults

Without a `config.tsv` in `$D`, `config::config_value` reads the defaults from `<skill>/kit/config.tsv`; `plugin/config.tsv` and the `config.env` in `$D` take precedence over them.

## Relationship with Hades-Skill

This is part of the Rust rewrite of the [Hades-Skill](https://github.com/The-Hades-Organization/Hades-Skill) tools. Hades-Skill remains the source until the cutover, when it starts calling the binary.

## License

MIT. See `LICENSE`.
