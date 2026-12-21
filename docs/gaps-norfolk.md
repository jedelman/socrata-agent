# Gaps in the records Siren reads: Norfolk

Built 2026-12-08 by `scripts/build-gaps.js` from `src/gaps/norfolk.js`. Generated: edit the catalog, not this page.

Each gap is measured by code against the live portal, at the same access the open-ended tools have, and dated. A gap has a shape and consequences: what the records Siren reads hold or leave out, and the questions that leaves unanswered. It never gives a cause. The spec is `docs/gaps.md`; every request behind these numbers is in `data/gaps/norfolk.trace.json`.

## The trees topic

Topic-wide checks read cmvv-agyb, qzfe-wj25, jz6u-9g3c, u85v-sad9. The catalog search “tree” is checked for datasets placed neither in nor out.

- Outside the topic: STORM | System to Track, Organize, Record, and Map (mrv3-rcpc). Its description, as read 2026-12-08, in its words: “STORM, an acronym for System to Track, Organize, Record and Map, captures data collected by residents and city staff during and after inclement weather events. The app captures incidents such as flooded streets, damaged trees, disabled vehicles, downed cable lines, etc.” STORM records incidents reported during and after weather events, damaged trees among them. Those reports are not the City Tree Inventory’s records or Forestry work orders, so the topic-wide column checks leave STORM out. Placed outside the tree topic in the Inc 4 catalog PR; Jason approved the catalog, entries and placements, on 2026-11-06 (A16).

## MyNorfolk 311 requests: out of Siren’s reach by rule

`norfolk.311.restricted` · Out of Siren's reach by rule · state: open · measured 2026-12-21

I don't query MyNorfolk 311 requests (nbyu-xjez) for open-ended questions. Siren's rule, read from its city profile on 2026-12-21, in its words: “MyNorfolk 311 requests are not available to open-ended queries: some request types point at a single household.”

**Where:** MyNorfolk 311 requests; MyNorfolk 311 requests (nbyu-xjez); citywide.

**Questions these records can’t answer, or answer only in part**

- How many tree requests reached MyNorfolk 311 in my ward last year? (can’t answer)  
  I can't answer this: I don't query MyNorfolk 311 requests for open-ended questions, by Siren's rule as read on 2026-12-21.

**What would close it**

- source request: A reviewed plugin that counts MyNorfolk 311 tree requests citywide and by ward, from an exact list of request types, showing “fewer than 5” for small counts as docs/gaps.md I17 requires.

## Agenda items with no street address in their titles

`norfolk.legislation.no-address` · Partial coverage (in the records I read) · state: open · measured 2026-12-21

I found no street address in the titles of 719 of 1,514 agenda items (47%) in Siren's agenda index (built 2026-12-21, meetings 2023-07-11 through 2026-12-17), so I can't match them to a block.

**Where:** agenda items in public meetings; Siren's agenda index; citywide; meetings.date 2023-07-11 through 2026-12-17.

**Questions these records can’t answer, or answer only in part**

- Did the Council act on anything that affects my block? (only in part)  
  With Siren's agenda index (norfolk-legislation) I can answer this only in part: I found no street address in the titles of 719 of 1,514 agenda items (47%) in the index built 2026-12-21, measured 2026-12-21, so I can't match them to a block.

**What would close it**

- source request: List citywide agenda items beside block matches, so agenda items with no street address in their titles still show.

## No field for tree condition (City Tree Inventory)

`norfolk.tree-inventory.no-condition` · Absent or empty field (in the records I read) · state: open · measured 2026-12-08

I found no column for tree condition, health or risk in any of the 4 tree datasets I read (cmvv-agyb, qzfe-wj25, jz6u-9g3c, u85v-sad9), as I read them on 2026-12-08. I found problem codes such as “Dead Tree” on 789, “Diseased” on 128 and “Damaged Tree” on 271 Forestry work orders in the City's Work Orders records (qzfe-wj25), as I read them on 2026-12-08.

**Where:** city-managed trees; City Tree Inventory (cmvv-agyb), Work Orders (qzfe-wj25); citywide.

**Questions these records can’t answer, or answer only in part**

- What condition are the street trees on my block in? (only in part)  
  With the City's Work Orders records (qzfe-wj25) I can answer this only in part: I found problem codes such as “Dead Tree” on 789, “Diseased” on 128 and “Damaged Tree” on 271 Forestry work orders, measured 2026-12-08, and I found no column for condition in the City Tree Inventory (cmvv-agyb).
- Which street trees are at risk of failing? (only in part)  
  With the City's Work Orders records (qzfe-wj25) I can answer this only in part: I found problem codes such as “Dead Tree” on 789, “Diseased” on 128 and “Damaged Tree” on 271 Forestry work orders, measured 2026-12-08, and I found no column for condition in the City Tree Inventory (cmvv-agyb).

**What would close it**

- dataset proposal: Add tree condition to the City Tree Inventory.
- meeting question: Does the City record the condition of its street trees, and where can residents read it?

<details><summary>How this was measured</summary>

- `SELECT problem_description AS v, count(*) AS n WHERE area = 'Forestry' GROUP BY problem_description ORDER BY n DESC, problem_description LIMIT 200` on qzfe-wj25, read 2026-12-08T22:00:52.969Z ([run it yourself](https://data.norfolk.gov/resource/qzfe-wj25.json?$query=SELECT%20problem_description%20AS%20v%2C%20count(*)%20AS%20n%20WHERE%20area%20%3D%20'Forestry'%20GROUP%20BY%20problem_description%20ORDER%20BY%20n%20DESC%2C%20problem_description%20LIMIT%20200))

</details>

## City trees with no usable trunk size

`norfolk.tree-inventory.no-usable-size` · Absent or empty field (in the records I read) · state: open · measured 2026-12-08 · optional entry

I found 6,904 of 94,009 city trees (7%) with neither a trunk-size range nor a trunk diameter above zero in the City Tree Inventory (cmvv-agyb), leaving out rows labeled “PRIVATE TREES”, as I read it on 2026-12-08. Its description of trunk_diameter, in its words: “The approximate trunk diameter of the tree. Since trees grow over time, the current diameter may be larger than what data shows.”

**Where:** city trees; City Tree Inventory (cmvv-agyb); citywide.

**Questions these records can’t answer, or answer only in part**

- How big are the trees on my block? (only in part)  
  With the City Tree Inventory (cmvv-agyb) I can answer this only in part: I found 6,904 of 94,009 city trees (7%) with neither a trunk-size range nor a trunk diameter above zero, measured 2026-12-08, so I can't give their size.

**What would close it**

- dataset proposal: Fill the trunk size on every city tree record.

<details><summary>How this was measured</summary>

- `SELECT count(*) AS whole, sum(case(trunk_diameter_range IS NULL,1,true,0)) AS no_range, sum(case(trunk_diameter IS NULL,1,true,0)) AS no_dia, sum(case((trunk_diameter IS NULL OR trunk_diameter <= 0) AND trunk_diameter_range IS NULL,1,true,0)) AS no_usable WHERE (common_name IS NULL OR common_name != 'PRIVATE TREES') LIMIT 100` on cmvv-agyb, read 2026-12-08T22:00:53.269Z ([run it yourself](https://data.norfolk.gov/resource/cmvv-agyb.json?$query=SELECT%20count(*)%20AS%20whole%2C%20sum(case(trunk_diameter_range%20IS%20NULL%2C1%2Ctrue%2C0))%20AS%20no_range%2C%20sum(case(trunk_diameter%20IS%20NULL%2C1%2Ctrue%2C0))%20AS%20no_dia%2C%20sum(case((trunk_diameter%20IS%20NULL%20OR%20trunk_diameter%20%3C%3D%200)%20AND%20trunk_diameter_range%20IS%20NULL%2C1%2Ctrue%2C0))%20AS%20no_usable%20WHERE%20(common_name%20IS%20NULL%20OR%20common_name%20!%3D%20'PRIVATE%20TREES')%20LIMIT%20100))

</details>

## Removal orders created on or after their end date

`norfolk.work-orders.created-on-or-after-end` · Created on or after its end date · state: open · measured 2026-12-08

Of 383 Forestry removal work orders with status “Complete” and an end date from 2025-12-08 through 2026-12-07, I found 129 (34%) with an end date on or before the day they were created (27 before it, 102 the same day), in the City's Work Orders records (qzfe-wj25), as I read them on 2026-12-08.

**Where:** Forestry removal work orders; Work Orders (qzfe-wj25); status as recorded: Complete; citywide; end_date 2025-12-08 through 2026-12-07.

**Questions these records can’t answer, or answer only in part**

- Can I find out before a street tree near me is removed? (only in part)  
  With the City's Work Orders records (qzfe-wj25) I can answer this only in part: I found 129 of 383 Forestry removal work orders with status “Complete” and an end date from 2025-12-08 through 2026-12-07 (34%) created on or after the day of their end date, measured 2026-12-08, so a search of these records made before their end date finds no order for them.

**What would close it**

- meeting question: Does the City give residents notice before it removes a street tree, and where is that notice recorded?
- watch: A private watch on your own street, once Siren offers watches. (not offered yet)

<details><summary>How this was measured</summary>

- `SELECT count(*) AS whole, sum(case(date_trunc_ymd(end_date) < date_trunc_ymd(created_datetime),1,true,0)) AS before, sum(case(date_trunc_ymd(end_date) = date_trunc_ymd(created_datetime),1,true,0)) AS same WHERE area = 'Forestry' AND primary_task_description = 'Removal' AND status_code = 999 AND end_date >= '2025-12-08T00:00:00' AND end_date < '2026-12-08T00:00:00' LIMIT 100` on qzfe-wj25, read 2026-12-08T22:00:51.564Z ([run it yourself](https://data.norfolk.gov/resource/qzfe-wj25.json?$query=SELECT%20count(*)%20AS%20whole%2C%20sum(case(date_trunc_ymd(end_date)%20%3C%20date_trunc_ymd(created_datetime)%2C1%2Ctrue%2C0))%20AS%20before%2C%20sum(case(date_trunc_ymd(end_date)%20%3D%20date_trunc_ymd(created_datetime)%2C1%2Ctrue%2C0))%20AS%20same%20WHERE%20area%20%3D%20'Forestry'%20AND%20primary_task_description%20%3D%20'Removal'%20AND%20status_code%20%3D%20999%20AND%20end_date%20%3E%3D%20'2025-12-08T00%3A00%3A00'%20AND%20end_date%20%3C%20'2026-12-08T00%3A00%3A00'%20LIMIT%20100))
- `SELECT count(*) AS whole, sum(case(date_trunc_ymd(end_date) < date_trunc_ymd(created_datetime),1,true,0)) AS before, sum(case(date_trunc_ymd(end_date) = date_trunc_ymd(created_datetime),1,true,0)) AS same WHERE area = 'Forestry' AND primary_task_description = 'Removal' AND status_code = 999 AND end_date IS NOT NULL LIMIT 100` on qzfe-wj25, read 2026-12-08T22:00:51.861Z ([run it yourself](https://data.norfolk.gov/resource/qzfe-wj25.json?$query=SELECT%20count(*)%20AS%20whole%2C%20sum(case(date_trunc_ymd(end_date)%20%3C%20date_trunc_ymd(created_datetime)%2C1%2Ctrue%2C0))%20AS%20before%2C%20sum(case(date_trunc_ymd(end_date)%20%3D%20date_trunc_ymd(created_datetime)%2C1%2Ctrue%2C0))%20AS%20same%20WHERE%20area%20%3D%20'Forestry'%20AND%20primary_task_description%20%3D%20'Removal'%20AND%20status_code%20%3D%20999%20AND%20end_date%20IS%20NOT%20NULL%20LIMIT%20100))

</details>

## No field naming a requester or approver (Work Orders)

`norfolk.work-orders.no-approver` · No field naming who decided (in the records I read) · state: open · measured 2026-12-08

I found no column naming a requester or approver of a work order among the 32 columns of the City's Work Orders records (qzfe-wj25), as I read them on 2026-12-08.

**Where:** Work Orders columns; Work Orders (qzfe-wj25); citywide.

**Questions these records can’t answer, or answer only in part**

- Which City office approves street-tree removals, and on what criteria? (only in part)  
  With the City's Work Orders records (qzfe-wj25) I can answer this only in part: I found no column naming a requester or approver of a work order among its 32 columns, measured 2026-12-08, so I can name only the department, priority and problem code the records hold.

**What would close it**

- meeting question: Which City office approves street-tree removals, and on what criteria?
- foia draft: Records-request draft: waits for a records_to_request entry for removal policy, criteria, the approving position and counts by request source with names left out, added to data/cases/norfolk-trees.json by case-file PR.

## No field for notice to residents

`norfolk.work-orders.no-notice-field` · Absent or empty field (in the records I read) · state: open · measured 2026-12-08

I found no column for notice to residents in any of the 4 tree datasets I read (cmvv-agyb, qzfe-wj25, jz6u-9g3c, u85v-sad9), as I read them on 2026-12-08.

**Where:** tree datasets; City Tree Inventory (cmvv-agyb), Work Orders (qzfe-wj25), Significant Trees (jz6u-9g3c), Tree Planting Program (u85v-sad9); citywide.

**Questions these records can’t answer, or answer only in part**

- How much notice does the City give before removing a street tree? (can’t answer)  
  I found no column for notice to residents in any of the 4 tree datasets I read (cmvv-agyb, qzfe-wj25, jz6u-9g3c, u85v-sad9), measured 2026-12-08, so I can't answer this from them.

**What would close it**

- meeting question: Does the City give residents notice before it removes a street tree, and where is that notice recorded?

## No field for a planned date (Work Orders)

`norfolk.work-orders.no-planned-date` · Absent or empty field (in the records I read) · state: open · measured 2026-12-08

I found no column for a planned or scheduled date among the 32 columns of the City's Work Orders records (qzfe-wj25), as I read them on 2026-12-08. Its description of start_date, in its words: “Date the work on the work order began.” I found 348 Forestry removal work orders with status “New Work Order” or “On-Going” (49 of them with an end date), a median of 938 days since created, as I read them on 2026-12-08.

**Where:** Forestry removal work orders; Work Orders (qzfe-wj25); citywide.

**Questions these records can’t answer, or answer only in part**

- When is a logged tree removal on my street planned to happen? (can’t answer)  
  I found no column for a planned or scheduled date in any of the 4 tree datasets I read (cmvv-agyb, qzfe-wj25, jz6u-9g3c, u85v-sad9), measured 2026-12-08, so I can't answer this from them.

**What would close it**

- meeting question: Does the City keep a planned date for each street-tree removal, and can residents see it?
- foia draft: Records-request draft: waits for a records_to_request entry for planned removal dates, added to data/cases/norfolk-trees.json by case-file PR.

<details><summary>How this was measured</summary>

- `SELECT count(*) AS whole, sum(case(end_date IS NOT NULL,1,true,0)) AS with_end WHERE area = 'Forestry' AND primary_task_description = 'Removal' AND status_code in (2, 4) LIMIT 100` on qzfe-wj25, read 2026-12-08T22:00:52.394Z ([run it yourself](https://data.norfolk.gov/resource/qzfe-wj25.json?$query=SELECT%20count(*)%20AS%20whole%2C%20sum(case(end_date%20IS%20NOT%20NULL%2C1%2Ctrue%2C0))%20AS%20with_end%20WHERE%20area%20%3D%20'Forestry'%20AND%20primary_task_description%20%3D%20'Removal'%20AND%20status_code%20in%20(2%2C%204)%20LIMIT%20100))
- `SELECT created_datetime WHERE area = 'Forestry' AND primary_task_description = 'Removal' AND status_code in (2, 4) ORDER BY created_datetime, work_order_number LIMIT 1 OFFSET 173` on qzfe-wj25, read 2026-12-08T22:00:52.534Z ([run it yourself](https://data.norfolk.gov/resource/qzfe-wj25.json?$query=SELECT%20created_datetime%20WHERE%20area%20%3D%20'Forestry'%20AND%20primary_task_description%20%3D%20'Removal'%20AND%20status_code%20in%20(2%2C%204)%20ORDER%20BY%20created_datetime%2C%20work_order_number%20LIMIT%201%20OFFSET%20173))
- `SELECT created_datetime WHERE area = 'Forestry' AND primary_task_description = 'Removal' AND status_code in (2, 4) ORDER BY created_datetime, work_order_number LIMIT 1 OFFSET 174` on qzfe-wj25, read 2026-12-08T22:00:52.648Z ([run it yourself](https://data.norfolk.gov/resource/qzfe-wj25.json?$query=SELECT%20created_datetime%20WHERE%20area%20%3D%20'Forestry'%20AND%20primary_task_description%20%3D%20'Removal'%20AND%20status_code%20in%20(2%2C%204)%20ORDER%20BY%20created_datetime%2C%20work_order_number%20LIMIT%201%20OFFSET%20174))

</details>

## No field for trees per work order

`norfolk.work-orders.no-trees-per-order` · Absent or empty field (in the records I read) · state: open · measured 2026-12-08

I found no column for the number of trees on a work order among the 32 columns of the City's Work Orders records (qzfe-wj25), as I read them on 2026-12-08.

**Where:** Work Orders columns; Work Orders (qzfe-wj25); citywide.

**Questions these records can’t answer, or answer only in part**

- How many street trees did the City remove last year? (only in part)  
  With the City's Work Orders records (qzfe-wj25) I can answer this only in part: I found no column for the number of trees on a work order among its 32 columns, measured 2026-12-08, so I can count removal orders, not trees.

**What would close it**

- foia draft: A Forestry work-order export with the number of trees per order, request source, and whether a City crew or a contractor did the work.

## Forestry removals with no street (Work Orders)

`norfolk.work-orders.removal-no-street` · Absent or empty field (in the records I read) · state: open · measured 2026-12-08

I found 587 of 2,428 Forestry removal work orders with status “Complete” (24%) with no street in the City's Work Orders records (qzfe-wj25), created 2020-08-05 through 2026-12-07, as I read them on 2026-12-08. Of the 298 with status “Complete” created since 2025-12-08, I found 24 with no street, and 21 of those 24 with no ward or civic league either, as I read them on 2026-12-08. Of the 348 with status “New Work Order” or “On-Going”, I found 81 with no street, as I read them on 2026-12-08.

**Where:** Forestry removal work orders; Work Orders (qzfe-wj25); status as recorded: Complete; citywide; created_datetime 2020-08-05 through 2026-12-07.

| Year created | With none | Of |
|---|---|---|
| 2020 | 21 | 206 |
| 2021 | 44 | 316 |
| 2022 | 101 | 500 |
| 2023 | 134 | 407 |
| 2024 | 152 | 350 |
| 2025 | 113 | 364 |
| 2026 | 22 | 285 |

**Questions these records can’t answer, or answer only in part**

- Was a city tree removed on my street? (only in part)  
  With the City's Work Orders records (qzfe-wj25) I can answer this only in part: I found 587 of 2,428 Forestry removal work orders with status “Complete” (24%) with no street, measured 2026-12-08, so a street search can't find them.
- Is a tree removal logged for my street? (only in part)  
  With the City's Work Orders records (qzfe-wj25) I can answer this only in part: I found 587 of 2,428 Forestry removal work orders with status “Complete” (24%) with no street, measured 2026-12-08, so a street search can't find them.
- Which streets had city tree removals last year? (only in part)  
  With the City's Work Orders records (qzfe-wj25) I can answer this only in part: I found 587 of 2,428 Forestry removal work orders with status “Complete” (24%) with no street, measured 2026-12-08, so a street search can't find them.

**What would close it**

- meeting question: Does the City plan to record a street on every Forestry work order?
- dataset proposal: Record a street on every Forestry work order.
- watch: A private watch on your own street, once Siren offers watches. (not offered yet)

<details><summary>How this was measured</summary>

- `SELECT status_code, status_description, count(*) AS whole, sum(case(street IS NULL,1,true,0)) AS no_street, sum(case(contractor_cost > 0,1,true,0)) AS cc, sum(case(end_date IS NOT NULL,1,true,0)) AS has_end WHERE area = 'Forestry' AND primary_task_description = 'Removal' GROUP BY status_code, status_description ORDER BY status_code, status_description LIMIT 100` on qzfe-wj25, read 2026-12-08T22:00:50.911Z ([run it yourself](https://data.norfolk.gov/resource/qzfe-wj25.json?$query=SELECT%20status_code%2C%20status_description%2C%20count(*)%20AS%20whole%2C%20sum(case(street%20IS%20NULL%2C1%2Ctrue%2C0))%20AS%20no_street%2C%20sum(case(contractor_cost%20%3E%200%2C1%2Ctrue%2C0))%20AS%20cc%2C%20sum(case(end_date%20IS%20NOT%20NULL%2C1%2Ctrue%2C0))%20AS%20has_end%20WHERE%20area%20%3D%20'Forestry'%20AND%20primary_task_description%20%3D%20'Removal'%20GROUP%20BY%20status_code%2C%20status_description%20ORDER%20BY%20status_code%2C%20status_description%20LIMIT%20100))
- `SELECT min(created_datetime) AS min_created_datetime, max(created_datetime) AS max_created_datetime WHERE area = 'Forestry' AND primary_task_description = 'Removal' AND status_code = 999 LIMIT 100` on qzfe-wj25, read 2026-12-08T22:00:51.089Z ([run it yourself](https://data.norfolk.gov/resource/qzfe-wj25.json?$query=SELECT%20min(created_datetime)%20AS%20min_created_datetime%2C%20max(created_datetime)%20AS%20max_created_datetime%20WHERE%20area%20%3D%20'Forestry'%20AND%20primary_task_description%20%3D%20'Removal'%20AND%20status_code%20%3D%20999%20LIMIT%20100))
- `SELECT date_extract_y(created_datetime) AS y, count(*) AS whole, sum(case(street IS NULL,1,true,0)) AS part WHERE area = 'Forestry' AND primary_task_description = 'Removal' AND status_code = 999 GROUP BY y ORDER BY y LIMIT 100` on qzfe-wj25, read 2026-12-08T22:00:51.233Z ([run it yourself](https://data.norfolk.gov/resource/qzfe-wj25.json?$query=SELECT%20date_extract_y(created_datetime)%20AS%20y%2C%20count(*)%20AS%20whole%2C%20sum(case(street%20IS%20NULL%2C1%2Ctrue%2C0))%20AS%20part%20WHERE%20area%20%3D%20'Forestry'%20AND%20primary_task_description%20%3D%20'Removal'%20AND%20status_code%20%3D%20999%20GROUP%20BY%20y%20ORDER%20BY%20y%20LIMIT%20100))
- `SELECT count(*) AS whole, sum(case(street IS NULL,1,true,0)) AS part, sum(case(street IS NULL AND ward IS NULL AND civic_league IS NULL,1,true,0)) AS no_loc WHERE area = 'Forestry' AND primary_task_description = 'Removal' AND status_code = 999 AND created_datetime >= '2025-12-08T00:00:00' LIMIT 100` on qzfe-wj25, read 2026-12-08T22:00:51.385Z ([run it yourself](https://data.norfolk.gov/resource/qzfe-wj25.json?$query=SELECT%20count(*)%20AS%20whole%2C%20sum(case(street%20IS%20NULL%2C1%2Ctrue%2C0))%20AS%20part%2C%20sum(case(street%20IS%20NULL%20AND%20ward%20IS%20NULL%20AND%20civic_league%20IS%20NULL%2C1%2Ctrue%2C0))%20AS%20no_loc%20WHERE%20area%20%3D%20'Forestry'%20AND%20primary_task_description%20%3D%20'Removal'%20AND%20status_code%20%3D%20999%20AND%20created_datetime%20%3E%3D%20'2025-12-08T00%3A00%3A00'%20LIMIT%20100))

</details>

## Off the board today

- `norfolk.tree-inventory.survey-date` (evidence_unverified): Finding norfolk-trees#no-citywide-assessment was last checked 2026-11-09, more than 30 days ago.
- `norfolk.utility.line-clearance` (evidence_unverified): Finding norfolk-trees#dominion was last checked 2026-11-09, more than 30 days ago.
- `norfolk.work-orders.no-contract-link` (evidence_unverified): Finding norfolk-trees#contract-removal was last checked 2026-11-09, more than 30 days ago.

## Retired ids

Never reused: `norfolk.work-orders.removal-recorded-late`, `norfolk.work-orders.removal-no-future-date`, `norfolk.work-orders.contract-work`, `norfolk.work-orders.trees-per-order`, `norfolk.work-orders.removal-no-approver`, `norfolk.tree-inventory.survey-age`, `norfolk.tree-inventory.no-trunk-size`.
