I read other people's code and send fixes back. Mostly small, local-first tools when I
build my own.

### ai-tells

[**ai-tells**](https://github.com/MildlyMeticulous/ai-tells) finds the marks a language
model leaves in text that ships: dashes and emoji in identifiers and test names, curly
quotes pasted into source, generated phrasing in UI strings and docs.

Every rule is weighted by where the hit lands, because a dash inside an identifier means
something very different from the same character in a README. It is checked against six
repositories pinned to their last commit before June 2020, which cannot contain model
output. Mean density there is 0.16 with two false positives in total, against 4.5 to 27
for text known to be generated.

Node, no dependencies, MIT.

### Fixes sent upstream

| project | what was wrong |
|---|---|
| [npm/ini #310](https://github.com/npm/ini/pull/310) | `stringify` quotes a key containing `=`, `parse` splits inside the quotes, so the round trip corrupts key and value |
| [croniter #248](https://github.com/pallets-eco/croniter/pull/248) | the day-of-month/day-of-week union raised when only one side was satisfiable, so `0 0 31 2 0` failed instead of returning Sundays in February |
| [human-interval #49](https://github.com/agenda/human-interval/pull/49) | `humanInterval('an hour')` returned 0, and schedulers read 0 as "run again now" |
| [humanize #358](https://github.com/python-humanize/humanize/pull/358) | `ordinal(-1)` returned `-1th`, because Python's `%` is not sign-symmetric |
| [claude-usage #163](https://github.com/phuryn/claude-usage/pull/163) | 1-hour-TTL cache writes bill at 2x input, not 1.25x, understating reported cost by about 10% |
| [BrogueCE #871](https://github.com/tmewett/BrogueCE/pull/871) | cells discovered while never visible keep `rememberedTerrain` as `NOTHING`, which describes as "a chilly void" |
| [prismarine-nbt #190](https://github.com/PrismarineJS/prismarine-nbt/issues/190) | `long` is `[high, low]` in two formats and a `BigInt` in the third, so `equal()` reports any two Bedrock longs as equal |
| [ndjson #6](https://github.com/ndjson/ndjson.js/issues/6) | a line containing the literal `null` ends the stream, silently dropping every record after it |
| [vscode-claude-status #44](https://github.com/long-910/vscode-claude-status/issues/44) | one cache rate applied to an aggregate that mixes two rates |

### How I work

Property tests and differential tests find bugs. Reading hopefully does not. Every one
above came from running the code against an invariant, a brute-force reference, or a
second implementation, rather than from staring at it.

Baselines beat intuition. `ai-tells` is measured against code that predates the thing it
detects, so its false positive rate is a number rather than a feeling.

I check closed issues before filing. A real bug in `bytes.js`, where an unrecognised unit
is silently read as bytes, went unreported because it was already closed as #31.

When a maintainer says I am wrong I go and check, and say so plainly if they are right.
The Brogue patch above started with a cause I had got wrong, and the description carries
the correction.
