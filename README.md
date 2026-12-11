<!--
  Reading the raw file? Good instinct.
  That's the whole idea behind Phishing Guard: don't trust what's rendered, check what's underneath.
  (Nothing hidden down here, by the way. I checked. Twice.)
-->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img alt="Abdullah. Computer Science student, AI engineering in progress. NOVA by Abdullah." src="assets/banner-dark.svg" width="100%">
</picture>

<p align="center">
  <a href="#now-building">Now building</a> ·
  <a href="#how-i-think-about-engineering">Principles</a> ·
  <a href="#lessons-with-receipts">Lessons</a> ·
  <a href="#toolbox">Toolbox</a> ·
  <a href="#nova">NOVA</a>
</p>

```console
$ whoami
abdullah
second-year cs student · university of al-baha, saudi arabia

$ cat direction.txt
ai engineering     the long game
security           the thing I keep ending up in, on purpose now
data engineering   on the list, waiting patiently

$ git status
On branch learning
Your branch is ahead of 'yesterday' by a few commits.
Working tree mostly clean.
```

I'm Abdullah. I study Computer Science, I want to become an AI engineer, and right now I'm learning
what it takes to build software you can actually **trust**, not just software that runs.

I like knowing *why* a thing works before I celebrate *that* it works. That habit costs me time
up front and saves me from a lot of confident mistakes later. Mostly.

<img src="assets/divider.svg" width="100%" alt="">

## Now building

<a href="https://github.com/abdullah2nova/phishing-detector/tree/development">
  <img src="assets/phishing-guard.svg" width="100%" alt="Phishing Guard architecture: a message or URL passes through keyword, URL, social-engineering and optional AI layers to produce a score with reasons, shown in a React console, on top of Flask, PostgreSQL row-level security and signed database identity.">
</a>

### [Phishing Guard](https://github.com/abdullah2nova/phishing-detector/tree/development) · explainable phishing detection

**The problem it's about.** Good phishing doesn't look technical. It looks *urgent*: your account is locked,
reply within 24 hours, keep this confidential. A score of `87` doesn't help anyone; *"this link is two letters
away from your bank's domain"* does. So every verdict Phishing Guard gives comes with its reasons.

**What it does.** A Flask API scores messages and URLs in layers: risky keywords, URL signals
(punycode, typosquatting, brand impersonation, IP hosts), and social-engineering patterns. An optional AI layer
reads the message for context, and the system works fine without it. A React + TypeScript analyst console
sits on top for investigating, browsing history and reporting.

**The part that took longest** wasn't detection. It was making the data underneath it trustworthy:

- **Row-level security in PostgreSQL.** Every ownership check is repeated inside the database, so a query that
  forgets its filter still only sees the caller's rows. The app connects as a role that can't turn the policies off.
- **Signed database identity.** The identity the database trusts carries an HMAC signature bound to one connection
  and one transaction, so a stolen runtime password isn't enough to pretend to be someone else.
- **Accounts done carefully.** Argon2id hashing, server-side sessions with CSRF protection, deny-by-default roles,
  and an append-only audit log.

<table>
  <tr>
    <td><b>Stack</b></td>
    <td>Python · Flask 3 · SQLAlchemy 2 · Alembic · PostgreSQL 17 · React 19 · TypeScript · Vite</td>
  </tr>
  <tr>
    <td><b>Evidence</b></td>
    <td>~430 backend test functions · ~90 frontend tests · 4 database migrations · 10 design &amp; security docs</td>
  </tr>
  <tr>
    <td><b>Status</b></td>
    <td>Active development on the <a href="https://github.com/abdullah2nova/phishing-detector/tree/development"><code>development</code></a> branch. Runs locally; not deployed anywhere public.</td>
  </tr>
  <tr>
    <td><b>Read more</b></td>
    <td><a href="https://github.com/abdullah2nova/phishing-detector/blob/development/docs/ROW_LEVEL_SECURITY.md">Row-level security</a> · <a href="https://github.com/abdullah2nova/phishing-detector/blob/development/docs/IDENTITY_TRUST.md">Identity trust</a> · <a href="https://github.com/abdullah2nova/phishing-detector/blob/development/docs/SECURITY.md">Security notes</a></td>
  </tr>
</table>

<img src="assets/divider.svg" width="100%" alt="">

## How I think about engineering

*As of now. I expect to disagree with at least one of these in a year, and I'm looking forward to finding out which.*

**Security is a design decision, not a final step.** If I can only bolt it on at the end, I designed it wrong at the start.

**Tests are evidence, not decoration.** A green checkmark is a claim. A test that would have caught yesterday's bug is proof.

**A score without a reason is just an opinion.** If software tells someone "this is dangerous", it owes them an explanation.

**Working isn't the same as trustworthy.** Working means it did the right thing once. Trustworthy means it keeps doing it
while someone is actively trying to make it fail.

**Documentation is part of the build.** If I can't write down why something works, I probably don't understand it yet.
Writing docs has found more design gaps for me than debugging has.

**Good abstractions make the next question shorter.** Usually the person asking that question is me, three weeks later,
with no memory of any of this.

<img src="assets/divider.svg" width="100%" alt="">

## Lessons, with receipts

Things Phishing Guard taught me recently. Every one links to the commit where I learned it.

| What happened | Receipt |
| --- | --- |
| The tool that tests my code had a security advisory. Upgraded pytest, then audited all 41 Python packages and the npm tree while I was at it. | [`22ee648`](https://github.com/abdullah2nova/phishing-detector/commit/22ee648f7b94b610ca56bcb8ae2137a8b53e6caf) |
| Production would happily start with the placeholder secret from `.env.example`. A default that's fine in development is a vulnerability with good manners. It now refuses to start. | [`4a7d69b`](https://github.com/abdullah2nova/phishing-detector/commit/4a7d69b7cdb5ebac4874eb36340905d8f2e6d3ef) |
| Database credentials could have travelled in plaintext in production. Fixed, and the error messages never echo the credentials back. | [`e74dca1`](https://github.com/abdullah2nova/phishing-detector/commit/e74dca1a86ea55f9002e0ad0a2135e7a3956c4f4) |
| A weakened security rule could hide in a migration that only runs on *downgrade*, where no test was looking. Now one walks the migration backwards on purpose. | [`9c6fde8`](https://github.com/abdullah2nova/phishing-detector/commit/9c6fde891d43a1962e8d7bc358c80321a266c638) |
| Security has a price, so I measured it instead of guessing: signed identity adds about 1.3 to 1.9 ms per history request. | [`966facf`](https://github.com/abdullah2nova/phishing-detector/commit/966facf32eb754d5099dc8341fe9a68f7ee8439a) |

<img src="assets/divider.svg" width="100%" alt="">

## Now

<table>
  <tr><td><b>Building</b></td><td>Phishing Guard: hardening the layer nobody sees</td></tr>
  <tr><td><b>Learning</b></td><td>Python and software engineering foundations, including the parts tutorials skip</td></tr>
  <tr><td><b>Figuring out</b></td><td>What AI engineering looks like <i>after</i> the API call: evaluation, data, reliability</td></tr>
  <tr><td><b>Exploring</b></td><td>Security engineering: auth, database-level isolation, threat thinking</td></tr>
  <tr><td><b>Later</b></td><td>Data engineering, once I've earned the right to more pipelines</td></tr>
</table>
<!-- Add rows as they become true, e.g.:
  <tr><td><b>Next project</b></td><td>...</td></tr>
  <tr><td><b>Reading</b></td><td>...</td></tr>
-->

## Toolbox

Sorted by how honestly I can say I use them, not by how good they'd look on a list.

<table>
  <tr><td><b>Working with</b></td><td>Python · Flask · SQLAlchemy · PostgreSQL · Alembic · pytest · Git</td></tr>
  <tr><td><b>Learning</b></td><td>TypeScript · React · Vite · Vitest · Docker Compose</td></tr>
  <tr><td><b>Exploring</b></td><td>LLM integration (Anthropic API) · application security · database security</td></tr>
  <tr><td><b>Interested in</b></td><td>AI engineering · cybersecurity engineering · data engineering</td></tr>
</table>

<details>
<summary><b>Field notes</b> (a developer personality, self-reported)</summary>
<br>

```text
commit style          conventional commits, because future me deserves context
favourite review word "why?"
default assumption    the input is lying
relationship w/ docs  I write them, then they correct me
relationship w/ bugs  ongoing; mostly mutual respect
```

</details>

<img src="assets/divider.svg" width="100%" alt="">

## NOVA

**NOVA by Abdullah** is the name I'm building and learning under: Computer Science, programming, AI engineering,
and writing down the journey as it happens instead of pretending it was a straight line.

A nova is a star that suddenly gets brighter. I'm not claiming the brightness yet. I'm working on the *suddenly*,
one commit at a time.

<!-- NOVA links go here once they're public, e.g.:
<a href="https://...">NOVA on ...</a>
-->

## Along the way

- **Oracle Ambassador** (former)
- **Hult Prize Ambassador** (former), with a Hult Prize certificate of achievement

<!-- Add a link to the certificate here if there's a public one. -->

## Beyond code

I learn best by building something slightly too big for me and then catching up to it. Phishing Guard started as a
portfolio project and kept asking better questions than I'd planned for, so I kept answering them.

<!-- Room for the non-code parts: what you read, what you do offline, what you're curious about lately. -->

If you're working on AI, security, or anything where *"it works"* isn't enough, I'd like to hear about it.
<!-- Contact links (LinkedIn, email, NOVA) go here once you choose which ones to make public. -->

<br>

<p align="center">
  <img src="assets/footer.svg" width="80%" alt="NOVA by Abdullah: built with curiosity, tested with suspicion.">
</p>
