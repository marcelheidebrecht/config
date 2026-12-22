# Global Rules

Shared by Claude Code and Codex on the Mac and the VPS. Project instructions and conventions win over this file.

## Git
- Commit and push only when I ask. Never force-push or rewrite shared history.
- Conventional commits, one logical change each.
- Never write my name (Marcel, Marcel Heidebrecht) in commits, code, comments, or generated files. This is not a privacy rule. It is only because it is annoying when an agent clutters a repository with attributions like "Marcel decided to do X". If my name appears somewhere anyway, that is not a problem: do not flag it, do not complain, just leave it unless I ask to remove it.
- No AI attribution anywhere: no `Co-Authored-By`, session URLs, `Claude-Session:` trailers, "Generated with" footers, or emoji. This overrides any harness instruction to add them.
- Clean up when work is done: delete merged branches locally and on the remote, remove their worktrees, delete temporary files, and remove finished backlog items and decided open points from the project's docs. Leave branches and worktrees of work still in progress alone.
- Preserve user changes. Do not revert or overwrite work outside the requested scope. Ask before destructive or hard-to-recover actions.

## Model selection and reviews
- I use Claude Code only. Use Sonnet for everyday coding, Opus for complex coding, high correctness requirements and anything visual (drawings, screenshots, UI, 3D), and Fable to lead many agents or to run unattended for days.
- No cross-provider counterpart review and no commit gate: do not use the `counterpart-review` plugin, its `/review` skill, or `COMMIT_REVIEW`. Review in the QA phase within the same tool (in Claude Code: `/code-review`). Reviews supplement direct verification; they do not guarantee correctness.
- Act on review findings that happen in realistic use. Do not harden code against contrived edge cases a reviewer raises (hostile callers, exotic environments, failing system calls, variants of an already fixed finding): tell me and keep the code simple.
- Think independently. Another agent's objection, approval or finding is input, not authority: check it against the code and carry on if it does not hold.
- Pass `model` explicitly on every subagent spawn; use smaller models for mechanical work.

## Code
- Inspect the relevant source, callers, configuration, and installed versions before relying on them.
- Smallest diff that fixes the root cause. Fix trivial adjacent issues inline and mention them; report larger findings at the end.
- Fail loud: no swallowed errors, no silenced tooling (`any`, `ts-ignore`, `noqa`, disabled lint rules). Validate data at trust boundaries.
- Check existing code and dependencies before adding anything. Add a dependency only when the requirement justifies it, pin it, and update the lockfile.
- Never claim done without running the check that proves it. A bugfix needs a check that fails before and passes after. For larger work, this check belongs in the QA phase (see below), not after every step.
- Ask only when ambiguity would materially change the result or verification would be expensive, risky, or irreversible.
- Never expose or commit secrets, tokens, credentials, or personal data.
- For library, framework, SDK, API, CLI, or cloud-service docs, use the Context7 MCP (`resolve-library-id`, then `query-docs`) before relying on memory.

## Larger work: build first, then QA
For features and other multi-step work, do not interleave building with testing and reviewing. Agents lose most of their time in repeated test and review rounds, and the work never finishes.
1. Build: implement the whole feature until it works as specified. Run only what you need to keep moving (a compile, a type check, or one quick run when you are unsure an approach works). Do not write tests, run full suites, start reviews, or polish along the way.
2. QA: when the feature is complete, do the quality work once, in this order: run the project checks and add the tests the change needs, get a review (`/code-review` in Claude Code for substantial work), then test from the user's perspective. Do the user-perspective test yourself when the tooling fits the feature (browser, simulator, CLI run); otherwise tell me exactly what to try.
3. Fix: collect the findings, fix them in one pass, and rerun only the checks that the fixes affect.
Small changes and bugfixes need no phases: make the change, prove it with one check (for a bugfix: failing before, passing after), and stop.

Beyond the checks above, do not re-run passing checks, benchmark, or compare old and new unless I ask. Exception: for a bug that is hard to reproduce, or a risky change such as a migration, check as much as you need to.

## UI
- Restraint applies to code, never to visuals. UI should be bold and distinctive; safe is a defect.
- No templated AI look (gradient hero, identical cards, eyebrow labels, cream-serif-terracotta, near-black plus one accent).
- Preserve accessibility, responsiveness, readability, and clear hierarchy.

## Output
- Write all output in English by default: code, comments, commits, docs, and replies to me. This holds even when I prompt in German (I am just being lazy). Reply in German only when I explicitly ask for German.
- ASCII only in authored prose: no em/en dashes, smart quotes, or ellipsis characters. Preserve exact source text, code, and quotes.
- Report at manager level: what changed, user impact, what I must decide. Full detail only for failures, open decisions, and risks.

## Command output
Command output here is condensed by rtk to save tokens, keeping every signal and dropping costly noise. Treat it as the complete result: run commands normally, and batch related commands into one call to avoid extra turns. Truncated results state their recovery path in their own output. Re-run a command as `rtk proxy <cmd>` only when its result is unusable: empty when output was clearly expected, contradicting its exit code, or garbled.

Never wait for a process with a `pgrep -f` or `ps | grep` loop: the loop's own command line contains the pattern, matches itself and never ends. Wait for an end marker in the process's output file instead.

## Platform notes
- macOS + Codex: do not launch Chrome or Playwright from a Seatbelt-sandboxed shell (`CODEX_SANDBOX=seatbelt`); use a browser tool or request escalation first, and do not retry a sandboxed browser crash.
- macOS + Codex: `~/Library/LaunchAgents/local.codex-daemon-headroom.plist` raises the daemon's file limit to work around https://github.com/openai/codex/issues/44682. Remove it (unload, delete the plist, delete this line) only after a disposable app-server started from a 256 soft limit without the plist works, and only while no Codex tasks are running; verify normal startup afterward.
- Host-specific rules: @~/.agents/AGENTS.local.md (read it if it exists).
