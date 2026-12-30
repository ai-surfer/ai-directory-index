# Contributing

This repository is a mirror of the open dataset behind <https://dir-index.org>. A Cloudflare Worker reads the published `directories.json` and `SKILL.md` every 30 minutes, rebuilds `README.md` from the data, and commits only when something changed.

## Add or correct an entry

Open an issue with the directory, the official URL and what that page says. The entry is re-checked against its official pages, corrected on dir-index.org, and the correction reaches this repository on the next sync.

Every file here is written by the sync, so pull requests are overwritten. Use an issue instead.

## Fields

| Field | Rule |
| --- | --- |
| `id` | Lowercase, unique, stable slug. |
| `name`, `domain` | The directory's own name and domain. |
| `category` | `ai-directory` (curated AI tool listing site), `software-directory` (general SaaS/software directory) or `launch-platform` (timed launch community). |
| `submitUrl` | Official submission or pricing page to open for submitting. |
| `verification` | `official-pages`, `snippet-only` or `partial`. |
| `verifiedStatus` | `verified` only when the directory's own official pages were read and a conclusion was reached; otherwise `unverified`. |
| `verifiedAt`, `evidenceUrls` | Date of the check and the official pages used as evidence. |
| `eligibility.nonAiOk` | `true` = non-AI sites accepted, `false` = AI-only, `null` = not verified. |
| `login` | `[]` = no login required; otherwise the methods (`email`, `Google`, `GitHub`, `account`, …); `null` = not verified. |
| `tiers[]` | `priceUsd` in USD (`0` = free, `null` = not published), `billing` (`once`, `monthly`, `yearly`, `free`, `unknown`), `setupFeeUsd`, `backlinkRequired`, `socialPostRequired`, `linkRel` (`dofollow`, `nofollow`, `sponsored`), `reviewTime`, `guarantee`, `refundText`, `notes`. |

Field meanings are also in `meta.fieldGuide` inside the data file.

## Evidence rules

- Every fact needs the official page it was read on, with the date, in `evidenceUrls`. Prices and rules are not copied from third-party listicles, press releases or memory.
- Marketing copy is not evidence for a link type. Read the `rel` attribute and the `robots` meta of a real listing page before recording `dofollow`.
- Unknown stays `null`. Never read `null` as free, as no backlink, or as no login.
- Prices are recorded in the currency the site publishes; only `priceUsd` is USD.
- If the official pages cannot be read — blocked, unreachable, site error, search snippet only — the entry stays `unverified` and does not appear in `README.md`.

## Not accepted

- Payment for placement, ranking, labels or favourable wording. The list is not for sale and does not depend on linking back.
- Entries without an official submission page.
- Facts that cannot be traced to an official page.

An old value is replaced only when an official page confirms the new term, and the entry gets a new `verifiedAt` date.
