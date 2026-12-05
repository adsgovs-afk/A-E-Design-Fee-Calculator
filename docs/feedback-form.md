# Feedback Form: A/E Design Fee Calculator

| | |
|---|---|
| **Form version** | 1.0 |
| **Last updated** | 5 December 2026 |
| **Applies to tool version** | 1.0 (update this when you change the tool) |
| **Suggested location in repository** | `docs/feedback-form.md` |
| **Where the live form runs** | Google Forms or Microsoft Forms (GitHub Pages cannot collect answers) |
| **Estimated completion time** | About 2 to 3 minutes |

This file is the source text of the feedback form. The live form is built from it in a form service. Keeping the text here gives the project a version history, so results from different versions can be compared.

Legend: **○** choose one, **☐** choose any that apply.

---

## Changelog

| Version | Date | Change |
|---|---|---|
| 1.0 | 2026-12-05 | First version: 15 questions in 5 sections. |

**Rules for editing this form**
1. Do not renumber or reuse question IDs. Add new IDs instead, so old and new responses can be compared.
2. When you change a question or its options, increase the version and add a changelog line.
3. Record which tool version each batch of responses relates to.

---

## Form title and introduction

**Title:** Help improve the A/E Design Fee Calculator

**Introduction (paste as the form description):**

> Thank you for trying the calculator. It is a benchmarking and decision-support tool, not a statement of what anyone should charge. Your honest feedback, including criticism, will decide how it develops. This takes about 2 to 3 minutes. Please do not enter client names, addresses or anything that identifies a project or a person. Answers are used only to improve the tool.

---

## Section 1: About you

**Q1 · `role` · Your main role** (Required, ☐)
- ☐ Architect
- ☐ Structural engineer
- ☐ Mechanical / electrical engineer
- ☐ Civil engineer
- ☐ Quantity surveyor / cost consultant
- ☐ Project manager / client representative
- ☐ Contractor
- ☐ Academic / student
- ☐ Other

**Q2 · `experience` · Years of professional experience** (Required, ○)
- ○ Under 3
- ○ 3 to 7
- ○ 8 to 15
- ○ Over 15

**Q3 · `region` · Country or region where you mainly work** (short answer, optional)

**Q4 · `firm_size` · Your firm size** (○, optional)
- ○ Sole practitioner
- ○ 2 to 10 people
- ○ 11 to 50 people
- ○ Over 50
- ○ Not applicable

---

## Section 2: Your test

**Q5 · `test_type` · What did you do with the tool?** (Required, ○)
- ○ Entered a real past project
- ○ Entered a typical or imaginary project
- ○ Only looked at it without entering data

**Q6 · `building_type` · Building type you tested** (dropdown matching the tool's list, plus "Other")

**Q7 · `fee_comparison` · How did the tool's total fee compare with the fee you charged, or would normally charge?** (○; the key calibration question)
- ○ More than 20% below mine
- ○ 5% to 20% below mine
- ○ Within 5%
- ○ 5% to 20% above mine
- ○ More than 20% above mine
- ○ I can't compare

**Q8 · `closest_method` · Which method came closest to your own number?** (○)
- ○ Method A: percentage of construction cost
- ○ Method B: bottom-up hours
- ○ Method C: unit rate
- ○ The average of the three
- ○ None of them

---

## Section 3: Your impression

**Q9 · `ratings` · Rate each from 1 (strongly disagree) to 5 (strongly agree)** (grid, one choice per row)

| ID | Statement |
|---|---|
| `rate_realistic` | The results feel realistic. |
| `rate_clear` | I understood how the fee was calculated. |
| `rate_easy` | The tool was easy to use. |
| `rate_useful` | The tool would help me prepare or check a fee proposal. |

**Q10 · `missing_factors` · Which factors are missing or matter more than the tool allows?** (☐)
- ☐ Client type or reputation
- ☐ Procurement route (design-bid-build, design-build and others)
- ☐ Project programme or construction duration
- ☐ Site or location conditions
- ☐ Sustainability or certification requirements
- ☐ BIM or level of detail required
- ☐ Liability and insurance
- ☐ Additional services (surveys, visualisation and others)
- ☐ Local fee rules or professional-body guidance
- ☐ Other

**Q11 · `would_use` · Would you use a tool like this in your work?** (○)
- ○ Yes, regularly
- ○ Occasionally
- ○ Unlikely
- ○ No

---

## Section 4: Your words

**Q12 · `over_under` · Where do you think the tool overestimates or underestimates, and what is the one thing you would change first?** (long answer, optional)

**Q13 · `trust` · What would make you trust this tool more?** (long answer, optional)

---

## Section 5: Help develop it (optional)

**Q14 · `contribute` · Would you like to help develop it?** (☐)
- ☐ Review the numbers and methodology
- ☐ Share anonymised fee ranges (fee, construction cost, size, phases; no client or project names)
- ☐ Test it for my region or building type
- ☐ Not now

**Q15 · `email` · Your email, only if you want me to contact you** (short answer, optional)

**Closing message (paste as the confirmation text):**

> Thank you. Your answers will be used to improve the tool. If you left an email, I will contact you only about this project.

---

## Why each question matters

| Questions | What you learn |
|---|---|
| Q1 to Q4 | Who is responding, so you can separate architects from engineers, and junior from experienced pricers. |
| Q5, Q6 | Whether feedback comes from real projects or from curiosity. Weight real-project answers more. |
| Q7 | The main calibration signal: is the tool systematically high or low? |
| Q8 | Which method to trust or fix first. |
| Q9 | Realism, clarity, usability and usefulness as scores you can track between versions. |
| Q10 | Which new factors to prioritise. |
| Q11 | Likely adoption. |
| Q12, Q13 | Specific faults and trust issues the checkboxes cannot capture. |
| Q14, Q15 | Who might become a reviewer or co-maintainer. |

---

## Form settings

- Do not collect email addresses automatically. Q15 is the only place an email is requested, and it is optional.
- Do not require sign-in if you want responses from people without an account.
- Turn on the response summary charts, and link responses to a spreadsheet so you can filter by role and region.
- Use the **respondent** link when sharing, never the editor link.
- Keep the response spreadsheet private. Never commit it to a public repository.

---

## Privacy and data handling

- State what you collect and why, as in the introduction.
- Do not publish individual responses. Quote comments only anonymised, or with permission.
- If respondents may be in regions with data-protection laws (for example the EU or UK), check what you must state or provide, such as how to request deletion.
- Ask contributors not to submit confidential or client-identifying data, and keep any shared fee data to anonymised ranges. Check local rules on sharing pricing data before pooling it.

---

## How to read the results

These are suggestions, not fixed rules.

1. Wait for enough responses. Around 20 to 30 give a rough pattern; fewer is anecdote.
2. Split results by `role` and `region` before drawing conclusions.
3. Weight answers from real past projects (`test_type`) more heavily.
4. Look at `fee_comparison`. If most real-project answers sit more than 20% above or below, adjust the defaults. If answers spread both ways, the method may be missing factors; check `missing_factors`.
5. Tally `missing_factors` and `over_under`. Factors named repeatedly become the next features.
6. Count `contribute`. A handful of willing reviewers across different disciplines (for example 3 to 5) is a reasonable sign that an open-source stage could work.
7. Record the tool version each batch of feedback relates to, and repeat the form after major changes.
