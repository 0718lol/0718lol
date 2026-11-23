# 0718lol

## AI coding agent skills

- **[pr-test-receipt](https://github.com/0718lol/pr-test-receipt)** · Pre-PR verification skill that checks your Git diff, isolates committed `HEAD` when the working tree is dirty, catches `0`-test false passes, and outputs a paste-ready PR Test Receipt.
- **[skill-slim](https://github.com/0718lol/skill-slim)** · Usage-based health check and slim-down for AI coding agent skills, rules, and plugins across Claude Code, Codex, Gemini CLI, and Cursor.
- **[verify-engineering-work](https://github.com/0718lol/verify-engineering-work)** · Risk-aware reliability workflow for AI coding agents: evidence, precise edits, validation, and measurable evaluation.
- **[scout-before-build](https://github.com/0718lol/scout-before-build)** · Codex skill that scouts GitHub, product examples, and design references before building new projects.

## Open source contributions

- **Orca** · Fixed stale Git diffs after in-place edits that preserve file size and modification time. [Merged PR #47639](https://github.com/stablyai/orca/pull/47639) · [Issue #47631](https://github.com/stablyai/orca/issues/47631)
- **redis-py** · Fixed 1 ms float drift in datetime-to-millisecond expiry conversions. [Merged PR #4595](https://github.com/redis/redis-py/pull/4595)
- **FastGPT** · Reported unmatched OpenSandbox file edits in the sandbox adapter. [Merged PR #8338](https://github.com/labring/FastGPT/pull/8338)
- **Dify** · Fixed Arabic and Lao date formatting by loading their locale data. [Merged PR #45571](https://github.com/langgenius/dify/pull/45571)
- **HAMi** · Documented global Helm settings and name overrides. [Merged PR #3208](https://github.com/Project-HAMi/HAMi/pull/3208)
- **life-distributable** · Reported that `lifectl obs --until YYYY-MM-DD` excluded observations from the named day. The maintainer fixed it and credited the report. [Issue #146](https://github.com/mattabate/life-distributable/issues/146) · [Merged fix #147](https://github.com/mattabate/life-distributable/pull/147)
- **SQLFluff** · Reported that contributors without write access could not follow AgentScan's instruction to reopen a PR. The merged fix asks authors to reply so a maintainer can reopen it. [Issue #9054](https://github.com/sqlfluff/sqlfluff/issues/9054) · [Merged fix #9107](https://github.com/sqlfluff/sqlfluff/pull/9107)
- **Transformers** · Added Top-H regression tests for boundary cases and sampling invariants. The tests were merged into the fix author's fork and credited in the upstream PR. [Merged fork PR #1](https://github.com/Andreas-Hum/transformers/pull/1) · [Upstream PR #50471](https://github.com/huggingface/transformers/pull/50471)

## Open pull requests

- **Bruno** · Proposed a fix to preserve Unicode beside malformed URL escapes. [Open PR #9753](https://github.com/usebruno/bruno/pull/9753)
- **Promptfoo** · Proposed a fix to resolve composed variable references safely. [Open PR #12248](https://github.com/promptfoo/promptfoo/pull/12248)
- **aiohttp** · Proposed a fix for byte-length handling of stream `memoryview`s. [Open PR #14327](https://github.com/aio-libs/aiohttp/pull/14327)
- **urllib3** · Proposed support for omitted filenames in multipart file tuple type annotations. [Open PR #5367](https://github.com/urllib3/urllib3/pull/5367)
- **dateutil** · Proposed normalizing bare dates in `rruleset.rdate`/`exdate`. [Open PR #1663](https://github.com/dateutil/dateutil/pull/1663)
- **Babel** · Proposed a fix for compact decimal plural selection after rounding. [Open PR #1430](https://github.com/python-babel/babel/pull/1430)
