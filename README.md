Mostly messing with combinatorics, low-precision math, and random edge cases in libraries I run into.

### Current stuff

- **[exact-mxfp4](https://github.com/MildlyMeticulous/exact-mxfp4)** - exact quantization-free scale selection for MXFP4 (E8M0/E2M1), with proofs and a Python verifier.
- **[combinatorial-bounds-2026](https://github.com/MildlyMeticulous/combinatorial-bounds-2026)** - explicit constructions and Python verification for permutation codes ($M(13,5) \ge 10{,}834{,}560$), asymmetric covering codes ($D(10,3) \le 30$), spherical packings, and a stochastic-rounding CG counterexample.
- **[hn-2adic-obstruction](https://github.com/MildlyMeticulous/hn-2adic-obstruction)** - a 2-adic obstruction showing $\chi(\mathrm{UD}(\mathbb{Q}(\sqrt{3},\sqrt{11})^2)) = 4$ (Hadwiger-Nelson), with exact arithmetic and SAT certificates.
- **[ai-tells](https://github.com/MildlyMeticulous/ai-tells)** - small zero-dep Node script for spotting LLM phrasing and punctuation artifacts in repos.
- **[shortlist](https://github.com/MildlyMeticulous/shortlist)** - filtered browser for the Claude Code plugin directory.

### Merged upstream

- **[tokio](https://github.com/tokio-rs/tokio/pull/8333)** - buffer reserve optimization in `tokio-util`'s `LengthDelimitedCodec::encode`
- **[liquidjs](https://github.com/harttle/liquidjs/pull/943)** - added the `squish` filter
- **[music-metadata](https://github.com/Borewit/music-metadata/pull/2685)** - four tag/parser PRs ([`#2685`](https://github.com/Borewit/music-metadata/pull/2685), [`#2686`](https://github.com/Borewit/music-metadata/pull/2686), [`#2687`](https://github.com/Borewit/music-metadata/pull/2687), [`#2688`](https://github.com/Borewit/music-metadata/pull/2688): RIFF UTF-8 decoding, APEv2 dates, Ogg/Speex comments, Vorbis fields)
- **[claude-usage](https://github.com/phuryn/claude-usage/pull/163)** & **[vscode-claude-status](https://github.com/long-910/vscode-claude-status/pull/45)** - fixed 1-hour cache write pricing (2x input instead of 1.25x)

Also reported a couple of bugs that got fixed upstream: HTML export XSS in [DiscordChatExporter](https://github.com/Tyrrrz/DiscordChatExporter/issues/1567) ([`#1575`](https://github.com/Tyrrrz/DiscordChatExporter/issues/1575)) and lone-surrogate corruption in [msgpackr](https://github.com/kriszyp/msgpackr/issues/195).
