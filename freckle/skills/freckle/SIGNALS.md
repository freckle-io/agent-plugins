# Freckle Dataset Signals Reference

Dataset Signals watch the Dataset Entries a workspace already keeps in one input Dataset and append provider findings to a separate output Dataset in the same Workbook. The input Dataset is the desired monitor set: adding a Dataset Entry starts monitoring it, editing a Dataset Entry replaces its monitor, and deleting a Dataset Entry stops its monitor. Deleting the Signal Provider Configuration stops every monitor.

Provisioning, updates, and deletion are asynchronous. `signals get` prints the configuration status plus aggregate monitor counts (`total`, `provisioning`, `active`, `failed`, `deleting`, `paused`, and `deleted`); poll it until the expected terminal state. A successful create or delete command confirms that Freckle accepted the request, not that every monitor has reached its terminal state.

Signals use Freckle-managed provider access. Never ask for or pass a provider API key, webhook URL, or secret.

## Create

`signals list` prints the Signal types and their per-finding credit costs:

```bash
freckle signals list
freckle signals list --json
```

The CLI create command supports these Signal types:

**Filterable company**

- `company_job_openings` - Monitor job postings from company
- `company_new_hires` - Monitor new hires at company

**Company**

- `company_funding_rounds` - Monitor funding rounds at company

**Contact**

- `contact_job_changes` - Monitor contact job changes

Every company type requires `--company-domain-path`; `--company-profile-url-path` is optional (for `company_funding_rounds` it must be a LinkedIn company page). The filterable company types also accept repeatable `--department`, repeatable `--seniority`, and repeatable `--job-titles`:

```bash
freckle signals create <input-dataset-id> <output-dataset-id> \
  --signal-type company_new_hires \
  --company-domain-path /company/domain \
  --company-profile-url-path /company/linkedinUrl \
  --department Operations \
  --seniority Director
```

`company_funding_rounds` takes no filters; passing `--department`, `--seniority`, or `--job-titles` fails. Each finding is one newly announced round with its amount in USD, round type, announcement date, and source links. TAMradar reviews rounds before releasing them, so findings can arrive a few days after the announcement:

```bash
freckle signals create <input-dataset-id> <output-dataset-id> \
  --signal-type company_funding_rounds \
  --company-domain-path /company/domain
```

### Company filter values

`--department` and `--seniority` accept only these exact values; anything else fails at create time. Without `--job-titles`, a finding must match one value from each provided filter, so combining department and seniority narrows results.

- Departments: `Accounting`, `Administrative`, `Business Development`, `Consulting`, `Customer Success`, `Design`, `Education`, `Engineering`, `Finance`, `Human Resources`, `Information Technology`, `Leadership`, `Legal`, `Manufacturing`, `Marketing`, `Media and Communication`, `Operations`, `Product Management`, `Project Management`, `Purchasing`, `Quality Assurance`, `Real Estate`, `Research`, `Sales`, `Support`
- Seniorities: `Owner`, `CXO`, `Vice President`, `Director`, `Manager`, `Senior`, `Entry`, `Training`, `Partner`

`--job-titles` takes precedence: once it is set, the Signal provider (TAMradar) matches on titles alone and ignores `--department` and `--seniority`. Leave those two flags out whenever you pass `--job-titles`, and put any level or department the user wants into the titles themselves (`"VP Sales"`, `"Head of Operations"`). Repeat the flag to match any of several titles; each plain title is quoted automatically and the values combine with OR:

```bash
freckle signals create <input-dataset-id> <output-dataset-id> \
  --signal-type company_job_openings \
  --company-domain-path /company/domain \
  --job-titles "Senior Manager" \
  --job-titles "Head of Operations"
```

For full control, pass a single value containing quotes, parentheses, or `AND`/`OR`/`NOT`; it is sent as a raw boolean expression where multi-word titles must be double-quoted, e.g. `--job-titles '("Staff Engineer" OR "Principal Engineer") AND NOT "Manager"'`.

Contact job-change monitoring requires a company domain and a contact LinkedIn profile URL — job-change detection quality drops sharply without the profile URL. Contact email and full name pointers are optional supplements:

When you turn this signal on, Freckle runs an initial scan across your entire dataset to find anyone whose current job differs from your records, then keeps monitoring for changes going forward – each job change found is charged.

```bash
freckle signals create <input-dataset-id> <output-dataset-id> \
  --signal-type contact_job_changes \
  --company-domain-path /company/domain \
  --contact-profile-url-path /contact/linkedinUrl \
  --contact-email-path /contact/email
```

When the input Dataset lacks a LinkedIn profile URL column, add an enrichment step to the Workbook's Workflow that populates it, run that enrichment, and only then create the Signal. Entries whose profile URL is still blank at provisioning time fail as source-data exceptions instead of being monitored.

### One round, then create

A Signal gets exactly one [batch grill](SKILL.md#shared-operating-rules) round before `signals create`. Lead the round with the [what-will-run summary](SKILL.md#shared-operating-rules) — here: what Freckle will watch, what counts as a finding, which filters narrow it, where findings land, and the per-finding credit cost from `signals list`. For example: "Freckle will watch the 340 companies in *Target Accounts* and add a row to *New Hires* each time one hires a Director-level Operations leader. 2 credits per finding." Below the summary, number every decision the request or an inspection has not already settled, with a recommended answer for each:

- Which input and output Datasets, when more than one candidate fits.
- For the filterable company types: job titles, or department and seniority, or no filter. Job titles replace department and seniority rather than adding to them, so when the user asks for both, recommend job titles that carry the level and department, and tell the user that a department or seniority filter would be ignored alongside them.
- For any Signal other than contact job changes, the lookback — always ask the user exactly: **“Include results from last 24 hours?”** This item carries no recommendation; the user decides it even when every other creation detail is known. Yes → pass `--include-last-24-hours`; no → omit it. The flag includes qualifying events from the 24 hours before each monitor was created; when provider submission occurs more than 24 hours later, the cutoff is limited to the rolling 24 hours before submission. Without the flag, only events after provider creation qualify. Initial findings can arrive asynchronously.

The user's answers are the approval: create the Workbook, Datasets, and Signal on them in the same turn, restating the summary only where an answer changed it. Do not present a separate plan or ask for a second confirmation — this round is the plan gate. A second round happens only when an answer opened a decision that did not exist before.

Contact job-change Signals do not support lookback. Do not ask the lookback question or pass
`--include-last-24-hours` when `--signal-type contact_job_changes` is selected.

Both Datasets must be active, distinct, and in the same active Workbook. Creation prints the Signal Provider Configuration id and a `signals get` command. It is asynchronous and may take up to 3 hours; Freckle emails the user when the Signal launches and when its first event arrives. When the organization is out of credits, creation fails with a billing URL; show the user that URL instead of retrying.

## Inspect configured Signals

List every active configuration in the current organization, configurations for one input Dataset, or configurations
across a Workbook:

```bash
freckle signals configuration list --active
freckle signals configuration list --input-dataset-id <input-dataset-id>
freckle signals configuration list --workbook-id <workbook-id>
freckle signals configuration list --workbook-id <workbook-id> --json
```

Exactly one scope flag is required. `--active` is organization-wide, returns only configurations whose status is
exactly `active`, and omits monitor status to keep the response compact. The Dataset and Workbook forms include monitor
status. The Workbook form aggregates configurations across its Datasets.

```bash
freckle signals get <signal-provider-configuration-id>
freckle signals get <signal-provider-configuration-id> --json
```

## Turn monitoring off or on

Toggle a Signal Provider Configuration by id. Turning it off preserves the configuration and historical findings:

```bash
freckle signals off <signal-provider-configuration-id>
freckle signals on <signal-provider-configuration-id>
```

`off` aliases `pause`; `on` aliases `reactivate`. The long forms and JSON output are also available:

```bash
freckle signals pause <signal-provider-configuration-id> --json
freckle signals reactivate <signal-provider-configuration-id> --json
```

Both operations are idempotent. A successful `off`/`pause` response reports `enabled: false`; a successful
`on`/`reactivate` response reports `enabled: true`. Their output prints only the configuration; monitors transition
asynchronously, so run `signals get` for monitor counts and progress:

```bash
freckle signals get <signal-provider-configuration-id>
```

Reactivation requires Signals to be enabled for the organization and enough available credits. Pause and reactivate do
not repair a non-zero `failed` count, and the CLI has no retry command; direct the user to the web app.

## Delete

```bash
freckle signals delete <signal-provider-configuration-id>
freckle signals delete <signal-provider-configuration-id> --json
```

Delete is idempotent and asynchronous. Repeating it is safe. Historical findings remain in the output Dataset. While deletion is in progress, new findings can still be stored, billed, and admitted to downstream connections. Poll `signals get` until the configuration is `deleted`.
