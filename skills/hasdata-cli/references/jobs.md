# Jobs reference

Subcommands: `indeed-listing`, `indeed-job`, `glassdoor-listing`, `glassdoor-job`. Indeed: 5 credits. Glassdoor: 10 credits.

`*-listing` searches by query/location; `*-job` deep-dives a specific posting by URL or ID.

---

## indeed-listing

```bash
hasdata indeed-listing \
  --keyword "backend engineer" --location "Remote" \
  [--date-posted 7] [--remote-type remote|hybrid] \
  [--sort relevance|date] [--start 0] \
  --raw | jq '.jobs[] | {title, company, location, date, salary, url}'
```

Other flags worth knowing:
- `--domain www.indeed.com|uk.indeed.com|ca.indeed.com|de.indeed.com|...`
- `--next-page TOKEN`: recommended pagination cursor from `pagination.nextPage`
- `--sponsored-only`

## indeed-job

```bash
hasdata indeed-job --url "https://www.indeed.com/viewjob?jk=..." --raw | jq '.job'
```

Returns top-level `requestMetadata` + `job` (`title`, `company`, `location`, `salary`, `benefits`, `details`, `description`, `descriptionHtml`).

## glassdoor-listing

```bash
hasdata glassdoor-listing --keyword "data scientist" --location "Boston" --raw \
  | jq '.jobs[] | {title, employer: .employer.name, salary, rating: .employer.rating}'
```

Glassdoor includes employer ratings and salary estimates per result. Use this when the user cares about employer reputation alongside the role.

## glassdoor-job

```bash
hasdata glassdoor-job --url "https://www.glassdoor.com/Job/jobs.htm?...JV=..." --raw | jq '.job'
```

Returns top-level `requestMetadata` + `job` (`title`, `employer`, `salary`, `benefits`, `requirements`, `description`, `datePosted`, `ageInDays`, `expired`).

---

## Non-obvious use cases

- **Salary-negotiation research** — `indeed-listing --keyword ROLE --location CITY` then `jq '[.jobs[].salary | select(.)] | sort_by(.min)'` to build a defensible range before a comp conversation.
- **"Should I move for this job?"** — same role across 3–5 cities; compare median salaries to local cost of living.
- **Hiring-pattern intel on a competitor** — `indeed-listing --keyword "company:NAME" --location "Boston"` (or use `glassdoor-listing` filtered by employer) returns recent postings; surfaces what teams are growing, what stack they're on, what locations they're in.
- **"Are they really hiring or is this a ghost job?"** — check `date` / `isoDate` on `indeed-listing` (`jq '.jobs[] | {title, date, isoDate}'`) or `ageInDays` / `datePosted` on `glassdoor-job` (`jq '.job | {datePosted, ageInDays, expired}'`). Postings older than 60 days that haven't been refreshed are often ghosts.
- **Stack popularity by region** — `indeed-listing --keyword "Rust" --location "Berlin"` vs `--location "San Francisco"` to compare absolute postings and salary deltas for a specific tech.
- **Career-pivot research** — `indeed-listing --keyword "TARGET ROLE" --location "Boston" --raw | jq -r '.jobs[].description'` then summarize the most-required skills with an LLM. Reveals the actual gap, not what bootcamps claim.
- **Employer reputation deep-dive** — `glassdoor-listing` and `glassdoor-job` return employer ratings (`.jobs[].employer.rating` for listings and `.job.employer.rating` for details) alongside salary ranges and requirements. Use before applying or accepting.
- **Remote-job filter** — `--remote-type remote` on `indeed-listing` (or `--remote-only` on `glassdoor-listing`) cuts to fully-remote postings; use `--domain uk.indeed.com` etc. to find role markets outside the US.
- **Visa-friendly employer detection** — search `indeed-listing --keyword "ROLE H1B sponsorship" --location "Boston"` or `indeed-listing --keyword "ROLE relocation" --location "Boston"` — listings that mention these are more likely to support visa transfers.
- **Internship search** — `indeed-listing --keyword "ROLE internship" --location "Boston"` for early-career searches.
- **Salary-band reverse engineering** — Glassdoor's `.salary` is often an estimate; cross-check by sampling 5–10 indeed postings for the same role/title in the same city and computing your own median.
- **"Who's leaving Company X?"** — `glassdoor-listing --keyword "previously at: COMPANY" --location "Boston"` is a stretch query but sometimes surfaces postings where ex-employees describe their transition.
- **Detect layoffs before the news** — sudden surge in `indeed-listing --keyword "ex-COMPANY" --location "Boston"` postings in a region often precedes the announcement.

## Common patterns

```bash
# Salary distribution for a role
hasdata indeed-listing --keyword "senior python developer" --location "New York, NY" \
  --raw | jq '[.jobs[].salary | select(. != null)] | unique'

# Compare same role on both platforms
for src in indeed-listing glassdoor-listing; do
  echo "=== $src ==="
  hasdata "$src" --keyword "platform engineer" --location "SF" --raw \
    | jq '.jobs[:5][] | {title, company: (.company // .employer.name), location}'
done
```

Start with Indeed for breadth; escalate to Glassdoor when employer ratings or interview-difficulty data are needed.
