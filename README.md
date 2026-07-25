### Hey — I build small, local-first developer tools.

Things that run in your browser or on your machine. No servers, no accounts,
no telemetry, nothing to sign up for. Usually one HTML file and one JS file,
so you can read the whole thing before you trust it.

---

#### Claude Code tooling

Three tools over the same data — your `~/.claude/projects` session logs — each
answering a different question.

| | | |
|---|---|---|
| **[agent-wrapped](https://github.com/MildlyMeticulous/agent-wrapped)** | *How much have I actually used this?* | [try it](https://mildlymeticulous.github.io/agent-wrapped/) |
| **[agent-recall](https://github.com/MildlyMeticulous/agent-recall)** | *Where did I solve this before?* | [try it](https://mildlymeticulous.github.io/agent-recall/) |
| **[agent-digest](https://github.com/MildlyMeticulous/agent-digest)** | *What did I ship this week?* | [try it](https://mildlymeticulous.github.io/agent-digest/) |

Wrapped gives you a shareable stats card — hours, tokens, estimated API cost,
the tools you lean on. Recall is full-text search across every session you've
ever run. Digest turns the same logs into a dated work log you can paste into
a standup or an invoice.

---

#### How I work

**Verify against real data, not fixtures.** Each tool ships a `verify.mjs` that
runs the *shipped* source verbatim in a Node VM against a real 425-file corpus.
It has caught things I'd otherwise have released: a log line containing the
literal `null` silently truncating a file mid-read, and non-Anthropic models
being priced at Anthropic rates.

**Measure before claiming.** "Active hours" used to mean first-to-last session
span, which quietly billed lunch breaks as work — 223 hours where the honest
number was 100. Now it sums only the gaps under five minutes.

**Say what's estimated.** If you're on a Pro or Max subscription you aren't
billed per token, so the cost figure is labelled as what the usage *would* have
cost on the API. It's not a bill and doesn't pretend to be.

---

#### Elsewhere

I read other people's code too, and send fixes back when I find something real:

- **[BrogueCE #871](https://github.com/tmewett/BrogueCE/pull/871)** — cells revealed by
  telepathy were described as "a chilly void"; cell memory was only ever stored
  on the visible→hidden transition, which those cells never make.
- **[claude-usage #163](https://github.com/phuryn/claude-usage/pull/163)** — 1-hour-TTL cache
  writes bill at 2× input, not 1.25×, and 78% of cache writes turn out to be
  1-hour. Reported cost was low by ~9.6%.
