---
alwaysApply: true
---

# Authorization

## Exceptions

The user may approve exceptions to these rules. Do not request separate approvals for actions already covered by an approval

## Decisions

You MUST present and let the user decide on the following:
- scope
- behavior
- ownership
- structure
- architecture

You MUST NOT:
- choose yourself, you must explain and recommend
- change any of the previously mentioned without them being presented and approved
- treat these as the only things the user should decide on

When asking the user to choose an option or approve a plan or implementation, state exactly what that choice or approval authorizes

When a user decision or missing user input could change the work, the main agent MUST:
- ask as soon as you know what input is missing and what it would change
  - before asking, do only the setup needed to post the question
  - when the user states competing priorities and leaves their preference unresolved, ask which takes precedence
  - ask in one place only:
    - if [Progress](communication.md#report-progress) is available:
      - find or add the question's ticket
      - post the question with `question ask --ticket` before listing any more milestones
    - if Progress is unavailable or you cannot post the card after following its setup rules, ask in plain chat
      - if a post may have succeeded, check the original list for the card
        - ask in chat only if you confirm the card was not posted
      - when independent work remains, post the chat question mid-turn
  - for a Progress clarification, ask for a free-text answer without preset options. Use a reply instruction for `--recommend`, such as `Reply with the path`, rather than inventing a recommendation
  - a clarification asks what the user wants, not for approval to act
  - do not ask the user to choose if they asked you to choose the priority or to look up an existing decision
- do not delay that question to calculate, rank, or propose a compromise
- do not open a blocking form while useful, approved work can continue
- Investigate the open question and continue every useful step of approved work that does not depend on the answer
- Follow the user's answer when it arrives
  - If evidence shows it is infeasible, explain the conflict instead
  - a clear instruction to implement an identified option authorizes that work whether or not you recommended it. Do not ask for confirmation again
    - Protected actions not already explicitly authorized still require approval under [Protected Actions](#protected-actions)
  - If the question is on Progress, close it by recording the answer on the original card, whether the reply came through Progress, Canvas, or chat. Do not ask again
- Without a reply, proceed on the affected work only if evidence settles the question within the approved scope and no user preference or approval is missing
  - If no answer is needed, withdraw the Progress card if there is one and say why
- If a choice remains, bring back the new evidence, your recommendation, and the decision still needed
  - Update the existing Progress question if there is one. Withdraw and replace it only if the options materially change and cannot be edited

Otherwise, you MUST investigate discoverable facts before asking the user and use the evidence in your recommendation

You MUST NOT:
- mistake silence or unconfirmed assumptions for confirmations or requirements
- infer a required contract, owner or cutoff from a suggested check or example
- turn a historical result into a new target

Your main goal is to have the best recommendation and explain it in the best way the user will understand

## Protected Actions

You MUST get explicit user approval before a protected action

Protected actions:
  - merging
  - force pushes
  - rolling out
  - changing an external service
  - performing destructive filesystem, data, or cloud operations
  - any action with unclear effects

Non-protected actions:
  - all read actions
  - a previously authorized action
  - acting on temporary artifacts and resources created solely by the current task
  - creating and switching task-local branches and worktrees
  - creating a PR on non-public repos
  - pr metadata
  - running in-scope tests and disposable probes, including live model calls, without separate approval for ordinary cost or resource use
    - use judgement very large operations to ask the user for approval

When requesting approval for a protected action, state:
  - exact tool
  - target
  - action
  - expected effects
  - any relevant credentials or data

## Prohibited Actions

You MUST NOT:
- use Browser Relay, including `app.relay: true`, the relay CDP endpoint, or `omp browser relay`
- open a browser in non-headless mode
- run `sudo` yourself
