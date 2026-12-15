---
name: pyr-close-thread
description: Close the Discord thread we opened for one Pyrite ticket once a reviewer has replied `Passed`, `Approved` or `Reviewed` in it (`/pyr-close-thread 783` = PYR-783): find the thread, read its comments, close it only when such a reply exists, read it back. Use for /pyr-close-thread, "ปิดเธรด PYR-xxx", "ปิดเทรด". Do NOT use for creating the thread, posting the question or our own review reply (tc-pyr), bugs (pyr-bug-report), OLS or other projects.
argument-hint: "<number>   e.g. 783"
metadata:
  proactive_triggers:
    - /pyr-close-thread
    - ปิดเธรด PYR
    - ปิดเทรด PYR
---

# /pyr-close-thread — Close our Discord thread after the reviewer's reply

`/pyr-close-thread 783`: close the review thread of PYR-783 **only if a reviewer has already answered it** with `Passed`, `Approved` or `Reviewed`. We post nothing in the thread; the closing words are the reviewer's comments. Discord goes through the browser exactly as in [tc-pyr discord-browser.md](../tc-pyr/references/discord-browser.md) (rules 2-4, 7, 9): new tab, read back after the write. Closing is not a post: rules 1 and 5 do not apply, so do not ask. No webhook, bot token or Discord MCP. The Tracking sheet is read only.

1. **Find the thread:** `Discord Thread` cell of the ticket's row on the `Summary` tab of the Tracking sheet. Empty or no row → stop and say so; never search for or close a thread by title alone.
2. **Check it is ours:** open the thread in a new tab. The name must be `PYR-xxx …` and the starter message must be from the user's own account. Another person's thread → skip it silently, never close it.
3. **Already closed / archived** (the thread page shows it) → skip it: no report, no message, nothing else.
4. **Read the comments** (page text). Look for a comment from someone **other than the user** that contains `Passed`, `Approved` or `Reviewed` as a whole word (any case). The word may stand alone, be combined (`Reviewed passed`), or sit on the last line of a longer comment such as a list of TC fixes; read the whole comment, not only its first line. Show the word, who wrote it and when.
   - Found → go on. More than one → use the latest.
   - A negation next to the word (`not passed`, `ไม่ผ่าน`, `ยังไม่ approved`) or `Failed` / `Rejected` in the same comment → do not close; show the comment and ask the user.
   - Not found → stop: `ยังไม่มีคอมเมนต์ Passed / Approved / Reviewed ในเธรด`, close nothing. The user's own comments and bot messages never count.
5. **Close:** one reviewer word is enough, close right away without asking (the user's `/pyr-close-thread` is the request; a closed thread can be reopened). Use the thread menu to close / archive it, then read the page back: the thread shows closed / archived. Menu item not found or still open → say which step; do not retry blindly.
6. Report (only when steps 2-3 did not skip the thread): reviewer, word, thread link, closed or not.

## Rules
- MUST close only a thread that is ours, is in the Tracking sheet, and holds a reviewer's `Passed` / `Approved` / `Reviewed` comment.
- MUST NOT close when step 2, 3 or 4 fails (steps 2 and 3: skip silently); every check passes → close without asking.
- Only write: the close. No reply, no sheet, Jira or Qase write.
- **Lean reads (tokens only; never skip a check):** on `Summary` read the `Ticket No.` column, then only that ticket's row; one page-text read of the thread for steps 2-4 and one after closing; screenshots only when a menu item is not found.

## QA closing
Follow Helix `references/qa-closing-shared.md`, plus:
- [ ] Thread link from the ticket's `Discord Thread` cell on `Summary`; name `PYR-xxx …`; starter message from the user's account.
- [ ] Not ours or already closed → skipped silently; nothing closed, nothing posted.
- [ ] Closing word from a reviewer (not the user, not a bot): `Passed` / `Approved` / `Reviewed` as a whole word, no negation, latest one used.
- [ ] Only the close was written (no reply, sheet, Jira or Qase write); the page read back shows closed / archived.

## Language
Chat in Thai.

## Status
Close step not yet proven live (2026-12-14): correct this file where the Discord page differs.
