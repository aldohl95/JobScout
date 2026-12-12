# 0002: Hosting provider

## Status
Accepted 2026-12-11

## Context
JobScout needs hosting for three things: the daily Python pipeline, PostgreSQL with pgvector, and the React review UI. Constraints:
- I want hands-on cloud experience that shows up in job postings, and AWS is the most commonly requested cloud.
- The project has a hard spending cap, so hosting costs must be predictable and limited.
- I have about 8 to 10 hours a week, so setup can't eat a whole phase.
- Deployment happens in Phase 6, so the specific services don't need to be chosen yet.

## Options considered
AWS - the most widely used cloud and the one employers ask for most. Lots of services to learn. Downsides: more setup and configuration, and many services bill by the hour, so a forgotten resource can cost real money.

Render + Netlify - what I used for SaveMySeat. Very simple, with free tiers. Downsides: I already know it, so it teaches me little new, and it signals less to employers.

## Decision
AWS, mainly for the hands-on experience. Which AWS services run the pipeline, the database and the UI will be decided with the 3-paths rule in Phase 6.

## Consequences
I gain AWS experience I can talk about in interviews and list on my resume.

I accept more setup work than Render and the risk of surprise costs. To limit that, I'll set up billing alerts and budgets before creating any resources, and tear down anything I'm not using.

Switching later is moderate work: the code itself stays portable, but deployment configuration would need redoing.
