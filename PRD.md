# PRD: AI HS-Code Classification Copilot

| | |
|---|---|
| **Status** | Draft. Prototype complete, open questions pending |
| **Prototype** | [Live demo](https://avmalla.github.io/AI-hs-code-classification-copilot/) · [Full-screen prototype](https://avmalla.github.io/AI-hs-code-classification-copilot/Copilot.dc.html) |
| **Nomenclature** | HS 2022 (assumed) |
| **Scope this round** | Desktop web, 6 screens, 4 sample product journeys |

---

## 1. Summary

Importers and exporters must give every product a Harmonized System (HS) code. The code decides duties, taxes, licensing and trade statistics. Choosing it today means reading dense tariff nomenclature, and a wrong code can lead to fines, shipment delays or overpaid duty.

The **AI HS-Code Classification Copilot** lets a user describe a product in plain words. It works out what the product is, asks only the questions that change the classification, and suggests up to three ranked six-digit HS codes. Each suggestion explains why it fits. When the AI isn't confident, the user can hand the case to a trade-compliance specialist.

**Guiding principle:** *Understand the product first. Classify it second. Ask questions only when necessary.*

---

## 2. Problem

- **Classification is expert work.** The HS has about 5,000 six-digit subheadings, and many products sit near the boundary between headings (sparkling vs. still wine, a T-shirt vs. a polo shirt).
- **Existing tools ask too much or too little.** Long generic questionnaires waste time. Keyword search returns codes without explaining them.
- **Users can't tell how sure a suggestion is.** A single code with no reasoning invites blind trust, which is a compliance risk.
- **Escalation is disconnected.** When users are unsure, they restart the case by email to a broker or specialist.

---

## 3. Goals and non-goals

### Goals
1. Get a user from a free-text description to a confirmed six-digit HS code in **one sitting, with as few questions as possible**.
2. Ask **only questions that change the classification** of *this* product, and never ask about anything already stated.
3. Make every suggestion **explainable**: the reasons, the deciding answers, and the legal references behind it.
4. Be **honest about uncertainty**: qualitative fit labels, "Not sure" answers that keep options open, and a clear route to a human specialist.
5. Produce a **saved record** of what the user confirmed.

### Non-goals (this release)
- Binding customs rulings or legal determinations.
- National tariff extensions (8–10-digit codes), until verified tariff data is connected.
- Duty or tax calculation, and export-control or sanctions screening.
- Mobile layouts.
- Bulk or catalogue classification (CSV upload).

---

## 4. Users

| Persona | Need |
|---|---|
| **SME importer/exporter** (primary) | Classifies a few products occasionally. Isn't a customs expert. Wants a fast, defensible answer. |
| **Operations / logistics coordinator** | Prepares shipping documents. Needs a code and a record to attach. |
| **Trade-compliance specialist** (reviewer) | Receives escalated cases. Needs the full context, the AI candidates and the user's concern in one place. |

---

## 5. User flow

The prototype has six steps, shown in a progress bar at the top of every screen:

```
1 Product  →  2 Clarify  →  3 Check answers  →  4 Suggestions  →  5 Specialist review (optional)  →  6 Saved
```

### 5.1 Product input
- **Product description** (required, free text). Helper text: what it is, what it's made of, how it's built or used.
- **Trade direction** (required): Import / Export.
- **Destination country** (required, searchable list).
- **Country of origin** (optional, searchable list).
- A "How it works" panel sets expectations: recognise the product → ask what's missing → check answers and compare up to three codes.
- Disclaimer: suggestions are guidance, not a legally binding customs determination.

### 5.2 Clarify
- The system shows **what it recognised**: product category and likely HS chapter (e.g. *Wine of fresh grapes · Chapter 22*).
- **"Already known — won't be asked"**: attributes taken from the description (e.g. container, volume, ABV), plus one sentence saying what it won't ask about.
- **One question per screen**, each with:
  - a short label, the question, a hint
  - 2–5 options specific to the product, plus **"Not sure"** and **"Other (describe)"**
  - a **"Why this matters"** line tied to the legal distinction it decides
- **Questions adapt to answers.** Example: the wine "added flavouring" question only appears after "Still". A drone of 250 g or less adds a "Designed as a toy?" question.
- At most **4 questions**. Questions stop as soon as there is enough to classify, and sometimes none are needed.

### 5.3 Check answers
- Review of product details (AI-extracted attributes), trade context and clarification answers, each editable.
- **Editing an answer previews its impact before saving.** It shows questions that will be removed, questions newly required, and that suggestions will be reassessed. Then: *Save and reassess* / *Cancel*.

### 5.4 Suggested HS codes
- **Up to 3 candidates**, ranked, each showing:
  - **Fit label**: *Strong match*, *Possible — needs confirming*, or *Less likely — for comparison* (at most one Strong).
  - **Code broken into tiles**: Chapter / Heading / Subheading, plus a dashed **National** tile that stays empty until tariff data is loaded.
  - Official-style title, **reasons** (each citing the description or a specific answer), and **supporting references** (HS heading, Section/Chapter Notes, Explanatory Notes).
- Lower-ranked candidates **always say why they're still shown**.
- Context strip: product, trade direction, destination, origin, nomenclature (HS 2022), and a note on how the destination country extends the code (e.g. EU CN 8-digit, US HTS 10-digit).
- **Insufficient-information state**: "We can't suggest a reliable code yet," with the reason, plus *Edit answers* or *Request specialist review*.
- Actions: select a candidate → **Confirm and save**, *Edit answers*, or *Request specialist review*.

### 5.5 Specialist review (optional)
- Case summary filled in automatically: description, category, trade context, answers, escalation reason and AI candidates.
- Optional "What's your concern?" note.
- A clear warning before submitting that a request **doesn't** mean the classification has been reviewed or approved.
- Confirmation state: reference number, status *Awaiting review*, and a reminder that nothing has been approved yet.

### 5.6 Saved
- A record of the selected six-digit code and title, product description, trade direction, destination, origin, and national-extension status.
- Start a new classification.

---

## 6. Sample journeys (prototype)

| Journey | Description | Recognised as | Questions asked | Top suggestion |
|---|---|---|---|---|
| **A · Red wine** | Red wine, 750 ml glass bottle, 13% ABV · Import to Germany from Chile | Wine of fresh grapes (Ch. 22) | Still or sparkling? → *(if still)* added flavouring? | 2204.21 |
| **B · Insulated bottle** | Stainless-steel vacuum bottle, 750 ml · Export to US from Vietnam | Vacuum-insulated vessel (Ch. 96) | Electrical features? | 9617.00 |
| **C · Camera drone** | Drone with camera, GPS, wireless · Import to UK from China | Unmanned aircraft (Ch. 88) | Max take-off mass → *(if ≤250 g)* toy? → flight control | 8806.22 |
| **D · Cotton T-shirt** | Men's 100% cotton knitted T-shirt · Export to Japan from Bangladesh | Knitted upper-body garment (Ch. 61) | Collar or buttoned opening? | 6109.10 |

Codes in the prototype are **illustrative sample data** and haven't been checked against official tariffs.

---

## 7. Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-1 | Accept a free-text description, trade direction, destination (required) and origin (optional). | Must |
| FR-2 | Reject input that isn't a physical, tradeable product, with a short explanation. | Must |
| FR-3 | Recognise the product category and likely HS chapter, and extract classification-relevant attributes (max 6). | Must |
| FR-4 | Never ask about an attribute already stated or answered. | Must |
| FR-5 | Generate questions one at a time, each with product-specific options plus "Not sure" and "Other". | Must |
| FR-6 | Each question shows why it matters for the classification. | Must |
| FR-7 | Adapt the next question to previous answers. Stop when enough is known. Hard cap of 4 questions. | Must |
| FR-8 | Allow editing any answer. Preview the impact on dependent questions, then reassess. | Must |
| FR-9 | Return up to 3 ranked HS 2022 six-digit candidates with fit label, reasons and references. | Must |
| FR-10 | At most one "Strong" candidate. "Not sure" answers lower the fit to "Possible". | Must |
| FR-11 | Never return national tariff digits without verified tariff data. | Must |
| FR-12 | Show an insufficient-information state instead of a low-confidence guess. | Must |
| FR-13 | Escalate to specialist review with an auto-filled case summary and optional note. | Should |
| FR-14 | Save a confirmed classification record. | Must |
| FR-15 | Show how the destination country extends the six-digit code. | Should |
| FR-16 | Show disclaimers that suggestions aren't binding determinations. | Must |

---

## 8. AI approach

The prototype uses two model calls:

- **Understand and ask** (fast model): validate the input, recognise the category and chapter, extract attributes, and choose the next question or stop. It is called once per question and is told what has already been asked and answered.
- **Classify** (stronger model): given confirmed facts, return up to 3 candidates with fit, reasons and references, or flag that information is insufficient.

Guardrails written into the prompts:
- Output is JSON only and is checked before display.
- Ask only about facts that change the 4- or 6-digit classification.
- Don't re-ask "Not sure" answers.
- Never overstate certainty, and never add national digits.
- On failure, show a retry message, and never show a made-up result.

For production, the candidates need to be grounded in an authoritative HS / tariff database (see open questions).

---

## 9. UX principles

1. **One question per screen**, always with "Why this matters."
2. **Show what's already known** so users trust that they won't be asked twice.
3. **Explain, don't just answer.** Every code comes with reasons and references.
4. **Qualitative confidence** (Strong / Possible / Less likely) rather than false-precision percentages.
5. **Preview before change.** Edits show their downstream impact first.
6. **Honest states.** Simulated actions, missing tariff data and unreviewed escalations are labelled clearly.
7. **Accessible.** Real buttons, inputs and labels, and contrast that meets WCAG AA.

---

## 10. Success metrics

| Metric | Target (initial) |
|---|---|
| Time from description to confirmed code | < 3 minutes median |
| Questions asked per classification | ≤ 2 median |
| Top-1 suggestion matches specialist-verified code | ≥ 85% on a benchmark set |
| Correct code within top-3 | ≥ 95% |
| Escalation rate | Tracked. Should fall as accuracy improves. |
| User-reported confidence in the result | ≥ 4 / 5 |

---

## 11. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Wrong code leads to penalties or overpaid duty | Disclaimers, reasons and references, fit labels, specialist escalation, no national digits without data |
| AI makes up codes or references | Validate codes against the HS 2022 table, ground references in the source, keep the insufficient-information state |
| Users treat suggestions as binding | Repeated disclaimers, saved record labelled "not a customs determination" |
| Classification confused with export control (e.g. drones) | Show explicitly that export-control status isn't assumed and is separate |
| HS edition changes (HS 2028) | Store the nomenclature version on every record, and plan transition handling |

---

## 12. Open questions

1. **Brand:** the prototype uses the Organic system (terracotta / cream), but the brief asked for navy. Which one wins?
2. **HS edition:** HS 2022 is assumed. How will the HS 2028 transition be handled?
3. **Fit labels:** qualitative instead of percentages. Is a numeric score defensible?
4. **Specialist review:** who responds, what is the expected turnaround, and does the user need an account or email?
5. **Trade direction:** does it change any questions, or only the tariff context shown?
6. **Tariff data:** which source powers national extensions (EU TARIC, US HTS, UK Trade Tariff, …)?
7. **Mobile:** out of scope this round. When does it come in?

---

## 13. Prototype limitations

- The four sample journeys are scripted. Other descriptions are classified live by AI only when the prototype runs inside Claude.
- Codes and references are sample data and haven't been verified.
- Specialist submission and saving are simulated. Nothing is sent or stored.
