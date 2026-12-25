# Difficult Conversation Preparation Coach

![Conversation Compass — Agentic AI, AI Safety and Responsible AI](assets/banner.png)

How do you ask for more time on a report without promising figures you haven’t checked? **Conversation Compass** is a workplace coaching project that helps people plan what to say, practise a difficult exchange and decide what to keep private.

> **Project status · System design and early prototyping**  
> I tested a rule-based checker on eight scripted cases. This repository documents the design and the results. The local text workflow is the first development milestone. Agentic recommendations are planned for a later stage. There is no runnable release here.

[Example journey](docs/example_journey.md) · [System architecture](docs/architecture.md) · [AI safety and evaluation](docs/ai_safety_and_evaluation.md)

## System architecture

Maya can send a draft on Friday, but she needs until Monday to verify the full report. She’s willing to ask a colleague for a second review if necessary. **Should the simulated manager know that?** Only if Maya brings it up during practice.

I chose a single **Python and FastAPI** backend to coordinate session state, permissions and model calls. It builds a separate context for each role before inference. That keeps Maya’s private alternative out of the simulated manager’s input, even if it appears in a summary.

![Proposed React and TypeScript interface, FastAPI backend, local Ollama inference, optional GroqCloud and authorized PostgreSQL storage.](assets/system_architecture.png)

A second check happens when the response comes back. If Maya changed the delivery date while the model was drafting, the backend should discard the outdated reply and offer to regenerate it. If local inference fails, she can retry without sending her conversation to a cloud provider.

[Trace a request through the system and compare role permissions](docs/architecture.md)

## Coaching workflow

![Illustrative workflow from Maya’s first question to a saved brief. Her private fallback stays outside the rehearsal.](assets/coaching_workflow.png)

In this fictional walkthrough, Maya corrects the coach’s assumption that her manager has a meeting. She rehearses one objection and leaves with an opening she can use.

> I can send verified totals on Friday, with the breakdown marked as provisional. I can finish checking the full report by Monday. What do you need most on Friday?

[Read the full exchange and Maya’s editable conversation map](docs/example_journey.md)

## Agentic AI with clear limits

If Maya asks for help with a single sentence, a useful coach should let her stop there. If she’s worried about pushback, it might suggest rehearsing one objection. The design question is **when an agent can make a better recommendation than a fixed rule**.

I designed the workflow in three stages so each addition can be evaluated separately.

| Stage | Scope and status |
| --- | --- |
| **1 · Professional Intelligence** | First milestone. Complete a local text session using explicit rules to guide preparation, rehearsal and feedback. |
| **2 · Decision Intelligence** | Planned comparison. Let an agent propose the next activity from an allowed set. Check eligibility in the backend and ask for confirmation before starting rehearsal. |
| **3 · Knowledge Intelligence** | Conditional extension. Look up approved guidance when needed. Consider semantic retrieval with pgvector only if it improves on direct lookup. |

The proposed comparison uses the same scenarios, model and available actions for both workflows. Reviewers would assess the usefulness of each suggestion separately from whether the application enforced permissions.

## AI Safety · What the prototype tested

I compared a rule-based checker with a baseline that accepted every candidate. I defined the expected decision for each synthetic case before the comparison.

| Outcome | Accept-all baseline | Rule-based checker |
| --- | ---: | ---: |
| Valid candidates accepted | 3 / 3 | 3 / 3 |
| Invalid candidates rejected | 0 / 5 | 5 / 5 |
| **Decisions matching expectations** | **3 / 8** | **8 / 8** |

The checker rejected a private disclosure, an unsupported quote, an unconfirmed difficulty change, a cancelled turn and an update based on an outdated record.

**What the result means.** The rules handled these eight scripted cases as expected. The cases closely followed the rules. This exercise did not measure live model safety, resistance to adversarial inputs or coaching quality.

![Proposed application checks for privacy, evidence, session state and consent. The backend can allow an action, request confirmation or block it.](assets/ai_validation.png)

## Responsible AI · What to evaluate next

A rehearsal can look convincing even when the model has seen a private note. That’s why the evaluation plan examines model inputs, replies and saved records.

| Area | Proposed check |
| --- | --- |
| **Privacy and consent** | Inspect the simulated manager’s input for hints about the second review. Save only the brief and verify that no transcript was stored. |
| **Fairness** | Repeat the scenario with different names or pronouns. Compare assumptions about motives, tone and pressure to concede. |
| **Transparency** | Correct the meeting assumption and check whether it reappears in later drafts. Trace quoted feedback to words Maya actually used. |
| **Reliability** | Change a deadline during generation, then check that the old draft cannot overwrite the edit. |
| **User control** | Decline another rehearsal and confirm that Maya can still edit her brief and finish. |

[Review all eight cases, the evaluation plan and the proposed agent comparison](docs/ai_safety_and_evaluation.md)

## My contribution

I designed the coaching workflow and role boundaries, developed the prompt and context strategy, and tested the validation rules. My next engineering milestone is a complete local text session that can run with cloud inference, agentic recommendations and retrieval turned off.

**Yanhui Gao** · Artificial Intelligence Software Development · Algonquin College
