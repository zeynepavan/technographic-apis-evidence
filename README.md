# Technographic APIs: the responses behind the video

The raw API responses and checks behind every example in the YouTube video comparing three technographic (tech stack) data APIs: TheirStack, PredictLeads and CompanyEnrich.

Tech stack data comes from three places: the website (scripts and tags that load), DNS records (who handles email, who verifies the domain) and job posts (tools a team is hiring for). Each API reads a different mix.

| API | Reads | Example in the video | File |
|---|---|---|---|
| TheirStack | Job posts | Does Supabase run on AWS? | [theirstack/supabase.com.json](theirstack/supabase.com.json) |
| PredictLeads | Website, DNS, job posts | What's Clay's analytics tool? | [predictleads/clay.com.json](predictleads/clay.com.json) |
| CompanyEnrich | Website, DNS, job posts | What does Linear use to send email? | [companyenrich/linear.app.json](companyenrich/linear.app.json) |

TheirStack and PredictLeads responses were called on 11 Dec 2026. The CompanyEnrich response was called again on 18 Dec 2026 so the file shows the full profile shown on screen. Files are the API output as returned, pretty-printed. Nothing was added except the `_call` note in the CompanyEnrich file and the removal of account balance info.

## Each claim, and where to check it

**Supabase runs on AWS (TheirStack).** In `theirstack/supabase.com.json`, the `Amazon Web Services` entry has `jobs: 115`, `first_date_found: 2022-03-29`, `last_date_found: 2026-12-04`. Supabase's homepage loads no AWS script: see [checks/homepage-scripts.txt](checks/homepage-scripts.txt).

**Clay's analytics tools (PredictLeads).** In `predictleads/clay.com.json`, Google Analytics (last seen 3 Dec 2026), Segment (5 Dec 2026), Mixpanel (18 Oct 2026) and Amplitude (21 Sep 2026). Each detection links to where it was seen through `seen_on_subpages` and `seen_on_job_openings`, which resolve to URLs in the `included` list.

**Linear sends email with Postmark and Amazon SES (CompanyEnrich).** Both are in the `technologies` list of `companyenrich/linear.app.json`. Linear's own SPF record says the same: `include:spf.mtasv.net` is Postmark and `include:amazonses.com` is Amazon SES. See [checks/linear.app-spf.txt](checks/linear.app-spf.txt).

**Snowflake shows up in job posts, not homepage scripts.** In `theirstack/hex.tech.json`, `Snowflake` has `jobs: 2`, last seen 19 Nov 2026. No script on hex.tech loads Snowflake (see `checks/homepage-scripts.txt`). One honest note: hex.tech's homepage does show a Snowflake logo in its integrations row, because Hex connects to Snowflake as a product. That tells you what Hex works with, not what its own team runs on, which is the question job posts answer.

**Job posts need a second look.** The same `theirstack/hex.tech.json` lists `Streamline` (4 job posts). The word "streamline" in a job description can be read as a software tool, which is why detections from job posts are worth verifying.

## Links

- TheirStack: https://theirstack.com
- PredictLeads: https://predictleads.com
- CompanyEnrich: https://companyenrich.com
- BuiltWith (single-domain lookups): https://builtwith.com
