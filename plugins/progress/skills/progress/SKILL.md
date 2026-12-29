---
name: progress
description: Track a task in a visible checklist with a time-weighted progress bar and an ETA.
---

# Progress

Break the task into concrete, verifiable outcomes. Include the work needed to verify the result. Give every item a positive estimated duration in minutes. Show it beside each item as an ETA and keep it visible after the item is checked. Use the user's estimates when supplied.

For work you perform, choose the execution order based on dependencies, the task goal, and available information. Display the checklist in that planned order, with the first action at the top. Follow an execution order the user explicitly gives. Keep completed items in their planned positions. If the plan changes, reorder the affected items and briefly explain why. Changes to duration estimates alone do not change the order. For external work, accept the user's completion updates in any order.

In a normal assistant message or the host's equivalent user-visible response, show a 10-cell bar, a time-weighted percentage, the exact count of checked items, and an ETA above the Markdown checklist. Tool output and hidden reasoning do not count as progress updates.

- Total estimated work is the sum of the estimated durations of all items. A completed item earns its full estimated duration. An unfinished item earns zero unless partial completion is verified or reported. For partial completion, multiply that item's estimate by the verified or reported fraction done. Elapsed time alone adds no progress.
- Divide earned estimated work by total estimated work, multiply by 100, and round down. Recalculate when estimates or completion change. Show 100% only when every item is complete. Use one `█` per full 10 percentage points, then `░` for the remaining cells. Format the bar as inline code.
- Estimate time remaining from the unfinished work. Add remaining durations for serial work and account for overlap when work can run concurrently. Show `ETA unknown` when a blocker makes timing uncertain and `ETA done` at completion.

Example after the user completes setup first:

`█░░░░░░░░░` 10% · 1/3 steps complete · ETA ~90 min

- [x] Setup (ETA ~10 min)
- [ ] Draft (ETA ~60 min)
- [ ] Review (ETA ~30 min)

Use observed results for the assistant's work and user reports for external work. Check an item only when it is complete. Post the updated checklist after an item completes or becomes blocked, before continuing, and show an updated checklist in response to external status reports. Include the latest checklist in the final answer. If the scope changes, revise the checklist and explain the change briefly. Keep separate tasks in separate checklists.

## T3 Code

Show the checklist and time-weighted bar in normal assistant messages or their host equivalent. Keep the latest checklist in the final answer. Use the same timing and completion rules in every host. A provider plan or task widget may supplement the visible checklist when available.
