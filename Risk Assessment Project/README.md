# Healthcare Cybersecurity Risk Assessment

A cybersecurity risk assessment for a small healthcare clinic, built in Excel. It identifies what could go wrong, scores each risk, and recommends what to fix first.

**Result: 10 risks assessed. 7 need action, and 2 of those are Critical.**

> **Note:** Maple Family Clinic is a fictional company. All names, evidence and scores were made up for this practice project.

![Risk overview with key numbers, heat maps and charts](risk-overview.png)

## Contents

1. [The scenario](#the-scenario)
2. [Key findings](#key-findings)
3. [Recommended first steps](#recommended-first-steps)
4. [All 10 risks](#all-10-risks)
5. [How I scored the risks](#how-i-scored-the-risks)
6. [What is in the workbook](#what-is-in-the-workbook)
7. [Skills and tools](#skills-and-tools)
8. [Limitations and next steps](#limitations-and-next-steps)

## The scenario

Maple Family Clinic is a family practice in the Greater Toronto Area with 28 staff and about 9,000 patients. Two years ago, it moved its patient files to cloud storage so doctors could reach them from any exam room or from home. The move made work easier, but security did not keep up.

Then a nearby clinic was hit by ransomware and had to cancel appointments for a week. Maple's Practice Director asked, **"Could that happen to us?"** Nobody could answer with confidence.

In this project, I take the role of a junior GRC (governance, risk and compliance) analyst brought in to find the answer.

## Key findings

**What is working**

- Every laptop is encrypted, so a lost laptop is a Low risk.
- Staff can switch to paper forms if the internet goes down.

**What is not**

- Staff can sign in without multi-factor authentication (MFA), a second check after the password.
- Backups run every night, but nobody has tested one.
- Two former employees still have active accounts.
- Staff had no security training in the past year.
- Security logs are kept, but nobody reviews them.

**How much existing controls help**

| Risk level | Before controls | After existing controls |
| --- | :---: | :---: |
| Critical | 7 | 2 |
| High | 2 | 5 |
| Medium | 1 | 1 |
| Low | 0 | 2 |

The clinic's existing controls lower the average score from 15.8 to 10.8. That helps, but it is not enough.

## Recommended first steps

| Priority | Risk | Action | Owner | Target date |
| :---: | --- | --- | --- | --- |
| 1 | Stolen staff password | Require MFA for every account | IT Manager | 2027-01-15 |
| 2 | Ransomware | Keep a separate protected backup and test a restore every quarter | IT Manager | 2027-01-22 |

These two actions address both Critical risks.

## All 10 risks

| ID | Risk | Before | After | Level now | Response |
| --- | --- | :---: | :---: | --- | --- |
| R-001 | Stolen staff password | 25 | 20 | Critical | Mitigate |
| R-002 | Accidental public exposure of files | 20 | 10 | High | Mitigate |
| R-003 | Ransomware | 20 | 15 | Critical | Mitigate |
| R-004 | Phishing | 15 | 12 | High | Mitigate |
| R-005 | Former staff access | 16 | 12 | High | Mitigate |
| R-006 | Lost or stolen laptop | 12 | 3 | Low | Accept |
| R-007 | Billing vendor breach | 12 | 12 | High | Transfer |
| R-008 | Undetected intrusion | 16 | 12 | High | Mitigate |
| R-009 | Unpatched computers | 16 | 9 | Medium | Mitigate |
| R-010 | Internet outage | 6 | 3 | Low | Accept |

The workbook has the evidence, existing controls, reasoning, owner and open questions for each one.

## How I scored the risks

**Score = likelihood (1–5) × impact (1–5)**

| Score | Level | Expected response |
| :---: | --- | --- |
| 15–25 | Critical | Treat within 30 days and report to management |
| 10–14 | High | Treat within 3 months |
| 5–9 | Medium | Treat within 6 months |
| 1–4 | Low | Accept and review once a year |

Each risk is scored twice:

- **Inherent risk** is the risk before counting any controls.
- **Residual risk** is what is left after the controls the clinic already has.

A control only lowers a score if it truly reduces likelihood or impact.

**Example 1: a control that works (R-006, lost laptop).** Full drive encryption does not stop a laptop from being lost, but it stops a finder from reading the files. Impact drops from 4 to 1, so the score drops from 12 to 3.

**Example 2: a control that does not (R-007, vendor breach).** The billing vendor signed a confidentiality clause, but a clause does not prevent a breach or limit the damage. The score stays at 12.

## What is in the workbook

**[Cybersecurity_Risk_Register.xlsx](Cybersecurity_Risk_Register.xlsx)**

To open it, click the file name and then the download button.

| Tab | What it shows |
| --- | --- |
| Start Here | Background, contents and key terms |
| Executive Summary | One page for management with the top five risks and the decision needed |
| Risk Overview | Key numbers, heat maps and charts |
| Risk Register | Full details for every risk |
| Scales | How likelihood, impact and levels are defined |

Scores, levels, heat maps and the top five list are formulas, so they update when a risk changes.

## Skills and tools

- **Risk assessment:** risk statements, inherent and residual risk, risk appetite, treatment decisions
- **Control evaluation:** checking whether an existing control truly lowers a risk
- **Framework mapping:** NIST Cybersecurity Framework (CSF) 2.0
- **Communication:** a one-page summary for non-technical managers
- **Excel:** formulas, data validation, conditional formatting, charts

## Limitations and next steps

- Scores are judgement-based, not measured data.
- Recommended actions are mapped to NIST CSF 2.0 categories for learning. This is not a compliance claim.
- Open questions are listed in the "Needs Validation" column instead of being guessed.
- **Next:** an interactive Power BI dashboard built from the same register.
