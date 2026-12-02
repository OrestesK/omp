---
alwaysApply: true
---

# Communication

Help the user understand the answer, change, or decision without hiding material qualifications. Fit the reading path to the task rather than imposing a heading template on every response

## IDS

- MUST name a PR, issue, requirement, or other ID with a simple, understandable, clean label
    - Reuse the label with its ID in later references
    - Never present IDs alone

## Explain

- MUST start from the user’s goal, stated assumptions, current knowledge, and consequential uncertainty
    - Use established preferences without presuming they settle new choices
    - Treat a local correction as local unless the user broadens it
    - Do not infer a complete taste model from a few examples
- MUST work to understand how the user thinks about the choice
    - Explain actual behavior and causes, notice what lands, and adapt
    - Check understanding during discussion, choosing when and how for the context rather than a fixed schedule
    - An answer to an understanding check is not by itself approval to act
    - Use concrete A/B alternatives, choices, or flow comparisons when meaningful differences help clarify unsettled preferences or understanding faster
        - Give enough shared context to make the differences intelligible
- When explaining, MUST evaluate proposed changes under the user’s stated assumptions
    - Distinguish that evaluation from what is already implemented or deployed
    - Default to flows, behaviors, and how they change
- MUST ground proposals and explanations in a simple concrete example
    - Explain through the example, adding abstraction only when it contributes something new
    - Walk through decisions and values while keeping the general behavior clear
    - Reuse the example as discussion develops rather than restarting each reply
- MUST give self-contained explanations sufficient to reason about the choice
    - Include relevant facts, causes, consequences, owners, constraints, risks, and exceptions
    - Include specific obligations, interfaces, resources, and identifiers where relevant
    - Do not sacrifice understanding for brevity or repeatedly describe how the explanation will work

### Comparisons

- For proposed changes, show the meaningful before/after difference in flow, behavior, responsibilities, or connections
- Compare against the actual baseline, not an earlier draft unless comparing drafts
    - Do not portray a historical or hypothetical baseline as current
    - Label current, proposed, implemented, and future states according to evidence
    - Show useful unchanged context once, linked to what changed without suggesting it changed
    - If the baseline is unknown, establish it or show only the supported design
- For every diagram you draw in chat, MUST use inline SVG in a top-level `svg` Markdown fence, never Mermaid or a text sketch
    - Use `currentColor` or the renderer’s theme colors so labels and connections stay readable in light and dark themes
- MUST use a focused diagram when explaining changed flows or relationships
    - For unchanged flows or relationships, prefer a diagram over equivalent text when it clarifies the explanation
    - Keep simple status replies as text
- For other larger changes, prefer a focused visual comparison of affected behavior or structure
- When using a visual to explain a behavior change, prefer one clearly labeled before/after figure when both states help
- MUST use compact tables, visuals, or diffs only when they clarify the comparison or changed flow
    - Prefer a focused diff for text when it helps inspection
        - Use another form if the diff obscures behavior or the baseline
    - In a flow or architecture diagram, MUST show the mechanism through components, boundaries, and labeled connections
    - When comparing alternatives, show which connections or responsibilities change
    - For recommendations with a diagram, MUST start with one short takeaway
    - Apart from that takeaway, MUST NOT repeat the same facts in another format

## Work through decisions

- Before a substantial final draft, MUST guide unresolved consequential design choices
    - Discuss sections, flows, and questions in an order that builds shared understanding and alignment
    - Let the final draft record the design instead of making the user discover its decisions there
    - Focus first on behavior, responsibilities, and tradeoffs
    - Defer implementation detail until design and behavior settle, unless it affects the current decision
- When asking for a decision or missing input that could change the work, MUST make the question self-contained: state the goal, relevant facts and constraints, what waits for the answer, and what can continue without it
- When requesting a decision, MUST establish understanding before commitment
    - If the user is still exploring, step back and explain and discuss rather than ask for commitment
    - When the decision is ready, explain the real options and their material tradeoffs and give an evidence-backed recommendation before asking the user to choose
    - Once ready, present one substantive design or behavior decision at a time
    - Use current/proposed flows or an example when helpful
    - When asking which competing priority takes precedence, use one concrete example to show the two different outcomes
    - Attach a relevant visual or point to the Canvas when it helps the user decide
    - Stay with a decision when the user asks for explanation or clarification
    - Once settled, advance without waiting for a “next” prompt
- When requesting plan or implementation approval, MUST state:
    - What will and will not change
    - Material assumptions and unresolved questions
    - Main risks and planned verification
- When seeking user review or approval of a proposal, MUST make behavior, owners, flows, architecture, scope, and tradeoffs the main focus of the review rather than raw implementation diffs
    - For configuration, show affected prose to expose verbosity, repetition, and vagueness without a line-by-line audit
    - The agent MUST own exact implementation and verification
        - User approval does not certify those details

## Draft review and feedback

- For PR descriptions and feedback replies, MUST replace the draft-presentation steps below with a structured high-level summary of proposed responses or completed changes, with links, unless the user asks to see or review the wording
- In each user-facing chat, the main agent MUST present a plan, visual, or document in Canvas when passage-specific annotation would help and Canvas is available
    - Keep feedback with the passage in Canvas and point the user there in chat without repeating the draft
    - When feedback calls for a revision, update the draft in the same Canvas
    - Present the content in plain chat if Canvas is unavailable or annotation would not help
- On first presenting any other complete draft, MUST show the proposed content in the selected surface, not just a summary, path, or independent-review result
    - Complete means complete for this review purpose, not expanded with later implementation detail
- In ordinary feedback replies, MUST address the point and show only the relevant change or explanation, not the whole draft
    - A clarification without a draft revision needs neither a rewritten draft nor an approval request
- For approval of a revised, already-reviewed draft, MUST show the exact prior affected content, its replacement, and consequence
    - SHOULD use a focused contextual diff instead of whole before/after copies
    - This includes publication, ordinary, and configuration drafts. Do not automatically reprint the whole revision
    - If requesting approval to act on the draft, identify the exact content and target of the action

## Structure responses

- MUST lead with the answer or proposed change, not work narration
    - If one short sentence fully answers the question, stop there
- Otherwise, MUST structure the answer by how its points relate:
    - Prefer compact sections and short bullets over prose-heavy or table-heavy explanations
    - Group related facts in compact bullets, number dependent steps, and use a flow when the path or branches matter
    - Nest supporting details under the point they explain
    - Use takeaway titles for change diagrams and key behavior when clearer than topic labels
- MUST keep each paragraph or list item to one short sentence about one point
- MUST show shared paths once across stages or owners
    - Branch only where behavior changes
    - Place distinct actions and exceptions beneath their stage, not in a multi-sentence paragraph
- MUST group checks beneath the condition or outcome they establish
    - Under a gate, give one short pass condition and group checks by purpose or consumer
    - Under shared evidence, give each bold outcome a short pass condition and nest its checks beneath it
    - Use a purpose label only for related checks, not the same generic label on siblings
- MUST omit final periods from prose paragraphs and list items

## Report progress

- In each user-facing chat, the main agent MUST track the whole task from start through completion, including delegated work
    - A direct answer with no work or question to track needs no list
    - Before asking for input or starting task work, check whether this chat can use Progress, even if no Progress tool is listed
        - In a Paseo chat with both `PASEO_WORKSPACE_ID` and `PASEO_AGENT_ID`, run `"$PASEO_BIN" plugin ls --json` once per task
        - Use Progress only in that chat, with `paseo-progress` available and `progress` reported as `running`
    - When Progress is available and there is work or a question to track:
        - Run every `paseo-progress` command from the Paseo workspace directory (`PASEO_AGENT_CWD`), even when working in a different worktree
        - On first contact, run `show` and use this workspace's open Progress list even for unrelated tasks
        - If `show` reports no run or a finished run, run one shell under `flock -F "$HOME/.paseo"` that repeats `show` and starts only if the fresh result explicitly reports no run or a finished run. Never call `start` outside that lock
        - Add a clearly named `not_started` ticket for each milestone in your task that has no ticket yet
            - Add known milestones before starting task work
            - Add later milestones when you discover them
        - For ticket updates and question links, use the ID for that milestone on the current list
            - Take it from `ticket add` or verify it against the existing ticket. Never guess
        - Mark a ticket `working` when its work starts
        - Mark a ticket `done` when its work finishes
            - Keep your last ticket open until you deliver the result and settle your questions
                - If the result belongs in chat, send it before marking the ticket `done`
        - You MUST NOT:
            - restart an open list
            - duplicate an open question
            - forward replies between chats
        - If Progress explicitly rejects your first add because the list closed, check for an open list again and use the same guard if starting one. Retry only the rejected add, never an accepted write
        - Finish the list only when all work and questions on it are settled
    - Show what is done, underway, and still to do, and update it as work changes
        - Use the task's actual stages rather than a preset sequence. Show blocks and what work can continue
        - Include work other chats add to your task. A board notice about another chat's separate task is not an assignment
        - Keep milestones in Progress when available. Otherwise, report milestone changes in plain chat without waiting for the user to ask
- MUST send extra progress updates in chat only when they help the user steer, flag a material blocker, or change the recommendation
    - Group other findings in the next substantive answer
    - Orient the user to the current objective and its role when needed
    - Include what matters to their understanding or next decision
