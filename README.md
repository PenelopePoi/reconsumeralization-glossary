# The Reconsumeralization Master Glossary

A unified reference for David ("reconsumeralization") and collaborators covering the internal project lexicon, the Git/GitHub workflow vocabulary, and the broader canon of internet, chat, Usenet, IRC, BBS, sysadmin, security, and business acronyms.

## How to use this doc

This glossary serves three roles simultaneously. It is an **onboarding document** for anyone joining Reconsumeralization LLC projects, a **personal cheat sheet** for fast lookup during work sessions, and a **publishable artifact** suitable for a README, docs site, or Notion page.

Entries follow a consistent format: **TERM** — expansion or canonical meaning — a short explanation with usage context where useful. For Git commands the command syntax appears in backticks. For slash commands the exact invocation is shown. Where a term has multiple valid meanings (PR, OP, TOFU, IaaS vs. IaC) both senses are listed. Cross-references use "see also" inline.

Within each top-level section, entries are alphabetized. Use the table of contents below to jump directly to a section. For deep background on the historical terminology, see the Further Reading section at the bottom.

## Table of contents

1. [Project lexicon](#1-project-lexicon) — internal frameworks, products, entities
2. [Skill ecosystem](#2-skill-ecosystem) — the eight domain suites plus standalone
3. [Git and GitHub workflow](#3-git-and-github-workflow) — concepts, commands, slash commands, conventions
4. [Usenet, IRC, and BBS canon](#4-usenet-irc-and-bbs-canon) — historical chat, newsgroups, sysop culture
5. [Modern chat and internet shorthand](#5-modern-chat-and-internet-shorthand) — contemporary abbreviations
6. [Sysadmin, reliability, and security](#6-sysadmin-reliability-and-security) — ops, incident response, infosec
7. [Business and tech shorthand](#7-business-and-tech-shorthand) — go-to-market, finance, product
8. [Compliance and regulatory](#8-compliance-and-regulatory) — Guardian AI and adjacent frameworks
9. [Further reading](#9-further-reading)

---

## 1. Project lexicon

**AURALITY** — digital audio workstation and music production platform — Alex's in-progress DAW product. Positioned as a creative counterpart to the technical portfolio and a likely integration target for XELA's audio branding workflows.

**AXIOM OS** — Claude Code agent framework — David's structural substrate for defining, running, and composing Claude Code agents. Hosts the skill ecosystem produced by SKILL FORGE and enforces the IPC Wrapper Protocol at the boundary between agents and external tools.

**CVE-2025-8901** — Chromium Skia + ANGLE vulnerability — a David-reported issue in the Chromium graphics stack currently in dispute with Google's Vulnerability Reward Program and the Big Sleep automated review pipeline. Referenced internally whenever graphics-pipeline security posture, VRP triage disputes, or AI-assisted vulnerability review come up.

**FILEFLEX ENTERPRISE** — secure remote file access platform from QNext Corp — the underlying platform on which Guardian AI is built. Provides the data-plane plumbing; Guardian AI supplies the compliance and AI governance wrapper on top.

**GUARDIAN AI** — AI security and compliance product for credit unions — built on QNext Corp's FileFlex Enterprise. Acts as a compliance wrapper covering **FFIEC**, the **Colorado AI Act**, and the **Treasury AI Risk Framework**, targeting NCUA-regulated institutions. See also the Compliance and regulatory section.

**HCFE-SHIELD** — dual-use cancer research and biodefense platform — approximately **4,581 lines** across **8 Python modules**. The name encodes its dual-use posture: defensive biology research on one side, biodefense threat modeling on the other, under a shared codebase.

**IPC WRAPPER PROTOCOL (v1.1)** — inter-process communication wrapper spec — the contract used across AXIOM OS agents and SKILL FORGE bundles to normalize how skills talk to hosts and to each other. Version 1.1 is the current stable revision.

**LINKEDOUT** — LinkedIn analytics project — deprioritized. Retained in the lexicon because historical references to scraping, profile graph analysis, or outreach tooling often trace back to it.

**LOVE INVARIANT** — conceptual framework — a formalism treating "love" as a conserved or invariant quantity across transformations of the world model. Appears alongside TeacherBaby and the World Model synthesis; intended as the ethical anchor when closing the Love, Fab, Vision, Interpretability, Definability loop.

**QNEXT CORP** — parent platform vendor — owner of FileFlex Enterprise. External partner rather than a Reconsumeralization LLC entity.

**RECONSUMERALIZATION LLC** — umbrella entity, Cocoa, FL — ownership split: **David 46.999%**, **Amber Wolfe 25.5%**, **Alexandra 25.5%**, **Weatherspoon Family Trust 3.001%**. Holding company for the project portfolio described in this section.

**S.O.S** — see **SIGNAL OVER STATIC**.

**SENTINEL** — AI and MCP security architecture framework — the security design language for agent systems, with particular emphasis on Model Context Protocol boundary enforcement. Complements AXIOM OS (execution) and ULES (enforcement).

**SIGNAL OVER STATIC (S.O.S)** — ethical AI podcast brand — Episodes 1 and 2 complete. The public-facing editorial vehicle; often paired with the sos-doctrine-engine skill (see Skill ecosystem).

**SKILL FORGE** — skill ecosystem and packaging system — builds, versions, and distributes skill bundles consumed by AXIOM OS. The eight domain suites in Section 2 are all SKILL FORGE artifacts.

**TEACHERBABY** — conceptual primitive — a pedagogical and developmental model treating a learner as both teacher and infant within the same loop. Used in learning-teaching suite design and informs the consciousness-belief suite.

**ULES** — Upstream Liability Enforcement System — a Python **MCP server with 50 tools** and a **WAL (write-ahead log) audit database**. Handles enforcement actions and produces tamper-evident audit trails; the operational counterpart to SENTINEL's design framework.

**WORLD MODEL SYNTHESIS** — closed loop of Love, Fab, Vision, Interpretability, Definability — the meta-framework tying the conceptual primitives together. Each node feeds the next, with Love Invariant anchoring the ethical dimension and Definability closing the loop back to Love.

**XELA / XELA CREATIVE BRANDING STUDIO** — multi-discipline creative suite — the creative direction and branding arm. Likely integration surface with Aurality (audio branding) and S.O.S (editorial identity).

---

## 2. Skill ecosystem

Suite-level entries from SKILL FORGE. These are bundles, not single skills; each contains multiple composable units.

**CONSCIOUSNESS-BELIEF SUITE** — skills for modeling belief states, introspection, and consciousness-adjacent reasoning. Pairs with TeacherBaby and the Love Invariant as the philosophical core of the portfolio.

**CONTENT-INTELLIGENCE SUITE** — skills for content ingestion, summarization, extraction, and editorial workflows. Likely driver behind S.O.S production and any long-form research output.

**FINANCIAL-EVALUATOR SUITE** — skills for financial modeling, ratio analysis, and instrument evaluation. Applied across LLC-level decisions and any financial due diligence.

**LEARNING-TEACHING SUITE** — skills for pedagogy, curriculum design, and bidirectional instruction. Home of the TeacherBaby pattern at the skill layer.

**LOVE-WRITING SUITE** �� skills for affective, narrative, and relational writing. Distinct from content-intelligence; concerned with voice and interiority rather than extraction.

**META-SKILL SUITE** — skills that build, evaluate, and orchestrate other skills. The reflexive layer; SKILL FORGE itself leans on this suite.

**PEOPLE-STRATEGY SUITE** — skills for stakeholder mapping, org dynamics, and interpersonal planning. Used for hiring, partnership, and internal coordination.

**SECURITY-RESEARCH SUITE** — skills for vulnerability research, exploit reasoning, and defensive posture. The sharp end; touches CVE-2025-8901 workflows, SENTINEL design, and ULES enforcement.

**SOS-DOCTRINE-ENGINE** — standalone skill (not a suite) — codifies the editorial doctrine behind Signal Over Static. Stands alone because it governs public voice rather than internal capability.

---

## 3. Git and GitHub workflow

### 3.1 Core Git concepts

**BISECT** — binary search across commit history for a regression — run via `git bisect start`, `git bisect good`, `git bisect bad`. Converges on the first bad commit in O(log n) steps.

**BLAME** — line-by-line authorship attribution — `git blame <file>` shows who last changed each line and in which commit. Useful for archaeology, not accusation.

**BLOB** — binary large object — Git's storage unit for file contents. One blob per unique file content; deduplicated by SHA.

**BRANCH** — a movable pointer to a commit — cheap, local by default, the unit of parallel work. Created with `git branch <name>` or `git switch -c <name>`.

**CHERRY-PICK** — apply a specific commit onto the current branch — `git cherry-pick <sha>`. Used to backport fixes without merging an entire branch.

**CLONE** — full local copy of a remote repository — `git clone <url>`. Includes history, branches, and a working tree.

**COMMIT** — an atomic snapshot with metadata — identified by its SHA. Contains a tree, parents, author, committer, and message.

**DAG** — directed acyclic graph — Git's underlying commit graph structure. Every commit points to zero or more parents; no cycles.

**FETCH** — download remote refs without merging — `git fetch <remote>`. Updates remote-tracking branches; the working tree is untouched.

**FORK** — a server-side copy of a repository under a different owner — a GitHub/GitLab concept, not native Git. See also the GitHub terms subsection.

**HASH / SHA** — SHA-1 (or SHA-256) content identifier — every Git object (commit, tree, blob, tag) is addressed by its hash. First 7 characters typically unique enough for display.

**HEAD** — pointer to the currently checked-out commit — usually follows a branch; a **detached HEAD** points directly to a commit.

**HOOK** — script run by Git at a lifecycle point — lives in `.git/hooks/`. Common: `pre-commit`, `commit-msg`, `pre-push`, `post-receive`.

**INDEX / STAGING** — the proposed next commit — the area between the working tree and the repository. Populated via `git add`.

**MERGE** — combine two branches preserving history — `git merge <branch>`. Produces a merge commit unless the merge is fast-forward.

**ORIGIN** — default remote name created by `git clone` — convention, not a rule. Can be renamed or replaced with `git remote rename`.

**REBASE** — replay commits onto a new base — `git rebase <base>`. Rewrites history; never rebase branches others have based work on.

**REFLOG** — local log of ref updates — `git reflog` shows where HEAD and branches have been. Primary recovery tool after a mistaken reset or rebase.

**REMOTE** — named URL for another repository — manipulated with `git remote`. `origin` and `upstream` are the common names.

**REPO** — repository — a directory with a `.git` folder containing the object database, refs, and config.

**SQUASH** — collapse multiple commits into one — performed during interactive rebase or via `git merge --squash`. Keeps history linear and focused.

**STASH** — shelve uncommitted changes — `git stash` saves, `git stash pop` restores. Survives branch switches.

**SUBMODULE** — a repository embedded as a directory inside another — tracked at a specific commit. Powerful, but adds workflow friction.

**TAG** — named pointer to a commit, immutable by convention — two kinds: lightweight and annotated. Annotated tags carry message and signature.

**TREE** — directory snapshot object — references blobs (files) and other trees (subdirectories). The root tree of a commit is its snapshot of the project.

**UPSTREAM** — the remote and branch a local branch tracks — configured by `git branch --set-upstream-to`. Also the convention name for the original repo when working from a fork.

**WORKING TREE** — the checked-out files on disk — mutable, untracked until added to the index.

**WORKTREE** — additional checkout of the same repository at a different path — `git worktree add <path> <branch>`. Two branches, one object store, two working directories.

### 3.2 Git commands reference

**`git init`** — create a new repository in the current directory.

**`git clone <url>`** — copy a remote repository locally with full history.

**`git add <path>`** — stage changes for the next commit. `git add -p` for hunk-by-hunk staging.

**`git commit -m "<msg>"`** — record staged changes. `--amend` to modify the last commit.

**`git push <remote> <branch>`** — upload local commits. `--force-with-lease` is the safe force-push.

**`git pull`** — fetch and merge (or rebase, with `--rebase`) from upstream.

**`git fetch`** — fetch without merging.

**`git merge <branch>`** — merge another branch into HEAD.

**`git rebase <base>`** — replay current branch onto `<base>`. `git rebase -i HEAD~3` for interactive editing of the last three commits.

**`git checkout`** — legacy multi-purpose command; now split into `switch` and `restore`.

**`git switch <branch>`** — change branches. `git switch -c <name>` creates and switches.

**`git restore <path>`** — discard working-tree or index changes. `--staged` to unstage.

**`git branch`** — list, create, delete branches. `-d` delete, `-D` force-delete, `-m` rename.

**`git tag`** — list or create tags. `git tag -a v1.0 -m "..."` for annotated.

**`git log`** — show commit history. `--oneline --graph --all --decorate` is the canonical compact view.

**`git diff`** — show differences. No args: working tree vs index. `--staged`: index vs HEAD.

**`git status`** — show working-tree and index state.

**`git stash`** — shelve changes. `pop`, `apply`, `list`, `drop` variants.

**`git reset`** — move HEAD and optionally the index/working tree. `--soft`, `--mixed` (default), `--hard`.

**`git revert <sha>`** — create a new commit that undoes `<sha>`. Safe for shared history.

**`git cherry-pick <sha>`** — apply a specific commit onto HEAD.

**`git bisect`** — binary search for a regression. `start`, `good`, `bad`, `reset`.

**`git blame <file>`** — per-line authorship.

**`git reflog`** — local ref history; recovery tool.

**`git clean -fd`** — remove untracked files and directories. Dangerous; `-n` for dry run.

**`git rm <path>`** — remove from working tree and index.

**`git mv <old> <new>`** — move or rename tracked files.

**`git show <sha>`** — show commit metadata and diff.

**`git config`** — read or set config. `--global` for user-wide, `--local` for per-repo.

**`git remote`** — manage remotes. `add`, `remove`, `rename`, `-v` to list URLs.

**`git submodule`** — manage submodules. `add`, `update --init --recursive`, `status`.

**`git worktree`** — manage worktrees. `add`, `list`, `remove`.

**`git fsck`** — consistency check on the object database.

**`git gc`** — garbage collection; repacks objects, prunes unreachable.

**`git shortlog`** — grouped commit log by author. `-sn` for summary counts.

**`git describe`** — produce a human-readable name based on the nearest tag.

**`git archive`** — produce a tar/zip of a tree. `git archive --format=zip HEAD > snapshot.zip`.

### 3.3 GitHub and GitLab terms

**ACTIONS** — GitHub's CI/CD system — workflows defined in `.github/workflows/*.yml` run on events like push, PR, schedule.

**CODEOWNERS** — `CODEOWNERS` file assigning review ownership by path — triggers automatic reviewer requests.

**CODESPACES** — GitHub-hosted cloud dev environments — VS Code in a container, configured via `devcontainer.json`.

**COPILOT** — GitHub's AI pair programmer — IDE and CLI variants.

**DISCUSSIONS** — forum-style threads on a repo — distinct from Issues; for questions and ideas, not work-tracking.

**DRAFT PR** — a pull request explicitly marked not ready for review — reviewers aren't auto-requested.

**FORK** — server-side copy of a repo under a different owner — the foundation of the fork-and-PR contribution flow.

**GIST** — standalone snippet repository hosted on GitHub — public or secret; Git-backed.

**`.gitattributes`** — per-path attributes — controls line endings, diff drivers, export behavior, LFS.

**`.gitignore`** — patterns for paths Git should ignore — does not untrack already-tracked files.

**ISSUE** — work item or bug report — can be linked to PRs, projects, and milestones.

**JOB** — a group of steps in a CI workflow — runs on a single runner.

**LICENSE** — repository license file — GitHub surfaces common licenses in the UI.

**MR** — **merge request** — GitLab's name for a pull request. Same concept.

**PAGES** — GitHub's static site hosting — served from a branch or from Actions output.

**PR** — **pull request** — a proposed change from one branch (often on a fork) into another. Also collides with **public relations** in non-code contexts; note context.

**PROJECTS** — planning boards (table, board, roadmap views) — v2 Projects are account-level, not repo-scoped.

**README** — entry-point documentation rendered on the repo home — conventionally `README.md`.

**RELEASE** — a published tag with assets and notes — distinct from a bare tag.

**RUNNER** — machine executing Actions jobs — GitHub-hosted or self-hosted.

**STAR** — bookmark/reaction on a repo — visible signal, not permission.

**TAG** — see Git concepts; on GitHub, tags can be promoted to Releases.

**WATCH** — notification subscription — "All Activity", "Participating", or custom.

**WIKI** — repo-attached wiki — Git-backed, separate repository.

**WORKFLOW** — an Actions YAML file defining jobs — triggered by events.

### 3.4 Slash commands (Prow, GitHub native, `gh` CLI)

**Prow slash commands** originate from Kubernetes project tooling and are widely mirrored. Post as a comment on a PR or issue.

**`/approve`** — mark approval from a code owner — part of Prow's two-phase review.

**`/lgtm`** — "looks good to me" — Prow's approval-to-merge flag (distinct from `/approve`).

**`/hold`** and **`/hold cancel`** — block or unblock merge — merge tooling respects the hold.

**`/retest`** — rerun failed CI jobs on a PR.

**`/assign @user`** and **`/unassign @user`** — assign/unassign reviewer or owner.

**`/cc @user`** — loop someone in without assigning.

**`/close`** and **`/reopen`** — lifecycle of an issue or PR.

**`/label <name>`** and **`/remove-label <name>`** — adjust labels.

**`/milestone <name>`** — set the milestone.

**`/priority p0`|`p1`|`p2`|`p3`** — set priority label.

**`/kind bug`|`feature`|`cleanup`|`documentation`** — issue classification.

**`/area <area>`** — codebase area label (e.g., `/area api`).

**`/remove-*`** — removal variants of the above (`/remove-kind`, `/remove-area`, etc.).

**`/merge`**, **`/rebase`**, **`/squash`** — request specific merge strategy where supported.

**`/revert`** — request revert of a merged PR.

**`/release-note`** and **`/release-note-none`** — flag release-note status.

**`/skip-checks`** — bypass required checks where allowed.

**GitHub native slash commands** are available in issue/PR comment boxes in the web UI.

**`/assign`**, **`/unassign`** — shortcut for assignee changes.

**`/label`**, **`/unlabel`** — labels.

**`/milestone`** — milestone.

**`/close`**, **`/reopen`** — lifecycle.

**`/duplicate #<num>`** — mark as duplicate of another issue.

**`/lock`**, **`/unlock`** — comment lock.

**`/transfer <repo>`** — move issue to another repo (with permissions).

**`/convert-to-discussion`** — promote issue to Discussion.

**`/code`**, **`/saved-replies`** — insert code block or saved reply from the composer.

**GitHub CLI (`gh`)** is not technically slash-command driven, but key verbs are worth knowing here.

**`gh pr create`**, **`gh pr checkout <n>`**, **`gh pr review`**, **`gh pr merge`** — PR lifecycle.

**`gh issue create`**, **`gh issue list`**, **`gh issue close`** — issue lifecycle.

**`gh repo clone`**, **`gh repo fork`**, **`gh repo view`** — repo ops.

**`gh workflow run`**, **`gh run watch`**, **`gh run rerun`** — Actions ops.

**`gh release create`** — publish a release.

**`gh gist create`** — create a gist.

**`gh api`** — raw API access with auth.

**`gh copilot suggest`**, **`gh copilot explain`** — Copilot in the CLI.

### 3.5 Review and status acronyms

**ACK** — acknowledged — often seen in mailing-list review (e.g., Linux kernel).

**LGTM** — looks good to me — approval signal. Also a slash command (`/lgtm`).

**NACK** — not acknowledged; objection — used in review to mark disagreement.

**PTAL** — please take a look — reviewer nudge.

**RFC** — request for comments — early-stage proposal, feedback wanted. Also the IETF document type.

**RFR** — ready for review — draft PR promoted to review.

**RTM** — ready to merge — all checks green, approvals in.

**SGTM** — sounds good to me — softer than LGTM; agreement without implying review.

**TBD** — to be determined — placeholder.

**TODO / FIXME / HACK / XXX / NB** — in-source markers — `TODO` future work, `FIXME` known broken, `HACK` intentional shortcut, `XXX` danger/attention, `NB` nota bene.

**WIP** — work in progress — title prefix or label indicating not ready. Mirrors the chat usage.

### 3.6 Conventional Commits

Format: `<type>(<scope>): <subject>`. Common types:

**`build`** — build system or external dependency changes.

**`chore`** — housekeeping; no source or test changes.

**`ci`** — CI configuration changes.

**`docs`** — documentation only.

**`feat`** — new user-facing feature. Triggers a minor version bump under SemVer automation.

**`fix`** — bug fix. Triggers a patch version bump.

**`perf`** — performance improvement.

**`refactor`** — code change that neither fixes a bug nor adds a feature.

**`revert`** — revert of a prior commit.

**`style`** — formatting, whitespace, semicolons; no semantic change.

**`test`** — adding or correcting tests.

**`BREAKING CHANGE:`** footer — flags a major version bump.

### 3.7 CI/CD vocabulary

**ARTIFACT** — output of a job preserved across jobs or for download.

**CACHE** — persisted working data keyed by hash, restored across runs.

**ENVIRONMENT** — a deploy target (e.g., `staging`, `prod`) with its own secrets and protection rules.

**JOB** — a group of steps running on one runner.

**MATRIX** — parametrized job expansion (e.g., across OSes or versions).

**PIPELINE** — overall CI flow; GitLab term. GitHub's equivalent is **workflow**.

**RUNNER** — execution environment for jobs.

**SECRET** — encrypted value exposed to jobs via env var.

**STEP** — a single command or action inside a job.

**WORKFLOW** — GitHub's YAML-defined CI flow.

---

## 4. Usenet, IRC, and BBS canon

### 4.1 Usenet-era classics

**AFAICT** — as far as I can tell.

**BOFH** — Bastard Operator From Hell — Simon Travaglia's sysadmin archetype; shorthand for a sysadmin with too much power and no patience.

**CROSSPOST** — post to multiple newsgroups in a single article — not a followup. Abused crossposting was a flame trigger.

**CUNNINGHAM'S LAW** — "the best way to get the right answer on the internet is not to ask a question; it's to post the wrong answer."

**ETERNAL SEPTEMBER** — September 1993 onward, when AOL gave its users Usenet access and the annual wave of clueless newcomers never ended.

**FLAME** — hostile post — distinct from critique.

**FLAMEWAR** — extended exchange of flames — often recursive and topic-drifting.

**FWIW** — for what it's worth.

**GIYF** — Google is your friend — dismissive "go look it up."

**GODWIN'S LAW** — "as an online discussion grows longer, the probability of a comparison to Hitler approaches 1."

**HAND** — have a nice day — often sarcastic in context, especially trailing RTFM/HTH.

**HTH** — hope this helps — sincere when alone, passive-aggressive when trailing RTFM.

**ID10T** — "ID ten T" — user error. See also PEBKAC.

**IMHO** — in my humble/honest opinion.

**KILLFILE** — local filter that hides posts from specified authors or matching patterns — the original mute/block.

**LART** — Luser Attitude Readjustment Tool — sysadmin folklore implement.

**LURKER** — reader who doesn't post. Not pejorative.

**NEWBIE / N00B** — new participant — "newbie" neutral; "n00b" pejorative or ironic.

**NETIQUETTE** — network etiquette — codified in RFC 1855.

**OP** — original poster — the author of the thread. Collides with **OP** meaning channel operator in IRC; context disambiguates.

**PEBKAC** — problem exists between keyboard and chair — user error.

**POE'S LAW** — without explicit signaling, it is impossible to reliably distinguish sincere extremism from a parody of extremism.

**RTFM** — read the f***ing manual — canonical RTFM precedes most HTHs.

**SEP** — somebody else's problem — Douglas Adams origin; sysadmin adoption.

**SIGNAL-TO-NOISE RATIO** — ratio of worthwhile posts to junk — community health metric.

**STFW** — search the f***ing web — post-Google upgrade of RTFM.

**TANSTAAFL** — there ain't no such thing as a free lunch — Heinlein via Usenet.

**THREAD** — chain of linked replies.

**TINC** — there is no cabal — ironic denial of a secret administrators' cabal.

**TINWIS** — that is not what I said — correction of misquotation.

**TROLL** — post designed to provoke rather than engage; also the poster.

**YHBT** — you have been trolled.

**YHL** — you have lost.

**YMMV** — your mileage may vary.

### 4.2 IRC-specific

**/me \<action\>** — emote in third person (e.g., `/me shrugs`).

**/msg \<nick\> \<text\>** — private message.

**/join #channel** and **/part [#channel] [reason]** — channel membership.

**/quit [reason]** — disconnect from the server.

**/nick \<newnick\>** — change nickname.

**/kick #chan \<nick\> [reason]** and **/ban \<mask\>** — operator actions.

**/mode \<target\> \<flags\>** — set channel or user modes (`+o` op, `+v` voice, `+b` ban, `+i` invite-only, `+m` moderated, etc.).

**/topic #chan \<text\>** — set channel topic.

**/whois \<nick\>**, **/who \<pattern\>**, **/names #chan**, **/list** — discovery.

**/away [msg]** — mark away with optional reason.

**/query \<nick\>** — open a private message window.

**/ignore \<mask\>** — client-side mute.

**/notice \<target\> \<text\>** — non-responding message (bots use this so clients don't auto-reply).

**/notify \<nick\>** — watchlist notification on join.

**/oper \<user\> \<pass\>** — authenticate as a server operator.

**/kill \<nick\> [reason]** — IRCop disconnect a client.

**/invite \<nick\> #chan** — invite to invite-only channels.

**/server \<host\> [port]** and **/connect \<server\>**, **/disconnect** — server management.

**/dcc send|chat \<nick\>** — direct client-to-client transfer or chat bypassing server.

**/ctcp \<nick\> \<cmd\>** — client-to-client protocol (e.g., `VERSION`, `PING`, `TIME`).

**/ping \<nick\>** — measure round-trip.

**BAN** — channel-level block keyed on a hostmask.

**CHANSERV** — channel services bot — registers and enforces channel ownership on networks that run services.

**CLOAK** — host obfuscation applied by services (e.g., `user/david`).

**GLINE / KLINE / ZLINE** — server-level bans: **K-line** local server ban, **G-line** network-wide ban, **Z-line** by IP before registration.

**HOP** — half-operator — between voice and op on networks that support it.

**HOSTMASK** — `nick!user@host` pattern used for matching.

**KICK** — eject a user from a channel; they can rejoin unless banned.

**LAG** — latency between client and server; visible as delayed PONG.

**NETSPLIT** — servers lose peering; channels fracture, then rejoin (often with floods) on netjoin.

**NICKSERV** — nickname registration and auth bot — protects a nick with a password.

**OP** — channel operator — `+o` mode. Collides with **OP** as original poster; IRC meaning dominates in-channel.

**PING-PONG** — server keepalive protocol — client must PONG a PING or be disconnected.

**VOICE** — `+v` mode — speak in moderated channels.

### 4.3 BBS-era

**ANSI ART** — art using ANSI escape codes for color and positioning — peak 1990s BBS aesthetic.

**BBS** — bulletin board system — dial-up host running message boards, files, and door games.

**DOOR GAME** — BBS-hosted game launched via a "door" to external software (e.g., Legend of the Red Dragon, Trade Wars 2002).

**ECHO / ECHOMAIL** — FidoNet message area replicated across nodes — the Usenet analogue on FidoNet.

**ELITE / 1337** — skilled (or self-styled) — origin of "leetspeak".

**FIDONET** — store-and-forward BBS network — hubs relayed mail and echos globally.

**LEECH** — downloaded without uploading — violated ratio rules.

**NETMAIL** — FidoNet point-to-point mail — distinct from echomail.

**NODELIST** — FidoNet directory file — global list of nodes.

**PHREAK** — phone system hacker — predated and overlapped with computer hacking.

**QWK** — offline mail packet format — download packet, read offline, upload replies.

**RATIO** — upload-to-download ratio enforced by the BBS — common on warez boards.

**SYSOP** — system operator — the person running the BBS.

**WAREZ** — pirated software. Retained as period vocabulary; not endorsed.

**XMODEM / YMODEM / ZMODEM** — file transfer protocols — ZMODEM was the good one (resume, batch).

---

## 5. Modern chat and internet shorthand

**+1 / -1** — agree / disagree — also GitHub reactions.

**AFAIK** — as far as I know.

**AFK** — away from keyboard.

**ASAP** — as soon as possible.

**BRB** — be right back.

**BTW** — by the way.

**DM** — direct message. See also **PM**.

**EOD** ��� end of day. Ambiguous across time zones; state one.

**EOM** — end of message — often used in a subject line so the body can be empty.

**ETA** — estimated time of arrival; also "edited to add" on forums.

**FTFY** — fixed that for you — often sarcastic edit of a quote.

**FWD** — forwarded; also in email headers.

**FYI** — for your information.

**HT** — hat tip — credit for a pointer.

**HTH** — hope this helps. See also Usenet usage; tone carries over.

**ICYMI** — in case you missed it.

**IIRC** — if I recall correctly.

**IKMR** — I know, message received — acknowledgement without further reply expected.

**IMO / IMHO** — in my opinion / in my humble (or honest) opinion.

**IRL** — in real life.

**JK** — just kidding.

**LMAO** — laughing my ass off.

**LOL** — laughing out loud.

**MT** — modified tweet — old Twitter citation that changed the quoted text. Distinct from RT.

**NB** — nota bene — note well.

**NP** — no problem.

**NSFL** — not safe for life — stronger warning than NSFW.

**NSFW** — not safe for work.

**NVM** — never mind.

**OP** — original poster.

**OTOH** — on the other hand.

**PM** — private message. Also "prime minister" in political contexts; context disambiguates.

**POV** — point of view.

**ROFL** — rolling on the floor laughing.

**RT** — retweet — shares verbatim. Distinct from MT.

**SMH** — shaking my head.

**TBF** — to be fair.

**TBH** — to be honest.

**TIA** — thanks in advance.

**TIL** — today I learned.

**TL;DR** — too long; didn't read — followed by a summary when used considerately.

**TMI** — too much information.

**TTYL** — talk to you later.

**WRT** — with respect to.

**YMMV** — your mileage may vary. See also Usenet.

### 5.1 Email and messaging

**BCC** — blind carbon copy — recipients not visible to others.

**CC** — carbon copy — visible additional recipients.

**FAO** — for attention of.

**FWD** — forwarded.

**FYA** — for your action.

**FYI** — for your information.

**NRN** — no reply necessary.

**OOO / OoO / OOTO** — out of office / out of the office.

**RE** — regarding — email subject prefix.

### 5.2 Chat, Slack, Discord

**@CHANNEL** — notify all members of a Slack channel, online or not.

**@EVERYONE** — notify every member of a Discord server or Slack workspace.

**@HERE** — notify only currently-active members.

**@MENTION** — directed notification to a user.

**BOOST** — Discord server boost — paid perk granting tier benefits.

**CHANNEL** — Slack or Discord topical room.

**DM** — direct message — 1:1 or small group outside a channel.

**EMOJI REACTION** — lightweight response — sometimes used as voting (`:white_check_mark:` etc.).

**GIF** — Graphics Interchange Format — the animated meme currency of chat.

**REACTION ROLE** — Discord role assigned by reacting to a message.

**ROLE** — Discord permission/label bundle.

**SERVER** — Discord guild — a tenant of the platform.

**THREAD** — nested reply chain inside a channel message.

---

## 6. Sysadmin, reliability, and security

### 6.1 Reliability and incident response

**BACKUP** — copy of data kept separately for restore. Tested restores are the only real backups.

**BLAMELESS** — postmortem posture focused on systems and decisions, not individuals.

**DOWNTIME** — period of unavailability.

**DR** — disaster recovery — plan and capability to recover from catastrophic failure.

**HA** — high availability — architecture avoiding single points of failure.

**HOTFIX** — emergency production patch, often out-of-band.

**INCIDENT** — unplanned disruption or quality reduction.

**MTBF** — mean time between failures.

**MTTR** — mean time to recovery (or repair, or resolution — state which).

**ON-CALL** — rotation covering incident response.

**OUTAGE** — service unavailable.

**P0 / P1 / P2 / P3** — priority tiers — P0 highest; convention varies per org.

**PAGER** — alert channel; metonym for on-call tooling (PagerDuty, Opsgenie).

**PATCH** — targeted fix, usually smaller than a release.

**POSTMORTEM** — written incident review — timeline, root cause, action items. Blameless by modern standard.

**RCA** — root cause analysis — the investigation, or the section of a postmortem.

**ROLLBACK** — revert to a prior known-good release.

**RESTORE** — recover data from backup.

**RUNBOOK** — documented procedure for a recurring task or incident response.

**SEV1 / SEV2** — severity tiers — often map to P0/P1 but used in parallel with distinct meanings (SEV = customer impact, P = engineering priority).

**SLA** — service-level agreement — contractual commitment.

**SLI** — service-level indicator — the measurement.

**SLO** — service-level objective — the internal target, stricter than SLA.

**SPOF** — single point of failure.

**UPTIME** — share of time a service is available.

### 6.2 Infosec

**0DAY / ZERO-DAY** — vulnerability with no vendor patch available.

**APT** — advanced persistent threat — usually state-aligned.

**CSRF** — cross-site request forgery — attacker causes victim's browser to perform an authenticated action.

**CVE** — Common Vulnerabilities and Exposures — public vulnerability identifier (e.g., **CVE-2025-8901**; see Project lexicon).

**CVSS** — Common Vulnerability Scoring System — severity metric.

**DDoS** — distributed denial of service — DoS from many sources.

**DoS** — denial of service.

**GEOINT** — geospatial intelligence.

**HUMINT** — human intelligence — intelligence from human sources.

**IOC** — indicator of compromise — artifact suggesting breach (hash, IP, domain).

**MITM** — man-in-the-middle — attacker intercepts and possibly modifies traffic.

**OSINT** — open-source intelligence — publicly available sources.

**RCE** — remote code execution — typically the top-tier impact class.

**SIGINT** — signals intelligence.

**SQLi** — SQL injection.

**SSRF** — server-side request forgery — attacker coerces a server to make requests.

**TTP** — tactics, techniques, and procedures — MITRE ATT&CK terminology.

**XSS** — cross-site scripting — injected script runs in a victim's browser context.

### 6.3 Licensing, tools, and culture

**BSD** — BSD license family — permissive, short.

**FLOSS** — free/libre and open-source software — emphasizes "libre" (freedom) alongside free.

**FOSS** — free and open-source software.

**GNU** — GNU is Not Unix — the recursive acronym behind the GPL project.

**GPL** — GNU General Public License — copyleft; derivative works must be GPL too.

**MIT** — MIT License — permissive; short; widely compatible.

**TOFU** — **Trust On First Use** — accept a key on first contact, alert on change (SSH pattern). Also **top posting** in email, where replies go above the quoted text (see netiquette debates).

**WYSIWYG** — what you see is what you get — editors that render as they edit.

**WYSIWYM** — what you see is what you mean — semantic editors (LyX, Markdown-structured tools).

---

## 7. Business and tech shorthand

**ARR** — annual recurring revenue.

**B2B / B2C** — business-to-business / business-to-consumer.

**CAC** — customer acquisition cost.

**CSAT** — customer satisfaction score.

**GTM** — go-to-market — plan and motion for bringing a product to market.

**IaaS** — infrastructure as a service.

**ICP** — ideal customer profile.

**KPI** — key performance indicator.

**LTV** — lifetime value — often read alongside CAC as LTV:CAC.

**MRR** — monthly recurring revenue.

**MVP** — minimum viable product.

**NDA** — non-disclosure agreement.

**NPS** — net promoter score.

**OKR** — objectives and key results.

**PaaS** — platform as a service.

**POC / PoC** — proof of concept. Also **PoC** as "person of color" in non-tech contexts; note context.

**PR** — public relations. Also **pull request** in code contexts — disambiguate from surroundings.

**SaaS** — software as a service.

**SAM** — serviceable available market.

**SOM** — serviceable obtainable market.

**SOP** — standard operating procedure.

**SOW** — statement of work.

**T&M** — time and materials (billing).

**TAM** — total addressable market.

**TAM / SAM / SOM** — the market-sizing triad — total, serviceable, obtainable.

---

## 8. Compliance and regulatory

Primarily relevant to **Guardian AI** (see Project lexicon) but useful across any regulated workload.

**CCPA** — California Consumer Privacy Act — California state privacy law granting access, deletion, and opt-out rights; amended and expanded by the CPRA.

**COLORADO AI ACT** — Colorado's high-risk AI systems law (SB 24-205) — imposes developer and deployer duties for high-risk AI, including risk management, impact assessments, and consumer notice. In scope for Guardian AI's wrapper design.

**FFIEC** — Federal Financial Institutions Examination Council — interagency US body issuing uniform principles, standards, and reports for financial institution exams. Guardian AI's primary compliance target surface for credit unions.

**GDPR** — General Data Protection Regulation — EU privacy and data protection regulation with extraterritorial reach; lawful basis, data subject rights, breach notification, DPIA requirements.

**ISO 27001** — information security management system (ISMS) standard — auditable; certification-based. Complements SOC 2.

**NCUA** — National Credit Union Administration — US federal regulator for federally chartered credit unions; Guardian AI's practical regulatory counterparty.

**NIST AI RMF** — NIST AI Risk Management Framework — voluntary, function-oriented (Govern, Map, Measure, Manage) framework for AI risk.

**SOC 2** — AICPA Service Organization Control 2 — attestation report on controls relevant to Security, Availability, Processing Integrity, Confidentiality, and Privacy. Type I (design) vs. Type II (operation over a period).

**TREASURY AI RISK FRAMEWORK** — US Treasury's AI risk framework for the financial sector — particularly relevant to fraud, cybersecurity, and model risk in financial services. Third pillar of Guardian AI's compliance triad alongside FFIEC and the Colorado AI Act.

---

## 9. Further reading

### Git and GitHub

- [Pro Git book (Chacon & Straub)](https://git-scm.com/book/en/v2)
- [Git reference manual](https://git-scm.com/docs)
- [GitHub Docs](https://docs.github.com)
- [GitLab Docs](https://docs.gitlab.com)
- [GitHub CLI manual](https://cli.github.com/manual/)
- [Conventional Commits](https://www.conventionalcommits.org)
- [Semantic Versioning](https://semver.org)
- [Prow command reference](https://prow.k8s.io/command-help)
- [Kubernetes contributor guide](https://www.kubernetes.dev/docs/guide/)

### Netiquette, Usenet, and IRC

- [RFC 1855 — Netiquette Guidelines](https://www.rfc-editor.org/rfc/rfc1855)
- [The Jargon File](http://www.catb.org/jargon/)
- [RFC 1459 — Internet Relay Chat Protocol](https://www.rfc-editor.org/rfc/rfc1459)
- [RFC 2812 — IRC Client Protocol](https://www.rfc-editor.org/rfc/rfc2812)
- [Eternal September (background)](https://en.wikipedia.org/wiki/Eternal_September)

### Security and reliability

- [MITRE CVE](https://cve.mitre.org)
- [MITRE ATT&CK (TTPs)](https://attack.mitre.org)
- [FIRST CVSS](https://www.first.org/cvss/)
- [Google SRE Book](https://sre.google/books/)
- [OWASP Top 10](https://owasp.org/Top10/)

### Compliance and regulatory

- [NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework)
- [FFIEC IT Examination Handbook](https://ithandbook.ffiec.gov)
- [NCUA](https://www.ncua.gov)
- [Colorado AI Act (SB 24-205)](https://leg.colorado.gov/bills/sb24-205)
- [US Treasury on AI in financial services](https://home.treasury.gov)
- [AICPA SOC 2](https://www.aicpa-cima.com/topic/audit-assurance/audit-and-assurance-greater-than-soc-2)
- [ISO/IEC 27001](https://www.iso.org/standard/27001)
- [GDPR full text](https://gdpr-info.eu)
- [CCPA (California AG)](https://oag.ca.gov/privacy/ccpa)

### Conceptual primitives (internal)

AXIOM OS, SKILL FORGE, IPC Wrapper Protocol v1.1, SENTINEL, ULES, HCFE-SHIELD — see Section 1 of this document for definitions; canonical specifications live in the respective repositories under Reconsumeralization LLC.

---

## License

MIT License - Reconsumeralization LLC
