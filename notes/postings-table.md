# Postings table design

One row per job posting from a job board feed. Used by the daily ingest flow (find by key, compare hash, insert or update and flag).

## Columns

| Column | Type | Nullable | Why |
|---|---|---|---|
| `source` | text | No (PK) | Which job board it came from (greenhouse, lever, ashby); half of the unique key. |
| `job_id` | text | No (PK) | The posting's ID at that source; text because Greenhouse uses numbers and Lever/Ashby use UUIDs. |
| `company_slug` | text | No | The board name used to fetch the feed (e.g. `ramp`). |
| `company_name` | text | No | The display name shown in the digest and tracker (e.g. Ramp). |
| `title` | text | No | Job title; part of the content hash. |
| `location` | text | Yes | Raw location text from the feed; some sources leave it empty. |
| `job_link` | text | No | The application link the tracker needs. |
| `cleaned_description` | text | No | Description with HTML stripped; part of the content hash and the input to extraction. |
| `content_hash` | text | No | Fingerprint of title, location and cleaned description, used to detect changes. |
| `first_seen` | timestamptz | No | When ingestion first saw the posting. |
| `last_seen` | timestamptz | No | Updated on every run that still sees the posting; used to notice when a job disappears. |
| `last_changed_at` | timestamptz | No | When the content hash last changed; used to flag changed jobs for review. |
| `raw_payload` | jsonb | Yes | The original feed JSON for this posting. |

**Primary key:** composite (`source`, `job_id`).

## Decisions

- **Composite primary key on (source, job_id):** the pair already uniquely identifies a posting, so no extra generated ID is needed.
- **One table, no separate companies table:** volume is small (about 3 relevant jobs a day), so company slug and name live on the posting. Split them into a companies table later if needed.
- **`last_changed_at` is not null:** on first insert it is set to the same time as `first_seen`, so every row always has a value.
- **`raw_payload` is nullable:** rows can still be saved when a source has no JSON or for older rows. Keeping the raw JSON lets extraction be re-run later, even after a posting disappears from its feed.
- **`location` is nullable raw text:** feeds sometimes leave it empty and use different formats; cleaning it up belongs to the extraction step.
