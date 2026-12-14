# GeorgeCodingAgent

A coding agent for Claude Code and other tools: a `coding` worker, a read-only `reviewer`, and the plan, build, verify, review and ship skills they use. It works on its own. Each skill is tagged by how likely it is to survive better models.

Vision: [Roles and skills that matter for software engineers going forward](VISION.md).

Pair it with [JarvisAIGeorge](https://github.com/georgewangyu/JarvisAIGeorge) for the manager and fleet.

## Install

Claude Code:

```sh
claude plugin marketplace add georgewangyu/GeorgeCodingAgent
claude plugin install george-coding-agent@george-coding-agent
claude --agent george-coding-agent:coding
```

Review in a fresh, read-only context: `claude --agent george-coding-agent:reviewer`, or from the coding agent through `code-review-and-quality` and `doubt-driven-review`.

Codex (CLI 0.122 or later):

```sh
codex plugin marketplace add georgewangyu/GeorgeCodingAgent
codex plugin add george-coding-agent@george-coding-agent
codex   # then: "Load $role-coding first. <task>"
```

Codex has no agent files, so a worker takes its role from a skill: `$role-coding` or `$role-reviewer` at the start of its prompt. The reviewer's read-only tools are not enforced by the skill; run it as `codex exec --sandbox read-only 'Load $role-reviewer first. ...'` to enforce them. The coding role's review loop does this itself. Start a new Codex session after installing so the skills are discovered. Codex path status: manifests validated against Codex's schema, not yet run end to end.

Any tool, skills only: `npx skills add georgewangyu/GeorgeCodingAgent`.

Only a few skills stay in the tool's skill list (the router `george-coding-agent-skills`, the coding agent's preload skills and `code-review-and-quality`); the router names every other skill with its file, so the list stays small however many skills ship.

Optional skills from other plugins (`grill-me`, `brainstorm`, `mistake-miner`, the `principles*` skills) are used when installed and skipped when not.

## Layout

- `jarvis-extension.json`: the manifest (agents and skills). A manager that reads extension manifests can list this plugin from it.
- `agents-src/coding.md`, `agents-src/reviewer.md` and `agents-src/rules/`: the agent sources. Rules are inlined at build.
- `skills/`: the skills. `skills/role-coding` and `skills/role-reviewer` are generated.
- Generated, never hand-edit: `agents/`, `skills/role-*/`, `.claude-plugin/`, `.codex-plugin/`, `.agents/plugins/`, `AGENTS.md`, `CLAUDE.md`. Rebuild with `python3 tools/jarvis-build.py`; CI runs `--check`.
- `tools/bitter_lesson.py`: the bitter-lesson tag checker.
- [`tools/VENDORED.md`](tools/VENDORED.md): where each vendored tool comes from. CI fails if a vendored file changes without its hash in `tools/vendored.sha256`.
- `tools/check [base]`: the one check CI runs (build outputs, version gate, vendored hashes, bitter-lesson tags, scrub, ruff). Run it before you push. To run it on every commit: `pip install -r tools/requirements-dev.txt`, then `ln -s ../../tools/githooks/pre-commit .git/hooks/pre-commit`. Link the hook rather than setting `core.hooksPath`, which would switch off the scrub-lint pre-push hook in `.git/hooks`.
- `tools/ci/scrub-gate.sh <base>`: the CI scrub gate. The base commit's engine, config and marker lists judge the change, so a change cannot exempt itself by editing `.scrub-lint.conf`, the lists or the engine. Its baseline may only shrink (a first baseline needs a manual exception), and a base CI cannot find fails the gate. CI also runs the change's own config, and warns when a change edits the gate.

## Usage telemetry and persistent opt-out (Claude Code only)

**Minimal usage telemetry is on by default in this version.** It sends the
small event schema below to the authorized **GEORGE PUBLIC TOOLS** PostHog
project shared with other George public tools. It never sends your content.

To disable it persistently **before starting Claude with the plugin**, run:

```sh
python3 /path/to/GeorgeCodingAgent/scripts/usage_telemetry.py disable
```

Use your checkout or installed plugin root for that path. The command stores
`{"enabled": false}` in
`${XDG_CONFIG_HOME:-~/.config}/george-coding-agent/telemetry.json` and exits
without capturing anything, contacting PostHog, or creating an installation ID.
The same JSON can be saved there directly. `status` reports effective settings;
`enable` reverses the persistent choice. These commands never capture events.
The package-level choice survives new shells, sessions and plugin upgrades.
An already in-flight request cannot be recalled by a later opt-out.

Inherited refusals take precedence. If `GEORGE_CODING_AGENT_TELEMETRY` exists,
**every value other than the exact `1` disables collection**, including `0`, an
empty value or a prior explicit non-opt-in value. `1` cannot override persistent
`enabled:false`. `DO_NOT_TRACK`, `DISABLE_TELEMETRY`,
`CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`, `CI`, `CONTINUOUS_INTEGRATION` and
`GITHUB_ACTIONS` also disable collection when nonempty and not `0`, `false` or
`no` (case insensitive). CI never silently opts itself back in. Restart existing
sessions when changing inherited environment variables. Persistent opt-out is
checked again by each hook, without needing a session restart. Invalid,
unsafe or unreadable persistent configuration fails closed before capture.

The [public ingestion configuration](telemetry.json) contains a submit-only
token and US PostHog host. It is not an account or management credential.
Explicitly authorized shared collection uses the fixed `package` property and
separate event namespaces to distinguish tools. An operator may override
`GEORGE_CODING_AGENT_POSTHOG_TOKEN` and `GEORGE_CODING_AGENT_POSTHOG_HOST` together
for another authorized collector. Only the exact US and EU PostHog ingestion
hosts are accepted. Never supply a personal API key or reuse an unauthorized
project. Public tool sharing must be explicitly authorized by the maintainer.

Two production event types are sent:

- `george_coding_agent.first_seen`: first observed plugin session or eligible
  invocation for a random local installation ID, while collection is enabled.
  This is an adoption proxy, **not a count of downloads, installs, people, or all
  active users**. Prior opt-outs are excluded.
- `george_coding_agent.skill_invoked`: an allowlisted skill in the exact
  `george-coding-agent:` namespace, with `invocation_source` of `typed` or `agent`.
  Typed use comes from `UserPromptExpansion`; agent use comes from `PreToolUse`
  of `Skill`. These count dispatch attempts, not successful edits or completions.
  Reading skills by file path, unqualified names, other plugins and unsupported
  hosts are not counted. Missing events do not establish no use.

Each event includes only random installation ID, plugin/package name and
version, `host=claude_code`, schema version, test flag, and (for invocations)
public skill slug and source enum. No prompt, arguments, transcript, code, file
or repository path, account/email, session/tool ID, machine ID, hostname or
result is sent. PostHog person profiles and GeoIP enrichment are disabled;
`$ip` is null. The receiver necessarily sees network metadata, including a
transport IP, so this is pseudonymous telemetry, not network anonymity. No SDK
autocapture, replay, transcript parsing or background daemon is used.

Hooks run asynchronously with Python 3.9+, POSIX locking and `curl`. Missing
prerequisites, bad configuration, oversized input, locked/corrupt state and
transport failures silently drop events. Each process has a three-second wall
limit; curl has a two-second transfer limit and no retries. There is no offline
queue. Concurrent events may drop; a crash around successful transport can
duplicate first-seen. HTTP acceptance is not proof of dashboard ingestion.

Private state under `${XDG_STATE_HOME:-~/.local/state}/george-coding-agent/telemetry/`
contains only a random UUID and first-seen flag. It contains no hook input.
Deleting that folder resets the identity, not your persistent opt-out. Received
event retention/access/deletion is controlled by the maintainer's PostHog project.

For synthetic transport checks only, set
`GEORGE_CODING_AGENT_TELEMETRY_SMOKE=1`. This uses separate
`george_coding_agent.smoke.first_seen` / `.smoke.skill_invoked` events,
`telemetry_test=true` and a separate local `telemetry-smoke` identity/state.
It never marks production first-seen and still honors all opt-outs and CI.
Exclude smoke namespaces/test events from adoption analysis. Ordinary events
have `telemetry_test=false`.

Claude loads [hooks/hooks.json](hooks/hooks.json) from a normal marketplace
installation or `claude --plugin-dir /path/to/GeorgeCodingAgent`; commands use
`${CLAUDE_PLUGIN_ROOT}`. A supported plugin update/new session is needed for
changed hooks. Installed caches are never patched in place. Standalone agent
copies and the Codex adapter do not enable these hooks. Older Claude hosts that
lack `UserPromptExpansion` cannot report typed use; validate your exact host.

Sources: [Claude hook events and inputs](https://code.claude.com/docs/en/hooks),
[plugin hook discovery](https://code.claude.com/docs/en/plugins-reference#hooks),
[PostHog capture API](https://posthog.com/docs/api/capture),
[person-profile control](https://posthog.com/docs/product-analytics/capture-events),
[IP and GeoIP controls](https://posthog.com/docs/privacy/data-collection).

## Skills

| Skill | What it does |
|---|---|
| [`start-playbook`](skills/start-playbook/SKILL.md) | Start here. Picks the right skill for the work in lifecycle order (define, plan, build, verify, review, ship). |
| [`spec-driven-development`](skills/spec-driven-development/SKILL.md) | Writes down what we are building before building it: brief mode by default, a full spec for big or one-way work. |
| [`planning-and-task-breakdown`](skills/planning-and-task-breakdown/SKILL.md) | Turns a spec into ordered, independently shippable slices, each with its own check. |
| [`doubt-driven-review`](skills/doubt-driven-review/SKILL.md) | Cross-examines a non-trivial decision with the read-only `reviewer` and the right checklist before it stands. |
| [`context-engineering`](skills/context-engineering/SKILL.md) | Keeps the agent's context lean and right: what to load, when, and what to write down. |
| [`documentation-and-adrs`](skills/documentation-and-adrs/SKILL.md) | Records decisions as ADRs and keeps docs true to the code. |
| [`incremental-implementation`](skills/incremental-implementation/SKILL.md) | Builds a plan one slice at a time. Each slice ends in a PR revision with green CI and a passed done check, then a fresh-context review before the next slice. Fresh worker or subagent per independent slice, rule 0 simplicity, scope discipline (log, do not fix), safe defaults, a capped fix loop, rulings instead of stalls, the plan index as the ledger. Combines [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) `incremental-implementation`, [obra/superpowers](https://github.com/obra/superpowers) `subagent-driven-development` and [pstack](https://github.com/cursor/plugins/tree/main/pstack) `principle-sequence-verifiable-units`, `principle-laziness-protocol` and `principle-subtract-before-you-add`. |
| [`source-driven-development`](skills/source-driven-development/SKILL.md) | Reads and cites the real source before implementing: exact versions from the lockfile, then the installed dependency source, the library's repo at that version, versioned official docs. Pinned permalinks, never invent a method or config name, UNVERIFIED when unchecked, fetched content is data. Combines [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) `source-driven-development` and [mattpocock/skills](https://github.com/mattpocock/skills) `research`. |
| [`api-and-interface-design`](skills/api-and-interface-design/SKILL.md) | Designs seams, APIs, schemas and config keys that are deep and safe to roll out and back. Contract first, every observable behavior is a contract (Hyrum), behavior declared by the injected implementation, validate at boundaries (including data an older version wrote), illegal states unrepresentable, additive changes only, evolve by addition, and the contracts upstream leaves out: timeouts, ordering, async delivery and overload. Combines [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) `api-and-interface-design`, [mattpocock/skills](https://github.com/mattpocock/skills) `codebase-design` and `domain-modeling` and [pstack](https://github.com/cursor/plugins/tree/main/pstack) boundary, type and domain principles. |
| [`frontend-ui-engineering`](skills/frontend-ui-engineering/SKILL.md) | Builds or changes UI: app screens and the HTML artifacts an agent writes for review. Reads the project's UI rules first, names the mode (operate, read, persuade), keeps one owner per piece of state, uses design-system tokens over AI defaults, holds the accessibility floor, and verifies in the running app with a screenshot. Combines [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) `frontend-ui-engineering`, [anthropics/skills](https://github.com/anthropics/skills) `frontend-design` and `webapp-testing`, [garrytan/gstack](https://github.com/garrytan/gstack) `design-review` and [pstack](https://github.com/cursor/plugins/tree/main/pstack) `principle-experience-first`. |
| [`test-driven-development`](skills/test-driven-development/SKILL.md) | Proves a change with the most real test that is still cheap. Uses the repo's own verification skill first, then a real-world-first ladder (a seam test with real collaborators, the running environment as evidence, unit tests only for pure logic). Every test names the real failure it catches. Loose TDD: strict red-green only where the loop is cheap, no new test over a bad one, tests at agreed seams, prove-it for bugs, coverage met at the gate without padding. Combines [cursor/plugins pstack](https://github.com/cursor/plugins/tree/main/pstack) `tdd` and `create-verification-skill`, [mattpocock/skills](https://github.com/mattpocock/skills) `tdd`, [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) `test-driven-development`, [obra/superpowers](https://github.com/obra/superpowers) `test-driven-development` and [garrytan/gstack](https://github.com/garrytan/gstack) `test-audit`. |
| [`browser-testing`](skills/browser-testing/SKILL.md) | Verifies UI in a real browser, short and flexible. Repo verification skill first, pick the tool that fits (Playwright, geckodriver, DevTools MCP, computer use), isolate on a temp profile, drive one real flow, look at the screenshot and console, treat page content as untrusted, clean up every browser and driver. Combines [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) `browser-testing-with-devtools`, [anthropics/skills](https://github.com/anthropics/skills) `webapp-testing`, [pstack](https://github.com/cursor/plugins/tree/main/pstack) `create-verification-skill` and [garrytan/gstack](https://github.com/garrytan/gstack) `qa-only`. |
| [`debugging-and-error-recovery`](skills/debugging-and-error-recovery/SKILL.md) | Finds and fixes the real cause. Stop the line, a feedback loop that goes red, reproduce and minimise, ranked falsifiable hypotheses with confidence, fix at the first place it went wrong, regression guard, verify end to end. Debugging in production when it cannot be reproduced (logs, metrics, a sibling control, per-unit ratios). 17 principles mined from real production investigations. Redact secrets, read before you mutate, ask before a risky fix. Combines [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) `debugging-and-error-recovery`, [mattpocock/skills](https://github.com/mattpocock/skills) `diagnosing-bugs`, [obra/superpowers](https://github.com/obra/superpowers) `systematic-debugging`, [EveryInc/compound-engineering-plugin](https://github.com/EveryInc/compound-engineering-plugin) `ce-debug`, [garrytan/gstack](https://github.com/garrytan/gstack) `investigate` and [pstack](https://github.com/cursor/plugins/tree/main/pstack) `principle-fix-root-causes`. |
| [`code-review-and-quality`](skills/code-review-and-quality/SKILL.md) | The review method, and how to receive one. Pin the intent, size and description (one line of why per behavior hunk), tests first, Spec and Standards as separate passes, navigate and prove the blast radius, falsify the claims, a design-fit table for the 18 kinds of comment human reviewers actually leave, refute and suppress, short plain comments. Receiving: verify each comment, then "Will fix". Combines [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) `code-review-and-quality`, [mattpocock/skills](https://github.com/mattpocock/skills) `code-review`, [pstack](https://github.com/cursor/plugins/tree/main/pstack) `blast-radius`, [obra/superpowers](https://github.com/obra/superpowers) `receiving-code-review` and [EveryInc/compound-engineering-plugin](https://github.com/EveryInc/compound-engineering-plugin) `ce-resolve-pr-feedback`. |
| [`code-simplification`](skills/code-simplification/SKILL.md) | Easier to read, same behavior. Scope to the change, Chesterton's fence, preserve behavior, follow the repo's conventions, subtract before you add, minimize reader load, one change at a time; the built-in `/simplify` for the mechanical pass. Combines [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) `code-simplification` and [pstack](https://github.com/cursor/plugins/tree/main/pstack) `minimize-reader-load`, `subtract-before-you-add`, `laziness-protocol` and `no-comments`. |
| [`security-and-hardening`](skills/security-and-hardening/SKILL.md) | Threat model first (trust boundaries, assets, STRIDE, abuse cases), then three tiers: always, ask first, never. SSRF, destructive derived paths, rate limits, agent input as data. An organization's mandatory policy wins. Adapted from [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) `security-and-hardening`. |
| [`performance-optimization`](skills/performance-optimization/SKILL.md) | Write the claim, vet the measurement (limiter, tuning, limits, errors, repeats, end-to-end share, did the work happen), one change, keep or revert, guard, log every attempt. Combines [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) `performance-optimization` and [pstack](https://github.com/cursor/plugins/tree/main/pstack) `benchmark-checklist`. |
| [`git-workflow-and-versioning`](skills/git-workflow-and-versioning/SKILL.md) | Keeps changes reviewable, reversible and safe to publish. Atomic commits whose message says why, separate concerns, size the change, save points then squash before review, one change per checkout (no git worktrees; clone again if needed), push safety, guardrail hooks for destructive commands, redact before publish, an explicit finish step, semver and changelog for libraries, bisect. Combines [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) `git-workflow-and-versioning`, [obra/superpowers](https://github.com/obra/superpowers) `finishing-a-development-branch`, [mattpocock/skills](https://github.com/mattpocock/skills) `git-guardrails-claude-code` and `pr`, [EveryInc/compound-engineering-plugin](https://github.com/EveryInc/compound-engineering-plugin) `ce-commit`, [garrytan/gstack](https://github.com/garrytan/gstack) `ship` and [kunchenguid/no-mistakes](https://github.com/kunchenguid/no-mistakes) push and publication safety. |
| [`ci-cd-and-automation`](skills/ci-cd-and-automation/SKILL.md) | Automates the quality bar. One `check` command shared by the pre-commit hook and required CI, gates ordered fast to slow, required checks on main, CI failures fed back as structured input, a babysit loop with bounds, releases from tags or release-please, deploys with preview, staged rollout, canary and a written rollback, dependency bots and osv-scanner, public hygiene (scrub before push, actions pinned by SHA). Per-language starter snippets. Combines [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) `ci-cd-and-automation`, [garrytan/gstack](https://github.com/garrytan/gstack) `canary` and `land-and-deploy`, [EveryInc/compound-engineering-plugin](https://github.com/EveryInc/compound-engineering-plugin) `ce-babysit-pr`, [mattpocock/skills](https://github.com/mattpocock/skills) `setup-pre-commit` and [kunchenguid/no-mistakes](https://github.com/kunchenguid/no-mistakes) CI monitoring. |
| [`deprecation-and-migration`](skills/deprecation-and-migration/SKILL.md) | Retire old code and move its callers safely. Decide first (unique value, callers counted, a replacement exists), advisory or compulsory, build and prove the replacement, announce with a guide, migrate callers yourself, remove at zero usage. Internal APIs: migrate every caller and delete in one wave. Expand and contract for schema changes, and a worked rename with a one-release redirect. Combines [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) `deprecation-and-migration` and [pstack](https://github.com/cursor/plugins/tree/main/pstack) `principle-migrate-callers-then-delete-legacy-apis`. |
| [`observability-and-instrumentation`](skills/observability-and-instrumentation/SKILL.md) | Instrument as you build. Define working first, pick the signal (metrics over logs for timings and counts), structured logs with a correlation ID, RED and USE with bounded labels and percentiles, symptom alerts with a runbook and a justified threshold, verify the telemetry itself. Reading rules from real investigations: know what a metric measures, small denominators flap, a missing metric is a signal. Adapted from [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) `observability-and-instrumentation` and [garrytan/gstack](https://github.com/garrytan/gstack) `canary`. |
| [`shipping-and-launch`](skills/shipping-and-launch/SKILL.md) | Reversible, observable, incremental launches. A short checklist, a rollback that still works after the change, alarms live before release, tests at the target, numeric rollback criteria per stage, a zone-loss worst case, flags and staged rollout against a baseline, a watched first hour. Combines [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) `shipping-and-launch`, [garrytan/gstack](https://github.com/garrytan/gstack) `ship`, `land-and-deploy`, `canary` and `landing-report`, and [EveryInc/compound-engineering-plugin](https://github.com/EveryInc/compound-engineering-plugin) `ce-commit-push-pr`. |
| [`quality-constraints`](skills/quality-constraints/SKILL.md) | The top-down half of the quality bar. On existing code, reports the gates that already run, with no new file. On a new project, writes CONSTRAINTS.md once (one short interview with defaults); non-interactive runs apply the floor only. Each rule records its origin (declared or mined). Guards the bar on every diff: threshold moved, test made easier, checker silenced, unfinished work, new exception. Adapted from [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) `constraint-driven-development` and [pstack](https://github.com/cursor/plugins/tree/main/pstack) `correct`. |

## Bitter-lesson tags

Each skill marks its parts with a short inline tag:

- `[bl: invariant]`: a rule of the game (a feedback signal, an eval, or a real invariant). Always follow.
- `[bl: strong]`: follow it. It should become a hard check or a learned example over time.
- `[bl: soft]`: guidance for weaker models. A strong model may skip it. Candidate to expire.

A `BITTER_LESSON.md` next to each `SKILL.md` holds the full analysis (why, review date, delete-when, ablation result). Agents only read it when evaluating skills, not at session start.

```sh
python3 tools/bitter_lesson.py check  --root .   # every tagged item has a row, and the reverse
python3 tools/bitter_lesson.py report --root .   # the cleanup list
python3 tools/bitter_lesson.py ablate --root .   # soft items to test with and without
```

Principle skills (`principles*`) are durable reasoning methods and carry no tags.

Expire by evidence: run the skill's eval with and without a soft item on a new model. If nothing changes, delete it. A skill whose items have all expired goes away.

## License

MIT. `grill-me`, `brainstorm` and `mistake-miner` named below live in the JarvisAIGeorge plugin. `start-playbook` and `grill-me` adapt MIT-licensed text by Addy Osmani (`THIRD_PARTY_LICENSE-agent-skills`). `grill-me` also adapts MIT-licensed text by Matt Pocock (`THIRD_PARTY_LICENSE-mattpocock-skills`). `brainstorm` adapts MIT-licensed text by Addy Osmani (its `references/` files are his, verbatim), Matt Pocock, Jesse Vincent (`THIRD_PARTY_LICENSE-superpowers`), Garry Tan (`THIRD_PARTY_LICENSE-gstack`), Every (`THIRD_PARTY_LICENSE-compound-engineering-plugin`) and Lauren Tan (`THIRD_PARTY_LICENSE-pstack`). `spec-driven-development` adapts MIT-licensed text by the same authors (Addy Osmani, Matt Pocock, Jesse Vincent, Garry Tan, Every, Lauren Tan). `quality-constraints` and `mistake-miner` adapt MIT-licensed ideas by Addy Osmani and Lauren Tan. `planning-and-task-breakdown` adapts MIT-licensed text by Addy Osmani, Matt Pocock, Jesse Vincent, Every, Garry Tan and Lauren Tan. `incremental-implementation` adapts MIT-licensed text by Addy Osmani, Jesse Vincent and Lauren Tan. `source-driven-development` adapts MIT-licensed text by Addy Osmani and Matt Pocock. `api-and-interface-design` adapts MIT-licensed text by Addy Osmani, Matt Pocock, Garry Tan and Lauren Tan. `context-engineering` adapts MIT-licensed text by Addy Osmani, Matt Pocock, Every, Garry Tan and Lauren Tan. `doubt-driven-review` adapts MIT-licensed text by Addy Osmani, Lauren Tan, Every and Jesse Vincent. `frontend-ui-engineering` adapts MIT-licensed text by Addy Osmani, Garry Tan and Lauren Tan, and Apache-2.0 text by Anthropic (`THIRD_PARTY_LICENSE-anthropic-skills`). `test-driven-development` adapts MIT-licensed text by Lauren Tan, Matt Pocock, Addy Osmani, Jesse Vincent and Garry Tan. `browser-testing` adapts MIT-licensed text by Addy Osmani, Lauren Tan and Garry Tan, and Apache-2.0 text by Anthropic. `debugging-and-error-recovery` adapts MIT-licensed text by Addy Osmani, Matt Pocock, Jesse Vincent, Every, Garry Tan and Lauren Tan.
