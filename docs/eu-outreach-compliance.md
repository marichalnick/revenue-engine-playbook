# EU B2B outreach compliance

A practical checklist for cold outreach to business contacts in the EU. Two legal layers apply at the same time, and most mistakes come from looking at only one of them:

| Layer | What it governs | Key question |
|---|---|---|
| **ePrivacy rules** (national laws implementing Directive 2002/58/EC, art. 13) | Sending unsolicited electronic marketing (email, SMS) | *May I send this message at all, or do I need prior consent?* |
| **GDPR** | Processing personal data (collecting, enriching, storing, scoring contacts) | *Do I have a legal basis, and am I meeting transparency, minimisation and objection rights?* |

> This document is not legal advice. Rules differ per country and change through case law. Check the official source for each target country and get a lawyer to review before running campaigns at scale.

---

## 1. The myths

| Myth | Reality |
|---|---|
| "B2B email is exempt from GDPR." | A work email like firstname.lastname@company.eu identifies a person, so it is personal data. GDPR applies in full. |
| "Generic addresses (info@) are never personal data." | Often true, but a Belgian DPA draft recommendation notes that a functional address can still be personal data if it can be linked to one person. |
| "Legitimate interest covers everything." | Legitimate interest is a GDPR basis. It does **not** override a national ePrivacy rule that requires consent for email marketing. |
| "If it's one-to-one and personalised, it isn't marketing." | A message promoting your services is direct marketing regardless of personalisation or the professional nature of the address. |
| "Soft opt-in lets me email prospects." | Soft opt-in covers **existing customers** (contact obtained in the context of a sale, similar products, opt-out offered). It does not cover cold prospects. |

---

## 2. Country notes (verify before use)

These summaries reflect the general position as understood at the time of writing. Rules for emailing **individuals at companies** differ most between countries.

| Country | Email to personal work address (cold) | Email to generic company address | Notes |
|---|---|---|---|
| **Belgium** | Prior consent required (Code of Economic Law art. XII.13); personal work addresses are treated as addresses of natural persons | Allowed without consent for legal persons using impersonal addresses (Royal Decree of 4 April 2003), offer must target legal persons | Strict. Economic Inspection and Data Protection Authority both enforce. Opt-out requests must be acknowledged and kept on a suppression list |
| **Netherlands** | Consent regime for natural persons; position on employees of legal persons is debated | Generally permitted with opt-out for legal persons | Check the Telecommunications Act and ACM guidance |
| **Germany** | Prior express consent required, B2B included | Same | Among the strictest; cold email is very high-risk |
| **France** | Generally permitted without consent if the message relates to the recipient's professional role, with opt-out | Permitted | Check CNIL guidance |
| **UK** (not EU, often in scope) | Permitted to employees of corporate bodies without consent, with opt-out; sole traders and partnerships need consent | Permitted | UK GDPR and PECR apply |

Practical consequence: **design channel mix per country.** Where cold email to individuals needs consent, use LinkedIn, phone to business numbers, events, generic addresses and inbound content, and only email people who opted in.

---

## 3. GDPR checklist for prospecting

### Before collecting data

- [ ] **Purpose defined:** "B2B prospecting for [product] to [persona] at [ICP]". Written down.
- [ ] **Legal basis chosen:** usually legitimate interest (art. 6(1)(f)). Document a **legitimate interest assessment** with three tests:
  - Purpose test: is the interest legitimate? (Selling a relevant B2B product: generally yes.)
  - Necessity test: is processing this data necessary for it? (Name, role, work email, company: yes. Private phone, home address, personal social accounts: no.)
  - Balancing test: would the person reasonably expect this contact given their role? Signal-based relevance helps here; mass untargeted sending hurts.
- [ ] **Data minimisation:** only fields you use. No sensitive data, no private contact details.
- [ ] **Sources documented:** for each contact, store `source` and `collected_at`.
- [ ] **Vendor check:** data providers and tools (enrichment, sending, CRM) have a DPA, state their own legal basis, and support deletion. Note where data is stored (EU or with adequate transfer safeguards).

### At first contact

- [ ] **Transparency (art. 14):** when data was not collected from the person, they must be informed within a reasonable period and at the latest at first communication. Minimum in the first message: who you are, why you contact them, where you got their data, and a link to a privacy notice covering the rest (purposes, basis, retention, rights).
- [ ] **Right to object stated explicitly** from the first message, separately from other information.
- [ ] **Commercial nature recognisable** and **sender identifiable** (real name, company, address or registration number in the signature).
- [ ] **Opt-out mechanism** in every message, free and simple ("Reply 'stop' and I won't contact you again" works if it is honoured).

### After contact

- [ ] **Opt-outs honoured fast** (aim for 48 hours) and acknowledged where required.
- [ ] **Global suppression list** across all campaigns and clients, stored as hashed email or domain where possible. Check it before every send.
- [ ] **Access and deletion requests** handled within one month.
- [ ] **Retention limit:** delete or anonymise prospects who did not engage after a set period (e.g. 6-12 months). Shorter than for customers.
- [ ] **Records of processing** updated with the prospecting activity.

---

## 4. Running outreach for someone else

If you run campaigns on behalf of a client:

| Topic | Recommended setup |
|---|---|
| Roles | Client = controller (their product, their purpose). You = processor. |
| Contract | Data processing agreement (art. 28): instructions, confidentiality, sub-processors (your tools), security, deletion at end. |
| Sending identity | Domains and mailboxes in the client's name, sender is a real person at or for the client. |
| Suppression | Client's existing opt-outs imported before the first send. Your own cross-client list kept separately. |
| Country rules | Agreed in writing which countries and channels are in scope, and who signed off on the legal assessment. |
| Exit | All data returned or deleted at contract end, confirmed in writing. |

---

## 5. Deliverability hygiene (also a compliance signal)

High bounce and complaint rates are both a deliverability problem and a sign the targeting is not "reasonably expected".

- [ ] SPF, DKIM and DMARC configured on every sending domain
- [ ] Separate sending domains from the main company domain
- [ ] New mailboxes warmed up for 2-3 weeks before cold sending
- [ ] Low daily volume per mailbox (low double digits of cold emails)
- [ ] Bounce rate < 2%, spam complaint rate well below 0.3%
- [ ] One-click unsubscribe header where your sending tool supports it

---

## 6. Message footer template

Adapt per country and add a link to your privacy notice.

```
--
[Name] | [Role], [Company] | [Address or company registration number]
I contacted you because [one-line reason tied to your role / the signal].
Your business contact details come from [source]. More info: [privacy notice URL]
Not relevant? Reply "stop" and I will not contact you again.
```

---

## 7. Quick go / no-go before each campaign

| Question | Go if |
|---|---|
| Is every target country's email rule checked? | Yes, and channels adjusted |
| Is the legitimate interest assessment written for this campaign? | Yes |
| Does every contact have a documented source? | Yes |
| Is the suppression list applied? | Yes |
| Does message 1 contain identity, reason, source and opt-out? | Yes |
| Is a DPA signed (when working for a client)? | Yes |

Any "no" means: do not send yet.

---

## Further reading

- Belgian Data Protection Authority, draft recommendation 01/2025 on direct marketing: https://autoriteprotectiondonnees.be/publications/aanbeveling-01-2025-over-de-verwerking-van-persoonsgegevens-bij-direct-marketing.pdf
- Court of Justice of the EU, judgment of 13 November 2025 (Inteligo Media) on soft opt-in and its relation to GDPR legal bases, summary (Dutch): https://legalnews.be/handel-consument/versoepeling-van-de-regels-rond-direct-marketing-het-eu-hof-van-justitie-wijzigt-de-visie-van-de-gba-monard-law/
- Overview of Belgian email marketing rules (Dutch): https://overloop.com/nl/blog/koude-acquisitie-wetgeving
