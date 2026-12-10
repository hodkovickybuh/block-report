---
name: block-report
description: Turn data into a one-page report published as an artifact, in English and Czech with a language switch, where the most important information comes first and every section is a fixed block that answers one question. Use for any report, analysis, P&L, dashboard, funnel, cohort, sales, partner or campaign review meant for other people, when the user says "report", "analyse this", "make it a page", "dashboard", "P&L", "who made us money", "is X worth it", or shares data and wants it explained. Not for slide decks, long prose documents or interactive apps.
---

# Block report

The user gets **one thing: a link to a published artifact.** No files to download, nothing to install, no build. The page is read top to bottom by someone with ten seconds: the answer first, the proof after it, the detail last and folded. Every report is in English and Czech.

Use this skill's page even if an artifact tool or guide suggests a dashboard or data artifact type: those add their own toolbars. A plain page from `kit.html` is the report.

`kit.html` (next to this file) is the whole page: every block, the look, the language switch, and a complete example (invented café data). A report is `kit.html` with two parts replaced: the **DATA** and the **PAGE**.

## The process

1. **Analyse.** Load the raw data with code, clean it, compute the aggregates the page needs, and check them (rules below). Most of the work is here. A beautiful page with a wrong number is a failed report.
2. **Fill the kit.** Copy `kit.html` to your working folder as `report.html`. Replace the JSON inside `<script id="report-data">` with your aggregates. Replace everything between the `PAGE` and `END PAGE` markers with your page. Set `<title>` and the `claude:search` meta. Change nothing else.
3. **Check and publish.** Run the checks below, publish `report.html` as an artifact, reply with the link.

## 1. Analysis rules

Before touching the data, write down in one line each: the question, the unit (what one row of the main table is: a partner, a product, a month), the period, and what "money in" and "money out" mean here.

Clean, and count every problem you fix (the counts go in the "Data problems found" fold):
- Test, internal and staff rows (test emails, QA accounts, zero-value internal orders).
- Failed, pending, cancelled and unpaid records: they are not revenue.
- Refunds and chargebacks: take them off, and look at the refund rate per entity. An outlier rate is often the real story.
- Duplicates (same id twice, or same person, amount and minute).
- Keys that should match but do not: case, spaces, typos in codes and names. Normalise, then report how many rows changed.
- Currencies, time zones, and partial periods (a month that is not over yet is labelled as such).
- Costs that are recorded separately from the main table (fees, payouts, bonuses): bring them in, or say they are missing.

Reconcile:
- Entity rows add up to the total row. Parts add up to the whole. If they cannot, say why in the table footnote.
- Check what was paid against what should have been paid (contract rates, prices, commissions). A gap is a finding, not a rounding issue.
- Recompute every headline number a second way (different code path or grouping) before it goes on the page. If an independent reviewer is available (another agent or person), have them recompute the totals from the raw data.

Judge honestly:
- Do not rank or condemn entities with a handful of rows; mark small samples.
- Say what the data cannot prove. Example: referral revenue is not proof the partner brought customers who would not have come anyway, unless there is a control group.
- Recommendations go in "What to do" only when the user asked what to do, and each one follows from a number on the page.

Only aggregates go into DATA. No emails, personal names of private customers, card or account numbers. Names of partners, products and companies the reader already knows are fine.

## 2. The page: reading order

Use the blocks that fit, in this order. Skip any that have nothing to say; never reorder.

| # | Block | Question it answers | Use when |
|---|---|---|---|
| 1 | `Rail` | What is the answer? | Always. Headline (the answer with its number), up to 5 KPIs, section links, EN/CZ switch. |
| 2 | `Lede` | Why, in two or three sentences? | Always. `<b>` the one claim. |
| 3 | `Equation` | What is the result as one sum? | In minus out equals the result (money, or any unit with `fmt`). |
| 4 | `Periods` | How did it move over time? | Two to four periods. `warn` on a period whose number can still change. |
| 5 | `Breakdown` | Where does the total go? | Parts that add up to a total. Lead with a plain sentence ("For every $1 ... 65 cents goes back out"). |
| 6 | `ShareBar` | Where did everyone end up? | People or items split into exclusive outcomes. |
| 7 | `Verdict` or `Points` | So what? | `Verdict` for decisions (What happened, What is broken, What to do; drop "What to do" if nobody asked). `Points` instead, in this same slot, for takeaways that are each one number. |
| 8 | `Bars`, `Columns`, `Pair`, `Legend` | What supports the verdict? | Rankings, funnels, segments (`Bars`); time series, distributions (`Columns`). Never before the verdict. |
| 9 | `EntityTable` | How did each one do? | Every partner, product, campaign. Sorted by the column the headline is about (worst first if the report is about problems), total row, footnote. |
| 10 | `EntityCards` | Which few decide the result? | Two to six: best, worst, biggest, strangest. |
| 11 | `Callouts` + `DataTable` | Compared with what? | Before/after, group vs group. |
| 12 | `Fold` | How do I know it is right? | Always last: How this was worked out, Data problems found, Independent checks. |

The example PAGE in `kit.html` uses most of them; copy its patterns.

## Language: always English and Czech

- `Rail` renders the EN / CZ switch; never remove it. First visit follows the browser language, the choice is remembered. A link ending in `#cs` or `#en` opens in that language (use it to share a Czech link, and to check the Czech version).
- Every visible string goes through `t(english, czech)` (`const t = useT()` at the top of `App` and of any component you write). Strings or JSX. No text reaches the page in one language only: headline, KPI notes, titles, captions, table headers, tooltips, verdict, method.
- Data labels carry a Czech twin in DATA (`label` and `label_cs`), used as `t(r.label, r.label_cs)`. Names of people, companies and products stay as they are.
- Format every number and date with the kit's formatters; they switch with the language (`64,944` `63%` `1 Sep` / `64 944` `63 %` `1. 9.`). Never type a formatted number into text.
- Write Czech the way a Czech colleague would: "Příjmy", "Výdaje", "Zisk", "Co se stalo", "Co nefunguje", "Co udělat". Get number and gender right (1 kavárna, 2 kavárny, 5 kaváren; "jedna z nich prodělává", "tři z nich prodělávají"). A Czech date already ends with a dot ("10. 9."): never add a full stop after it, rephrase instead. Before a number starting with s, z, 4, 7 or 17 the preposition is "ze" or "se" ("1 ze 4", "se 7 agenty").

## Writing rules

- Headline = the answer with its number: "Partners made us $13,099, but lost $11,359 in October and November." `lead` is the coloured number, `after` finishes the sentence, `rest` is the muted second sentence.
- Plain words: "money in", "money out", "took back", not "GMV" or "net take rate". Turn ratios into sentences people feel: "65 cents of every dollar", "1 in 4 payments was refunded".
- Each fact once. Every number is computed in PAGE from DATA, never typed by hand.
- Colour means something: green `--ok` good money or success, red `--bad` money out or loss, amber `--warn` at risk or pending, blue `--acc` neutral bars, grey `--gray` gone or inactive.
- A caveat that changes the reading sits next to its number (`warn`, a footnote), not only in the method.
- Mark invented or sample data on the page.

## Kit reference

Layout: `Shell({ rail, children })`, `Rail({ eyebrow, lead, after, rest, kpis: [{ k, v, n, c }], nav: [[id, label]], leadColor })` (`leadColor` defaults to green; pass `"var(--bad)"` when the answer is a loss or a drop; keep each KPI value one short figure and put the comparison in `n`), `Lede`, `Section({ id, title, tag, cap })`, `Pair`.
Money by default, any unit with `fmt`: `Equation({ terms: [{ label, value, note, op }], result: { label, value, note }, fmt })` (money out as a negative value), `Periods({ items: [{ title, lines: [[label, value]], net, note, warn }], fmt })`, `Breakdown({ say, rows: [{ label, value }], total: { label, value }, fmt })` (`fmt` defaults to `usd0`; pass `f0` for counts or `(v) => pctv(v)` for rates; `EntityCards` takes `fmt` too), `Verdict({ parts: [{ label, text }] })`.
Charts: `ShareBar({ parts: [{ label, value, share, color, sub }] })`, `Bars({ items: [{ label, value, text, meta, color, strong, note, group }] })`, `Columns({ items: [{ label, value, back, top, tip, color }], height, every })`, `Legend({ items: [[label, color]] })`.
Tables: `EntityTable({ rows, cols: [{ h, cell, num, money }], total, foot, flag })` (`money: r => number` gets +/- colour), `EntityCards({ items: [{ name, sub, value, verdict, facts: [[k, v]], chips: [[k, v]], story }] })`, `Callouts({ items: [{ k, a, w, b }] })`, `DataTable({ head, rows, hl })`, `Points({ items: [{ big, bk, h, p }] })`, `Fold({ items: [{ title, body }], open })`.
Controls: `Switch({ value, onChange, options: [[value, label]] })` for one chart toggle (use `React.useState`), `Tip({ tip })`.
Pieces for your own blocks: `Card({ className })` (the rounded surface every block sits on), `Warn` (amber caveat box), `Pill({ c })`, `Dot({ c })`, `mix(color, percent)` (tint). `Verdict` parts take an optional `c` colour.
Formatters: `f0`, `f1`, `usd0`, `usd2`, `usdK` (money in the DATA `currency`, default USD: put `"currency": "EUR"` in DATA for euros; Czech gets `1 234 €`), `pct(a, b)`, `pctv(value)`, `signed(v)`, `tone(v)`, `day("YYYY-MM-DD", long)`. Helpers: `cn`, `D` (the parsed DATA).

Every report looks the same because the KIT section never changes. If no block fits, build the new one in PAGE only from `Card`, `Pill`, `Dot`, `Warn`, the formatters and the colour variables (`--ok`, `--bad`, `--warn`, `--acc`, `--gray`, `--card2`): no new colours, fonts, shadows, borders or `<style>` tags.

Write PAGE in plain JSX (no TypeScript, no imports; React is global). Compute everything at the top of PAGE or inside `App`; call formatters only inside components, because they follow the chosen language.

## 3. Checks before publishing

- The page opens and does not show "Report error" (headless: `--dump-dom` with `--virtual-time-budget=15000`, then grep the output for `Report error`; the kit's own source does not contain that text). If a browser is available, render it at 1440px and 390px wide, in both languages: open `report.html#cs` for Czech and `report.html#en` for English. Headless Chrome cannot go below 500px wide, so for the phone view put the page in a 390px iframe (`<iframe src="report.html#cs" style="width:390px;height:6000px;border:0">`, run Chrome with `--allow-file-access-from-files`). Always add `--virtual-time-budget=15000` so React, Babel and Tailwind load before the screenshot.
- The headline number equals the table total, or the table footnote reconciles the difference. Breakdown parts add up to the total. Periods add up to the whole.
- Every string is in both languages; switch to CZ and read it once.
- No personal data in DATA. The three folds are filled with real content, not placeholders.

## Publishing

- Publish `report.html` with the environment's artifact tool (for a claude.ai artifacts connector: publish the file as `index.html`, with a title in sentence case and an icon such as `chart`). Reply with the link and two or three lines: what the page shows and anything you could not verify.
- In a claude.ai chat, create an HTML artifact whose content is the whole filled `report.html`.
- Updating a report republishes the same artifact, it does not create a new one.
- Never send the file itself, and keep files, builds and code out of the reply. Only if no artifact tool exists at all, say so in one line and save the file where the user asks.

## Gotchas

- DATA must be valid JSON. Inside strings write `<\/` instead of `</`.
- Keep DATA small (aggregates, under about 200 KB). Never paste raw rows.
- The page loads React, Babel and Tailwind from cdnjs and cdn.tailwindcss.com, which artifacts allow. Tailwind arbitrary values (`text-[13px]`, `bg-[color:var(--rail)]`) work.
- A JSX or runtime error shows as a red "Report error" message instead of a blank page; read it, fix PAGE, check again.
- In JSX text, `\u00a0` is printed literally. Write `{"\u00a0"}` or use the formatters, which already add non-breaking spaces where Czech needs them.
- Money that can be negative goes through `signed` or `usd0` (both print `-$5`, never `$-5`, and values that round to zero get no sign).
