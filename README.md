# Repo X-Ray — sample reports

You have just been handed a codebase you do not know. Repo X-Ray reads it and writes one
self-contained HTML page: how to run it, what is load-bearing, what the tests cannot see, where
the risk is, and what will break in CI.

**Look at what it produces before you decide anything:**

| Repository | Report |
|---|---|
| [psf/requests](https://github.com/psf/requests) | [requests.html](https://alexenabled.github.io/repo-xray-samples/requests.html) |
| [pallets/flask](https://github.com/pallets/flask) | [flask.html](https://alexenabled.github.io/repo-xray-samples/flask.html) |
| [expressjs/express](https://github.com/expressjs/express) | [express.html](https://alexenabled.github.io/repo-xray-samples/express.html) |
| [spf13/cobra](https://github.com/spf13/cobra) (Go) | [cobra.html](https://alexenabled.github.io/repo-xray-samples/cobra.html) |
| [BurntSushi/ripgrep](https://github.com/BurntSushi/ripgrep) (Rust) | [ripgrep.html](https://alexenabled.github.io/repo-xray-samples/ripgrep.html) |

Nothing was executed to produce them. The tool read the files and `git log`.

## Read this first

**[Fifteen ways a static analyser lies to you](https://alexenabled.github.io/repo-xray-samples/why-dead-code-tools-lie.html)**
— every false finding this tool produced on requests, flask, express, cobra, ripgrep and a real
in-house monorepo, and what each one actually was. My favourite: Rust block comments nest, so the
glob `src/**/*.rs` inside a doc comment ended the comment early and hid 354 lines, including three
live `mod` declarations. Useful whether or not you ever run this thing.

## Why these findings can be trusted

On all five repositories, in four languages, it reports **no missing production dependencies and
no dead files** — because there are none. Getting there meant teaching it that:

- imports inside `try: / except ImportError:` and `if TYPE_CHECKING:` are optional by design
- `node:path` is a Node builtin and `setuptools` is the build system
- a package imported only from `docs/`, `tests/` or `examples/` is a dev dependency
- config files, `bin/` and `scripts/` tools, and framework-loaded folders are run, not imported
- `import.meta.glob('./*.tsx')` really does load those files
- Rust block comments nest, `build.rs` is run by cargo, `#[cfg(test)]` is a test, and
  `crates/*/benches/` is a bench target
- a Go import path resolves through the module name in `go.mod`, and a first segment without a dot
  is the standard library

Where code is loaded from a variable it cannot resolve, the report says the dead-code list cannot
be trusted, instead of guessing.

## Get it

**[appenable.gumroad.com/l/aiblnz](https://appenable.gumroad.com/l/aiblnz)** — $39, one developer,
every repository you work on, client work included. Python 3.10+, no dependencies.
