# IRCTC Manual Testing Project

A comprehensive manual software testing project covering core end-to-end user flows, functional requirements, UI/accessibility checks, and test documentation for the **IRCTC (Indian Railway Catering and Tourism Corporation)** web portal.

> **Disclaimer:** This is a practice/educational manual testing project. No live payments were processed, no real train tickets were booked, and no actual reservations were cancelled during testing.

---

## 📌 Project Overview

This repository contains manual testing artifacts designed to validate the functionality, usability, validation handling, and user experience of the IRCTC online ticket booking system.

### Objectives
- Design and execute structured test cases across critical railway booking workflows.
- Verify form validations, error handling, boundary conditions, and user feedback messages.
- Validate navigation consistency, data integrity (train timings, fares, PNR details), and accessibility basics.
- Document defects clearly with reproduction steps, expected vs. actual results, and severity.

---

## 🧪 Modules Covered (Scope of Testing)

| # | Module | Description |
|---|---|---|
| 4.1 | **Home Page & Navigation** | Visibility, readability, and routing of login, registration, train search, and top-level IRCTC services. |
| 4.2 | **User Registration** | Mandatory field indicators, input validation, feedback messages, and account creation rules. |
| 4.3 | **Login & Logout** | Valid/invalid credential handling, captcha/verification steps, and session termination. |
| 4.4 | **Train Search** | Source/destination station inputs, journey date, class/quota filters, and no-results handling. |
| 4.5 | **Train Details & Availability** | Verification of train routes, timings, class-wise fares, and seat availability accuracy. |
| 4.6 | **Passenger Details & Booking** | Passenger information validation, berth preferences, and pre-payment booking review. |
| 4.7 | **Payment & Booking Confirmation** | Payment gateway redirection flow and e-ticket (ERS) summary presentation *(simulated/non-live)*. |
| 4.8 | **PNR Status & Booked Ticket History** | PNR enquiry accuracy and authenticated booked ticket history retrieval. |
| 4.9 | **Ticket Cancellation** | Selection of eligible e-tickets/passengers and cancellation confirmation workflow *(simulated/non-live)*. |
| 4.10 | **FAQ & Help** | Integrity of help documentation, links, and support resources (no broken links/missing files). |
| 4.11 | **UI & Accessibility** | Layout rendering, broken asset checks, form labels, focus indicators, headings, and keyboard navigation. |

---

## 🛠️ Tools & Methodology

- **Testing Type:** Manual Testing (Functional, Negative, UI/UX, Smoke & Basic Accessibility Testing)
- **Test Design Techniques:** Equivalence Partitioning, Boundary Value Analysis, Error Guessing
- **Documentation Tools:** Microsoft Excel / Google Sheets (for Test Cases & Bug Reports), Word / PDF (for Test Plan & Summary Report)
- **Version Control:** Git & GitHub

---

## 📂 Suggested Repository Structure

*(Update these filenames to match what you upload to your repo)*

```text
IRCTS-manual-testing-project/
├── docs/
│   ├── Test_Plan.pdf
│   └── Test_Summary_Report.pdf
├── test-cases/
│   └── IRCTC_Test_Cases.xlsx
├── bug-reports/
│   └── IRCTC_Defect_Log.xlsx
├── screenshots/
│   └── ... (reference & evidence screenshots)
└── README.md
