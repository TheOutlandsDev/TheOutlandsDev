<p align="center"><img src="assets/outlands-dev-lab-banner.jpg" alt="OUTLANDS Dev Lab. A netrunner stands at the foot of a red digital wall." width="100%"></p>

<p align="center">
  <a href="#selected-openai-contributions">OpenAI contributions</a> ·
  <a href="#outlands-dev-lab--one-engineering-ecosystem">System map</a> ·
  <a href="#codex-research">Codex research</a> ·
  <a href="#outlands-projects">OUTLANDS projects</a> ·
  <a href="#game-projects">Game projects</a> ·
  <a href="#applications-and-tools">Applications and tools</a> ·
  <a href="#about-and-links">About</a>
</p>

# Connor O'Shea · OUTLANDS Dev Lab

Software engineer building a connected ecosystem of AI-assisted development, reliable applications, and distributed infrastructure. Independent OpenAI contributor and U.S. Army veteran.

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

OUTLANDS is my independent engineering lab for building reliable, AI-assisted software on infrastructure I own. Its projects explore the full development and operations lifecycle: distributed infrastructure, developer access, AI-assisted coding, applications, observability, testing and recovery.

I develop the components separately so their interfaces, failure modes and validation evidence can be understood and reused. Working applications, portable replays, and research prototypes have different levels of maturity; the common architecture is a direction, not a claim that every repository is already deployed or integrated.

### How the pieces fit together

The map below shows the **conceptual architecture and engineering feedback loop**, not the current live deployment or verified runtime connections.

```mermaid
flowchart TD
    A["Infrastructure and access<br/>Linux nodes · K3s direction · private workspace"] -.-> B["Developer workflow<br/>Dev Phone · Code Atlas · Agent Workbench"]
    B -.-> C["Applications and workloads<br/>Workflow Lab · Workfloor · public tools · games"]
    C -.-> D["Reliability and evidence<br/>telemetry · tests · backup and recovery"]
    D -.-> B
    E["Foundational research<br/>Rust protocol · resource-control models"] -.-> A
    D -.-> F["Upstream contributions<br/>reproducible OpenAI reports and fixes"]
```

| Layer | Representative components | Engineering focus |
| --- | --- | --- |
| Infrastructure and resource management | [Private Workspace Blueprint](https://github.com/TheOutlandsDev/outlands-private-workspace-blueprint), [Resource Pool Control Plane](https://github.com/TheOutlandsDev/resource-pool-control-plane), [Container Resource Governor](https://github.com/TheOutlandsDev/container-resource-governor) | Private access, workload admission, resource limits and maintenance drain; reference implementations and replays. |
| Developer access and AI workflows | [Dev Phone](https://github.com/TheOutlandsDev/outlands-dev-phone), [Code Atlas](https://github.com/TheOutlandsDev/code-atlas), [Agent Workbench](https://github.com/TheOutlandsDev/outlands-agent-workbench), [Codex Completion Relay](https://github.com/TheOutlandsDev/codex-completion-relay) | Local and remote development, source navigation, reviewable changes, and completion-event research. The relay demonstrates a mock wake, not native Dot delivery. |
| Applications and reusable tools | [Workflow Lab](https://github.com/TheOutlandsDev/workflow-lab), [Workflow Dashboard](https://github.com/TheOutlandsDev/workflow-dashboard), [Workfloor](https://github.com/TheOutlandsDev/workfloor), [Public Tools](https://github.com/TheOutlandsDev/outlands-public-tools) | Full-stack workflows, SQL/reporting, application state, reusable tools and explicit data contracts. |
| Reliability and evidence | [Incident Ledger](https://github.com/TheOutlandsDev/steven-incident-ledger), [SQLite backup and restore](https://github.com/TheOutlandsDev/sqlite-backup-restore-replay), [Telemetry privacy replay](https://github.com/TheOutlandsDev/service-telemetry-privacy-replay), [Source Export Gate](https://github.com/TheOutlandsDev/source-export-gate) | Reproducible evidence, failure handling, safe exports, and recovery checks. |
| Foundational research | [OUTLANDS Protocol](https://github.com/TheOutlandsDev/outlands-protocol), [Learning System Explorer](https://github.com/TheOutlandsDev/learning-system-explorer) | Rust state transitions, consensus, storage and peer-session research; tools to explore systems and their relationships. |
| Operational workloads | [Game Tools](https://github.com/TheOutlandsDev/outlands-game-tools), [Game projects](#game-projects) | Deployment, compatibility, server management, monitoring and recovery using practical workloads. |

### Distributed systems and operational engineering

The [Blueprint Start Here index](https://github.com/TheOutlandsDev/outlands-private-workspace-blueprint/blob/main/docs/START-HERE.md#learn-the-k3s-setup) introduces a fictional three-node fleet. The [SPT and Fika guide](https://github.com/TheOutlandsDev/outlands-spt-k3s) and [DayZ guide](https://github.com/TheOutlandsDev/outlands-dayz-k3s) show two workload placement, persistence, and recovery patterns on K3s.

The next validation targets are concurrent workloads, namespace and resource isolation, recovery from node or service loss, and measurable workload behavior under contention. A small self-hosted lab is a useful environment to study these patterns; it is not equivalent to production multi-tenant cloud scale or a high-availability SaaS deployment.

For examples of the evidence methodology, [Workflow Lab](https://github.com/TheOutlandsDev/workflow-lab) has a connected browser → API → disposable PostgreSQL replay, and [Resource Pool Control Plane](https://github.com/TheOutlandsDev/resource-pool-control-plane) demonstrates synthetic capacity admission and maintenance drain. Each project's validation record defines the actual tested scope.

[Explore the full project map](https://github.com/TheOutlandsDev/outlands-public-tools/blob/main/docs/PROJECT-MAP.md) · [Tool-to-system relationships](https://github.com/TheOutlandsDev/outlands-public-tools/blob/main/docs/TOOL-TO-SYSTEM-MAP.md) · [OpenAI contribution evidence](docs/CODEX-RESEARCH.md)

## Start here

- **Open-source contributions:** [OpenAI work index](docs/CODEX-RESEARCH.md#upstream-outcomes) · [Co-authored Codex Security SDK pricing fix](https://github.com/openai/codex-security/commit/1d639158aee98518985abc59be31e2e8c0eda44f)
- **Build or try infrastructure:** [Blueprint Start Here](https://github.com/TheOutlandsDev/outlands-private-workspace-blueprint/blob/main/docs/START-HERE.md) · [Agent Workbench](https://github.com/TheOutlandsDev/outlands-agent-workbench)
- **Apps and developer tools:** [Workfloor](https://github.com/TheOutlandsDev/workfloor) · [Public Tools catalog](https://theoutlandsdev.github.io/outlands-public-tools/)
- **Games and modding:** [Game projects and setup guides](#game-projects)

[Browse the project map](https://github.com/TheOutlandsDev/outlands-public-tools/blob/main/docs/PROJECT-MAP.md) or [see all public repositories](https://github.com/TheOutlandsDev?tab=repositories).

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

These projects cover self-hosting, local AI development, mobile development, and protocol engineering. Each project links to its setup or research evidence.

| Project | What it does | Start here |
| --- | --- | --- |
| **Private Workspace Blueprint** | Shows how to assemble a private app hub with Homepage, Docker, and Tailscale. Runnable examples cover owner and reader roles, state, recovery, and OIDC with a fake provider. | [Build guide](https://github.com/TheOutlandsDev/outlands-private-workspace-blueprint) |
| **Container Resource Governor** | Replays a container CPU policy that raises priority for active workloads, lowers it after an idle cooldown, and protects workloads when telemetry is stale or missing. The demo uses fictional activity. | [Run the replay](https://github.com/TheOutlandsDev/container-resource-governor) |
| **Agent Workbench** | Provides a browser workspace for running an opted-in local coding workflow against a project copy, inspecting the diff, and downloading a patch for review. | [Invented demo and setup](https://github.com/TheOutlandsDev/outlands-agent-workbench) |
| **Dev Phone** | Documents an Android development console that runs small programs locally and connects to an existing development PC. Includes acceptance evidence from one evaluated phone. | [Source and method](https://github.com/TheOutlandsDev/outlands-dev-phone) |
| **OUTLANDS Protocol** | An original Rust reference implementation for studying account transitions, consensus, storage, and peer sessions. Published as research source. | [Component map and checks](https://github.com/TheOutlandsDev/outlands-protocol) |

## Game projects

I build game systems, modding tools, and server recovery workflows. The project guides explain the required game versions, third-party dependencies, and which workflows have been tested.

### Mods and player setups

| Project | What it does | Start here |
| --- | --- | --- |
| **OUTLANDS SPT** | Provides matching Client and SelfHost setup, update helpers, and headless diagnostics for a compatible SPT installation. | [Compatibility and setup](https://github.com/TheOutlandsDev/outlands-spt-modpack) |
| **OUTLANDS BO2** | Adds private multiplayer setup, native bots, and progression features, with platform-specific validation. | [Project guide](https://github.com/TheOutlandsDev/outlands-bo2-mod) |
| **GAMMA Clear Sky Warfare** | Adds campaign presets and optional addons, with a separate experimental co-op launcher and Story workshop. | [Choose a test track](https://github.com/TheOutlandsDev/gamma-clearsky-warfare) |
| **IW4x Bot Warfare Extras** | Adds bot behaviors and presets along with a local learning-file trainer. | [Setup and commands](https://github.com/TheOutlandsDev/iw4x-bot-warfare-extras) |
| **State of Decay 2 QOL** | Collects experimental setup recipes for first-person play, storage, recruitment, and other quality-of-life changes. | [Setup and compatibility](https://github.com/TheOutlandsDev/outlands-state-of-decay-2-qol) |

### Game operations and reusable tools

| Project | What it does | Start here |
| --- | --- | --- |
| **OUTLANDS Game Tools** | Collects diagnostics, save utilities, and original SPT modules. The fictional LTX example can be run without a game installed. | [Choose a tool](https://github.com/TheOutlandsDev/outlands-game-tools) |
| **OUTLANDS WoW** | Preserves gameplay modules, database changes, and an operations kit for rebuilding the Living Azeroth server. Includes isolated reconstruction and recovery evidence. | [Source kit and rebuild path](https://github.com/TheOutlandsDev/outlands-wow) |
| **Over The Top: WWI Server Manager** | Provides dedicated-server lifecycle controls, campaign checkpoints, health checks, and recovery and rollback tools. | [Manager source and guide](https://github.com/TheOutlandsDev/outlands-ott-wwi-server-manager) |

## Applications and tools

### Try an application

| Project | What it does | Try it |
| --- | --- | --- |
| **Workfloor** | Reviews overdue work orders, shows the source records behind a report, and checks for inflated SQL counts. The demo uses invented manufacturing records. | [Browser demo](https://theoutlandsdev.thatrobotguy.chatgpt.site/demos/workfloor/) · [Source and setup](https://github.com/TheOutlandsDev/workfloor) |
| **Code Atlas** | Maps selected project folders and opens source in read-only VS Code tabs. The project includes native Linux validation. | [Browser demo](https://theoutlandsdev.thatrobotguy.chatgpt.site/demos/code-atlas/) · [Source and setup](https://github.com/TheOutlandsDev/code-atlas) |
| **Local Site Builder** | Builds a small website locally with a browser editor, separate draft and published content, and verified backup and restore. | [Maintained application](https://github.com/TheOutlandsDev/outlands-public-tools/tree/main/tools/local-site-builder) · [Standalone source and history](https://github.com/TheOutlandsDev/outlands-local-site-builder) |
| **Portfolio Builder** | Turns structured project records into a portfolio PDF, offline HTML index, and evidence package. | [Maintained application](https://github.com/TheOutlandsDev/outlands-public-tools/tree/main/tools/portfolio-builder) · [Standalone source and history](https://github.com/TheOutlandsDev/outlands-portfolio-builder) |

### Find a tool or worked example

| I want to… | Where to start |
| --- | --- |
| Browse reusable Python tools and complete local applications | [Browse the live tool catalog](https://theoutlandsdev.github.io/outlands-public-tools/) · [OUTLANDS Public Tools](https://github.com/TheOutlandsDev/outlands-public-tools) · [Complete tool catalog](https://github.com/TheOutlandsDev/outlands-public-tools/blob/main/catalog/generated/INDEX.md) |
| Validate source, compare revisions, or run a reporting exercise | [Developer Workspace and SQL Report Workbench guide](https://github.com/TheOutlandsDev/outlands-public-tools/blob/main/docs/START-HERE.md) |
| See a local dashboard with invented CPU, memory, and network data | [Resource Monitor browser demo](https://theoutlandsdev.thatrobotguy.chatgpt.site/demos/resource-monitor/) |
| Prepare a bounded source export with file selection and hash evidence | [Source Export Gate](https://github.com/TheOutlandsDev/source-export-gate) |
| Verify that a backup restores the records you expect | [SQLite Backup and Restore Replay](https://github.com/TheOutlandsDev/sqlite-backup-restore-replay) |
| Follow short, reproducible examples across categories | [Public tool workshops](https://github.com/TheOutlandsDev/outlands-public-tools/tree/main/workshops) · [Worked methods](https://github.com/TheOutlandsDev/outlands-public-tools/tree/main/methodology/worked-examples) |

[See the application download references, platform checks, and case notes](docs/APPLICATION-NOTES.md).

## About and links

I'm Connor O'Shea, a **software developer and U.S. Army veteran with hands-on medical-device manufacturing experience**. My manufacturing background keeps me focused on clear workflows, reliable records, and making tools usable by the next person.

<p align="center">
  <a href="https://theoutlandsdev.thatrobotguy.chatgpt.site">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/connor-o-shea-281173254/">LinkedIn</a> ·
  <a href="https://bugcrowd.com/h/therobotguy">Bugcrowd</a> ·
  <a href="https://www.youtube.com/@TheOutlandsDev">YouTube</a> ·
  <a href="https://www.linkedin.com/in/connor-o-shea-281173254/details/featured/">Case studies</a> ·
  <a href="https://github.com/TheOutlandsDev/TheOutlandsDev/blob/main/assets/SHOWCASE.md">Interface demos</a>
</p>

[Browse the project map](https://github.com/TheOutlandsDev/outlands-public-tools/blob/main/docs/PROJECT-MAP.md) for relationships between repositories. For a setup question, bug, or idea, open an issue in the relevant project with the version and a small example.

<sub>Original work is developed with AI assistance. Each repository documents its own license, upstream credits and validation scope.</sub>
