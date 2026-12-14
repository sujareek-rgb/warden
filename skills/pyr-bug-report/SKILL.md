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

`/pyr-bug-report 783 <bug seen>`: bug on PYR-783; the text is the title text (missing → ask). Same flow by hand or from `/qase-run` Step 4B, only after `บัคจริง`. Jira via the Atlassian MCP (`discover` for missing operations). Qase: project `Pyrite`, base `https://api.qase.io/v1`, token from `QASE_API_TOKEN` only.

1. **Intake (per bug):** story, Qase run id, failed case (Test Title), seen vs Expected, the case's Drive mp4 link. Missing → ask one line each; no case or no video → never open from a guess. Judge "wrong" by the ticket and the TC's Expected only, never the prototype.
2. **Priority first:** propose Low / Medium / High / Highest from the impact; the user may correct it. Priority decides link, Qase status and story status (step 4).
3. **Create the bug** per [references/write.md](references/write.md) "Bug fields": earlier bug for the case → stop; Description empty; title, Sprint, Parent, Root cause, Web browser, link.
4. **Rules by Priority:**

| Priority | Link (bug → story) | Qase status | Actual result in Qase | Story |
|---|---|---|---|---|
| Low / Medium | `Relates to` | `passed`, or `passed with minor issue` if it exists | bug link | not Block; back to `/qase-run` Step 4A |
| High / Highest | `Blocks` | `failed` | bug link + Drive mp4 link of the failing run | **Block** |

5. **Qase and column K** per write.md.
6. **Story status** per write.md.

## Rules
- MUST act only after the user said `บัคจริง` (by hand too). MUST follow steps 3-4 exactly.
- The only writes: the bug, its link, Priority, the Qase result, column K, the Block transition. No Jira comment, no TC or plan edit, never a second bug for one case.
- MUST NEVER edit the `Account Test` tab; no token or password in Jira, Qase, Drive or chat.
- Thai for explaining, asking and reporting; code, paths, errors and ticket terms exact; the title follows write.md. Report: bug key + link, Priority, link type, Qase status, story status, anything left to the user.
- **Lean reads (tokens only; never skip a check):** Jira in the default compact view plus only the fields the step needs (`issuelinks`, the Root cause and browser custom fields), never `view: full`; `getIssueLinkTypes` once per run; Qase responses piped through `jq`; the sheet's K cell by its row only; read back only what was just written.

## QA closing
Follow Helix `references/qa-closing-shared.md`, plus:
- [ ] No earlier bug; Description empty; title `[Project][Area][Feature] <Thai>`; Sprint and Parent set.
- [ ] Root cause description filled with a likely cause (a guess is fine, "unknown" is not); browser version is the real one from the run, number only (`159.0.8154.59`).
- [ ] Link type (`getIssueLinkTypes` checked), Qase status, actual result and column K match the table (read back).
- [ ] Block only for High / Highest (read back).
