# Changelog

Public-safe changes to Hannibal OS Starter. Historical entries describe their time; they are not current operating instructions.

## 2026-12-01 — Monthly refresh: Hermes v0.23.5, five skills, safer runtime switch

- Compatibility checked against Hermes v0.23.5 source (README, config fragment, routing docs). Routing code is unchanged since v0.22.5. New notes: a plain `hermes profile create` copies the launch profile's provider keys and reads the default profile's logins (`--no-credentials`, `--isolated-auth` opt out); `gateway restart` asks before interrupting live sessions (since v0.22.3); a restart whose wait runs out leaves the old process running (since v0.23.2); `agent.clarify_timeout` now defaults to 90 seconds, and the v0.23 migration rewrites an exact 3600 to 90.
- `scripts/hermes-runtime.sh`: if the restart fails or you decline its prompt, both links go back to the release that was live before. New test with stand-in runtimes. The health line now asks for one real message.
- `docs/runtime-updates.md`: switch when agents are idle and check the gateway's main PID changed; `all` installs no chat adapters, so name each platform's extra; never use `/tmp` itself as a scratch `HERMES_HOME`.
- `audit-router` 1.1.0: pick depth by how a wrong result fails; Standard depth gets one independent read; a same-model subagent is a separate context, not an independent model; gating audits are saved in the repo.
- `hermes-build-operations` 1.2.0: protected tests stay byte-identical; mutant runs for test-only findings; headless page checks with real input events; `failure_deliver: local` for status-line cron jobs; a short section on deploys and checks that touch live data.
- `agent-role-profile-design` 1.1.0: creating the next profile by clone-then-prune, checked against v0.22.5 and v0.23.5; close pilots as decisions; re-check a routed channel after upgrades.
- `true-stuck-check-reporting` 1.1.0 and `user-interview-operator` 1.1.0: small general rules (stale heartbeats, lagging clones, retired checks, `grep -a` on logs; contact confidentiality, who attends, second-call prep).
- Not changed: the build guide is still the public edition of private guide v35. The rulebook template (`templates/soul/SOUL.md`) is unchanged in this pass. No live gateway was changed or exercised.

## 2026-11-01 — Monthly refresh: build guide v35, builder skill, host basics

- Build guide (`docs/claude-hermes-build-loop.md`) is now the public edition of private guide v35 (dated 22 October 2026). New: carry each audit round's findings into the next prompt with a FIXED / NOT FIXED / PARTIALLY FIXED line per finding; a docs check on the brief before round 1; how `display.busy_input_mode` (`interrupt` or `steer`) changes in-thread messages; restate earlier instructions instead of pointing at them; cron status lines for time-boxed live events; reading long threads saved to a file; background Codex runs in the Claude desktop app; `printf '%s'` for hash re-derivation; probe audit models before every audit.
- `hermes-build-operations` 1.1.0: check whether `main` moved before item 1, a per-build evidence directory for long waits, a fuller remediation-round procedure, a pre-handback self-review checklist, a `no_agent` cron status line with an explicit thread target, leak scans that print only true/false, and editing a pull-request body with `gh api`.
- `spec-interview` 1.0.1: list drafted or deferred questions with reasons at confirmation, and ask before tagging when a later request reopens a derived rule.
- `docs/runtime-updates.md`: check MCP tools after every restart, and run experiments in a separate runtime copy rather than only a scratch `HERMES_HOME` (upstream issue #143259).
- `docs/security-boundaries.md`: host basics for an always-on agent server (key-only SSH, default-deny firewall, no public dashboard route, narrow credentials).
- Checked: the latest Hermes release is still v0.22.5, so the compatibility section is unchanged. The busy-input default was checked in v0.22.2 and v0.22.5 source; `no_agent` cron jobs and `platform:chat_id:thread_id` delivery in v0.22.2 source. No live gateway was changed or exercised.

## 2026-10-23 — Build loop, skills, and Hermes v0.22

- Later the same day: removed `templates/project/` and `scripts/render_project_templates.py`. The five project files now come only from [agent-trainer-harness](https://github.com/ogiberstein/agent-trainer-harness); the README names the three repos and what each is for.

- Added the Claude Code / Codex / Hermes build loop: README overview and the full orchestrator playbook in `docs/claude-hermes-build-loop.md`.
- Added 12 skills (`spec-interview`, `writing-plans`, `overengineering-defence`, `implementation-plan-adversarial-review`, `hermes-build-operations`, `audit-router`, `agent-role-profile-design`, `true-stuck-check-reporting`, `workstream-kill-and-archive-docs`, `plain-style`, `anti-slop-agent-guardrails`, `user-interview-operator`). Moved the three earlier skills (handover bootstrap, status refresh, evidence gating) into `skills/operating/`. All 15 are grouped as build, operating and communication.
- Added `scripts/install_skills.sh` for Hermes (category layout) and Claude Code (flat layout), with no-clobber by default.
- Added the shared agent rulebook (`templates/soul/SOUL.md`) and role contracts for the three profiles (`chief_of_staff`, `default`, and a `cio` domain lead), plus a `ROADMAP.md` project template and a fuller `AGENTS.md` template.
- Switched the routing example to the three-profile model: DM to `chief_of_staff`, markets channels to `cio`, project channels on `default` with channel prompts.
- Updated the routing fragment for Hermes v0.22.x: Slack routes, `slack.channel_prompts`, and the rule that a route to a missing profile rejects that chat's messages. Dropped the retired allowlist note.
- Added `scripts/hermes-runtime.sh` and `docs/runtime-updates.md`: side-by-side Hermes releases with a one-command rollback. Switch and rollback paths are tested with stand-in runtimes; the install path is not run end to end here.
- Made the MVP quality bar explicit across the README, skills and role contracts.
- Checked against Hermes v0.22.2 source and v0.22.5 docs. No live gateway was changed or exercised.

## 2026-08-11 — V2 truth alignment and paused-reference status

- Reframed the starter around current upstream Hermes as the runtime and a thin Hannibal layer for role contracts, project-control docs, native profiles/routing, operator judgment, observability, and cheap rollback.
- Marked Hannibal OS commercial/product work paused and this repository an unsupported public reference.
- Replaced the standalone router/custom profile/runtime examples with a native `gateway.profile_routes` fragment verified by source/docs inspection against Hermes `v2026.8.3` / `3c27eb6234bf91b8ceee9e9071591b31e9b148cb` and cross-checked against upstream `main` `f51aa6a9b5ce514e15f8e337777f522fd5cc6fa2`.
- Removed obsolete managed-deployment flags, V1 cgroup-symbol checks, custom restart-hardening contract, and bespoke recovery-platform guidance.
- No live Hermes runtime, profile, route, credential, gateway, service, cron, or customer state was changed or runtime-tested.

## Historical V1-era entries

The entries below are retained only as repository history. Their managed-deployment and restart-hardening guidance was superseded by the V2 refresh above.

### 2026-06-03 — Runtime workload isolation contract

Added public preflight guidance for a then-current custom managed-deployment isolation contract. The flags, symbol checks, and transient-unit requirements were removed from current guidance on 2026-08-11.

### 2026-05-23 — Public command and skill examples

Added public-safe examples for handover bootstrap, status refresh, and evidence gating. They remain optional prompt/skill examples and are not automatically installed.

### 2026-05-22 — Planned restart hardening evidence

Added a custom managed-restart evidence contract. It was removed from current guidance on 2026-08-11 in favor of current upstream Hermes lifecycle documentation, supervised change, observable failure, and simple rollback.
