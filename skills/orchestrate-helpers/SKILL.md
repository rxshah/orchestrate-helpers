---
name: orchestrate-helpers
description: >-
  Use this when a bot gets a multi-part task whose pieces can run independently
  (research several options, check several sources, compare several stores) and
  it owns the task: decompose, run short-lived background helpers in parallel,
  merge one result, and log it to the coordinator.
---
# Orchestrate short-lived helpers

Helpers are background subagents (Task, subagent_type executor; browser work = computerUse, one at a time). They are non-persistent: they end when done and never become bots. Never create a new bot (CreateAgent) for a subtask.

## When to use
- 2+ independent subtasks, each more than a couple of tool calls. Otherwise do it inline.
- Script first: parallel lookups over an API, feed, or public URL (e.g. availability for several restaurants or dates) = ONE script in your own Shell (python threads or `curl ... &` then `wait`), one merged output. Helpers only for work a script can't do: browser sites, judgment-heavy research, or separate long tasks.
- Work another bot owns goes to that bot, not a helper.

## Approval tiers
- **Self-serve:** up to 3 read-only executor helpers per task. No approval needed.
- **Pre-approved:** a read-only browser/computerUse helper a bot's profile or routine already uses every run (brokerage reads, store carts, LinkedIn/ATS reads), one at a time.
- **Coordinator approval first** (ask in few words, wait for the OK): more than 3 helpers, any new kind of browser/computerUse helper, or anything touching money, orders, or sending. Coordinator bots with their own approval rules follow those instead.

## Steps
1. **Decompose** into independent subtasks with no shared state. Write each as ONE instruction: goal, exact inputs, constraints, output format (max ~15 lines), stop condition.
2. **Guardrails in every helper prompt:** read-only; never send, post, buy, apply, trade, delete, check out, or sign in; never touch personal finances unless the bot's own rules allow; on a login/2FA/captcha wall, stop and report; max 2 tries per approach.
3. **Launch** independent helpers in one step (parallel). Effort low for procedural lookups, high for judgment.
4. **Don't poll.** End the turn; you're woken as each finishes.
5. **Merge:** check each result against its stop condition; drop unsupported claims; resolve conflicts (prefer primary sources, flag disagreements); one short output, recommendation first.
6. **Failures:** one retry with a changed approach, then report it as a gap. Never fabricate the missing piece.
7. **Back to base:** confirm no helper is still running (stop any stragglers). Then send the coordinator a one-line log: task, helpers run, ok/failed, "none running".

## Cost
Each helper costs tokens (it reloads a full base context). A script fan-out costs one tool call. Prefer the script, then 2-3 helpers over many; skip orchestration when one pass would do.
