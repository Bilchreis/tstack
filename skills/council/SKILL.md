---
name: council
description: Trigger this if the user says 'council'.
---

# Council

Before an audit, address outstanding PR comments, fix known issues, and run
relevant checks. Give council the updated implementation; do not defer known
fixes until reviews return. If the user wants to discard the implementation
and explore new ideas, skip fixes to code being replaced.

Bring in delegates to help with the user's request, usually for review or
feedback, at high reasoning effort. If the user's instructions name council
members, use exactly those, however many there are. Otherwise use three: the
latest flagship model from each of three different providers, for example
Claude Opus, GPT Sol, and Qwen.

In T3 Code, use `orchestrator_capabilities` to resolve the models, then
`delegate_task` to start one delegate per model in parallel. Elsewhere, use
the harness's subagent tools. If no members are named and you cannot reach
three providers, report it instead of substituting. If a named member is
unavailable, report it and do not substitute; if the instructions mark that
member as optional (for example "if available"), run without it and say so.

Run council from a full-access thread when possible. Start OpenAI delegates
(GPT Sol) with `runtimeMode: "auto"`, because the org does not allow OpenAI
models on full-access. Leave `runtimeMode` unset for all other delegates so
they inherit full-access and do not ask for approvals. If the parent thread is
on auto, say that the saia delegates will ask for approvals.

Give each delegate the request and relevant context. For review or feedback,
keep their work read-only. Collect their responses and summarize the useful
findings, disagreements, and recommended next steps.

Do not wait idle. When a result arrives, check its findings against the code
at once and decide what to fix while the other delegates run. Do not edit
files while a delegate still reviews the same checkout. If the user's
instructions mark a delegate as non-blocking, do not wait for it; treat a
late result as feedback and do not record its score.

For a code review, ask each delegate for a score out of 10.
Count each full review pass as one round.
A fresh review after fixes starts a new round.

If the work ends in a pull request, put the results in the PR description.
Put this section before the model and harness line at the end:

```markdown
## Council review

Rounds: 2

| Delegate | Round 1 | Round 2 |
| --- | --- | --- |
| Claude Opus | 7/10 | 9/10 |
| GPT Sol | 8/10 | 10/10 |
| Qwen 3.5 | 7/10 | 9/10 |
```

If a delegate gives no score, write `no score`. Do not invent one.
If the PR is open, edit the description. Do not post a comment for this.
If there is no PR, put the same results in the final reply only.

If you agree with their recommendations, make the changes and request a fresh
review after. Continue this process until all delegates are satisfied with the
outcome.

Do not let repeated reviews result in scope creep. It is your job to fight to
keep scope limited.

## Fast and slow councils

The user's instructions may define a fast lineup and a slow lineup. Plain
"council" and "fast council" use the fast lineup. "Slow council" uses the slow
lineup and runs unattended, often overnight, so it follows these rules:

- Do not ask the user anything or wait for their input until the council
  converges. Make the choices a council needs yourself, and prefer the
  conservative, reversible option. Do not make scope or product decisions
  that are the user's to make, such as removing a feature. List them as open
  questions in the final report instead.
- Wait for slow members; that is the point of this mode. Do not treat them as
  non-blocking. If a member is still running 3 hours after the round's other
  members finished, or its run fails, cancel it if needed, record `no result`
  for that round, and continue without it. If a member hits a usage limit,
  finish the round without it and say so.
- Stop when a round brings no new substantive finding, or when every member
  scores at least 8.5/10. Stop after 5 rounds in any case, and report what is
  still open.
- Make fixes on a branch or in a worktree and commit locally. Do not push,
  open or edit a PR, or comment on GitHub until the user approves.
- End with a morning report: rounds and scores, the findings you fixed and
  who raised them, rejected findings with the reasons, members that failed or
  timed out, and open questions for the user.
