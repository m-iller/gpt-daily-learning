# Setup and operation

## 1. Choose the surface

Use a normal ChatGPT scheduled task for scheduled lessons in ordinary ChatGPT. Codex local automations and Dot-owned scheduled tasks are different surfaces; use them only when the user explicitly chooses them. See [Scheduled tasks in ChatGPT](https://help.openai.com/en/articles/10291617-scheduled-tasks-in-chatgpt).

A recurring task in one existing chat can accumulate substantial history. Where the account supports it, a standalone scheduled task configured with **Start each run in new chat** gives each lesson its own conversation. Separating conversations does not guarantee a fixed token cost; actual allowance usage depends on the selected model, reasoning level, tools, and retrieved context.

## 2. Create and verify storage

Create an owner-only ChatGPT Space for learning, with a curriculum Page and progress Page. Copy the corresponding templates and replace placeholders. Link both from an index Page. Keep the journal compact. At minimum:

- A curriculum with stable topic IDs.
- The next new lesson and any issued but ungraded lessons.
- Per-topic evidence-based mastery status, errors, and scheduled review dates.
- The end-of-course rubric.

Do not rely only on conversation memory. Do not import an entire personal vault, and do not bind to a production project or external account without a need and the user's consent.

## 3. Create the task

1. Open ChatGPT → Scheduled (the item may be under More).
2. Select Add or New task.
3. Paste the filled [daily tutor instructions](templates/scheduled-task.md).
4. Select the agreed daily time and time zone.
5. Expand Advanced. Enable **Start each run in new chat** if offered. Choose the available requested reasoning model and effort. A sensible initial configuration for an in-depth technical course is GPT-6.3 Astra Medium, if supported.
6. Create the task. Reopen its saved details and verify the schedule, model, effort, mode, and instructions. Do not launch an unscheduled lesson unless asked.
7. Verify only one active task covers this course; pause superseded duplicates after the replacement is confirmed.

Ordinary ChatGPT and Work/Codex may support different task modes and storage capabilities. Plan features and menu labels can change. If a direct task creation tool cannot create the requested type, use an authorized, signed-in interface rather than an undocumented API. If the service requires login, request a supported sign-in handoff; do not request credentials in chat.

## 4. Validate the first actual lesson

| Check | Expected evidence |
| --- | --- |
| Independent conversation | A new chat for the scheduled run |
| Read | Current progress revision and correct next topic obtained from the journal |
| Teaching | Focused explanation, a tractable exercise and primary-source links |
| Record | Lesson marked issued/ungraded in the journal and read back |
| Answer | The actual learner's later answer receives an evidence-based score and correction; recorded only after the learner responds |

If the task lacks Page access, do not claim the journal is updating. Do not blindly retry, guess the next lesson, or mark topics as complete. Tell the learner what failed, preserve the current state, and ask for the last verified cursor or arrange an accessible storage alternative. Direct ChatGPT tasks cannot necessarily read files uploaded in a Project; the first-run validation matters.

## 5. Routine and completion

The next task reads only the needed current state and curriculum topic. For concurrent lessons, read the current journal before writing, preserve other results, and confirm the change. Track issued and graded separately. Use the review queue, not the entire history, to choose spaced review topics.

A default grading scale is 0–2 per assessment item. A topic can be judged mastered only on demonstrated understanding. For a multi-domain course, use a minimum threshold in each domain (e.g. 80% of available points on a representative cumulative assessment), plus no unresolved critical misunderstandings. Do not average a weak domain away. Retest weak areas with new scenarios.

After mastery, save a compact final report and stop the schedule when supported. If the task cannot stop itself, notify the user to pause it. Do not continue issuing lessons after the completion condition.

## Troubleshooting

- **No new chat option:** do not promise one. Consider an alternative supported surface or agree with the user on a shorter chat-rotation interval.
- **Model not available:** report the actual options and ask the user before substituting a requested model. There is no guarantee of quota-free background inference.
- **Journal stale or unavailable:** never infer progress from dates or an assistant's unverified claim. Read the actual stored state or request the verified cursor.
- **Duplicate task:** pause the superseded one; keep history until the user authorizes deletion.
- **Incorrect assessment:** re-evaluate the exact answer against the cited source and correct the journal; keep a brief correction record. Do not quietly rewrite an old score.
