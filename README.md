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

Nothing was executed to produce them. The tool read the files and `git log`.

## Read this first

**[Fourteen ways a static analyser lies to you](https://alexenabled.github.io/repo-xray-samples/why-dead-code-tools-lie.html)**
— every false finding this tool produced on requests, flask, express and a real in-house monorepo,
and what each one actually was. Useful whether or not you ever run this thing.

## Why these findings can be trusted

On all three repositories it reports **no missing production dependencies** — because there are
none. Getting there meant teaching it that:

- imports inside `try: / except ImportError:` and `if TYPE_CHECKING:` are optional by design
- `node:path` is a Node builtin and `setuptools` is the build system
- a package imported only from `docs/`, `tests/` or `examples/` is a dev dependency
- config files, `bin/` and `scripts/` tools, and framework-loaded folders are run, not imported
- `import.meta.glob('./*.tsx')` really does load those files

Where code is loaded from a variable it cannot resolve, the report says the dead-code list cannot
be trusted, instead of guessing.

## Get it

**[appenable.gumroad.com/l/aiblnz](https://appenable.gumroad.com/l/aiblnz)** — $39, one developer,
every repository you work on, client work included. Python 3.10+, no dependencies.
