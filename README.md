# 0718lol

I build tools that make AI coding agents **cheaper, leaner and more honest** — and fix bugs upstream in the libraries they run on.

## ⭐ Featured

- **[tokenpenny](https://github.com/0718lol/tokenpenny)** · See where your AI coding agents' tokens and dollars actually go — by project, branch and PR, across Claude Code, Codex, Gemini CLI, OpenCode and DeepSeek Harness. 100% local, zero config: `npx tokenpenny`
- **[mcp-gate](https://github.com/0718lol/mcp-gate)** · Zero-trust local firewall, bidirectional secret redactor, tool-poisoning detector and flight recorder for AI Agents & MCP servers — single Rust binary.
- **[mcp-arena](https://github.com/0718lol/mcp-arena)** · Open-source AI Agent & MCP real-world eval engine with click-to-replay failure traces and live leaderboard.
- **[traceflight](https://github.com/0718lol/traceflight)** · Local-first AI Agent & MCP flight recorder, active runaway circuit breaker, SQLite FTS5 analytics and React/Tailwind studio (zero runtime deps).

## AI coding agent skills

- **[pr-test-receipt](https://github.com/0718lol/pr-test-receipt)** · Pre-PR verification skill that checks your Git diff, isolates committed `HEAD` when the working tree is dirty, catches `0`-test false passes, and outputs a paste-ready PR Test Receipt.
- **[skill-slim](https://github.com/0718lol/skill-slim)** · Usage-based health check and slim-down for AI coding agent skills, rules, and plugins across Claude Code, Codex, Gemini CLI, and Cursor.
- **[verify-engineering-work](https://github.com/0718lol/verify-engineering-work)** · Risk-aware reliability workflow for AI coding agents: evidence, precise edits, validation, and measurable evaluation.
- **[scout-before-build](https://github.com/0718lol/scout-before-build)** · Codex skill that scouts GitHub, product examples, and design references before building new projects.

## Apps

- **[morpho](https://github.com/0718lol/morpho)** · Local-first universal file converter for images, audio/video, documents, PDFs and OCR — Rust + Tauri desktop app & CLI.
- **[branchlens](https://github.com/0718lol/branchlens)** · Local-first multi-branch AI deep research canvas with deterministic verbatim citation provenance, PDF/arXiv import and Ollama/BYOK streaming.
- **[agent-hub](https://github.com/0718lol/agent-hub)** · IM-style multi-agent platform: chat with PM, frontend, backend, QA and DevOps agents to drive the whole dev workflow, with live preview, a DAG canvas and code review.
- **[personal-ai-os](https://github.com/0718lol/personal-ai-os)** · Local-first personal AI workspace for PDFs, notes, search, memory, tasks and lightweight agents.
- **[cfop-3d-classroom](https://github.com/0718lol/cfop-3d-classroom)** · Interactive 3D CFOP teaching app with 134 training cases, learning paths, timed exams, and persistent learner profiles (Node.js + JSON/Firestore).
- **[feedback-pipeline](https://github.com/0718lol/feedback-pipeline)** · Multi-platform user-feedback ingestion and LLM analysis pipeline. Every AI conclusion traces back to the original post.

## Open source contributions

- **Orca** · Fixed stale Git diffs after in-place edits preserving file size and mtime, mid-word apostrophes in task search, literal `+`/`,` keybinding parsing, CommonMark code fences in Telegram formatting, and empty CLI selector/condition flags. [PR #47639](https://github.com/stablyai/orca/pull/47639) · [PR #47614](https://github.com/stablyai/orca/pull/47614) · [PR #47710](https://github.com/stablyai/orca/pull/47710) · [PR #62875](https://github.com/stablyai/orca/pull/62875) · [PR #64107](https://github.com/stablyai/orca/pull/64107)
- **OpenAI Agents SDK** · Co-authored the `v0.26.1` fix for replaying Chat Completions handoffs with null reasoning content, and reported three additional streaming and strict-schema bugs fixed upstream. [Co-authored PR #6254](https://github.com/openai/openai-agents-python/pull/6254) · [Fixed PR #6251](https://github.com/openai/openai-agents-python/pull/6251) · [Fixed PR #6281](https://github.com/openai/openai-agents-python/pull/6281)
- **Babel** · Fixed compact decimal plural selection to use the rounded display value instead of the pre-rounding value. [Merged PR #1430](https://github.com/python-babel/babel/pull/1430) · [Issue #1429](https://github.com/python-babel/babel/issues/1429)
- **redis-py** · Fixed 1 ms float drift in datetime-to-millisecond expiry conversions. [Merged PR #4595](https://github.com/redis/redis-py/pull/4595)
- **FastGPT** · Fixed unmatched OpenSandbox file edits in the sandbox adapter, and reported dropped parallel tasks on stop. [Merged PR #8338](https://github.com/labring/FastGPT/pull/8338) · [Issue #8566](https://github.com/labring/FastGPT/issues/8566) · [Merged fix #8570](https://github.com/labring/FastGPT/pull/8570)
- **Dify** · Fixed Arabic and Lao date formatting by loading their locale data. [Merged PR #45571](https://github.com/langgenius/dify/pull/45571)
- **Shiping** · Added a single-instance lock to prevent config resets on relaunch and fixed floating toolbar placement and keyboard bounds near the menu bar. [Merged PR #151](https://github.com/ooboqoo/shiping/pull/151) · [Merged PR #155](https://github.com/ooboqoo/shiping/pull/155)
- **LangGraph** · Reported missing message IDs and split `(role, content)` tuples inside `Overwrite` on `DeltaChannels`. [Issue #9757](https://github.com/langchain-ai/langgraph/issues/9757) · [Merged fix #9772](https://github.com/langchain-ai/langgraph/pull/9772)
- **HAMi** · Documented global Helm settings and name overrides. [Merged PR #3208](https://github.com/Project-HAMi/HAMi/pull/3208)
- **life-distributable** · Reported that `lifectl obs --until YYYY-MM-DD` excluded observations from the named day. The maintainer fixed it and credited the report. [Issue #146](https://github.com/mattabate/life-distributable/issues/146) · [Merged fix #147](https://github.com/mattabate/life-distributable/pull/147)
- **SQLFluff** · Reported that contributors without write access could not follow AgentScan's instruction to reopen a PR. The merged fix asks authors to reply so a maintainer can reopen it. [Issue #9054](https://github.com/sqlfluff/sqlfluff/issues/9054) · [Merged fix #9107](https://github.com/sqlfluff/sqlfluff/pull/9107)
- **Transformers** · Added Top-H regression tests for boundary cases and sampling invariants. The tests were merged into the fix author's fork and credited in the upstream PR. [Merged fork PR #1](https://github.com/Andreas-Hum/transformers/pull/1) · [Upstream PR #50471](https://github.com/huggingface/transformers/pull/50471)

## Open pull requests

- **Pipelock** · Reject trailing newlines and Unicode digits in Python verifier RFC3339Nano timestamps while preserving caller error wrappers. [Open PR #2423](https://github.com/pipelab-org/pipelock/pull/2423)
- **OpenCode** · Rewrite wildcard service URLs to loopback in `cli-rs`. [Open PR #70649](https://github.com/anomalyco/opencode/pull/70649)
- **Hermes Agent** · Remind model on `pre_verify` intercept and carry forward `MEDIA` tags. [Open PR #169229](https://github.com/NousResearch/hermes-agent/pull/169229)
- **MCP TypeScript SDK** · Await async extension setup before negotiated connect. [Open PR #3315](https://github.com/modelcontextprotocol/typescript-sdk/pull/3315)
- **CrewAI** · Proposed fixes for fail-closed hook allowlist filters and Anthropic HTTP(S) `image_url` conversion. [Open PR #9672](https://github.com/crewAIInc/crewAI/pull/9672) · [Open PR #9678](https://github.com/crewAIInc/crewAI/pull/9678)
- **Dify** · Proposed resolving OpenAPI `$ref` and `allOf` schemas in custom tool parameters and bodies. [Open PR #46890](https://github.com/langgenius/dify/pull/46890)
- **Babel** · Proposed fixes for DST fold intervals and changed-plural fuzzy marking. [Open PR #1501](https://github.com/python-babel/babel/pull/1501) · [Open PR #1504](https://github.com/python-babel/babel/pull/1504)
- **Promptfoo** · Proposed a fix to resolve composed variable references safely. [Open PR #12248](https://github.com/promptfoo/promptfoo/pull/12248)
- **aiohttp** · Proposed a fix for byte-length handling of stream `memoryview`s. [Open PR #14327](https://github.com/aio-libs/aiohttp/pull/14327)
- **urllib3** · Proposed support for omitted filenames in multipart file tuple type annotations. [Open PR #5367](https://github.com/urllib3/urllib3/pull/5367)
- **dateutil** · Proposed normalizing bare dates in `rruleset.rdate`/`exdate`. [Open PR #1663](https://github.com/dateutil/dateutil/pull/1663)
