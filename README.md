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
