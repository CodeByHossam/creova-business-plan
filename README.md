# Creova Client Acquisition — User Guide

This guide explains how to run the 30-day client-acquisition test, keep the lead tracker current, and decide what to improve. The system is deliberately simple:

- **Dashboard page:** the 30-day workflow and links to the cloud workbook.
- **Google Sheets workbook:** the saved record for progress, every prospect/contact, weekly activity, and learning.
- **Execution plan:** the detailed research, outreach, pricing, and delivery steps.

## 1. Open the tools

1. Open [index.html](./index.html) in a browser. No installation or server is needed.
2. Read the [execution plan](./Creova%20House%20%E2%80%94%20Quick%20Start%20notes.md) once, then use the dashboard's **Update in Sheets** links to mark progress.
3. Use the workbook tabs for all saved information:
   - [Dashboard Summary](https://docs.google.com/spreadsheets/d/1NtfBNXHCDUsNH-VvLE2YgQgMMiUwxodxpLGIcYTWybE/edit?gid=1869982309#gid=1869982309) — live scorecard and sector comparison.
   - [Plan Progress](https://docs.google.com/spreadsheets/d/1NtfBNXHCDUsNH-VvLE2YgQgMMiUwxodxpLGIcYTWybE/edit?gid=514017587#gid=514017587) — 19 acquisition tasks and 22 delivery checks.
   - [Private Lead Tracker](https://docs.google.com/spreadsheets/d/1NtfBNXHCDUsNH-VvLE2YgQgMMiUwxodxpLGIcYTWybE/edit?gid=1759472389#gid=1759472389) — one private row per prospect.
   - [Weekly Activity](https://docs.google.com/spreadsheets/d/1NtfBNXHCDUsNH-VvLE2YgQgMMiUwxodxpLGIcYTWybE/edit?gid=1340880777#gid=1340880777) — weekly metrics for each sector.
   - [Weekly Reviews](https://docs.google.com/spreadsheets/d/1NtfBNXHCDUsNH-VvLE2YgQgMMiUwxodxpLGIcYTWybE/edit?gid=846530975#gid=846530975) — weekly sales outcomes, observations, and next tests.
   - [View the published lead sheet](https://docs.google.com/spreadsheets/d/e/2PACX-1vTSNAuMHyUe6tmupEtjA9FyCD-6U9SBW0WRnHD88wHowoQVxAxbLC-LVMCwHYQIEUHbLCX6HD87Fohc/pubhtml?gid=0&single=true) only to inspect the public tab.
4. Open [exampl.html](./exampl.html) for a fictional, column-by-column guide to researching and entering a lead.

**Where is data saved?** Google Sheets is the source of truth. The workbook auto-saves to Drive when you are signed in with edit access. The HTML dashboard is a guide and set of links; it does not save data in the browser or sync form entries. If Google shows “View only,” switch to the owner account or request editor access.

**Protect prospect information:** the published link is visible to anyone who has it. Do not enter names, emails, phone numbers, private notes, or other identifying details in the published `Lead Tracker` tab. Keep working prospect data in the private tab and limit workbook access to people who need it.

## 2. Run the 30-day test

| Days | Focus | Done when |
|---|---|---|
| 1–3 | Set up the private tracker, one clear website offer, and portfolio proof. | Every lead can have an owner, score, status, and next action. |
| 4–10 | Research up to 40 active Houston businesses: 10 in each sector. | Each prospect is verified and scored; the list is ready to select from. |
| 11–17 | Send a balanced first wave of 20 personal messages: five per sector. | The sent date, delivery, message version, and next follow-up are recorded. |
| 18–25 | Complete follow-ups and handle real conversations. | Replies are recorded; suitable prospects get discovery and a scoped proposal. |
| 26–30 | Review the evidence and choose the next small test. | One learning and one change for the next cycle are written down. |

On a working day, aim for 45–60 minutes of research, 30–45 minutes of outreach or due follow-ups, and 10 minutes to update the tracker. Use the dashboard's task links to set the corresponding status in **Plan Progress**. Google Sheets saves the status to Drive.

## 3. Add and maintain leads

Use one row per business in **Private Lead Tracker**. Verify details from the business's own site or another reliable source; do not guess. Record the sector, website, appropriate contact route, a specific verified opportunity, and the next action.

### Score consistently

Enter the five score components in their input columns. The sheet totals them out of 10 and assigns a priority automatically:

| Criterion | Range |
|---|---:|
| Real activity | 0–2 |
| Sector fit | 0–2 |
| Website improvement opportunity | 0–3 |
| Payment capacity | 0–2 |
| Accessibility of a contact route | 0–1 |

A score of **7 or more is a prompt for human review**, not an automatic reason to contact. Check that the business is active, the improvement matters to its customers, and your offer fits.

### Keep the pipeline accurate

- Update a lead's status after each meaningful event: contact sent, reply, meeting, proposal, won, lost, or do not contact.
- Record the actual first-contact date and the next follow-up. The `Next Follow-up (auto)` column calculates a suggested date from the last-contact date and follow-up count.
- Increase the follow-up count when you send a follow-up; stop at two follow-ups after the first message, and stop the sequence as soon as the person replies.
- Log the reply type, meeting, proposal amount, outcome, and a short factual note when relevant.
- Keep the formula columns (ID, total score, priority, and automatic next follow-up) intact. Do not type over them.
- If you add rows beyond the prepared 40, copy the last prepared row so formulas, dropdowns, and formatting continue, then check the new formulas before using it.

Follow up once after **3–4 business days**, then once more **7–10 days after the first follow-up**. Be polite, relevant, and truthful. Do not bulk-send identical messages, scrape contact lists, or continue after an opt-out.

## 4. Enter weekly activity and learning

Every Friday, update the cloud workbook:

1. In **Weekly Activity**, use the next four prefilled sector rows for the week. Enter the week-ending date, qualified leads added, messages delivered, human replies, positive replies, and meetings. The rate columns calculate automatically.
2. In **Weekly Reviews**, use the matching week row. Record proposals, signed wins, contract value in USD, delivery hours, prospecting/outreach hours, one useful observation, and the next test.
3. Check **Dashboard Summary** to compare sector results and cycle totals.

Enter delivered, personalized outreach—not drafts, bounced emails, or automated messages. Count all human replies separately from positive replies. Keep weekly numbers as weekly increments; do not enter cycle-to-date totals each week. The prepared tabs have 12 weekly slots. If you need more, copy the last row(s) so formulas and formatting continue, then verify the formulas before using them. Put notes about one specific prospect in that prospect's `Notes` cell in **Private Lead Tracker**.

The HTML page no longer saves checklist ticks, activity, or learning in browser storage. Google Sheets is the persistent record and is accessible across your signed-in devices. Older browser-only values from an earlier dashboard version are not automatically imported; keep that old browser data until you have copied any needed history into the workbook.

## 5. Read the results

Use **Dashboard Summary** for the live **Cycle conversion** and **Sector comparison** formulas. A zero or blank means there is not yet a usable denominator.

| Measure | How to read it |
|---|---|
| Human reply rate | All human replies ÷ delivered messages |
| Positive reply rate | Positive replies ÷ delivered messages |
| Meeting rate | Meetings booked ÷ delivered messages |
| Proposal-to-win rate | Projects won ÷ proposals sent |
| Delivery rate | Contract value won ÷ delivery hours |
| Prospecting hours per positive reply | Prospecting/outreach hours ÷ positive replies |

Compare sectors using delivered messages, not the number of leads researched or messages attempted. Give a sector at least **10 delivered messages and all scheduled follow-ups** before treating its result as a signal. If the sample is smaller, record what happened but call it preliminary.

Use the decision rules on the dashboard page as guardrails:

- **No positive replies after 20 delivered messages and completed follow-ups:** pause the next batch; review the target audience, offer, and opening message before sending more.
- **Replies but no meetings:** make the call to action or next step easier to accept.
- **Meetings but no proposals:** review qualification and discovery; only propose when there is a real need, decision-maker, and next step.
- **One sector looks weak:** do not drop it until it has enough delivered messages and follow-ups.
- **Several price objections:** record the exact objection and test a smaller scope or clearer deliverables before lowering your rate.

Do not treat these small-sample results as guaranteed market benchmarks. Change **one variable at a time**—sector, audience, offer, or message—so the next test teaches you something. Keep the starting prices in the execution plan as hypotheses; estimate hours before quoting and protect the $40/hour target by adjusting scope or declining work when needed.

## 6. Keep the plan useful

At the end of each week, update the tracker first, enter activity and learning in the workbook, then review the scorecard. At the end of day 30:

1. Note the total qualified leads, delivered messages, positive replies, meetings, proposals, wins, and time spent.
2. Identify which step is losing prospects: targeting, message, follow-up, meeting, or proposal.
3. Keep what has evidence behind it; choose one change for the next cycle.
4. Update the plan's dates and targets to match the next cycle. Do not rewrite the history or count the same activity twice.

If a result looks surprising, check that the tracker and weekly totals agree before changing the strategy.

## Project files

- [Dashboard](./index.html) — 30-day workflow and links to cloud-saved records.
- [Filled-row example](./exampl.html) — fictional sample row and sources for each field.
- [Execution plan](./Creova%20House%20%E2%80%94%20Quick%20Start%20notes.md) — detailed work steps and project-delivery checklist.
- [Arabic project playbook](./Creova_House_Client_Acquisition_and_Project_Playbook_AR-3.docx) — supporting reference.
