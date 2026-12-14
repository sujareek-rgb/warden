---
name: pyr-close-thread
description: Close the Discord thread we opened for one Pyrite ticket (`/pyr-close-thread 783` = PYR-783): pick the closing word `Passed` / `Approved` / `Reviewed` from the ticket's evidence, reply it in the thread, close the thread, read it back. Use for /pyr-close-thread, "ปิดเธรด PYR-xxx", "ปิดเทรด". Do NOT use for creating the thread or the question post (tc-pyr), bugs (pyr-bug-report), OLS or other projects.
argument-hint: "<number>   e.g. 783"
metadata:
  proactive_triggers:
    - /pyr-close-thread
    - ปิดเธรด PYR
    - ปิดเทรด PYR
---

# /pyr-close-thread — Reply and close our Discord thread

`/pyr-close-thread 783`: close the review thread of PYR-783. Every Discord write goes through the browser exactly as in [tc-pyr discord-browser.md](../tc-pyr/references/discord-browser.md) (rules 1-7, 9): new tab, text typed and read back, asked right before sending, read back after. No webhook, bot token or Discord MCP. Jira via the Atlassian MCP, sheets read only.

1. **Find the thread:** `Discord Thread` cell of the ticket's row on the `Summary` tab of the Tracking sheet (read only). Empty or no row → stop and say so; never search for or close a thread by title alone.
2. **Check it is ours:** open the thread in a new tab. The thread name must be `PYR-xxx …` and its starter message must be from the user's own account. Another person's thread → stop; never close it.
3. **Pick the closing word** from the evidence, first match wins; show the word and its evidence in chat:

| Word | Evidence |
|---|---|
| `Passed` | `/qase-run` finished for the ticket: story is `Done` and the Qase run has every case `passed` (a `passed with minor issue` counts as passed) |
| `Approved` | Jira `TC Status` = `QA-REVIEWED` and the reviewer (not the creator) wrote an approval in the thread |
| `Reviewed` | Jira `TC Status` = `QA-REVIEWED`, no approval message in the thread yet |

   No row matches (`TC Status` still `IN PROGRESS` / `DONE`, story `Block`, a case failed or not run) → stop, say why, close nothing. The user may name another word; use it only if the evidence does not contradict it, else say so.
4. **Reply:** type the word, show text + thread, ask `โพสต์ใน Discord ไหม? (ใช่ / ไม่)`, send only on a clear `ใช่`, read the thread back for the reply.
5. **Close:** a second write, so ask again: `ปิดเธรดนี้ไหม? (ใช่ / ไม่)`. Only on `ใช่`, use the thread menu to close / archive it, then read the page back: the thread shows closed / archived. Menu item not found or thread still open → say which step, do not retry blindly.
6. Report: closing word + evidence, thread link, closed or not.

## Rules
- MUST ask before the reply and again before closing; one `ใช่` never covers both. `ไม่` or no answer → do nothing more and give the text as ready-to-paste.
- MUST never close a thread that is not ours, is not in the Tracking sheet, or whose evidence does not match a word.
- MUST send the word once only; never send twice to make it show.
- Writes: one reply and the close. No sheet, Jira or Qase write.

## Language
Chat in Thai. The reply in Discord is the single English word.

## Status
Close step not yet proven live (2026-12-14): correct this file where the Discord page differs.
