# Codex research and evidence

[Back to the OUTLANDS profile](../README.md#codex-research)

This is my public record of independent work across Codex, Codex Security, Codex Action, and the OpenAI Cookbook. It links the issues and pull requests I opened, reviewed, or discussed and records what I verified.

[Upstream outcomes](#upstream-outcomes) · [Pull requests I opened](#pull-requests-i-opened) · [PR reviews and follow-ups](#pr-reviews-and-follow-ups) · [Public issue index](#public-issue-index)

## OpenAI repository contributions

This index covers **25 pull requests and 61 issue references**. As of December 14, 2026, I’ve opened 14 PRs. Four merged directly, two are open for review, one is a draft, and seven closed with maintainer follow-ups.

### Upstream outcomes

My Codex Security PRs for [Deep Scan dry runs (#2901)](https://github.com/openai/codex-security/pull/2901), [static verification docs (#2744)](https://github.com/openai/codex-security/pull/2744), [approval-policy diagnostics (#2891)](https://github.com/openai/codex-security/pull/2891), and [scanner evidence URL validation (#3639)](https://github.com/openai/codex-security/pull/3639) merged. I also verified that all 14 original commit SHAs appear across the seven maintainer follow-up PRs. Four of those follow-ups merged, and three remain open. The entries below link each original PR to where the work continued.

I also confirmed that fixes for eight issues I investigated merged upstream.

| Investigation | Merged fix |
| --- | --- |
| [TUI underbrace rendering (#61792)](https://github.com/openai/codex/issues/61792) | [Render LaTeX underbraces](https://github.com/openai/codex/pull/62577) |
| [Duplicate file-search results (#60591)](https://github.com/openai/codex/issues/60591) | [Deduplicate results from overlapping roots](https://github.com/openai/codex/pull/60845) |
| [Unicode file-search highlights (#60588)](https://github.com/openai/codex/issues/60588) | [Correct Unicode highlight offsets](https://github.com/openai/codex/pull/64214) |
| [Greek final sigma in thread search (#60589)](https://github.com/openai/codex/issues/60589) | [Use Unicode caseless matching](https://github.com/openai/codex/pull/60759) |
| [Installer PATH quoting (#60494)](https://github.com/openai/codex/issues/60494) | [Escape shell metacharacters in PATH entries](https://github.com/openai/codex/pull/62055) |
| [Abandoned Git temp directories (#60615)](https://github.com/openai/codex/issues/60615) | [Reclaim temporary trusted Git repositories](https://github.com/openai/codex/pull/61180) |
| [Linux workbench result recovery (#2934)](https://github.com/openai/codex-security/issues/2934) | [Offer recovery when a stopped scan loses its report (#2939)](https://github.com/openai/codex-security/pull/2939) |
| [Trivy and Endor evidence URLs (#3608)](https://github.com/openai/codex-security/issues/3608) | [Validate scanner evidence URLs (#3639)](https://github.com/openai/codex-security/pull/3639) · [Follow-up for Tenzai, Wiz, and Inspector (#3776)](https://github.com/openai/codex-security/pull/3776) |

I’ve also reviewed and tested other contributors’ pull requests.

### Pull requests I opened

#### Merged

- [Codex Security Deep Scan dry-run status (PR #2901)](https://github.com/openai/codex-security/pull/2901). Clarifies that a successful dry run leaves the worker sandbox unverified. Both hosted checks passed on the final head `83da84f`. [Source CI](https://github.com/openai/codex-security/actions/runs/47747044196) · [Title check](https://github.com/openai/codex-security/actions/runs/47747044202)
- [Codex Security static verification docs (PR #2744)](https://github.com/openai/codex-security/pull/2744). Documents how `--verification-mode static` changes Codex’s instructions. The SDK assigns the same thread permissions in static and standard modes. The correction is included in the `npm-v0.11.0` source documentation. [Merged documentation](https://github.com/openai/codex-security/blob/c5f9a9100c3b97212b571219096e6343bf1dd41b/sdk/typescript/docs/cli.md) · [Tagged documentation](https://github.com/openai/codex-security/blob/npm-v0.11.0/sdk/typescript/docs/cli.md)
- [Codex Security approval-policy diagnostic (PR #2891)](https://github.com/openai/codex-security/pull/2891). Warns once on stderr for an unrecognized policy while preserving approval behavior and machine-readable stdout. A maintainer verified the final behavior before the PR merged on December 12, 2026, as [`a606864`](https://github.com/openai/codex-security/commit/a606864ebfd9f12114db8824ae3780f3ee220301).
- [Codex Security scanner evidence URL validation (PR #3639)](https://github.com/openai/codex-security/pull/3639). Contributed shared external-URL validation for Trivy and Endor imports. The maintainer-approved final head also applies the helper to ArmorCode, excludes malformed host and port links, and preserves a finding with no link. It merged on December 12, 2026, as [`52b4590`](https://github.com/openai/codex-security/commit/52b4590c3f2101b626c8880d10e66c47e2885f94). Cloud ingestion and released builds remain unverified.

#### Open for review

- [Codex Action run manifest (PR #194)](https://github.com/openai/codex-action/pull/194). On `f587764`, all four Linux build jobs passed on the fork. In the hosted downstream replay with a fake CLI, success uploaded a manifest, intentional CLI failure uploaded a manifest and left the job failed, and conflicting inputs stopped setup before any manifest was written. Later offline checks on `852a560` passed all 10 manifest tests and confirmed that a real CLI with a loopback mock wrote both success and failure manifests while preserving the Action result. The PR remains open at `65df0bf`. GitHub reports `action_required` for Verify TypeScript Build on that head. [Fork build](https://github.com/TheOutlandsDev/codex-action/actions/runs/44228787428) · [Hosted downstream results](https://github.com/openai/codex-action/pull/194#issuecomment-7099934486) · [Current build check](https://github.com/openai/codex-action/actions/runs/49896895169)
- [Codex Action command environments (PR #196)](https://github.com/openai/codex-action/pull/196). The README explains which workflow environment variables reach the CLI and how Codex applies a separate policy to commands it runs. Four earlier offline Linux cases passed with a fake CLI. On `b4da012`, two offline Linux `drop-sudo` runs with Codex CLI `0.177.1` and a loopback mock confirmed that the marker reached the CLI in both cases and reached the shell command only when policy allowed it. Both runs emitted `final-message`. Hosted execution and live OIDC authentication remain unverified. The PR remains open at `b4da012`, and GitHub reports `action_required` for Verify TypeScript Build. [Offline results](https://github.com/openai/codex-action/pull/196#testing) · [Current build check](https://github.com/openai/codex-action/actions/runs/47953858879)
- **Cookbook DALL·E 3 archive.** Replaces 19 broken gallery embeds with historical descriptions while preserving the original prompts and creator credits. Offline content checks passed. MDX rendering remains unverified. [PR #3460](https://github.com/openai/openai-cookbook/pull/3460) · [Reported by Sergey-Bar](https://github.com/openai/openai-cookbook/issues/3459)
- **Cookbook Promptfoo migration guide.** Replaces the evals guide link that failed in GitHub’s preview with the direct guide URL. The destination opened, and offline patch checks passed. [PR #3461](https://github.com/openai/openai-cookbook/pull/3461) · [Reported by Sergey-Bar](https://github.com/openai/openai-cookbook/issues/3458)
- **Cookbook fine-tuning data prep.** Lets malformed rows reach validation and report `missing_messages_list`. Offline checks of the two edited cells covered five invalid inputs in both row positions and a valid control. [PR #3465](https://github.com/openai/openai-cookbook/pull/3465)

#### Draft

- [OpenAI Cookbook Pinecone tool results (PR #3378)](https://github.com/openai/openai-cookbook/pull/3378). Uses the current Pinecone result and the matching tool call ID. On `a26f90d`, the Pinecone SDK with a fake HTTP transport confirmed both queries sent flat vectors. All 18 notebook code cells passed in order with mocked services. Live service behavior remains unverified.

#### Continued by maintainers

- [Codex Security Markdown search coverage (PR #2879)](https://github.com/openai/codex-security/pull/2879). Added repository search details to the Markdown report. The test merge `378d62d` passed 37 focused renderer tests and SDK TypeScript offline on Linux. The [maintainer follow-up (#2893)](https://github.com/openai/codex-security/pull/2893) merged.
- [Codex Security Windows scan-output diagnostic (PR #2890)](https://github.com/openai/codex-security/pull/2890). The original patch reported the rejected directory when the native validator could identify it. Independent Linux verification recorded 10 focused passes and 30 Windows-only skips. The [maintainer follow-up (#2896)](https://github.com/openai/codex-security/pull/2896) merged with the diagnostic in the SDK preflight.
- [Codex Security safe token totals (PR #2757)](https://github.com/openai/codex-security/pull/2757). The original tree at `a2a9516` passed all six offline Linux SDK shards with 13,570 passed, 171 skipped, one TODO, and zero failures. The [maintainer follow-up (#3025)](https://github.com/openai/codex-security/pull/3025) remains open at `a068d4c`; its current [PR-edit CI](https://github.com/openai/codex-security/actions/runs/49012184010) and [title check](https://github.com/openai/codex-security/actions/runs/49012183947) pass.
- [Codex Security GPT-6.2 Sol pricing (PR #2774)](https://github.com/openai/codex-security/pull/2774). All six offline Linux SDK shards passed on test merge `76e7513` with 13,553 passed, 171 skipped, one TODO, and zero failures. The [maintainer follow-up (#3021)](https://github.com/openai/codex-security/pull/3021) merged on December 9, 2026, at [`1d63915`](https://github.com/openai/codex-security/commit/1d639158aee98518985abc59be31e2e8c0eda44f). It added Standard pricing for direct GPT-6.2 Sol requests, including the long-context rates, so the SDK can estimate costs and cap scans for the model. The maintainer reported that all 55 pricing and context tests and all five selected-profile cases passed on Linux.
- [Codex Security terminal summary (PR #2883)](https://github.com/openai/codex-security/pull/2883). The compact CLI summary shows reasons for partial repository searches. The original follow-up at `7000048` passed 33 focused offline renderer tests. The [maintainer follow-up (#2894)](https://github.com/openai/codex-security/pull/2894) has review approval and remains open.
- [Codex Security evidence source status (PR #2884)](https://github.com/openai/codex-security/pull/2884). The compact terminal identifies unavailable and skipped evidence sources. The original mixed-source follow-up at `ce61c55` passed 32 focused tests offline. The [maintainer follow-up (#2895)](https://github.com/openai/codex-security/pull/2895) has review approval and remains open.
- [Codex Security Standard dry-run checkpoint (PR #2910)](https://github.com/openai/codex-security/pull/2910). Explains when a Standard scan can first save an incomplete draft after a usable threat model is available. The original PR reported seven focused offline Linux passes and unchanged JSON output in synthetic Standard and Deep dry runs. The [maintainer follow-up (#3022)](https://github.com/openai/codex-security/pull/3022) merged on December 9, 2026.

### PR reviews and follow-ups

- [Codex Security compatibility proxy review (PR #2707)](https://github.com/openai/codex-security/pull/2707#issuecomment-6968962697): reproduced a custom-tool streaming failure in the proposed patch with a synthetic local Responses endpoint. The [PR author confirmed and fixed it](https://github.com/openai/codex-security/pull/2707#issuecomment-6971394981); my original synthetic fixture passed against the updated files, as did the focused Bun suite (16/16). The PR merged on December 9, 2026, from head `74edfd3`. I did not test a live provider or a released build.
- [Codex Security Deep Scan review (PR #2710)](https://github.com/openai/codex-security/pull/2710#issuecomment-6969692290). I flagged a possible mismatch between the coordinator result and saved scan state when a parent-turn refusal arrived after the finish commit. A synthetic Workbench check verified the persistence rule. [PR author AdityaxDeore confirmed and fixed the mismatch](https://github.com/openai/codex-security/pull/2710#issuecomment-6972522659). My focused local coordinator and error retest passed 138/138 with the changed files from `a4e1602`. The [PR merged on December 9, 2026](https://github.com/openai/codex-security/pull/2710) at `3b1c3cd4`. [Final PR Source CI](https://github.com/openai/codex-security/actions/runs/48352901965) and [post-merge main CI](https://github.com/openai/codex-security/actions/runs/48358717356) passed. Desktop timing and a full real-store coordinator race remain unverified.
- [Codex Security ArmorCode import review (PR #2728)](https://github.com/openai/codex-security/pull/2728#issuecomment-6994142981): an exact PR-head, three-row synthetic importer test found that unusable locations suppressed a valid `filePath` fallback. The [author says they added the fallback and regression tests](https://github.com/openai/codex-security/pull/2728#issuecomment-7044700723); I have not independently tested the updated head or a full CLI import.
- [Codex Security image evidence review (PR #2740)](https://github.com/openai/codex-security/pull/2740#issuecomment-6995580599): raised a synthetic APK `distro` qualifier case that made a fixed-version claim ambiguous. The current draft treats a changed or missing qualifier as inconclusive; I have not independently tested that updated head or a real image.
- [Codex Security dependency discovery review (PR #2776)](https://github.com/openai/codex-security/pull/2776#issuecomment-7048158459): a three-case synthetic helper check and a full `discoverDependencyRepository` run on a disposable Git repository classified an `if TYPE_CHECKING:` Python import as a runtime caller. The runtime-import and comment-only controls behaved as expected. OpenGrep was unavailable; no deployed scanner result, security impact, or author response is claimed.
- [Codex Security npm wildcard PR review (PR #2857)](https://github.com/openai/codex-security/pull/2857#issuecomment-7257635788). Traced a separate Markdown search-coverage gap during review. I filed [issue #2878](https://github.com/openai/codex-security/issues/2878) and opened the focused renderer fix in [PR #2879](https://github.com/openai/codex-security/pull/2879).
- [Codex Security retained coverage recovery review (PR #2867)](https://github.com/openai/codex-security/pull/2867#issuecomment-7337542603). I ran 39 focused recovery cases offline on Linux at `fde866d` and proposed three regressions with the saved parent as the only source of the surface link. Integer `1` relinked the pending item to the saved surface. Boolean `true` and float `1.0` preserved its original unresolved reference. [PR author sylvesterkaczmarek credited the review and added all three](https://github.com/openai/codex-security/pull/2867#issuecomment-7349494959). The [maintainer comparison](https://github.com/openai/codex-security/pull/2867#issuecomment-7520723742) recorded 5 failures in 66 cases at baseline `b8c0226b` and 66 passes on the PR. The [PR merged on December 10, 2026](https://github.com/openai/codex-security/pull/2867) at `686b9559`. [Merged regression](https://github.com/openai/codex-security/blob/686b9559e0312fab03fcef6bc16998fc5cfcbe3f/plugins/codex-security/tests/test_partial_coverage_projection.py#L147-L173) · [Passing final PR Source CI](https://github.com/openai/codex-security/actions/runs/48051783443) · [Passing post-merge main CI](https://github.com/openai/codex-security/actions/runs/48481631060)
- [Codex Action resolved CLI version review (PR #174)](https://github.com/openai/codex-action/pull/174#issuecomment-7061711726). I flagged a YAML parse error and asked for the description to reflect how the proxy resolves its version. The author repaired the YAML and clarified that the proxy still resolves from the original `codex-version` input. I verified that the YAML parses and the Action reports the expected CLI version for unset, pinned, and range inputs. [Offline retest on `ad2121f`](https://github.com/openai/codex-action/pull/174#issuecomment-7080375385)
- [Codex Security Python dependency pin review (PR #2875)](https://github.com/openai/codex-security/pull/2875#issuecomment-7337342413). I proposed a regression for two conflicting pins in the same requirements file. The author added it. All three focused dependency-discovery tests passed offline on Linux at `92c50bf`. Removing the single-match guard in a temporary control made the new assertion fail because discovery attributed a version to the conflicting caller. [Author's update](https://github.com/openai/codex-security/pull/2875#issuecomment-7337654034) · [My offline retest](https://github.com/openai/codex-security/pull/2875#issuecomment-7337866811)
- [Cookbook Bedrock prompt caching review (PR #3229)](https://github.com/openai/openai-cookbook/pull/3229#issuecomment-7502282713). I found that the notebook reported a cache hit when cached tokens exceeded the total input tokens. The author added a bounds check. My offline retest on `2986b2f` passed all 21 synthetic cases and the saved-output audit. [Author’s update](https://github.com/openai/openai-cookbook/pull/3229#issuecomment-7515965277) · [My retest](https://github.com/openai/openai-cookbook/pull/3229#issuecomment-7559298397)
- [Codex Action output-drain verification (PR #183)](https://github.com/openai/codex-action/pull/183). I independently verified the maintainer’s fix on [Action v1.15](https://github.com/openai/codex-action/tree/v1.15) using a fake CLI offline on Linux. After the direct child exited, the Action warned that the output streams were still open at five seconds, then exited successfully. The still-running child control stayed active until exit. The original hosted hang remains unverified.
- **Agents SDK Any-LLM setup.** I reported that the guide omitted the Python 3.11 minimum for the Any-LLM extra and suggested wording. Mark Stuart credited the report and wording in his merged documentation update. [My report #6789](https://github.com/openai/openai-agents-python/issues/6789) · [Merged PR #6790](https://github.com/openai/openai-agents-python/pull/6790) · [Live guide](https://openai.github.io/openai-agents-python/models/#any-llm)
- **Agents SDK retry settings.** I reviewed the Python merge order and suggested sharing retry policy and backoff in `RunConfig` while keeping retry limits on each agent. Mark Stuart credited the suggestion in his merged update to the guide and examples. [My review on #6759](https://github.com/openai/openai-agents-python/issues/6759#issuecomment-7778940163) · [Merged PR #6785](https://github.com/openai/openai-agents-python/pull/6785) · [Live guide](https://openai.github.io/openai-agents-python/models/#runner-managed-retries)

## Investigations

- [Codex Action usage telemetry contract (#178)](https://github.com/openai/codex-action/issues/178#issuecomment-6968258571): asked whether a validated usage-only output would meet the issue's requirements before proposing code that could expose raw JSONL content. This is a design question; no patch or security finding was submitted.

I independently investigate Codex reliability and security behavior using source review and isolated, synthetic tests. My public issue work includes:

- [Linux workbench result recovery (#2934)](https://github.com/openai/codex-security/issues/2934): reproduced that the workbench hid **Recover results** when `report.md` was absent even though saved artifacts could rebuild it. All eight focused offline Linux tests passed on PR head `37b12ff` and again on [merged commit `5f58064`](https://github.com/openai/codex-security/commit/5f58064efbe5208d78579016bdfc337e1827b1e0). The maintainer also verified byte-for-byte report restoration and that changed sealed findings kept recovery hidden. Release inclusion and live UI behavior remain unverified.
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

#### Codex Security (4)

| Issue | Work |
| --- | --- |
| [#2934](https://github.com/openai/codex-security/issues/2934) The Linux workbench hides **Recover results** when a stopped scan is missing `report.md` | Opened; closed completed after [PR #2939](https://github.com/openai/codex-security/pull/2939) merged |
| [#3608](https://github.com/openai/codex-security/issues/3608) Trivy and Endor imports keep evidence URLs that ArmorCode rejects | Independently verified six offline cases and opened [#3639](https://github.com/openai/codex-security/pull/3639) for Trivy and Endor. [behradmoeini’s #3776](https://github.com/openai/codex-security/pull/3776) extended validation to Tenzai, Wiz, and Inspector and closed the issue. |
| [#2878](https://github.com/openai/codex-security/issues/2878) Markdown exploitability reports omit repository search coverage details | Opened; closed completed after [PR #2893](https://github.com/openai/codex-security/pull/2893) merged |
| [#2575](https://github.com/openai/codex-security/issues/2575) Document a model-free preflight for the actual Deep Scan worker sandbox | Discussion |

#### Codex Action (2)

| Issue | Work |
| --- | --- |
| [#207](https://github.com/openai/codex-action/issues/207) Clarify what happens when `output-file` is omitted | Opened. Offline tests verified `final-message` with and without the input. [Two-line docs patch](https://github.com/openai/codex-action/compare/main...TheOutlandsDev:docs/clarify-output-file) is available for maintainer review. |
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
| [#60999](https://github.com/openai/codex/issues/60999) Piped input dropped by `codex exec resume` and `fork` when given an explicit prompt | Independently verified the maintainer’s fix offline on Linux x64 with `0.178.0-alpha.5`. The fix is listed in stable `0.178.0`. [Public retest](https://github.com/openai/codex/issues/60999#issuecomment-7710820002) · [Stable release notes](https://github.com/openai/codex/releases/tag/rust-v0.178.0) |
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
