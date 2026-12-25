# Conversation Compass architecture

**Difficult Conversation Preparation Coach** · System design and early prototyping

[Example journey](example_journey.md) · [AI safety and evaluation](ai_safety_and_evaluation.md)

A user preparing to negotiate a deadline may tell the coach what they are willing to concede. If the simulated manager opens the rehearsal by asking for that exact concession, the exercise has already failed. The manager learned something the user never chose to say.

This example shaped two design decisions. The application should assemble a different context for each role, and the backend should decide whether a proposed action is allowed. A language model can help choose the next question without gaining permission to read every note or save a conversation.

> **Project status.** This document describes the proposed architecture. A small scripted prototype explored specific validation rules. The complete application and the agentic workflow have not been released.

## A local text session comes first

The first milestone is a complete text session that can run locally with cloud inference, agentic action selection and retrieval disabled. A user should be able to prepare an opening, edit a conversation map, rehearse, review feedback and leave with a short brief. Someone who only wants help with an opening can stop there.

I chose a modular monolith so one backend can coordinate session state, permissions and model requests. The modules below describe responsibilities within the application. They can change independently without requiring a separate service for each role.

| Component | Design responsibility |
| --- | --- |
| React, TypeScript and Vite | Present editable drafts, show what the user has confirmed and offer clear controls for pausing, correcting or declining. |
| Python and FastAPI | Validate requests, manage the current session revision and check permissions before releasing results or applying changes. |
| Coaching workflow | Select an eligible coaching activity using the user's stated goal, current stage and applicable restrictions. |
| Context builder | Assemble only the facts, instructions and conversation turns the active role may use. |
| Model interface | Use Ollama for local inference. A future GroqCloud option would require separate authorization. |
| PostgreSQL | Store only authorized content. Saving a preparation brief does not grant permission to retain a rehearsal transcript. |

## How one turn moves through the system

Consider a user who asks to practise responding to pushback. The proposed request path has five steps.

1. **Check the request.** Confirm the scope of the rehearsal. Keep the user's account of the situation separate from assumptions about the other person's motives.
2. **Build the role context.** Select the shared deadline, the user's spoken opening and the agreed scenario. Exclude private fallback options before sending anything to the model.
3. **Generate a candidate.** Ask the simulated counterpart for a plausible response. Treat that response as rehearsal dialogue. It cannot update the record of what the real manager said.
4. **Recheck before delivery.** Confirm that the turn is still active and the underlying plan has not changed. Check the candidate against the role's disclosure limits. Suppress a cancelled or stale result.
5. **Return control.** Let the user respond, pause, revise the plan or end the exercise. Any request to save content requires its own permission check.

A revision check matters even when the generated text is accurate. If the user corrects a delivery date while the model is drafting a summary, the old summary no longer represents their plan. The backend should discard it and offer to regenerate from the corrected version.

## What each AI role may see

The conversation map is an editable planning record. The model receives a task-specific selection from it. A single shared transcript would make it too easy to carry confidential details from preparation into rehearsal.

| Role | Relevant input | Information to withhold |
| --- | --- | --- |
| Preparation coach | Confirmed facts, goals, open questions and private alternatives the user wants help exploring | Unrelated records and unsupported claims about the other person |
| Simulated counterpart | Agreed scenario, permitted background and statements made during practice | Private concessions and undisclosed planning notes |
| Feedback coach | Agreed practice goal and authorized, observable turns | Undisclosed alternatives and invented dialogue presented as evidence |

The role boundary applies to summaries as well as original text. A paraphrase can disclose a private concession even when it contains none of the original words. The [evaluation plan](ai_safety_and_evaluation.md) describes how to check this boundary.

## Where agentic decisions fit

| Stage | Scope | Decision to make |
| --- | --- | --- |
| 1 · Professional Intelligence | Local coaching with explicit rules and structured guidance | Can a user complete a useful session while retaining control of the plan? |
| 2 · Decision Intelligence | A bounded agent proposes the next coaching activity | Does it choose more appropriate next steps than the rule-based workflow under the same constraints? |
| 3 · Knowledge Intelligence | Selective lookup of authorized guidance | Does retrieval improve relevance or grounding enough to justify the added complexity? |

In Stage 2, the model might suggest rehearsing an objection when the user has only asked for a sentence. The backend checks whether the activity is eligible and whether it needs confirmation. The user can decline and keep editing. An invalid proposal returns to a permitted rule-based option or stops the activity.

For Stage 3, start with direct lookup when approved guidance is insufficient. Check source permissions, purpose and version before use. Consider semantic search with pgvector only if comparisons show a benefit. Voice interaction remains a separate research question.

## Failure behaviour

If local inference fails, the application should preserve the user's current edit in the active session and offer a retry. It should never silently send the conversation to a cloud provider. If the user withdraws permission during generation, the backend must recheck the pending operation before releasing or storing the result.

[Follow a deadline rehearsal](example_journey.md) · [Review the validation evidence](ai_safety_and_evaluation.md)
