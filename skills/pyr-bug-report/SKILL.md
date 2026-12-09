---
name: pyr-bug-report
description: Open a bug for one Pyrite ticket (`/pyr-bug-report 783 <bug seen>` = bug on PYR-783): Priority, title `[Project][Area][Feature] <Thai>`, empty Description, Sprint, Parent, link by Priority, Qase result, TC sheet column K, Block only for High/Highest. Use for /pyr-bug-report, "เปิดบัค PYR-xxx", or a real bug handed over by /qase-run. Do NOT use for OLS or other projects (create-bug), running the plan (qase-run), TCs (tc-pyr) or retest.
argument-hint: "<number> <bug seen>   e.g. 783 ค้นหาด้วยชื่อผู้ใช้งานไม่ได้"
metadata:
  proactive_triggers:
    - /pyr-bug-report
    - เปิดบัค PYR
---

# /pyr-bug-report — Open a bug for one Pyrite ticket

`/pyr-bug-report 783 <bug seen>` = a bug on PYR-783; the text after the number is what went wrong (title text; missing → ask). Same flow by hand or from `/qase-run` Step 4B after `บัคจริง`. Jira via the Atlassian MCP (`discover` for missing operations). Qase: project `Pyrite`, base `https://api.qase.io/v1`, token from `QASE_API_TOKEN` only.

## Step 1 — Intake

Per bug: story `PYR-xxx`, Qase run id and failed case (Test Title), seen vs Expected, the case's Drive mp4 link. From `/qase-run` all are known; by hand ask one line per missing item. No case or no video → ask; never open a bug from a guess. Only after the user said `บัคจริง`.

Judge "wrong" against the ticket and the TC's Expected only, never the prototype (illustration only, team decision).

## Step 2 — Priority first

Propose Low / Medium / High / Highest from the impact; the user may correct it. Priority decides link, Qase status and story status (Step 4).

## Step 3 — Create the bug

Search the story's links first: a bug for this case already exists → stop and show it (one bug per case). Otherwise use Helix `create-bug-workflow` (its confirm-before-create still applies), with **Description empty** (title, Priority, Sprint, Parent and the link only; evidence lives in Qase):

- **Title** = `[<Project>][<Area>][<Feature>] <what is wrong>`. `<Project>` = `NCBS` (or `UCBS` for the UCBS site); then 1-2 brackets outer to inner as the Qase suite / ticket names them (`[Admin][User Management]`, `[Security/Auth]`, `[Credits and Grades]`, `[Register][Learner]`). No space between brackets, one space before the text: one line of the wrong behaviour in Thai (ticket terms, UI labels in quotes, error codes exact). E.g. `[NCBS][Admin][User Management] ระบบไม่สามารถค้นหาข้อมูลด้วย 'ชื่อผู้ใช้งาน' ได้`, `[NCBS][Security/Auth] Register Learner ไม่ได้ API sign-up ตอบกลับ 500 Internal Server Error`. No `Bug:` / `[Bug]`, no ticket key, no expected sentence.
- **Sprint** = the card's sprint if active, else the board's active sprint; unclear → ask.
- **Parent** = best-fit epic (default the card's epic); unsure → ask.
- **Link** bug → story with the exact type name from `getIssueLinkTypes`; no `Relates to` / `Blocks` type → ask, never another.

## Step 4 — Rules by Priority

| Priority | Link (bug → story) | Qase status | Actual result in Qase | Story |
|---|---|---|---|---|
| Low / Medium | `Relates to` | `passed`, or `passed with minor issue` if it exists | bug link | not Block; back to `/qase-run` Step 4A |
| High / Highest | `Blocks` | `failed` | bug link + Drive mp4 link of the failing run | **Block** |

## Step 5 — Qase and the TC sheet

`POST /result/Pyrite/{run_id}` again for the case (latest wins): status per the table; actual result = what was seen + bug link on its own line (+ mp4 link on its own line for High / Highest; keep an existing mp4 link for Low / Medium). Then column K of the Drive TC sheet, row by Test Title, only that cell: `passed` → `PASSED`, `failed` → `FAILED`. Read both back once (Qase result and the K cell).

## Step 6 — Story status

- Any High / Highest → `getTransitionsForJiraIssue`, transition `PYR-xxx` to **Block** (Block / Blocked; no match → ask), then read the card's status back once. No pass comment while it is open.
- Only Low / Medium → no Block. If every other case passed and none is blocked / skipped, those cases count as passed: hand back to `/qase-run` Step 4A (report, pass comment, Done); by hand → tell the user.

## Rules

- MUST act only after `บัคจริง`; MUST NOT open a second bug for one case.
- MUST follow Steps 3-4 exactly (empty Description, title format, Sprint, Parent, link and Block by Priority).
- The only writes: the bug, its link, Priority, the Qase result, column K, the Block transition. No Jira comment, no TC or plan edit.
- MUST NEVER edit the `Account Test` tab; MUST NOT write the token or any password in Jira, Qase, Drive or chat.

## Language and report

Thai for explaining, asking and reporting; code, paths, errors and ticket terms exact; the title follows Step 3. Report: bug key + link, Priority, link type, Qase status, the story's status, anything left to the user.

## QA closing

Follow Helix `references/qa-closing-shared.md`, plus:

- [ ] No earlier bug for the case; Description empty; title `[Project][Area][Feature] <Thai>`; Sprint and Parent set.
- [ ] Link type matches Priority (`getIssueLinkTypes` checked); Qase status, actual result and column K match the table (read back).
- [ ] Story in Block only for High / Highest (status read back).
