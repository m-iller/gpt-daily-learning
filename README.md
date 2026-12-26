# GPT Daily Learning

A reusable, source-grounded learning workflow for ChatGPT, Dots, and agent-assisted setup: **one lesson per fresh chat, a persistent curriculum, and a compact mastery journal**.

This repository contains templates, not a tutor application, plugin, or a learner's actual records. No API billing, local daemon, or access to a personal vault is required for the baseline workflow.

## Quick start

Give your Dot or coding agent this repository and ask:

> Set up a daily learning course for **[subject]** using GPT Daily Learning. My current level is **[baseline]**, my goal is **[outcome]**, and I can study **[minutes]** per day. Use **[language]** and send lessons every morning at **[time/time zone]**. Research primary sources, create a private ChatGPT Space curriculum and progress journal, and configure one ordinary ChatGPT scheduled task with a fresh chat for each run. Verify the setup and first run.

The agent should follow [AGENTS.md](AGENTS.md) and the [setup guide](SETUP.md).

## Architecture

| Layer | Responsibility |
| --- | --- |
| Curriculum | Stable prerequisite-ordered topics, learning objectives, primary sources, mastery gates |
| Progress journal | Current lesson, issued/ungraded lessons, evidence-backed scores, misconceptions, review queue |
| Scheduled task | Fetch the current state, select the next topic, deliver a focused lesson in a new chat |
| Lesson chat | Teach, question, give candid corrective feedback, and write verified results back to the journal |

The journal is the source of truth; chat history is not the database. Do not copy entire transcripts into the journal. Keep the curriculum and current state separate so a new lesson need not reconstruct all prior context.

## Files

- [AGENTS.md](AGENTS.md): operational instructions for a Dot or agent configuring a course.
- [SETUP.md](SETUP.md): setup, verification, limitations, and recovery.
- [templates/curriculum.md](templates/curriculum.md): canonical course outline.
- [templates/progress.md](templates/progress.md): private mastery record.
- [templates/scheduled-task.md](templates/scheduled-task.md): instructions for the daily scheduled tutor.

## Design choices

- Default 15–20 minutes a day; adapt to the learner.
- Use authoritative sources and verify current technical details.
- Grade correctness, reasoning, and transfer, not the learner's confidence.
- Review detected gaps with spaced retrieval; an unanswered lesson is never marked mastered.
- End on a defined mastery gate, not a calendar date or an arbitrary number of delivered lessons.
- Prefer a private ChatGPT Space for actual learning data; this public Git repository holds only generic templates.

## Compatibility

Scheduled-task models, chat modes, tool access, and plan limits vary by account and can change. Do not assume a model or storage connector is available until verified. A standalone ChatGPT task can start a new chat for each run where supported. The first run must prove that the private journal is readable and writable. See [official Scheduled Tasks documentation](https://help.openai.com/en/articles/10291617-scheduled-tasks-in-chatgpt) and [ChatGPT Learn: Scheduled tasks](https://learn.chatgpt.com/docs/automations).

No relationship with or endorsement by OpenAI is implied.
