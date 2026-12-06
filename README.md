# Sample reports

Real output from two static analysis tools, so you can see what they produce before running
anything of your own. Nothing was executed to produce these reports.

**Repo X-Ray** — read a codebase you do not know: entry points, what is load-bearing, where the
risk is, what the tests cannot see. Reports for requests, flask, express, cobra and ripgrep.
See also *Fifteen ways a static analyser lies to you*.

**env-xray** — will this repository run anywhere but the machine it was written on: what must be
set before it starts, what fails silently instead, what the example file forgot. Reports for
outline, immich, documenso and netbox. See also *Why environment-variable linters cry wolf*,
which lists all 215 false findings the tool produced before it was fixed, grouped by cause.

https://alexenabled.github.io/repo-xray-samples/

---

**[Why your code-analysis tool is lying to you](https://github.com/AlexEnabled/codebase-takeover-kit)**
— eleven structural reasons a static reading of a codebase reaches a false conclusion, each one
traced from a real run against netbox, immich, outline or documenso. One of them turned 970
"dead" files into 16. Read it before you put any of this output in front of a client.

---

## More measured work

Everything here comes out of the same habit: measure it, then say what the measurement does
*not* support.

- **[Which Claude Code token fixes actually save money](https://alexenabled.github.io/claude-code-token-costs/token-savings-measured.html)** —
  fifteen configurations measured one change at a time. `--allowedTools ""` saves exactly zero
  tokens, the narrowing form makes your prompt 1,563 tokens *bigger*, and model choice beat every
  trim by 23x.
- **[The "wasted tokens" number everyone quotes is about 16x too high](https://alexenabled.github.io/claude-code-token-costs/)** —
  34,434 real requests, and why pricing removable tokens at the input rate overstates so badly.
- **[Your headless Claude Code evals are probably not reading CLAUDE.md](https://alexenabled.github.io/claude-code-token-costs/headless-claude-md.html)** —
  a rule obeyed 3/3 one way and 0/3 the other.


## Also measured

Four write-ups, all free, all from runs that are recorded rather than recalled:

- [Where 34,434 real Claude Code requests' tokens actually went](https://alexenabled.github.io/claude-code-token-costs/) — the "wasted tokens" figure everyone quotes is about 16x too high.
- [Which token fixes actually save money](https://alexenabled.github.io/claude-code-token-costs/token-savings-measured.html) — `--allowedTools ""` saves exactly zero; model choice beat every trim by 23x.
- [Your headless evals are probably not reading CLAUDE.md]( https://alexenabled.github.io/claude-code-token-costs/headless-claude-md.html) — a rule obeyed 3/3 injected properly and 0/3 sitting in `CLAUDE.md`.
- [When Claude Code subagents actually pay for themselves](https://alexenabled.github.io/claude-code-token-costs/subagent-economics.html) — splitting the work costs 1.97x as much at 1,668 lines and is 4.3x cheaper at 10,328; on a sparse audit it takes precision from 1.000 to 0.714.

The tools behind them are at [appenable.gumroad.com](https://appenable.gumroad.com).
