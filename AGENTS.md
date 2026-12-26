# Agent instructions: create a daily learning course

Apply these instructions when the user explicitly asks you to configure a course using this repository. They do not grant permissions, authorize paid usage or override the user's privacy constraints.

## 1. Capture the goal

Identify the subject, current experience, outcomes the learner wants, available daily time (default 15–20 minutes), preferred lesson language, and morning window/time zone. Use known facts; ask only for consequential missing information. Do not access a personal diary or unrelated files.

## 2. Research and design the curriculum

- Use reputable primary sources: published standards, official product documentation, author-published university materials, original papers, and vendor references for version-specific behavior.
- Verify each source and relevant section before using it. Never fabricate citations or technical behavior.
- Sequence prerequisites before applications. Break complex areas into short, numbered lessons with explicit objectives, a small exercise, periodic mastery checks, and a final assessment.
- When the user requests independent research agents, split independent subject areas and use the exact requested model if available (e.g. GPT-6.3 Astra). Transfer concise assignments in English. Do not silently substitute a model if the requested one is unavailable. Reconcile results, check citations, remove overlap, and state actual limitations.
- Use [templates/curriculum.md](templates/curriculum.md). A course is not just a list of topics: it has observable achievement criteria.

## 3. Establish private persistent state

- Use an existing appropriate private Space or create one with the user's authorization. Create a curriculum Page and a separate progress Page based on [templates/progress.md](templates/progress.md).
- Verify ownership and access; no public links, sharing changes, private source files, actual grades, chat IDs, or credentials in Git.
- Keep the lesson pointer, mastery statuses, short evidence summaries, specific misconceptions, review dates, and links to lesson chats. Do not store full conversation transcripts unless explicitly requested.
- Verify the Pages are accessible by their canonical links. If a move is unsupported, link the existing Pages from a Space index rather than duplicating or overwriting them.

## 4. Configure one scheduled task

- Use the ordinary ChatGPT Scheduled feature when requested, not a Dot reminder or local Codex automation. Keep the requested destination and schedule.
- In Scheduled → Add → Advanced, choose daily time, the user's time zone, **Start each run in new chat** and the requested supported model/effort (suggest GPT-6.3 Astra Medium for a 15–20 minute technical course, High when justified and available). The UI may vary; check actual controls and plan limits.
- Populate [templates/scheduled-task.md](templates/scheduled-task.md) with the exact current curriculum and journal URLs, not placeholder links. Use the user's language. Never include a secret.
- Do not silently replace separate chats with a long running chat. If an existing task is being replaced, verify the new task before pausing the old one; preserve the old chat until deletion is separately authorized. Do not create duplicates or launch extra lessons solely as tests.
- Scheduled tasks created in a project may not be able to access uploaded project files. Use the verified common storage path. Do not claim that a scheduler can read/write the Page based solely on a successful creation.

## 5. Acceptance checks

Confirm and report:
1. Curriculum and progress Pages saved and accessible, correct user and access.
2. Exactly one active lesson schedule, correct cadence and time zone, independent new-chat mode, selected model and reasoning effort.
3. At the first intended run: a new lesson chat, relevant primary source links, correct topic selection, and a real journal read/write with readback. An issued lesson is ungraded until a real answer.
4. After the learner answers: candid grading, concrete correction, and an actual journal update. Never create a fictional response or pass a test by inventing learner output.
5. If any capability is missing, identify the blocker. Keep the successful parts, offer the smallest workable alternative, and do not claim the setup fully works until verified.

Return the curriculum, progress record and scheduled-task links. Keep the chat reply concise. Do not add a course or send further lessons when the user asks only to discuss the setup.
