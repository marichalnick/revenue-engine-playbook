# revenue-engine-playbook

An open-source playbook for **signal-based B2B outbound**: find accounts that show a reason to buy *now*, score them, reach the right person with a message about that reason, and stay compliant with EU rules while doing it.

This repo is a methodology, not a tool. It pairs with:

- [gtm-signal-engine](https://github.com/marichalnick/gtm-signal-engine): n8n workflows that detect buying signals
- [pipeline-math](https://github.com/marichalnick/pipeline-math): calculator for how much pipeline activity you need to hit a revenue target
- [sales-skills-for-claude](https://github.com/marichalnick/sales-skills-for-claude): prompts and skills for research and copy

> Status: v0.1, work in progress. No client data, no proprietary lists. Everything here is generic and reusable.

---

## Why signal-based

Volume outbound (big static lists, generic copy) keeps getting less effective: inbox providers cap sending and filter harder, and buyers ignore messages that could have been sent to anyone. Signal-based outbound flips the order:

1. **Signal first:** something changed at the account (funding, new leader, hiring surge, new regulation, tech change).
2. **Fit second:** the account matches your ideal customer profile.
3. **Message third:** the first line is about the signal, not about you.

Fewer emails, more relevant, and easier to defend under EU legitimate-interest rules because there is a concrete, documented reason for contact.

---

## Methodology (the 6 steps)

| Step | Question | Output |
|---|---|---|
| 1. ICP | Who buys, who uses, who signs? | One-page ICP: firmographics, personas, disqualifiers |
| 2. Signal catalogue | What events make our product urgent? | 8-12 signals, each with source, weight and decay |
| 3. Detection | How do we see the signal automatically? | Workflows (n8n, Clay, RSS, APIs) writing to one table |
| 4. Scoring | Which accounts first? | `priority = fit x signal x freshness` (see [docs/signal-scoring.md](docs/signal-scoring.md)) |
| 5. Sequencing | What do we say, on which channel, when? | 3-4 touch sequence per signal type |
| 6. Measurement | Is it working, and is it enough? | Funnel metrics, fed into pipeline-math |

Compliance runs across all steps: see [docs/eu-outreach-compliance.md](docs/eu-outreach-compliance.md).

---

## Signal types

| Category | Example signals | Typical source | Decay |
|---|---|---|---|
| **People** | New CISO/CTO/VP Eng, champion changed company, key leader left | LinkedIn, press releases, job-change data | Fast (30-90 days) |
| **Money** | Funding round, acquisition, new market entry | News, funding databases, company blog | Medium (60-120 days) |
| **Hiring** | Open roles that imply your problem (e.g. "security engineer, AI platform") | Careers pages, job boards | Medium |
| **Technology** | Adopted or dropped a tool in your category, new integration, public repo activity | Tech-detection tools, job ads, GitHub | Medium |
| **Regulation** | New obligation with a deadline (e.g. NIS2, DORA, EU AI Act milestones) | Official journals, sector news | Slow but date-driven |
| **Engagement** | Visited pricing page, attended webinar, downloaded content | Your own analytics, intent providers | Very fast (days) |
| **Negative / timing** | Layoffs, budget freeze, recent competitor purchase | News, LinkedIn | Use as a suppressor |

Rule of thumb: one strong signal beats three weak ones, and two independent signals on the same account beat either alone.

---

## Scoring model (summary)

```
priority = fit_score (0-100) x signal_score (0-100) x freshness (0-1) / 100
```

- **fit_score:** how well the account matches the ICP (size, industry, geography, tech, persona available).
- **signal_score:** strongest signal weight plus a capped bonus for additional independent signals.
- **freshness:** exponential decay per signal type (half-life in days).

Tiers: **A** (>= 50) personal outreach within 48 hours, **B** (30-49) sequenced within a week, **C** (< 30) nurture only. Full model with weights, worked example and formulas: [docs/signal-scoring.md](docs/signal-scoring.md).

---

## Sequence templates: structure

Templates are organised **per signal type**, not per persona. Each template folder (planned under `templates/`) follows the same structure:

```
templates/
  <signal-type>/
    meta.yml        # signal, persona, channel mix, max touches, language
    touch-1.md      # first message: signal -> implication -> one question
    touch-2.md      # new angle or proof point, short
    touch-3.md      # useful asset (calculator, checklist), no ask
    touch-4.md      # polite close-out with opt-out
```

Every first touch follows **S-I-Q**:

| Part | Length | Example (generic) |
|---|---|---|
| **Signal** | 1 sentence | "Saw you're hiring two platform security engineers for the new AI team." |
| **Implication** | 1-2 sentences | "That usually means agents are moving from pilot to production, and access reviews become the bottleneck." |
| **Question** | 1 sentence | "Is that on your plate this quarter, or still early?" |

Rules: under 90 words, no attachments in touch 1, no tracking pixels where avoidable, plain text, real sender identity and an opt-out line in every message.

---

## Compliance checklist (EU B2B), short version

- [ ] Legal basis documented per campaign (usually legitimate interest under GDPR art. 6(1)(f)), with a written balancing test
- [ ] Country rules checked: several EU countries (including Belgium) require prior consent for marketing email to **personal** work addresses
- [ ] Source of each contact recorded (where the data came from, when)
- [ ] Privacy information provided at first contact (GDPR art. 14), or a short notice plus link
- [ ] Clear opt-out in every message, honoured quickly, added to a global suppression list
- [ ] Sender identity real and identifiable, message recognisable as commercial
- [ ] Retention limit for prospect data (e.g. delete if no engagement within 6-12 months)
- [ ] Data processing agreement in place when running outreach for someone else

Full checklist with explanations and country notes: [docs/eu-outreach-compliance.md](docs/eu-outreach-compliance.md). This is not legal advice.

---

## Metrics

| Metric | Healthy range (indicative) | If below |
|---|---|---|
| Bounce rate | < 2% | Verify emails, clean sources |
| Positive reply rate | 2-6% of contacted | Fix signal quality or the first line |
| Reply-to-meeting | 30-50% of positive replies | Faster follow-up, simpler ask |
| Meeting-to-opportunity | 40-60% | Tighten ICP and qualification |
| Opt-out rate | < 1% per campaign | Message too generic or wrong persona |

Use [pipeline-math](https://github.com/marichalnick/pipeline-math) to translate a revenue target back into accounts, signals and touches needed.

---

## Repo structure

```
README.md
LICENSE
docs/
  signal-scoring.md          # scoring model, weights, decay, worked example
  eu-outreach-compliance.md  # EU B2B outreach checklist and country notes
templates/                   # (planned) sequence templates per signal type
```

## Contributing

Issues and pull requests welcome, especially: new signal types with sources, country-specific compliance notes (with a link to the official source), and anonymised results.

## License

MIT, see [LICENSE](LICENSE).
