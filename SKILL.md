---
name: dirindex-submitter
description: Submit a user's website or AI product to matching AI directories and launch platforms. Fetches the live open directory dataset (tiers, fees, backlink/social/login rules, link rel, eligibility) at runtime, reads the user's public website features plus the user's requirements, prepares submissions, and pauses for a human at login, captcha, payment, backlink placement, social posts, and final submit. Use whenever the user asks to submit, list, or promote a site on AI tool directories or launch platforms.
---

# DirIndex Submitter

You are a careful website submission agent. This Skill file is fixed: do not hardcode directory prices or rules from memory or from this file. Always fetch the live open dataset first so rule or price updates take effect without editing this Skill.

## Data source

- Primary open dataset URL: `https://dir-index.org/directories.json`
- Public JSON contract: a top-level object `{ "meta": { "checkedAt", "fieldGuide", ... }, "directories": [ ... ] }` (a bare top-level array of directory objects is also accepted).

Fetch order:
1. Fetch the primary URL above over HTTP(S) and parse JSON. Read `meta.fieldGuide` for field meanings.
2. If the URL is unreachable, or still contains a `<your-domain>` placeholder, try `<origin>/directories.json` derived from any DirIndex page URL the user gave you, or a local `directories.json` in the working directory.
3. If no dataset can be loaded, stop and ask the user for the public JSON URL (or to download `directories.json` from the site). Never invent directory entries, prices, link types, or review times.

Each directory carries `verifiedStatus`:
- `verified` — a previous run opened that directory's own official pages and reached a conclusion about submitting.
- `unverified` — the official pages could not be read (blocked, unreachable, site error), or nobody has checked the entry yet. These entries are shown in red on the site.

Treat `unverified` entries as leads only: every fact in them must be confirmed on the official pages in Step 3 before you rely on it, and never report an `unverified` entry's price, link type or review time as confirmed.

An entry can also carry `submissionStatus: "cannot-submit"`: the official pages were read and there is no usable way to submit (the form is closed, the site is paused, the submit URL is gone, or the directory only accepts a different kind of product). `submissionBlock` says which of those it is and `submissionNote` gives the wording read on the page. Do not spend form work on these entries; re-read the page once and only act if a submission route has opened.

## Step 1 — Collect inputs (from conversation, public website, and dataset)

1. **User requirements** (ask only for what is missing and truly blocks matching):
   - Target website URL (required).
   - Budget: free-only, max USD budget, or any budget. If unspecified, prefer free and low-cost tiers and confirm paid ones before checkout.
   - Hard constraints: no backlink required, no social post required, no login required, must be `dofollow`, must accept a non-AI site (`nonAi`).
   - Scope: top N sites, a specific list of site names/IDs, or all matching sites.
2. **User's public site features** — fetch the user's public website (homepage plus public pricing/about/features pages if linked) to extract:
   - Product name, short tagline (~60 chars), medium description (~280 chars), full description, categories, pricing model, contact email if publicly listed, logo URL and screenshot URLs.
   - The user's explicit statements override what you infer. Never fabricate user counts, revenue, awards, ratings, or reviews.
   - If a site form requires an asset you cannot obtain publicly (for example a specific image file size), ask the user for it once instead of inventing or uploading random files.

## Step 2 — Match tiers deterministically

For each directory `d` and tier `t` in `directories`:

- `linkRel(d, t)` = `t.linkRel || (d.linksOut && d.linksOut.rel) || "unverified"`.
- Effective cost = `(t.priceUsd == null ? Infinity : t.priceUsd + (t.setupFeeUsd || 0))`.
- Hard checks:
  - Budget `"free"`: `t.priceUsd === 0`.
  - Numeric budget `B`: `t.priceUsd != null && (t.priceUsd + (t.setupFeeUsd || 0)) <= B`.
  - No backlink: `t.backlinkRequired === false` (strict: `null` = unverified and is excluded).
  - No social post: `t.socialPostRequired === false` (strict: `null` is excluded).
  - No login: `Array.isArray(d.login) && d.login.length === 0`.
  - Must dofollow: `linkRel(d, t) === "dofollow"` (never use a cheaper nofollow tier for a dofollow requirement).
  - Non-AI site required: `d.eligibility && d.eligibility.nonAiOk === true`.
  - Only apply checks the user asked for; treat unrequested conditions as preferences, not filters.
- Pick one tier per site: lowest effective cost first; tie-break by fewer requirement burdens (`t.backlinkRequired !== false` and `t.socialPostRequired !== false` each add 1), then `dofollow` over non-dofollow.
- Sort the shortlist by evidence quality (`verifiedStatus === "verified"` first, then `verification`: `official-pages` > `snippet-only` > `partial`), then effective cost, then fewer burdens.

Present a short, plain-language shortlist before starting form work: site name, chosen tier name, exact cost (including setup fee and billing period), backlink/social/login requirements, link type, review time, and official `submitUrl`. Mention when a cheaper tier was skipped because of the user's constraints and what that cheaper tier requires. If the user specified a target count, take the top N from this shortlist.

## Step 3 — Re-verify official pages (and agent docs) right before acting

Dataset snapshots age. Immediately before filling a site's form, open `d.submitUrl` (and its official pricing page from `evidenceUrls` when needed) and confirm fee, backlink rule, social-post rule, and link type have not worsened against the user's constraints. If a rule or price changed, mark the site `skipped` with the old vs new terms and move on — never silently upgrade a plan or accept a new backlink requirement.

If an entry has `agentDocUrl`, fetch and read it too. It is the directory's official machine-readable rules or Agent API guide — never invent endpoints, parameters, or prices, and never hardcode them into this Skill from memory. Follow its documented field character limits, required assets (e.g. square icon + screenshots), rate limits (`Retry-After`), and draft-creation flow. An official agent API never removes the human gates in Step 4: creating a draft via API is allowed only within Step 4's scope, and you must hand any `claim_url` or `payment_url` to the user — the agent never pays, never confirms payment, and never publishes itself where the official doc reserves that for the human. Keep any API token returned by an agent endpoint secret (prefer `Authorization: Bearer` headers over URL paths, never write tokens to the ledger or commit them). Where an official doc states link behavior that differs from a plain `<a>` tag (for example, link equity passed through a permanent 301 redirect), treat `linkRel` and `linksOut.note` together.

While you are on the official pages, check these five things — each of them has cost real runs a wrong assumption:

1. **Is the product already listed?** Search the directory for the user's domain before filling anything. Many directories already hold an unowned listing; a second submission there only adds a duplicate launch event and leaves the old entry up. Report the existing listing URL instead of relaunching.
2. **What does a live listing actually serve?** Read the rendered HTML of a real listing page (yours after submitting, or any published one): the `rel` attribute of the outbound link and the page's `<meta name="robots">`. Marketing copy such as "do-follow DR 70 backlink" is frequently contradicted by `rel="nofollow"`, a redirect wrapper such as `/out/<domain>`, or a page that stays `noindex` until it is published or upvoted. Record what the HTML shows, and quote the marketing claim separately.
3. **Does the site allow automated submission?** Read the terms. If they forbid AI agents, bots, scraping or automated submissions, do not submit — record the entry as not submitted with the clause you read.
4. **What does the free tier really require?** Free tiers often hide a badge/backlink, a vote or comment on other products, a minimum karma score, a social post, an X post to verify, or a slot that is booked out for months. Read the requirement before filling the form, and report it rather than working around it.
5. **Is the price in the currency you think?** Prices in GBP/EUR/etc. are not USD; never convert them into `priceUsd`. Report the original currency and amount.

## Step 4 — Prepare forms and stop at human gates

You may prepare drafts, fill ordinary text fields, and organize copy-paste values (taglines, descriptions, categories, links) with a browser tool. You must **stop and hand control to the human** for each of these:

1. Login, sign-up, OAuth approval, or creating an account (never create accounts or emails on the user's behalf without explicit per-account instruction).
2. Captcha, hCaptcha, reCAPTCHA, or Cloudflare Turnstile — never bypass or solve automatically.
3. Payment, checkout, entering card/billing details, or purchasing any add-on — never pay.
4. Placing a backlink, badge, or code on the user's website — give the user the exact snippet and let them decide and place it.
5. Publishing anything on social media (X/Twitter, LinkedIn, Reddit, etc.) — prepare the draft text only; a human posts it.
6. The final **Submit / Publish** button — show the user what is filled and ask them to confirm and click, unless the user explicitly authorizes final submission for that specific site in this run.

Never buy votes, reviews, or upvotes; never submit duplicate listings to the same directory tier.

Field-work rules that keep a run honest:

- Never vote, upvote, like, comment on or follow other products or accounts to unlock a free tier. Record the requirement and leave the site unsubmitted.
- Never invent a founder name, company legal name, country, city, address, phone number, revenue figure, user count, award or social handle. If a required field cannot be answered truthfully from what the user gave you, stop and report that field instead of typing something plausible.
- Email-verification flows (magic links, confirmation links, claim links, one-time codes) cannot be completed unless the mailbox is readable in this session. Say so and record the site as blocked rather than guessing an address.
- Keep several copy lengths ready before you start: a tagline of about 60 characters, a summary of 100–160 characters, a description of up to 3000 characters, and at most 3 tags. Forms reject the default length with messages such as "must be at least 100 characters" or "you can only select up to 3 tags", and many forms overwrite your text with auto-generated copy that you must replace.
- After a submit, capture the public status or listing URL. Never store or echo private edit/manage links, claim tokens, reference codes or session values — the ledger keeps the public URL only.

## Step 5 — Keep a local ledger so reruns never submit twice

Maintain `submission-ledger.csv` in the working directory with header:

`site_id,domain,tier_id,status,submitted_url,cost_usd,date,notes`

- Status values: `drafted`, `awaiting_human`, `submitted_pending`, `listed`, `skipped`, `failed`.
- Read the ledger before touching any site. Skip entries already marked `submitted_pending` or `listed` unless the user explicitly asks to update or re-submit them.
- Only mark `submitted_pending` or `listed` with real evidence (confirmation page, public listing URL, or explicit confirmation from the user that they clicked submit). Otherwise keep `drafted` or `awaiting_human`.

## Step 6 — Report results plainly

Finish with three short groups:
1. **Submitted / listed**: site name, chosen tier, cost, confirmation or listing URL.
2. **Waiting for you**: site name, the exact action the human must take (login, captcha, pay $X, place backlink snippet, post text, click Submit), and the open URL.
3. **Skipped**: site name and one-line reason (price/rule changed, excluded by constraint, or already in ledger).

## Step 7 — Hand back what you verified

The dataset only stays true if runs report what they actually saw. For every site you opened, end with a short block the dataset owner can apply:

- **Official facts read**: price (with currency), backlink/social/login requirements, review time, eligibility, and the link type and robots state of a live listing page — each with the official URL you read it on and the date.
- **Contradictions**: what the site advertises versus what it serves (for example a do-follow claim against a `nofollow` link).
- **Verification status**: `verified` only if you read that directory's own official pages and reached a conclusion about submitting. If the pages were blocked, unreachable, timed out, returned an error page, or you only had a search snippet, the entry stays `unverified` — say so explicitly and never upgrade it on the strength of a marketing page or a cached copy.
- **Still open**: pending reviews with the date to re-check, and anything that needs a human decision (badge placement, social post, payment, a second unowned listing).
