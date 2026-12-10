# Job board API survey

Companies surveyed:

-CoreWeave
-pathward
-linear
-ramp
-palantir
-zoox

## Fields by source

| Source | Unique ID field | Timestamp field | Description field | Location format | Missing or odd |
|---|---|---|---|---|---|
| Greenhouse | `id`: 10-digit number, e.g. 4718129006 | `updated_at` (e.g. 2026-12-09T19:25:54-05:00) and `first_published`, same format | `content`: HTML only, very messy | `offices`: list of office objects {id, name, location, child_ids, parent_id}. One job can list several offices. `name` is short ("Bellevue, WA"), `location` is the full version ("San Francisco, California, United States") but is sometimes null. Name can be "Remote" or "USA" with location null. Offices share a parent_id, likely a region like US | Location can be null, so fall back to name for city, state. Plenty of child_ids under Remote, which are likely sub-offices or sub-teams, not jobs |
| Lever | `id`: UUID, e.g. ab7e3425-81d5-4705-a7b5-cd60c8a45cdb, similar to Ashby | `createdAt`: a number in milliseconds since 1970 (e.g. 1793825826330 = early Nov 2026), not a date string, so it needs converting. Creation time only, no updated time | `descriptionPlain` (plain text) and `description` (cleaner HTML) | Nested in `categories` {commitment, location (city, state), team, allLocations list} | Docs don't list `createdAt`, but the real feed has it |
| Ashby | `id`: UUID, e.g. cd5ae036-0223-427a-b038-ba16ef9dcb32, completely different from Greenhouse | `publishedAt` (e.g. 2022-01-22T08:49:37.626+00:00), different format from Greenhouse. No updatedAt | Two descriptions: one HTML, one plain text with \n for spacing. Much cleaner than Greenhouse | `workplaceType` (e.g. Remote) plus an address object with postalAddress {addressCountry, addressRegion, addressLocality}; addressLocality can be missing. A main location (city, state/HQ) plus `secondaryLocations` | Locations are listed twice. Has an `isRemote` field. Docs don't list `id`, but the real feed has it |



## What makes a posting unique?
Greenhouse Id is a 10 digit integers where as ashby and lever follow similar ids
All three have different time stamps greenhouse has both updated_at and first_published
greenhouse is snake case, lever and ashby are camelCase
ashby and lever have plain descriptions greenhouse only html
the location field is different for all 3
for ids add teh source + source_job_id


## What goes in the content hash, and what stays out?
location - location change is important
title - job title is important software developer is very different from forward deployed engineer
description(cleaned) - change in the description means change in my cover letter possibly

updated_at stays out because every touch to the posting would cause it to change which is not needed
raw Html - stays out
tracking links- stays out

## Daily ingest flow (upsert with change detection)
1. Fetch each company's feed. If the feed returns not found or errors, skip it and log it.
2. For each posting, look it up by key (source + source_job_id).
3. Not found: insert it as a new job.
4. Found: compute the hash and compare it with the stored one.
   - Same hash: nothing changed. Only update a "last seen" date (useful later for noticing when a job disappears).
   - Different hash: update the stored title, description, location and hash, keep the old version so I can see what changed, and flag it for review.
5. Running this twice in a row gives the same result (idempotent).



## Open questions
what to do after skip not found feeds? - skip + log
Which changes are big enough to redo the cover letter?

## Requirments
Each tracker row gets at least the job title, the application link, the cover letter link and the status "Not applied."