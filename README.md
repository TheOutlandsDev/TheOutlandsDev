<p align="center"><img src="assets/outlands-dev-lab-banner.jpg" alt="OUTLANDS Dev Lab. A netrunner stands at the foot of a red digital wall." width="100%"></p>

<p align="center">
  <a href="#selected-openai-contributions">OpenAI contributions</a> ·
  <a href="#outlands-dev-lab--one-engineering-ecosystem">The lab</a> ·
  <a href="#start-here">Start here</a> ·
  <a href="#codex-research">Codex research</a> ·
  <a href="#outlands-projects">Projects</a> ·
  <a href="#game-projects">Game hosting</a> ·
  <a href="#watch-outlands">Videos</a> ·
  <a href="#applications-and-tools">Apps and tools</a> ·
  <a href="#about-and-links">About</a>
</p>

# Connor O'Shea · OUTLANDS Dev Lab

Full-stack software engineer and U.S. Army veteran building practical applications, developer tools, AI-assisted workflows and self-hosted infrastructure. Independent OpenAI contributor. OUTLANDS Dev Lab is my personal engineering lab, where I design, test, operate and document original systems.

[Outlands Dev Lab website](https://theoutlandsdev.github.io/outlands/) · [Explore the OUTLANDS Blueprint](https://github.com/TheOutlandsDev/outlands-private-workspace-blueprint) · [Portfolio](https://theoutlandsdev.thatrobotguy.chatgpt.site) · [LinkedIn](https://www.linkedin.com/in/connor-o-shea-281173254/) · [YouTube](https://www.youtube.com/@TheOutlandsDev) · [Public project map](https://github.com/TheOutlandsDev/outlands-public-tools/blob/main/docs/PROJECT-MAP.md)

## Selected OpenAI contributions

- **Released · Codex Security 0.17.0 (#4255).** I authored a fix to preserve the scrolled Details viewport when delayed worker events arrive, with Michael D’Angelo as co-author of the final merged commit. [Merged PR](https://github.com/openai/codex-security/pull/4255) · [Commit](https://github.com/openai/codex-security/commit/46232456574ceaf6d387cc1f3163dc8e731e4bdf) · [Named release credit](https://github.com/openai/codex-security/releases/tag/npm-v0.17.0).

- **Released · Codex Security 0.14.0.** The [official release notes](https://github.com/openai/codex-security/releases/tag/npm-v0.14.0) credit @TheOutlandsDev for my [approval-policy diagnostic (#2891)](https://github.com/openai/codex-security/pull/2891) and [scanner evidence URL validation (#3639)](https://github.com/openai/codex-security/pull/3639).
- **Regression tests adopted · Codex Security.** I proposed three recovery test cases that Sylvester Kaczmarek added to his fix, released in v0.13.0. [PR author’s acknowledgment](https://github.com/openai/codex-security/pull/2867#issuecomment-7349494959) · [Tagged tests](https://github.com/openai/codex-security/blob/npm-v0.13.0/plugins/codex-security/tests/test_partial_coverage_projection.py#L147-L173)
- **Independently verified · Codex CLI.** I retested the maintainer’s piped-input fix on a Linux prerelease. The fix shipped in stable v0.178.0. [My retest](https://github.com/openai/codex/issues/60999#issuecomment-7710820002) · [Release notes](https://github.com/openai/codex/releases/tag/rust-v0.178.0)
- **Released · Codex Security 0.15.0.** I co-authored two CLI reporting fixes that explain incomplete repository searches and keep unresolved evidence failures visible. [#2894 merge](https://github.com/openai/codex-security/commit/55e6eac0c69da52a885ee2c740a56704c34ff9db) · [#2895 merge](https://github.com/openai/codex-security/commit/71f06bc75faffc492dd477e7750d430ea3ae760d) · [0.15.0 release](https://github.com/openai/codex-security/releases/tag/npm-v0.15.0)

- **Merged and credited · OpenAI Cookbook (#3603, #3605, #3610).** I proposed focused regressions for exact-limit Slack search pagination, late trace spans, and overlapping same-name tool-call attribution. The PR authors adopted those checks and credited my review before the changes merged. [#3603](https://github.com/openai/openai-cookbook/pull/3603#issuecomment-8020033315) · [#3605](https://github.com/openai/openai-cookbook/pull/3605#issuecomment-8020034766) · [#3610](https://github.com/openai/openai-cookbook/pull/3610#issuecomment-8042277934).
- **Merged and credited · Node Quickstart (#149) and Cookbook (#3714).** Justin Beckwith credited my review for spotting an unnecessary 30-second wait after completion and verifying longer Markdown fences with CRLF. The maintainer authored the merged regression tests. [Quickstart #149](https://github.com/openai/openai-quickstart-node/pull/149) · [Cookbook #3714](https://github.com/openai/openai-cookbook/pull/3714).

- **Merged and credited · OpenAI Cookbook (#3758, #3747).** Justin Beckwith credited my empty tool-result verification in the voice-evaluation fix and adopted my rejected-logger rollback regression for the Twilio translation demo. The maintainer authored both merged changes; my checks were offline. [Voice evaluation #3758](https://github.com/openai/openai-cookbook/pull/3758) · [Twilio rollback #3747](https://github.com/openai/openai-cookbook/pull/3747#issuecomment-8079862704).

[See all open, closed, and merged OpenAI work, with evidence and attribution](https://github.com/TheOutlandsDev/TheOutlandsDev/blob/main/docs/CODEX-RESEARCH.md#current-public-participation-index)

## OUTLANDS Dev Lab — one engineering ecosystem

OUTLANDS connects my work across software engineering, AI, private infrastructure, reliability and creative projects. I build systems on infrastructure I own, use games and fictional workloads to exercise real operational problems, and publish reusable source, examples and documentation rather than live private configurations.

### What is real, and what is research?

| Area | Evidence and current direction |
| --- | --- |
| **Self-hosted Linux / K3s lab** | A three-node Linux cluster has hosted SPT/Fika and DayZ workloads. Public hosting guides explain repeatable placement, persistent state, access and rollback. Cross-node availability and disaster recovery are separate validation goals; this is not a production HA claim. |
| **Developer workflows** | Code Atlas, the Android Dev Phone and Agent Workbench provide distinct developer interfaces. The workbench operates on project copies and produces reviewable patches; the completion relay is a mock-wake prototype. |
| **Full-stack applications** | Workfloor, Workflow Lab, Workflow Dashboard and Local Site Builder cover real application contracts using fictional records, local databases and reproducible demonstrations. |
| **Reusable tools and research** | Original tools, synthetic replays, model-evaluation fixtures and protocol code are published with their own test scope. Documented integrations are not assumed to be deployed. |

### Architecture and engineering feedback loop

This is the lab's **logical system map**, not a diagram of private network routes, credentials, machine identities or live services.

```mermaid
flowchart TD
    A["Private infrastructure<br/>Linux · K3s · authorized access"] --> B["Developer tools<br/>Dev Phone · Code Atlas · Agent Workbench"]
    A --> C["Workloads<br/>Apps · Game servers · Experiments"]
    C --> D["Reliability workflows<br/>Metrics · Tests · Backups · Recovery"]
    D --> B
    B -.-> E["Public reference systems<br/>Synthetic examples · Replays · Documentation"]
    D -.-> E
```

[Full project map](https://github.com/TheOutlandsDev/outlands-public-tools/blob/main/docs/PROJECT-MAP.md) · [Tool-to-system relationships](https://github.com/TheOutlandsDev/outlands-public-tools/blob/main/docs/TOOL-TO-SYSTEM-MAP.md) · [OpenAI contribution evidence](docs/CODEX-RESEARCH.md)

## Start here

| I want to… | Where to start |
| --- | --- |
| Explore original applications and developer tools | [Public Tools catalog](https://github.com/TheOutlandsDev/outlands-public-tools) · [Interface showcase](assets/SHOWCASE.md) |
| Build a private workspace | [Private Workspace Blueprint](https://github.com/TheOutlandsDev/outlands-private-workspace-blueprint/blob/main/docs/START-HERE.md) |
| Host co-op SPT/Fika or DayZ | [SPT/Fika on K3s](https://github.com/TheOutlandsDev/outlands-spt-k3s) · [DayZ on K3s](https://github.com/TheOutlandsDev/outlands-dayz-k3s) |
| Watch the games behind the engineering | [Our videos](#watch-outlands) · [TheOutlandsDev YouTube](https://www.youtube.com/@TheOutlandsDev) |
| Explore real upstream work | [OpenAI work index](docs/CODEX-RESEARCH.md#upstream-outcomes) · [Co-authored Codex Security SDK pricing fix](https://github.com/openai/codex-security/commit/1d639158aee98518985abc59be31e2e8c0eda44f) |

[Browse all public repositories](https://github.com/TheOutlandsDev?tab=repositories).

## Codex research

I contribute to OpenAI’s Codex projects through source review, isolated reproductions, regression tests, and upstream patches. The [contribution index](docs/CODEX-RESEARCH.md) tracks current outcomes and attribution.

| Selected work | What I did |
| --- | --- |
| [Deep Scan dry-run status (#2901)](https://github.com/openai/codex-security/pull/2901) | **Merged.** Clarified that a successful dry run leaves the worker sandbox unverified. The final head passed hosted CI. |
| [Static verification docs (#2744)](https://github.com/openai/codex-security/pull/2744) | **Merged.** Clarified what static verification changes and which thread permissions the SDK uses. The `npm-v0.11.0` source docs include the correction. [Tagged documentation](https://github.com/openai/codex-security/blob/npm-v0.11.0/sdk/typescript/docs/cli.md) |
| [Approval-policy diagnostic (#2891)](https://github.com/openai/codex-security/pull/2891) | **Merged.** Added a one-time stderr warning for unrecognized scan approval policies while preserving approval behavior and machine-readable stdout. A maintainer verified the behavior before merge. |
| [Trivy and Endor evidence URLs (#3639)](https://github.com/openai/codex-security/pull/3639) | **Merged.** Contributed shared external-URL validation for scanner imports. The maintainer-approved final head excludes malformed Trivy and Endor links, applies the same check to ArmorCode, and preserves findings with no link. I did not independently test live Cloud ingestion or the published v0.14.0 package. |
| [Linux workbench recovery (#2934)](https://github.com/openai/codex-security/issues/2934) | **[Merged maintainer fix (#2939)](https://github.com/openai/codex-security/pull/2939).** Reproduced the hidden **Recover results** path and independently passed eight focused Linux recovery tests. The maintainer verified byte-for-byte report restoration and the tampered-findings control before merge. |
| [GPT-6.2 Sol pricing (#3021)](https://github.com/openai/codex-security/pull/3021) | **Merged maintainer follow-up.** My [original contribution (#2774)](https://github.com/openai/codex-security/pull/2774) added published Standard pricing and regression coverage; the maintainer's merged change enabled SDK cost estimates and capped scans. |
| [Standard dry-run checkpoint (#3022)](https://github.com/openai/codex-security/pull/3022) | **Merged maintainer follow-up.** Continued my [original #2910](https://github.com/openai/codex-security/pull/2910), clarifying when a Standard scan first saves an incomplete draft. |
| [Markdown search coverage (#2893)](https://github.com/openai/codex-security/pull/2893) | **Merged maintainer follow-up.** Added repository search details to the report and incorporated both original commits from [#2879](https://github.com/openai/codex-security/pull/2879). |
| [Windows scan-output diagnostics (#2896)](https://github.com/openai/codex-security/pull/2896) | **Merged SDK follow-up.** Names the file blocking creation of the output directory, continuing my [original #2890](https://github.com/openai/codex-security/pull/2890) and Linux verification. |
| [Safe token totals (#3974)](https://github.com/openai/codex-security/pull/3974) | **Merged independent contributor fix.** I proposed overflow checks in [#2757](https://github.com/openai/codex-security/pull/2757) and [verified six focused Linux cases](https://github.com/openai/codex-security/pull/3025#issuecomment-7626311453) on the broader follow-up, which closed unmerged. TangoEnSkai authored the narrower merged fix. |

### Completed upstream review outcomes

- **Merged · Cookbook #3684.** I proposed a sparse-score regression for the image-evaluation CSV and summary. The author incorporated that case into the merged tests. [My review](https://github.com/openai/openai-cookbook/pull/3684#issuecomment-8079371132) · [Merged change](https://github.com/openai/openai-cookbook/pull/3684/files)
- **Merged maintainer follow-up · Cookbook #3623.** Justin Beckwith referenced my closed, unmerged Promptfoo link correction in his replacement migration, which removed the old relative link. [Merged replacement](https://github.com/openai/openai-cookbook/pull/3623)
- I verified the five-second output-drain timeout after the direct child exits using a fake CLI offline on Linux. [Action v1.15](https://github.com/openai/codex-action/tree/v1.15) · [Maintainer fix (#183)](https://github.com/openai/codex-action/pull/183)

The [OpenAI work index](docs/CODEX-RESEARCH.md) links to test evidence and [verified upstream outcomes](docs/CODEX-RESEARCH.md#upstream-outcomes).

## OUTLANDS projects

### Infrastructure, access and AI-assisted development

| Project | What it does | Source / evidence |
| --- | --- | --- |
| **Private Workspace Blueprint** | A public learning guide for a private app hub, owner/reader boundaries, state and recovery. | [Start here](https://github.com/TheOutlandsDev/outlands-private-workspace-blueprint/blob/main/docs/START-HERE.md) |
| **Resource Pool Control Plane** | Synthetic capacity admission, leases and maintenance drain. | [Seeded replay](https://github.com/TheOutlandsDev/resource-pool-control-plane) |
| **Container Resource Governor** | Portable CPU-priority policy demonstration using a simulated clock and adapter. | [Run the replay](https://github.com/TheOutlandsDev/container-resource-governor) |
| **Agent Workbench** | Local browser workspace, bounded project copies, explicit configuration and patch review. | [Source and setup](https://github.com/TheOutlandsDev/outlands-agent-workbench) |
| **Dev Phone** | Android development console and Outlands-branded interface; see the project’s version-specific acceptance and rollback records. | [Project](https://github.com/TheOutlandsDev/outlands-dev-phone) · [Screenshots](https://github.com/TheOutlandsDev/outlands-dev-phone/blob/main/docs/OUTLANDS-SCREENSHOTS.md) |
| **Code Atlas** | VS Code project maps, source browsing and syntax/validation navigation. | [Source and setup](https://github.com/TheOutlandsDev/code-atlas) · [Native Linux evidence](https://github.com/TheOutlandsDev/code-atlas/blob/main/docs/native-acceptance.md) |
| **Codex Completion Relay** | Independent completion-event and mock-wake research; no native Dot delivery claimed. | [Prototype and limits](https://github.com/TheOutlandsDev/codex-completion-relay) |
| **OUTLANDS Protocol** | Rust account-state, consensus, storage and peer-session research; no deployed network or production wallet. | [Implementation and validation scope](https://github.com/TheOutlandsDev/outlands-protocol) |

### Reliability, model evaluation and evidence

These are small, inspectable tools and reproducible examples, not claims that all components run together in production.

| Focus | Projects |
| --- | --- |
| **Data integrity and recovery** | [SQLite Backup/Restore](https://github.com/TheOutlandsDev/sqlite-backup-restore-replay) · [Service Backup Coverage](https://github.com/TheOutlandsDev/service-backup-coverage-replay) · [Pi Archive Receipt](https://github.com/TheOutlandsDev/pi-archive-receipt) |
| **Observability and incident records** | [Service Telemetry Privacy](https://github.com/TheOutlandsDev/service-telemetry-privacy-replay) · [Incident Ledger](https://github.com/TheOutlandsDev/steven-incident-ledger) |
| **Review and change evidence** | [Source Export Gate](https://github.com/TheOutlandsDev/source-export-gate) · [Coding Jobs Receipt](https://github.com/TheOutlandsDev/coding-jobs-receipt-replay) |
| **AI/model research and educational tools** | [Retrieval Quality Evaluator](https://github.com/TheOutlandsDev/retrieval-quality-evaluator) · [GGUF Metadata Replay](https://github.com/TheOutlandsDev/gguf-metadata-replay) · [Learning System Explorer](https://github.com/TheOutlandsDev/learning-system-explorer) |

## Game projects

Game hosting is one of the ways I test real systems: deployment, mod compatibility, updates, player state, performance, and recovery. Public code and reference guides are separate from private live configurations. Each project requires the appropriate authorized game and third-party dependencies.

### Host and play

| Project | What it does | Source / guide |
| --- | --- | --- |
| **OUTLANDS SPT** | Co-op Tarkov against AI with matching Client and SelfHost setup, mods and update helpers. | [Compatibility and setup](https://github.com/TheOutlandsDev/outlands-spt-modpack) · [K3s hosting guide](https://github.com/TheOutlandsDev/outlands-spt-k3s) |
| **DayZ on K3s** | Single-writer dedicated-server hosting with persistence, route and recovery boundaries. | [Hosting guide](https://github.com/TheOutlandsDev/outlands-dayz-k3s) |
| **OUTLANDS BO2** | Private multiplayer, native bots, progression and container-hosting documentation. | [Project guide](https://github.com/TheOutlandsDev/outlands-bo2-mod) |
| **GAMMA Clear Sky Warfare** | Optional campaign additions, separate experimental co-op launcher and Story workshop. | [Choose a test track](https://github.com/TheOutlandsDev/gamma-clearsky-warfare) |
| **HOOD Mods** | Original GDScript modules for shops, jobs and neighborhoods; Steam Workshop releases. | [Source](https://github.com/TheOutlandsDev/hood-mods) · [Workshop collection](https://steamcommunity.com/sharedfiles/filedetails/?id=3854084744) |
| **IW4x Bot Warfare Extras** | Original bot presets and a local learning-file trainer for a pinned baseline. | [Setup and commands](https://github.com/TheOutlandsDev/iw4x-bot-warfare-extras) |
| **State of Decay 2 QOL** | Experimental setup recipes for first-person play, storage and recruitment; gameplay checks remain version-specific. | [Setup and limits](https://github.com/TheOutlandsDev/outlands-state-of-decay-2-qol) |
| **OUTLANDS Game Tools** | Diagnostic applications, save utilities, original SPT modules and synthetic examples. | [Choose a tool](https://github.com/TheOutlandsDev/outlands-game-tools) |
| **OUTLANDS WoW** | Source and operations kit for rebuilding Living Azeroth, not an active server claim. | [Source kit](https://github.com/TheOutlandsDev/outlands-wow) |
| **Over The Top: WWI Server Manager** | Dedicated-server lifecycle, health checks, campaign checkpoint and recovery tools. | [Manager source](https://github.com/TheOutlandsDev/outlands-ott-wwi-server-manager) |

### Watch OUTLANDS

[**TheOutlandsDev on YouTube**](https://www.youtube.com/@TheOutlandsDev) — cinematic, voice-chat-free SPT co-op gameplay, highlights, and setup guides. See the mods and self-hosted systems behind the footage in our [SPT project](https://github.com/TheOutlandsDev/outlands-spt-modpack).

| Full raids | Sniper highlights | Close-quarters firefights |
| :---: | :---: | :---: |
| [![Woods raid screenshot](https://raw.githubusercontent.com/TheOutlandsDev/outlands-spt-modpack/main/videos/media/raid-09.jpg)](https://www.youtube.com/playlist?list=PLegkel_OBITA) | [![Woods thermal gameplay screenshot](https://raw.githubusercontent.com/TheOutlandsDev/outlands-spt-modpack/main/videos/media/raid-10.jpg)](https://www.youtube.com/playlist?list=PLE20A7szbYjk) | [![Reserve gameplay screenshot](https://raw.githubusercontent.com/TheOutlandsDev/outlands-spt-modpack/main/videos/media/raid-12.jpg)](https://www.youtube.com/playlist?list=PLS41kVi9mYbg) |

- [Woods — featured gameplay](https://youtu.be/UAT6SpR1Ag0)
- [Windows Client + SelfHost setup guide (public package 0.5.14)](https://youtu.be/1yRBzH8Gy5M). Check the [current setup and versions](https://github.com/TheOutlandsDev/outlands-spt-modpack) before installing.
- [Browse episodes by map and original raid series](https://github.com/TheOutlandsDev/outlands-spt-modpack/blob/main/videos/README.md)

Follow the channel for new gameplay and project walkthroughs. Joining the maintained private server requires approval; public repositories and videos do not grant access.

## Applications and tools

### Try an application

| Project | What it does | Explore |
| --- | --- | --- |
| **Workfloor** | Manufacturing and SQL reporting workbench using entirely invented records. Trace overdue orders, check join inflation and verify restore receipts. | [Source and setup](https://github.com/TheOutlandsDev/workfloor) · [Browser demo](https://theoutlandsdev.thatrobotguy.chatgpt.site/demos/workfloor/) |
| **Workflow Lab** | Synthetic React/TypeScript, API and relational database workflows; draft estimates, revisions, conflict and failure handling. | [Source and learning exercise](https://github.com/TheOutlandsDev/workflow-lab) |
| **Workflow Dashboard** | Local task dashboard using a Python API, SQLite and browser UI; fictional replay. | [Source and replay](https://github.com/TheOutlandsDev/workflow-dashboard) |
| **Code Atlas** | Visual source and project navigation for VS Code, with native Linux and separate fictional UI evidence. | [Browser demo](https://theoutlandsdev.thatrobotguy.chatgpt.site/demos/code-atlas/) · [Verified source and setup](https://github.com/TheOutlandsDev/code-atlas) |
| **Local Site Builder** | Local block editor, explicit draft/publish and backup/restore workflows. | [Maintained application](https://github.com/TheOutlandsDev/outlands-public-tools/tree/main/tools/local-site-builder) · [Standalone history](https://github.com/TheOutlandsDev/outlands-local-site-builder) |
| **Portfolio Builder** | Builds offline HTML, PDF and checked evidence ZIP from structured project records. | [Maintained application](https://github.com/TheOutlandsDev/outlands-public-tools/tree/main/tools/portfolio-builder) · [Standalone history](https://github.com/TheOutlandsDev/outlands-portfolio-builder) |

### Public tools and worked examples

The [OUTLANDS Public Tools collection](https://github.com/TheOutlandsDev/outlands-public-tools) brings together reusable tools, applications, installable components and reproducible workshops. The [76-tool install bundle](https://github.com/TheOutlandsDev/outlands-public-tools/blob/main/integrations/public-tools-bundle-76/START-HERE.md) includes selectable Python tools and published component contracts. Each tool has its own validation boundary.

| What you want to do | Start here |
| --- | --- |
| Browse tools | [Catalog](https://theoutlandsdev.github.io/outlands-public-tools/) · [Source catalog](https://github.com/TheOutlandsDev/outlands-public-tools/blob/main/catalog/generated/INDEX.md) |
| Review source, compare revisions or work through SQL examples | [Developer Workspace and SQL Report Workbench](https://github.com/TheOutlandsDev/outlands-public-tools/blob/main/docs/START-HERE.md) |
| Inspect fictional resource telemetry | [Resource Monitor demo](https://theoutlandsdev.thatrobotguy.chatgpt.site/demos/resource-monitor/) · [Actual interface screenshots and limits](assets/SHOWCASE.md) |
| Learn from demonstrations rather than production data | [Public workshops](https://github.com/TheOutlandsDev/outlands-public-tools/tree/main/workshops) · [Worked examples](https://github.com/TheOutlandsDev/outlands-public-tools/tree/main/methodology/worked-examples) |

[Application downloads and validation notes](docs/APPLICATION-NOTES.md) · [Full project map](https://github.com/TheOutlandsDev/outlands-public-tools/blob/main/docs/PROJECT-MAP.md).

## About and links

I'm Connor O'Shea, a full-stack software engineer and U.S. Army veteran with experience in medical-device manufacturing, workflow engineering and debugging. OUTLANDS Dev Lab is where I apply that background to independent software, AI-assisted development, operational engineering and creative projects. My aim is to make systems reliable, understandable and useful to the people who run them.

- **Code and evidence:** [GitHub](https://github.com/TheOutlandsDev?tab=repositories) · [Project map](https://github.com/TheOutlandsDev/outlands-public-tools/blob/main/docs/PROJECT-MAP.md) · [Interface demos](assets/SHOWCASE.md)
- **Portfolio and career:** [Portfolio](https://theoutlandsdev.thatrobotguy.chatgpt.site) · [LinkedIn](https://www.linkedin.com/in/connor-o-shea-281173254/) · [Featured case studies](https://www.linkedin.com/in/connor-o-shea-281173254/details/featured/)
- **Community and creative work:** [YouTube](https://www.youtube.com/@TheOutlandsDev) · [HOOD Workshop collection](https://steamcommunity.com/sharedfiles/filedetails/?id=3854084744) · [Bugcrowd](https://bugcrowd.com/h/therobotguy)

For a bug, setup question or idea, open an issue in the relevant project and include a version, expected behavior and small reproducible example. Private environments, live credentials and personal or employer data stay separate from public examples.

<sub>Original work is developed with AI assistance. Each repository documents its own license, upstream credits and validation scope.</sub>
