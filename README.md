I read other people’s code, find bugs, and send fixes upstream. When I build my own tools, they are usually small, local-first, and focused on doing one thing well.

### ai-tells

[**ai-tells**](https://github.com/MildlyMeticulous/ai-tells) detects common signs of generated text in software projects.

It looks for things such as unusual punctuation in identifiers and test names, curly quotes pasted into source files, and generated-sounding language in documentation or interface text.

Matches are weighted based on where they appear. A dash in a variable name matters more than the same dash appearing in a README.

To measure false positives, I tested it against six repositories pinned to their final commit before June 2020, before generated code and writing became widespread. Those repositories had a mean detection density of 0.16, with two false positives in total. Text known to be generated scored between 4.5 and 27.

Built with Node.js, with no dependencies. MIT licensed.

### Fixes sent upstream

| Project                                                                                | Issue                                                                                                                                                           |
| -------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [npm/ini #310](https://github.com/npm/ini/pull/310)                                    | `stringify` quotes keys containing `=`, but `parse` still splits inside those quotes, corrupting the key and value during a round trip.                         |
| [croniter #248](https://github.com/pallets-eco/croniter/pull/248)                      | The day-of-month and day-of-week union raised an error when only one side was valid. This caused `0 0 31 2 0` to fail instead of returning Sundays in February. |
| [human-interval #49](https://github.com/agenda/human-interval/pull/49)                 | `humanInterval('an hour')` returned `0`, which schedulers can interpret as “run again immediately.”                                                             |
| [humanize #358](https://github.com/python-humanize/humanize/pull/358)                  | `ordinal(-1)` returned `-1th` because Python’s modulo behaviour is different for negative numbers.                                                              |
| [claude-usage #163](https://github.com/phuryn/claude-usage/pull/163)                   | One-hour cache writes are billed at twice the input rate, not 1.25 times, causing reported costs to be understated by around 10%.                               |
| [BrogueCE #871](https://github.com/tmewett/BrogueCE/pull/871)                          | Cells discovered without ever being visible kept `rememberedTerrain` as `NOTHING`, causing them to be described as “a chilly void.”                             |
| [prismarine-nbt #190](https://github.com/PrismarineJS/prismarine-nbt/issues/190)       | `long` values use `[high, low]` in two formats and `BigInt` in another, causing `equal()` to treat different Bedrock long values as equal.                      |
| [ndjson #6](https://github.com/ndjson/ndjson.js/issues/6)                              | A line containing the literal value `null` ends the stream and silently drops every record that follows it.                                                     |
| [vscode-claude-status #44](https://github.com/long-910/vscode-claude-status/issues/44) | A single cache rate was applied to an aggregate containing entries billed at two different rates.                                                               |

### How I work

Most of these bugs were found through property testing or differential testing, rather than by reading the code and hoping something looked wrong.

I compare behaviour against invariants, brute-force reference implementations, or another implementation of the same format. This makes it easier to find cases that normal examples and unit tests miss.

I prefer measured baselines over intuition. `ai-tells`, for example, is tested against repositories that predate the kind of text it detects. That gives it a measurable false-positive rate instead of relying on whether something simply feels generated.

I also check existing and closed issues before reporting anything. I found a real bug in `bytes.js`, where an unrecognised unit is silently treated as bytes, but did not report it because the same behaviour had already been discussed and closed in issue #31.

When a maintainer disagrees with my analysis, I check it again. If they are right, I correct the report plainly. The Brogue patch above originally included an incorrect explanation of the cause, and the final description was updated to reflect that.
