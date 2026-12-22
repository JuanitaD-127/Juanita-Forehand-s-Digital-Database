# SOP: Configuring & Deploying Automated Assessment Workflows in Savvas Realize

*Grade 10 ELA · myPerspectives Unit 1: Progress and Promise · Section 508 accessibility with IEP, 504, and ELL supports*

| Field | Detail |
|---|---|
| SOP ID | ELA10-U1-ASSESS-001 |
| Version | 1.0 (draft, pending subject-matter review) |
| Owner | [Name, Title] |
| Effective date | [Date] |
| Review cycle | Annually, and after any Realize release that changes assessments, reports, or accessibility features |
| Applies to | New instructional technology and assessment specialists supporting Grade 10 ELA |

> [!IMPORTANT]
> **Read this first: items to verify before you publish this SOP**
>
> - **Screen labels change.** This SOP is based on Savvas's public help material and general Realize practice. For example, the report once called *Class Results by Assignment* is now called *Results by Assessment*. Walk through every step in your district's Realize and correct any label that differs.
> - **Extended time is not a simple switch.** Savvas's own feedback portal lists customizable testing accommodations (such as extended time) and wider text-to-speech coverage as ideas under future consideration. This SOP therefore uses scheduling and grouping workarounds plus a manual verification step. Ask your Savvas representative whether this has changed for your edition.
> - **Unit 1 assessment names vary by edition.** Complete [Section 9](#9-unit-1-assessment-inventory-complete-from-your-edition) from your own Program tab.
> - **Accessibility conformance documents.** Obtain the current accessibility conformance report (VPAT/ACR) for your edition from Savvas or your district and attach it to this SOP.

> [!WARNING]
> **Privacy:** This repository contains a process document and blank templates only. Never commit student names, IDs, IEP/504/ELL details, or real exports to this repository.

## Table of contents

1. [Purpose](#1-purpose)
2. [Scope](#2-scope)
3. [Roles and responsibilities](#3-roles-and-responsibilities)
4. [Key terms](#4-key-terms)
5. [Compliance and privacy guardrails](#5-compliance-and-privacy-guardrails)
6. [Prerequisites checklist](#6-prerequisites-checklist)
7. [Procedure overview](#7-procedure-overview)
8. [Detailed procedure](#8-detailed-procedure)
9. [Unit 1 assessment inventory](#9-unit-1-assessment-inventory-complete-from-your-edition)
10. [Accommodation crosswalk](#10-accommodation-crosswalk)
11. [Pre-launch quality checklist](#11-pre-launch-quality-checklist)
12. [Troubleshooting](#12-troubleshooting)
13. [Records, retention, and change log](#13-records-retention-and-change-log)
14. [Appendix A: Accommodation matrix template](#appendix-a-accommodation-matrix-template)
15. [Appendix B: Baseline workbook structure](#appendix-b-baseline-workbook-structure)
16. [Appendix C: File naming convention](#appendix-c-file-naming-convention)

## 1. Purpose

This SOP gives a new specialist a repeatable, auditable process for:

1. Setting up and assigning the digital assessments for Unit 1, *Progress and Promise*, in Savvas Realize.
2. Configuring and verifying accessibility so every Grade 10 student can take the assessments, in line with Section 508 and related accessibility expectations.
3. Implementing the testing accommodations written in student IEPs, 504 plans, and English learner (ELL) plans.
4. Exporting baseline data in a clean, secure, analysis-ready format.

## 2. Scope

**In scope:** Unit 1 digital assessments assigned through Realize, accommodation setup and verification, pre-launch accessibility checks, and CSV export of results.

**Out of scope:** Writing or changing IEP, 504, or ELL plans (that is the role of the plan team), scoring constructed responses (that is the teacher's role), and district-wide Realize administration such as rostering and SSO configuration.

## 3. Roles and responsibilities

| Role | Responsibility |
|---|---|
| **Assessment specialist (you)** | Configures assignments, runs accessibility checks, supports test day, exports data, maintains records |
| **ELA teacher** | Owns instruction, confirms assessment selection and schedule, scores written responses |
| **Special education case manager** | Confirms each student's IEP/504 testing accommodations and approves how they are implemented |
| **EL coordinator or ESOL teacher** | Confirms each student's allowable ELL accommodations and proficiency level |
| **Building or district accessibility lead** | Reviews accessibility defects, owns vendor escalation and legal compliance questions |
| **Data or SIS administrator** | Provides student identifiers and subgroup flags through approved channels |
| **Savvas support** | Resolves platform defects at [support.savvas.com](https://support.savvas.com/support/s/) |

## 4. Key terms

| Term | Meaning in this SOP |
|---|---|
| **Realize** | The Savvas digital platform where teachers assign content and view data |
| **myPerspectives** | The Savvas ELA curriculum used for Grade 10 |
| **IEP** | Individualized Education Program, a legally binding plan under IDEA |
| **504 plan** | A plan under Section 504 of the Rehabilitation Act that provides accommodations |
| **ELL / EL** | English language learner |
| **Section 508** | Federal requirement that information and communication technology be accessible; its technical standard references WCAG 2.0 Level AA |
| **WCAG** | Web Content Accessibility Guidelines, the international accessibility standard |
| **Baseline** | The first measured performance on Unit 1 skills, used later to measure growth |

## 5. Compliance and privacy guardrails

- **Section 508 and 504 are different laws.** Section 508 governs the accessibility of technology (originally for federal agencies). Section 504 protects students with disabilities in programs receiving federal funds. Schools commonly reference WCAG 2.1 AA in procurement and under ADA rules, so confirm your district's adopted standard and deadlines with your accessibility lead or counsel.
- **Accommodations are implemented as written.** Do not add, remove, or reinterpret an accommodation. If the platform cannot deliver it exactly, escalate to the case manager for an approved equivalent. Document the decision.
- **Protect student records (FERPA).** IEP, 504, and ELL status is sensitive. Never copy plan text into Realize, group names, file names, or email. Use short internal codes (see [Appendix A](#appendix-a-accommodation-matrix-template)) and share only with staff who have a legitimate educational interest.
- **Use neutral group names.** If you create small groups for accommodation cohorts, name them neutrally, for example *Group A* or *Extended Window 1*, never *IEP* or *ELL*.
- **Use only approved storage.** Exported data lives in the district-approved secure location, not on personal devices or in the Downloads folder.

## 6. Prerequisites checklist

- [ ] Active Realize teacher or administrator account with access to the Grade 10 ELA classes
- [ ] Classes and rosters are loaded and verified against the SIS
- [ ] Unit 1 content is visible in the Program tab for your edition
- [ ] Current accommodation list received from the case manager and EL coordinator, with the date received
- [ ] Test window and schedule confirmed with the teacher
- [ ] Student devices, browsers, and assistive technology checked against Savvas's current system requirements
- [ ] Access to a screen reader (NVDA, VoiceOver, or ChromeVox) and a keyboard-only test device
- [ ] Secure folder created for exports and records

## 7. Procedure overview

| Phase | Goal | Output |
|---|---|---|
| 1. Intake | Collect and confirm accommodations | Accommodation matrix (Appendix A) |
| 2. Roster check | Confirm classes and students | Verified roster |
| 3. Locate and preview | Find Unit 1 assessments and review them as a student | Assessment inventory (Section 9) |
| 4. Accessibility pre-flight | Test accessibility and log defects | Accessibility check record |
| 5. Assign | Create assignments, groups, and windows | Live assignments |
| 6. Pilot | Test with a staff test account or sample | Pilot sign-off |
| 7. Administer and monitor | Support test day and track completion | Completion log |
| 8. Export baseline | Export, clean, and secure data | Baseline file and data dictionary |

```mermaid
flowchart LR
    A[1. Intake] --> B[2. Roster check]
    B --> C[3. Locate and preview]
    C --> D[4. Accessibility pre-flight]
    D --> E[5. Assign]
    E --> F[6. Pilot]
    F --> G[7. Administer and monitor]
    G --> H[8. Export baseline]
    D -. defect found .-> I[Log, escalate, arrange alternative]
    I --> E
```

## 8. Detailed procedure

### Phase 1: Intake and accommodation matrix

1. Request the current testing accommodations for every Grade 10 ELA student from the case manager (IEP/504) and the EL coordinator (ELL). Ask for the **testing** accommodations only, not the full plan.
2. Record them in the accommodation matrix ([Appendix A](#appendix-a-accommodation-matrix-template)) using the student ID and accommodation codes, not names and not plan text.
3. Translate each accommodation into a delivery method using the crosswalk in [Section 10](#10-accommodation-crosswalk).
4. Send the matrix to the case manager and EL coordinator for written confirmation before you assign anything.
5. Re-confirm at least one week before the test window, because plans can change.

### Phase 2: Roster verification

1. In Realize, click **Classes** on the top navigation and select a class.
2. Open the roster and compare it with the SIS list. Note missing, duplicate, or misplaced students.
3. Fix issues through your district's rostering process, not by adding students manually, unless your SOP for rostering allows it.
4. Repeat for every Grade 10 ELA class.

### Phase 3: Locate and preview Unit 1 assessments

1. Open the Grade 10 myPerspectives program in the **Program** tab and navigate to **Unit 1: Progress and Promise**.
2. List every assessment you will deliver digitally (for example, any beginning-of-unit measure, selection assessments, the unit test, and the performance-based assessment, using the names shown in your edition). Record them in [Section 9](#9-unit-1-assessment-inventory-complete-from-your-edition).
3. Open each one and preview it **as a student**. Note question types, passages, media, time limits, and whether a read-aloud option is available.
4. Identify which items are automatically scored and which need teacher scoring, because this affects when data is ready to export.

### Phase 4: Accessibility pre-flight (Section 508 and WCAG checks)

Run these checks on each assessment before assigning it. Use a test or staff account, not a student account.

| Check | How to test | Pass condition |
|---|---|---|
| **Keyboard only** | Unplug the mouse. Use Tab, Shift+Tab, Enter, Space, and arrow keys | Every control is reachable and usable, the focus indicator is always visible, and there is no keyboard trap |
| **Screen reader** | Navigate with NVDA, VoiceOver, or ChromeVox | Headings, questions, answer choices, and buttons are announced meaningfully, and images have useful text alternatives |
| **Zoom and reflow** | Zoom the browser to 200%, then 400% | Text remains readable, nothing is cut off, and no horizontal scrolling is needed for normal reading |
| **Contrast and color** | Review text against backgrounds and check that meaning is not carried by color alone | Text is clearly readable and instructions do not rely on color only |
| **Audio and video** | Play any media | Captions or transcripts are available |
| **Time limits** | Check for any timer or session timeout | Time can be extended or adjusted for students who need it (WCAG 2.2.1 Timing Adjustable) |
| **Read-aloud** | Test the text-to-speech option if present | Confirm exactly what it reads (questions, answers, passages) so you know what to tell teachers |
| **Student device** | Repeat a spot check on the actual Chromebook, tablet, or laptop students will use | Same results on the real device and browser |

**If a check fails:**

1. Record it in the accessibility issue log (assessment, item, description, device, browser, date, screenshot).
2. Report it to your accessibility lead and to Savvas through [support.savvas.com](https://support.savvas.com/support/s/).
3. Arrange an **equally effective alternative** for affected students before the test (for example, a teacher-read format or an approved alternate format) and get case manager approval.
4. Do not assign the affected item to students who depend on the unsupported feature until an alternative is in place.

### Phase 5: Assign assessments and implement accommodations

1. From the Unit 1 content, click **Assign** on the assessment. In the assignment dialog, enter the start and due dates, add student instructions, and tick the box to **grade** the activity if it should be scored.
2. Choose who receives it: the **whole class**, a **small group**, or **individual students**.
3. **Standard delivery:** assign to the whole class with the standard window.
4. **Accommodated delivery (extended time, separate setting, or split sessions):** create neutrally named small groups from the roster for each accommodation cohort. Assign the assessment to those groups with the window and any additional dates the plan requires, for example a longer window or a different day. If your edition does not enforce per-student timers, the extra time is delivered through the schedule and proctoring, not by the platform, so record this in the matrix.
5. Write student-facing instructions in plain language. For ELL students, use short sentences and avoid idioms. Provide approved translated directions where the ELL plan allows.
6. After assigning, open the assignment and confirm that every student appears exactly once with the right dates. **Do not uncheck students when editing an assignment, because that can unassign them.**
7. Update the matrix with the date assigned and the delivery method for each student.

### Phase 6: Pilot

1. Log in with a staff test account or, if allowed, a student sample account and complete one short assessment from start to finish.
2. Confirm the assignment appears, opens, submits, and scores as expected.
3. Confirm the accessibility features you intend to rely on actually work in the assigned version.
4. Have the teacher and case manager review the matrix and sign off in writing.

### Phase 7: Administer and monitor

1. Brief proctors on each student's delivery method using codes, not plan text. Provide the matrix only to those who need it.
2. Deliver accommodations exactly as listed: separate setting, read-aloud by a human reader where text-to-speech is not available, breaks, and any ELL supports.
3. Open the assignment progress view during the window to see who has started, who has finished, and who has not begun. Follow up the same day.
4. Log every technical or accommodation incident (what, when, which student ID, how resolved).
5. If a student could not complete the assessment under their accommodations because of a platform problem, notify the teacher and case manager so they can decide on a make-up under the same conditions.

### Phase 8: Export baseline data

1. Confirm that all auto-scored work is complete and that the teacher has scored any constructed responses.
2. Click **Classes** on the top navigation and select a class.
3. Click **Data** in the left navigation. **Results by Assessment** appears first.
4. Select the assessment, then click **Export data** and **Export**. Realize downloads a **CSV** file you can open in Excel or Google Sheets.
5. Repeat for each class and each assessment.
6. Immediately move the files to the secure folder and delete any copies left in the browser's download location.
7. Combine the files into one baseline workbook using the structure in [Appendix B](#appendix-b-baseline-workbook-structure). Add subgroup flags (IEP, 504, ELL) by matching on **student ID** from the SIS, never by retyping from plans.
8. Keep the raw export files untouched and do all cleaning in a copy. Record every transformation in a data dictionary tab.
9. When reporting by subgroup, suppress or combine groups that are too small to protect student identity, following district policy.
10. Decide the baseline rule in advance. For example, if your edition includes a beginning-of-unit measure, use it as the Unit 1 baseline and use the unit test for growth. Otherwise use the district's designated benchmark. Document the rule in the workbook.

## 9. Unit 1 assessment inventory (complete from your edition)

| Assessment name (as shown in Realize) | Purpose | Auto-scored? | Read-aloud available? | Time limit? | Window | Accessibility check complete? |
|---|---|---|---|---|---|---|
| [Beginning-of-unit measure, if any] | Baseline | [Y/N] | [Y/N/Partial] | [Y/N] | [Dates] | [Date and initials] |
| [Selection assessment(s)] | Progress monitoring | [Y/N] | [Y/N/Partial] | [Y/N] | [Dates] | [Date and initials] |
| [Unit 1 test] | Mastery | [Y/N] | [Y/N/Partial] | [Y/N] | [Dates] | [Date and initials] |
| [Performance-based assessment] | Writing and analysis | [Y/N] | [Y/N/Partial] | [Y/N] | [Dates] | [Date and initials] |

## 10. Accommodation crosswalk

Use this table to translate a written accommodation into a delivery method. **Always confirm with the case manager or EL coordinator that the method meets the plan.**

| Written accommodation | Typical delivery in Realize | Verify |
|---|---|---|
| Extended time | Longer assignment window or separate session through a neutral small group; proctor enforces the extended time if the platform has no per-student timer | Confirm whether the assessment has a timer and whether it can be adjusted |
| Text-to-speech or read-aloud | Use the platform's read-aloud where it exists; otherwise a human reader as the plan permits | Confirm what text-to-speech covers (directions, questions, answers, passages) |
| Frequent or scheduled breaks | Plan the session around breaks; confirm whether progress saves and can resume | Test saving and resuming in the pilot |
| Separate or small-group setting | Assign to a small group scheduled in a separate room | Confirm room, proctor, and device |
| Screen magnification or large print | Browser zoom and operating-system magnifier | Check zoom to 200% and 400% |
| Screen reader | NVDA, VoiceOver, or ChromeVox on the student's device | Run the Phase 4 screen reader check on this assessment |
| Speech-to-text for written responses | Operating-system dictation if the plan allows | Test on the student's device and browser |
| Reduced distractions or chunking | Quiet setting or splitting the assessment across sessions through scheduling | Confirm with the teacher how sections can be split |
| Directions clarified or repeated | Proctor reads or paraphrases directions as the plan permits | Provide a standard script |
| ELL: bilingual or word-to-word dictionary | Approved dictionary provided at the testing station | Confirm it is permitted for this assessment |
| ELL: translated or simplified directions | Approved translated or plain-language directions | Confirm the translation is approved and does not translate test items unless permitted |
| ELL: extended time or small group | Same as above | Confirm with the EL coordinator |

## 11. Pre-launch quality checklist

- [ ] Accommodation matrix confirmed in writing by the case manager and EL coordinator
- [ ] Rosters verified against the SIS
- [ ] Every assessment previewed as a student
- [ ] All Phase 4 accessibility checks completed and logged
- [ ] Alternatives arranged for any failed accessibility check
- [ ] Small groups named neutrally and assigned correctly
- [ ] Dates, windows, and instructions reviewed by the teacher
- [ ] Assignment recipients checked, with each student appearing once
- [ ] Pilot completed and signed off
- [ ] Proctors briefed using codes, not plan text
- [ ] Secure export folder ready

## 12. Troubleshooting

| Problem | What to do |
|---|---|
| Student cannot see the assignment | Check the roster, the start date, and whether the student was included in the small group or individual selection |
| Student removed from an assignment by accident | Re-open the assignment and re-select the student, then confirm the dates |
| Read-aloud missing on an assessment | Check Section 9, log it, and use an approved alternative such as a human reader |
| Assistive technology does not work with an item | Log it in the accessibility issue log, escalate to Savvas, and arrange an equally effective alternative |
| Export is empty or incomplete | Confirm students have submitted, that scoring has finished, and that the right class and assessment are selected |
| Scores are missing for written responses | Teacher scoring may still be pending; export again after scoring |
| Report or button names differ from this SOP | Update the SOP and record the change in the change log |
| A student needs an accommodation the platform cannot deliver | Pause and contact the case manager or EL coordinator for an approved alternative |

## 13. Records, retention, and change log

**Keep:** the accommodation matrix, accessibility check record, issue log, incident log, pilot sign-off, raw exports, and baseline workbook. Retain and dispose of them according to district records policy.

| Date | Version | Change | By |
|---|---|---|---|
| [Date] | 1.0 | Initial draft | [Name] |

## Appendix A: Accommodation matrix template

| Student ID | Class | Plan type (code) | Accommodation code | Delivery method | Group assigned | Date confirmed | Confirmed by |
|---|---|---|---|---|---|---|---|
| [ID] | [Period] | [I / 5 / E] | [e.g., ET, TTS, SG] | [Method] | [Group A] | [Date] | [Initials] |

*Suggested codes: I = IEP, 5 = 504, E = ELL, ET = extended time, TTS = read-aloud, SG = small group or separate setting, BR = breaks, DT = dictation, DD = approved dictionary.*

## Appendix B: Baseline workbook structure

| Column | Source | Notes |
|---|---|---|
| Student ID | Realize or SIS | Primary key for matching |
| Class or period | Realize | |
| Assessment name | Realize export | |
| Score or percent | Realize export | Keep raw value |
| Standards or skill results | Realize export | If included in the report |
| Completion status | Realize export | |
| Date completed | Realize export | |
| Subgroup flags (IEP, 504, ELL) | SIS | Added by ID match only |
| Accommodation delivered (Y/N) | Matrix and test-day log | Supports fidelity checks |
| Notes | Specialist | Incidents or invalid attempts |

## Appendix C: File naming convention

```text
G10ELA_U1_[AssessmentCode]_[ClassPeriod]_[YYYYMMDD]_raw.csv
```

Use **raw** for untouched exports and **clean** for the working copy, for example `G10ELA_U1_Baseline_clean_20260115.xlsx`. Never include student names or plan information in a file name.
