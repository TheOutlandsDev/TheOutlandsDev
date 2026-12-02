# Codex research and evidence

[Back to the OUTLANDS profile](../README.md#codex-research)

This is my public record of independent work across Codex, Codex Security, and Codex Action. It links the issues and pull requests I opened, reviewed, or discussed and records what I verified.

[Upstream outcomes](#upstream-outcomes) · [Pull requests I opened](#pull-requests-i-opened) · [PR reviews and follow-ups](#pr-reviews-and-follow-ups) · [Public issue index](#public-issue-index)

## OpenAI repository contributions

This index covers **20 pull requests and 58 issues**. As of December 2, 2026, I’ve opened 12 PRs. One has merged, ten are open for review, and one is a draft.

### Upstream outcomes

My [static verification documentation PR](https://github.com/openai/codex-security/pull/2744) merged in Codex Security. I also confirmed that fixes for six issues I investigated merged upstream.

| Investigation | Merged fix |
| --- | --- |
| [TUI underbrace rendering (#61792)](https://github.com/openai/codex/issues/61792) | [Render LaTeX underbraces](https://github.com/openai/codex/pull/62577) |
| [Duplicate file-search results (#60591)](https://github.com/openai/codex/issues/60591) | [Deduplicate results from overlapping roots](https://github.com/openai/codex/pull/60845) |
| [Unicode file-search highlights (#60588)](https://github.com/openai/codex/issues/60588) | [Correct Unicode highlight offsets](https://github.com/openai/codex/pull/64214) |
| [Greek final sigma in thread search (#60589)](https://github.com/openai/codex/issues/60589) | [Use Unicode caseless matching](https://github.com/openai/codex/pull/60759) |
| [Installer PATH quoting (#60494)](https://github.com/openai/codex/issues/60494) | [Escape shell metacharacters in PATH entries](https://github.com/openai/codex/pull/62055) |
| [Abandoned Git temp directories (#60615)](https://github.com/openai/codex/issues/60615) | [Reclaim temporary trusted Git repositories](https://github.com/openai/codex/pull/61180) |

I’ve also reviewed and tested other contributors’ pull requests.

### Pull requests I opened

- [Codex Security static verification docs (PR #2744)](https://github.com/openai/codex-security/pull/2744). Merged after maintainer approval. The documentation clarifies that `--verification-mode static` changes Codex’s instructions. The SDK assigns the same thread permissions in static and standard modes.
- [Codex Security safe token totals (PR #2757)](https://github.com/openai/codex-security/pull/2757). Open. The tree at `a2a9516` passed all six offline Linux SDK shards with 13,570 passed, 171 skipped, one TODO, and zero failures. Upstream hosted workflows were awaiting approval at the November 30 check.
- [Codex Action run manifest (PR #194)](https://github.com/openai/codex-action/pull/194). Open. The optional manifest passed four Linux jobs on the fork and a [GitHub-hosted composite Action check](https://github.com/TheOutlandsDev/codex-action/actions/runs/44437763378) with synthetic success and failure cases. Those tests covered Linux without a real model call.
- [Codex Security GPT-6.2 Sol pricing (PR #2774)](https://github.com/openai/codex-security/pull/2774). Open for review. All six offline Linux SDK shards passed on test merge `76e7513` with 13,553 passed, 171 skipped, one TODO, and zero failures.
- [Codex Security Markdown search coverage (PR #2879)](https://github.com/openai/codex-security/pull/2879). Open for review. A repository-only synthetic export displayed the detail under **Search coverage records** and kept **Report limitations** separate. A test-only follow-up makes the regression independent of heading wording and level. The test merge `378d62d` passed 37 focused renderer tests and SDK TypeScript offline on Linux.
- [Codex Security terminal summary (PR #2883)](https://github.com/openai/codex-security/pull/2883). Open for review. The compact CLI summary shows reasons recorded in partial repository searches and preserves the existing `Gap:` line for an identical report limitation. The original regressions reproduced the missing output on `4370dd37a527`. The follow-up at `7000048` passed all 33 focused renderer tests offline and keeps routine match counts out of partial-search diagnostics.
- [Codex Security evidence source status (PR #2884)](https://github.com/openai/codex-security/pull/2884). Open for review. The compact terminal identifies unavailable and skipped evidence sources. The mixed-source follow-up at `ce61c55` passed 32 focused tests offline. Both local merge orders with #2883 produced the same tree, which passed 35 focused tests offline.

- [Codex Action command environments (PR #196)](https://github.com/openai/codex-action/pull/196). Open for review. The README explains which environment values reach the CLI and how Codex applies a separate policy to commands it runs. Four offline Linux cases passed with a fake CLI. The full privileged launch and hosted Actions remain unverified.
- [Codex Security Windows scan-output diagnostic (PR #2890)](https://github.com/openai/codex-security/pull/2890). Draft. Shows the rejected directory when the native validator can identify it. Independent Linux verification recorded 10 focused passes and 30 Windows-only skips. Native Windows linking, addon loading, and runtime behavior remain unverified.
- [Codex Security approval-policy diagnostic (PR #2891)](https://github.com/openai/codex-security/pull/2891). Open for review. Warns about an unrecognized effective approval policy while preserving approval behavior. All 150 focused tests ran offline on Linux. Full SDK suite coverage remains unverified.
- [Codex Security Deep Scan dry-run status (PR #2901)](https://github.com/openai/codex-security/pull/2901). Open for review. Clarifies that a successful dry run leaves the worker sandbox unverified. The PR reports 104 focused offline Linux passes and unchanged JSON in synthetic Standard and Deep dry runs. Worker sandbox enforcement was outside the test scope.
- [Codex Security Standard dry-run checkpoint (PR #2910)](https://github.com/openai/codex-security/pull/2910). Open for review. Explains when a Standard scan can first save an incomplete draft after a usable threat model is available. The PR reports seven focused CLI dry-run passes offline on Linux and byte-for-byte JSON parity in synthetic Standard and Deep dry runs.

### PR reviews and follow-ups

- [Codex Security compatibility proxy review (PR #2707)](https://github.com/openai/codex-security/pull/2707#issuecomment-6968962697): reproduced a custom-tool streaming failure in the proposed patch with a synthetic local Responses endpoint. The [PR author confirmed and fixed it](https://github.com/openai/codex-security/pull/2707#issuecomment-6971394981); my original synthetic fixture passed against the updated files, as did the focused Bun suite (16/16). The PR remains open; I did not test a live provider or a released build.
- [Codex Security Deep Scan review (PR #2710)](https://github.com/openai/codex-security/pull/2710#issuecomment-6969692290): identified a local-versus-persisted terminal-state mismatch when a parent-turn refusal arrives after finish commits. The [PR author confirmed and patched it](https://github.com/openai/codex-security/pull/2710#issuecomment-6972522659). A synthetic real-Workbench check established the persistence rule, and focused local coordinator/error tests with the updated PR files passed 138/138. The PR remains open; Desktop timing and a full real-store coordinator race remain unverified.
- [Codex Security ArmorCode import review (PR #2728)](https://github.com/openai/codex-security/pull/2728#issuecomment-6994142981): an exact PR-head, three-row synthetic importer test found that unusable locations suppressed a valid `filePath` fallback. The [author says they added the fallback and regression tests](https://github.com/openai/codex-security/pull/2728#issuecomment-7044700723); I have not independently tested the updated head or a full CLI import.
- [Codex Security image evidence review (PR #2740)](https://github.com/openai/codex-security/pull/2740#issuecomment-6995580599): raised a synthetic APK `distro` qualifier case that made a fixed-version claim ambiguous. The current draft treats a changed or missing qualifier as inconclusive; I have not independently tested that updated head or a real image.
- [Codex Security dependency discovery review (PR #2776)](https://github.com/openai/codex-security/pull/2776#issuecomment-7048158459): a three-case synthetic helper check and a full `discoverDependencyRepository` run on a disposable Git repository classified an `if TYPE_CHECKING:` Python import as a runtime caller. The runtime-import and comment-only controls behaved as expected. OpenGrep was unavailable; no deployed scanner result, security impact, or author response is claimed.
- [Codex Security npm wildcard PR review (PR #2857)](https://github.com/openai/codex-security/pull/2857#issuecomment-7257635788). Traced a separate Markdown search-coverage gap during review. I filed [issue #2878](https://github.com/openai/codex-security/issues/2878) and opened the focused renderer fix in [PR #2879](https://github.com/openai/codex-security/pull/2879).
- [Codex Action resolved CLI version review (PR #174)](https://github.com/openai/codex-action/pull/174#issuecomment-7061711726). I flagged a YAML parse error and asked for the description to reflect how the proxy resolves its version. The author repaired the YAML and clarified that the proxy still resolves from the original `codex-version` input. I verified that the YAML parses and the Action reports the expected CLI version for unset, pinned, and range inputs. [Offline retest on `ad2121f`](https://github.com/openai/codex-action/pull/174#issuecomment-7080375385)
- [Codex Security Python dependency pin review (PR #2875)](https://github.com/openai/codex-security/pull/2875#issuecomment-7337342413). I proposed a regression for two conflicting pins in the same requirements file. The author added it. All three focused dependency-discovery tests passed offline on Linux at `92c50bf`. Removing the single-match guard in a temporary control made the new assertion fail because discovery attributed a version to the conflicting caller. [Author's update](https://github.com/openai/codex-security/pull/2875#issuecomment-7337654034) · [My offline retest](https://github.com/openai/codex-security/pull/2875#issuecomment-7337866811)

## Investigations

- [Codex Action usage telemetry contract (#178)](https://github.com/openai/codex-action/issues/178#issuecomment-6968258571): asked whether a validated usage-only output would meet the issue's requirements before proposing code that could expose raw JSONL content. This is a design question; no patch or security finding was submitted.

I independently investigate Codex reliability and security behavior using source review and isolated, synthetic tests. My public issue work includes:

- [Guardian policy refresh diagnostics (#64736)](https://github.com/openai/codex/issues/64736). The existing integration test on `acd1a379` confirmed a generic host-facing error when a thread rejected a refresh. Both focused tests passed offline with a local diagnostics patch based on `bda8fc3c`. In the invalid-fallback case, the identified thread retained its previous policy and revision. In the suspended-refresh case, the error identified only the rejecting thread while the other thread applied the update. The evidence covers the core API on Linux.
- [Git-backed plugin refresh latency (#58885)](https://github.com/openai/codex/issues/58885): measured the delay and compared a local Linux candidate fix with unpatched current main.
- [Loaded-thread MCP endpoint retention (#58060)](https://github.com/openai/codex/issues/58060): reproduced stale and missing `codex_tui` registrations in offline Codex 0.167.0 tests, with explicit recovery limits.
- [CLA workflow pagination (#58461)](https://github.com/openai/codex/issues/58461): documented contributors missed beyond the first 100 PR commits and shared tested reference-fix guidance.
- [Plugin refresh cleanup (#55068)](https://github.com/openai/codex/issues/55068): added independent reproductions for duplicate refresh work and app-server shutdown behavior.
- [Loaded-thread sandbox override (#59730)](https://github.com/openai/codex/issues/59730): reproduced on Codex 0.167.0 that a same-server resume ignores an override while a fresh-server resume applies it; no sandbox bypass was demonstrated.
- [AgentPlugin hook loading (#59516)](https://github.com/openai/codex/issues/59516): reproduced missing declared hooks and tested a local candidate fix through synthetic installation, discovery, and hook execution. Another contributor [reproduced the root-hook gap on 0.170.0](https://github.com/openai/codex/issues/59516#issuecomment-7017784558); the issue remains open.
- [Marketplace removal visibility (#59689)](https://github.com/openai/codex/issues/59689): reproduced a plugin disappearing from the list while its synthetic skill remained active, and tested recovery and an install/removal race in a local candidate fix.
- **Thread and command lifecycle:** [cold pagination (#60529)](https://github.com/openai/codex/issues/60529#issuecomment-6779929404): tested tied-timestamp and partial-index cases; [missing app-server command events (#60470)](https://github.com/openai/codex/issues/60470#issuecomment-6784343061): reproduced model-visible output without command notifications on official Linux 0.167.1.
- **CLI input and startup cleanup:** [comma-named image paths (#60587)](https://github.com/openai/codex/issues/60587#issuecomment-6784707188): confirmed an existing PNG was omitted while Codex exited 0; [Git temporary directories (#60615)](https://github.com/openai/codex/issues/60615#issuecomment-6785215617): confirmed one survived SIGTERM and a successful restart. Both used network-disabled synthetic Linux controls.
- **Review and marketplace configuration:** [branch/tag review base (#60919)](https://github.com/openai/codex/issues/60919#issuecomment-6811094704): `--base main` selected a same-named tag; [inline marketplace entries (#60940)](https://github.com/openai/codex/issues/60940#issuecomment-6811088519): adding one marketplace removed another configuration entry. Both were reproduced on official Linux 0.167.1 with synthetic controls, and private candidate fixes were tested locally. No security impact was demonstrated.
- **CLI configuration:** [local marketplace `#` paths (#60896)](https://github.com/openai/codex/issues/60896#issuecomment-6811318196): an explicit local path registered its sibling; [MCP same-name re-add (#60927)](https://github.com/openai/codex/issues/60927#issuecomment-6811437468): a repeat add removed `enabled = false` and two timeouts. Both reproduced on official Linux 0.167.1 with isolated synthetic configuration; a private candidate fix was tested for #60896 only. No security impact was demonstrated.
- **File-search API reliability:** [Unicode highlight offsets (#60588)](https://github.com/openai/codex/issues/60588#issuecomment-6785662704): incorrect indices after combining marks and ZWJ emoji; [overlapping-root duplicates (#60591)](https://github.com/openai/codex/issues/60591#issuecomment-6785874541): 50 result rows held only 25 distinct files and omitted five valid matches. Both used synthetic files with official Linux 0.167.1 app-server; GUI rendering and session-based search were not tested.
- **Thread search:** [Greek final sigma occurrences (#60589)](https://github.com/openai/codex/issues/60589#issuecomment-6787044063): reproduced an exact-substring miss through the official Linux 0.167.1 app-server with synthetic text and tested a private candidate fix locally.
- **Additional CLI/MCP reliability checks:** [oversized MCP replies (#60383)](https://github.com/openai/codex/issues/60383#issuecomment-6756989945), [headless elicitation reporting (#60400)](https://github.com/openai/codex/issues/60400#issuecomment-6766198171), and [installer PATH quoting (#60494)](https://github.com/openai/codex/issues/60494#issuecomment-6757620856), each reproduced with synthetic local controls and stated limits.
- **Remote compaction diagnostics:** [proxy-dropped trigger context (#62177)](https://github.com/openai/codex/issues/62177#issuecomment-6981024676): an official Linux 0.168.0 synthetic relay reproduced the count-only failure; a private candidate added type-only context and a hint in focused Rust and app-server checks. This experimental-path diagnostic is not a bounty finding, and no live provider or Desktop run was tested.

- **TUI prompt rendering:** [shell-prompt tildes (#62296)](https://github.com/openai/codex/issues/62296#issuecomment-6992608280): observed Markdown strikethrough styling in a pinned current-main component test and tested a private alternative renderer. An [OpenAI maintainer closed the issue as not planned](https://github.com/openai/codex/issues/62296#issuecomment-7000672420), describing the behavior as expected GFM and recommending fenced code blocks. I did not independently validate the released Linux TUI.

- **Apply-patch preview parity:** [repeated-CR line endings (#62327)](https://github.com/openai/codex/issues/62327#issuecomment-6994807913): reproduced the reported parser-level mismatch in an isolated source copy and tested a private single-normalization candidate (68 unit, 28 existing integration, and seven new integration tests passed). The live TUI preview, released binary, and full downstream runtime remain unverified.

- **TUI math design:** [underbrace annotations (#61792)](https://github.com/openai/codex/issues/61792#issuecomment-6936878768): a focused offline renderer test confirmed the missing display path in a local checkout; I proposed a bounded terminal layout. An [OpenAI maintainer closed the issue as completed](https://github.com/openai/codex/issues/61792#issuecomment-7019901846), and [the renderer change merged upstream](https://github.com/openai/codex/pull/62577).

### Other tracked issue outcomes

| Issue | What the research covered | Status |
| --- | --- | --- |
| [#60529](https://github.com/openai/codex/issues/60529) | Cold descending thread pagination skipped synthetic rollouts sharing a file timestamp. | **Current status unknown:** our November 12 check recorded `closed/completed`, but the issue now returns 404, so I cannot verify its present state or why it is unavailable. |
| [#61271](https://github.com/openai/codex/issues/61271) | A failed `codex exec -o` run left an empty output file. | Closed, `not_planned`; a maintainer said early file binding is intentional. |
| [#62296](https://github.com/openai/codex/issues/62296) | Literal shell-prompt tildes appeared with Markdown strikethrough styling. | Closed, `not_planned`; maintainer said this is expected GFM behavior and recommended fenced code blocks. |

### Public issue index

Each entry links to the public discussion. I opened the items marked **Opened**.

#### Codex Security (2)

| Issue | Work |
| --- | --- |
| [#2878](https://github.com/openai/codex-security/issues/2878) Markdown exploitability reports omit repository search coverage details | Opened |
| [#2575](https://github.com/openai/codex-security/issues/2575) Document a model-free preflight for the actual Deep Scan worker sandbox | Discussion |

#### Codex Action (1)

| Issue | Work |
| --- | --- |
| [#178](https://github.com/openai/codex-action/issues/178) Expose trustworthy raw JSONL telemetry from Codex Exec Action | Discussion |

#### Codex (55)

| Issue | Work |
| --- | --- |
| [#64736](https://github.com/openai/codex/issues/64736) Identify rejecting threads in Guardian policy refresh errors | Opened |
| [#59689](https://github.com/openai/codex/issues/59689) Removing a local marketplace hides an installed plugin while its skill remains active | Opened |
| [#58885](https://github.com/openai/codex/issues/58885) Git-backed plugin source clone can hold up later local plugin refresh without a timeout | Opened |
| [#58461](https://github.com/openai/codex/issues/58461) CLA workflow ignores contributors beyond the first 100 PR commits | Opened |
| [#58338](https://github.com/openai/codex/issues/58338) MCP reload leaves an in-flight model resource read bound to a disabled server | Opened |
| [#58214](https://github.com/openai/codex/issues/58214) Exec-policy approval response can persist a prefix different from the offered amendment | Opened |
| [#62327](https://github.com/openai/codex/issues/62327) apply_patch: streaming preview shows a different old line than the applied patch for `\r\r\n` line endings | Discussion |
| [#62296](https://github.com/openai/codex/issues/62296) Codex CLI renders text between two shell-prompt tildes as multiline strikethrough | Discussion |
| [#62177](https://github.com/openai/codex/issues/62177) [Enhancement] Remote compaction v2 error should surface when a proxy/relay dropped the compaction trigger | Discussion |
| [#61792](https://github.com/openai/codex/issues/61792) [TUI math] Support underbrace annotations in display formulas | Discussion |
| [#61441](https://github.com/openai/codex/issues/61441) gitDiffToRemote fails on an unpushed topic branch when the remote default branch contains a slash | Discussion |
| [#61439](https://github.com/openai/codex/issues/61439) Standalone installer ignores ZDOTDIR and leaves codex off PATH in new Zsh sessions | Discussion |
| [#61436](https://github.com/openai/codex/issues/61436) Default skill installation strips executable bits and breaks the curated Playwright launcher | Discussion |
| [#61435](https://github.com/openai/codex/issues/61435) Importing an MCP server erases unrelated comments and disabled settings from the project config | Discussion |
| [#61431](https://github.com/openai/codex/issues/61431) apply_patch drops the executable bit when moving a script | Discussion |
| [#61271](https://github.com/openai/codex/issues/61271) codex exec --output-last-message leaves an empty file behind when the run fails (0.168.0) | Discussion |
| [#61078](https://github.com/openai/codex/issues/61078) Queue pagination can skip pending submissions after an earlier item is removed | Discussion |
| [#61075](https://github.com/openai/codex/issues/61075) Concurrent app-server config writes can both accept the same expected version | Discussion |
| [#61073](https://github.com/openai/codex/issues/61073) TypeScript SDK reuses item IDs across turns on the same thread | Discussion |
| [#61072](https://github.com/openai/codex/issues/61072) Local plugin search misses canonically equivalent accented display names | Discussion |
| [#61068](https://github.com/openai/codex/issues/61068) Generated TypeScript UserInput requires a defaulted text_elements field | Discussion |
| [#61067](https://github.com/openai/codex/issues/61067) App-server misclassifies unknown methods and malformed parameters as invalid requests | Discussion |
| [#61066](https://github.com/openai/codex/issues/61066) thread/list searchTerm misses a newly restored rollout until an unfiltered list repairs the index | Discussion |
| [#61065](https://github.com/openai/codex/issues/61065) thread/search created_at pagination skips or repeats threads created in the same second | Discussion |
| [#61035](https://github.com/openai/codex/issues/61035) codex exec resume silently ignores an explicit ID when --last is also supplied | Discussion |
| [#61029](https://github.com/openai/codex/issues/61029) Cannot assign a newly started empty thread to a project | Discussion |
| [#61023](https://github.com/openai/codex/issues/61023) Fuzzy search session can complete before its final results notification | Discussion |
| [#61013](https://github.com/openai/codex/issues/61013) codex exec resume starts a new thread when the session name is not found | Discussion |
| [#60999](https://github.com/openai/codex/issues/60999) codex exec resume and fork silently drop piped stdin when given a prompt | Discussion |
| [#60967](https://github.com/openai/codex/issues/60967) gitDiffToRemote inherits display settings that make patches non-applicable | Discussion |
| [#60965](https://github.com/openai/codex/issues/60965) gitDiffToRemote returns a non-applicable patch for tracked binary changes | Discussion |
| [#60940](https://github.com/openai/codex/issues/60940) Adding a marketplace discards other entries in a TOML inline table | Discussion |
| [#60927](https://github.com/openai/codex/issues/60927) Re-adding an MCP server silently resets its existing settings | Discussion |
| [#60919](https://github.com/openai/codex/issues/60919) Review --base selects a same-named tag instead of the branch | Discussion |
| [#60913](https://github.com/openai/codex/issues/60913) fs/readDirectory silently omits dangling symbolic links | Discussion |
| [#60903](https://github.com/openai/codex/issues/60903) Marketplace upgrade --json omits results when a batch partially fails | Discussion |
| [#60896](https://github.com/openai/codex/issues/60896) Local marketplace paths containing # are parsed as Git refs | Discussion |
| [#60885](https://github.com/openai/codex/issues/60885) codex mcp get prints an invalid remove command for names starting with a hyphen | Discussion |
| [#60615](https://github.com/openai/codex/issues/60615) app-server leaks ~/.codex/.tmp/git-* temp dirs when terminated during the startup plugin-marketplace check | Discussion |
| [#60592](https://github.com/openai/codex/issues/60592) App-server: archiving a paginated thread makes its saved timeline unreadable, including realtime transcripts | Discussion |
| [#60591](https://github.com/openai/codex/issues/60591) App-server fuzzy file search duplicates overlapping-root matches and drops valid results at the limit | Discussion |
| [#60589](https://github.com/openai/codex/issues/60589) App-server: thread/searchOccurrences misses an exact Σ substring at the end of a Greek word | Discussion |
| [#60588](https://github.com/openai/codex/issues/60588) File search highlights the wrong characters after combining accents or ZWJ emoji | Discussion |
| [#60587](https://github.com/openai/codex/issues/60587) CLI / TypeScript SDK: image paths containing commas are split into separate attachments | Discussion |
| [#60529](https://github.com/openai/codex/issues/60529#issuecomment-6779929404) Cold thread pagination with tied rollout timestamps | Recorded discussion. The issue is currently unavailable. |
| [#60494](https://github.com/openai/codex/issues/60494) Shell installer: literal $ in CODEX_INSTALL_DIR corrupts generated profile PATH | Discussion |
| [#60470](https://github.com/openai/codex/issues/60470) app-server: a unified-exec command classified as sandbox-denied at startup gets no item/started or item/completed | Discussion |
| [#60400](https://github.com/openai/codex/issues/60400) `codex exec`: MCP server elicitations are silently not accepted; the turn ends with exit code 0 and no event in `--json` | Discussion |
| [#60383](https://github.com/openai/codex/issues/60383) Stdio MCP replies over 16 MiB get silently dropped, MCP App requests hang until the 300s timeout | Discussion |
| [#59730](https://github.com/openai/codex/issues/59730) app-server: thread/resume on an already-loaded thread silently ignores sandbox/approval overrides | Discussion |
| [#59516](https://github.com/openai/codex/issues/59516) Codex CLI 0.166 does not honor plugins bundled hooks declared in AgentPlugin manifest form | Discussion |
| [#59405](https://github.com/openai/codex/issues/59405) [macOS CLI] Read-only help initializes writable PATH aliases before parsing | Discussion |
| [#58060](https://github.com/openai/codex/issues/58060) Existing session retains dead codex_tui loopback endpoint while fresh sessions work (0.165.0) | Discussion |
| [#55068](https://github.com/openai/codex/issues/55068) Plugin refresh error leaves orphaned marketplace-plugin-source clones and .tmp/git-* dirs (second unawaited refresh wave) | Discussion |
| [#34321](https://github.com/openai/codex/issues/34321) codex plugin list reports installed, enabled for a plugin whose plugins/cache payload is missing, and the model sees none of its skills | Discussion |

I document what each test proves and route validated security vulnerabilities through [OpenAI's private Bugcrowd program](https://bugcrowd.com/engagements/openai).
