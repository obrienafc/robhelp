# Rody O'Brien Legal Education Help Centre

Mintlify help centre for Rody O'Brien Legal Education learners: CPD seminars (`cpd/`) and FE-1 courses (`fe1/`), served at https://rodyobrien.com/help. Pages are MDX with YAML frontmatter; configuration is in `docs.json`. Run `mint instructions` (or `npx mint@latest instructions`) before Mintlify work.

## Audience

Solicitors taking CPD seminars, and FE-1 students (often working full time). Neither group is technical. Write for someone who wants to log in, find their notes or certificate, or sort out a payment.

## Facts

- Do not invent facts: prices, CPD point values, reply times, platform features or policies. Take them from rodyobrien.com, the platform itself, or the user.
- FE-1 facts (price, payment, cooling-off, transfers, access) come from rodyobrien.com/fe1/ and the FE-1 group and one-to-one terms. If the terms change, update `fe1/`.
- `grep -rn "REVIEW:"` lists facts still to confirm (none as of 9 Dec 2026). Group classes: Zoom link on Moodle. One-to-one: Zoom link by email. Card changes: email fe1@ for a Stripe link.
- Contact: cpd@rodyobrien.com, fe1@rodyobrien.com, (01) 539 4180. Hours: Monday to Friday, 9am to 6pm, closed weekends and bank holidays.
- Served under the /help base path: link pages by their path (`/fe1/payment`), never with a `/help` prefix.
- Learner platform: https://learn.rodyobrien.com. Certificate checker: https://cpd.rodyobrien.com/verify.
- Messages the platform shows (for example "Complete the seminar to download your CPD certificate.") are quoted exactly. If the platform wording changes, update every page that quotes it, including `cpd/common-problems.mdx`.

## Style

- Irish/UK English. Active voice, second person ("you"), "we" for Rody O'Brien Legal Education.
- Sentence case for headings. Bold for UI labels: **My courses**, **Log in**.
- Plain language, short sentences, no marketing tone.
- Use `<Steps>` for procedures and a callout (`<Note>`, `<Info>`, `<Warning>`) only for something the reader must not miss.

## Brand

- Green #2E5339 (dark #203A28), paper #F5F4EE, text #262626. Headings Fraunces, body Plus Jakarta Sans (Google Fonts). These match rodyobrien.com.
- Logos in `assets/logos/`: `logo.svg` (green, light mode) and `logo-light.svg` (paper, dark mode).

## Checks

Run `mint validate` and `mint broken-links` before pushing. A push to `main` deploys once the Mintlify GitHub app is connected.
