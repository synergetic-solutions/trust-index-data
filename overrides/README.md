# Overrides

One file per domain: a validated correction to a Trust Index profile, applied
with highest precedence (per field) when the pipeline publishes a release.
The issue tracker is an inbox, never a store — a correction is real only once
its file is merged here.

- **Machine-created** files are `<domain>.json`, opened as PRs by the
  [verify-correction workflow](../.github/workflows/verify-correction.yml)
  after an automated evidence check. A maintainer always merges.
- **Hand-maintained** files may be `<domain>.yml`/`.yaml`; the workflow will
  not touch a domain that has one.

Fields the pipeline honors: `name, segment, frameworks, crunchbase, linkedin,
founded, industry, summary, summarySource, firstObserved, hiring`. Everything
else in the file (`evidence`, `method`, `verifiedAt`, `issue`) is provenance
and is ignored by the merge.

`trustUrl: https://<domain>/<path>` points a record at a trust page on the
company's own site, checked by hand. The page must still be readable at each
refresh; a URL on any other domain is ignored.

`acceptRedirect: <registered domain>` records a review decision. A trust
center that redirects to another registered domain is held as a tier-D
candidate until someone checks it, so an acquirer's trust center is never
credited to the company it bought. Setting `acceptRedirect` to the target
domain admits the record at the tier its read earns. If the redirect later
points at a different domain, the record is held again. The pipeline never
copies this field onto the published record.

`acceptFrameworkCount: <n>` records a review decision on a long list. A record
with more than 20 families is held as a tier-D candidate until someone checks
it by hand, since a page template's catalog can produce a list that long.
Setting `acceptFrameworkCount` to the checked count admits a list of up to `n`
families at the tier its read earns. A
longer list is held again. The count is the only thing pinned, so a shorter list
or a same-length swap of one family for another passes with no new check. The
pipeline never copies this field onto the published record.

Example:

```json
{
  "domain": "acme.io",
  "founded": 2016,
  "evidence": "https://acme.io/about",
  "method": "evidence-presence-check",
  "verifiedAt": "2026-08-31",
  "issue": 47
}
```

The automated check verifies the corrected value appears on the cited public
page — presence, not comprehension. The PR reviewer makes the judgment call.
Unverifiable claims ("we hold X but don't publish it") are declined by
policy: publish it and the next refresh picks it up.
