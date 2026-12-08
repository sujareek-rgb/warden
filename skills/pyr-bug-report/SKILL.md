---
name: pyr-bug-report
description: Open a bug for a Pyrite ticket — `/pyr-bug-report 783 <the bug seen>` means a bug found on PYR-783, followed by what went wrong. Settles Priority, titles the bug `[Project][Area][Feature] <what is wrong in Thai>`, leaves Description empty, sets Sprint and Parent, links it to the story by Priority (Low/Medium `Relates to`, High/Highest `Blocks`), updates the Qase result and the Drive TC sheet column K, and moves the story to Block only for High/Highest. Use when the user types /pyr-bug-report, says "เปิดบัค PYR-xxx", or /qase-run hands over a failed case that the user confirmed is a real bug. Do NOT use for OLS or other projects (create-bug), for running the plan (qase-run), for writing TCs (tc-pyr), or for retesting a fixed bug.
argument-hint: "<number> <bug seen>   e.g. 783 ค้นหาด้วยชื่อผู้ใช้งานไม่ได้"
metadata:
  proactive_triggers:
    - /pyr-bug-report
    - เปิดบัค PYR
---

# /pyr-bug-report — Open a bug for one Pyrite ticket

`/pyr-bug-report 783 <bug seen>` = a bug on PYR-783; the text after the number is the bug that happened (use it for the title text and what was seen; missing → ask). Works the same called by hand or from `/qase-run` Step 4B (after the user answered `บัคจริง`). Jira via the Atlassian MCP (`discover` for operations not in the tool list). Qase: project `Pyrite`, base `https://api.qase.io/v1`, token from `QASE_API_TOKEN` only.

## Step 1 — Intake

Need, per bug: the story `PYR-xxx`, the Qase run id and case (Test Title) that failed, what was seen vs Expected, the Drive mp4 link of that case. From `/qase-run` these are already known. By hand: ask for what is missing, one line each. No evidence (no case, no video) → ask; never open a bug from a guess.

Open a bug only after the user said it is real (`บัคจริง`). Never on your own.

## Step 2 — Priority first

Settle Priority (Low / Medium / High / Highest) from the impact. Propose one and let the user correct it. Priority decides link, Qase status and story status (Step 4).

## Step 3 — Create the bug

Use Helix `create-bug-workflow` (its own confirm-before-create still applies). **Leave the Description empty**: no description text. Only title, Priority, Sprint, Parent and the link; steps / evidence live in the Qase result. Always set:

- **Title** = `[<Project>][<Area>][<Feature>] <what is wrong>`. `<Project>` = `NCBS` (or `UCBS` for the UCBS site). Then 1-2 more brackets, outer to inner, as the Qase suite / ticket names them (e.g. `[Admin][User Management]`, `[Security/Auth]`, `[Credits and Grades]`, `[Register][Learner]`). No space between brackets, one space before the text. The text is one line of the observed wrong behaviour in Thai (ticket terms, UI labels in quotes, error codes stay exact), e.g. `[NCBS][Admin][User Management] ระบบไม่สามารถค้นหาข้อมูลด้วย 'ชื่อผู้ใช้งาน' ได้`, `[NCBS][Security/Auth] Register Learner ไม่ได้ API sign-up ตอบกลับ 500 Internal Server Error`. No `Bug:` / `[Bug]` prefix, no ticket key, no expected-result sentence.
- **Sprint** = the current sprint: the card's own sprint if it is active, otherwise the active sprint of the card's board. Cannot tell → ask.
- **Parent** = the epic that fits the bug best (default: the card's own epic). Not sure → ask.
- **Link work item** (bug → story), exact type name checked with `getIssueLinkTypes` before linking; no type named `Relates to` / `Blocks` → ask, never pick another.

One bug per real failure; never a second bug for the same case (search the story's links first).

## Step 4 — Rules by Priority

| Priority | Link work item (bug → story) | Qase case status | Actual result in Qase | Story `PYR-xxx` |
|---|---|---|---|---|
| Low / Medium | `Relates to` the story | `passed`, or `passed with minor issue` if that status exists in Qase | bug link | not Block; follows `/qase-run` Step 4A |
| High / Highest | `Blocks` the story | `failed` | bug link + Drive mp4 link (the `.mp4` of the failing run) | transition to **Block** |

## Step 5 — Update Qase and the TC sheet

After the bug exists, `POST /result/Pyrite/{run_id}` again for the case (latest result wins): status per the table, actual result = what was seen + bug link on its own line (+ the mp4 link on its own line for High / Highest; for Low / Medium keep the mp4 link too if already there). Re-read it once. Update column K `Test Status` of the Drive TC sheet to match (`passed` → `PASSED`, `failed` → `FAILED`), only that column, row matched by Test Title.

## Step 6 — Story status

- Any High / Highest bug → `getTransitionsForJiraIssue`, then transition `PYR-xxx` to **Block** (the transition named Block / Blocked; no match → ask). No pass comment while such a bug is open.
- Only Low / Medium bugs → no Block. When every other case passed and none is skipped / blocked, those cases count as passed for `/qase-run` Step 4A (public report, pass comment, Done); hand back to `/qase-run` for it. Called by hand → tell the user.

## Rules

- MUST open a bug only after the user confirmed it is real; never on your own.
- MUST leave the Description empty.
- MUST title it `[Project][Area][Feature] <what is wrong in Thai>`.
- MUST set Sprint (current) and Parent (best-fit epic, ask if unsure).
- MUST link by Priority: Low / Medium → `Relates to`, Qase `passed` (or `passed with minor issue`), bug link in the actual result, story NOT moved to Block. High / Highest → `Blocks`, Qase `failed`, bug link + Drive mp4 link in the actual result, story moved to Block.
- MUST judge "wrong" against the ticket details and the TC's Expected Result only, never against the prototype (illustration only, team decision).
- MUST NOT create a second bug for the same case.
- MUST NEVER edit the account file / `Account Test` tab; MUST NOT write the token or any password in Jira, Qase, Drive or chat.
- MUST NOT edit TCs or the plan (the only sheet write is column K).
- The only Jira writes from this skill: the bug, its link, the Priority, and the Block transition. No comment.

## Language

Explain, ask and answer in Thai. Code, paths, error text and ticket terms stay exact. The bug title follows Step 3.

## Report (chat, short)

Bug key + link, Priority, link type, Qase status set, the story's new status, and anything left to the user.

## QA closing

Follow Helix `references/qa-closing-shared.md`, plus:

- [ ] Description empty; title matches `[Project][Area][Feature] <Thai>`; Sprint and Parent set.
- [ ] Link type matches Priority (`getIssueLinkTypes` checked); Qase status and actual result match the table; column K matches.
- [ ] Story moved to Block only for High / Highest.
