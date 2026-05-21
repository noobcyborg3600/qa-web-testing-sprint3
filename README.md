# QA Functional Testing — Web Application

**Sprint 3 · TripleTen QA Engineering Program**

---

## Project Summary

End-to-end functional testing of a web application in a simulated production environment. Designed and executed a test suite covering positive flows, negative flows, and edge cases — with full defect documentation and video evidence for reproducibility.

| Metric | Result |
|--------|--------|
| Test Cases Designed | See `/test-cases/` |
| Bug Reports Filed | See `/bug-reports/` |
| Video Walkthrough | ✅ Included |
| Defect Tracking | Jira |

---

## Scope

**Covered:**
- Core user flows (positive paths)
- Input validation (negative paths)
- Edge cases: boundary inputs, empty fields, special characters
- UI behavior under error conditions

**Out of scope:**
- Performance testing
- Security testing
- Mobile/responsive layout

---

## Test Design Approach

- **Equivalence Partitioning** — grouped valid/invalid input classes per field
- **Boundary Value Analysis** — tested at limits for numeric/length-constrained fields
- **Exploratory pass** — unscripted session after scripted execution to catch uncovered gaps

---

## Test Case Structure

Each test case documents:

| Field | Description |
|-------|-------------|
| ID | Unique identifier (TC-001, TC-002...) |
| Title | Short description of what is being tested |
| Preconditions | Required state before execution |
| Steps | Numbered reproduction steps |
| Expected Result | Defined correct behavior |
| Actual Result | Observed behavior during execution |
| Status | ✅ Passed / ❌ Failed |
| Notes | Observations, environment info |

→ Full test suite: [`/test-cases/test-suite.md`](./test-cases/test-suite.md)  
→ Original Google Sheets: [View here](https://docs.google.com/spreadsheets/d/1sIeZXD5_fcDAyeg3oBtXz_hrA8TGxgHA/edit)

---

## Bug Reporting Process

1. Reproduced the defect minimum 2x before reporting
2. Documented: title, severity, priority, steps, expected vs actual, screenshots
3. Filed in Jira with correct status, component, and assignee fields
4. Linked to failing test case by ID

→ Bug reports: [`/bug-reports/`](./bug-reports/)

---

## Evidence

| Type | Link |
|------|------|
| 🎥 Video Walkthrough (Loom) | [Watch](https://loom.com/i/f41dd690fb5346c3a6483cb1c5c0e781) |
| 📋 Test Cases (Google Sheets) | [Open](https://docs.google.com/spreadsheets/d/1sIeZXD5_fcDAyeg3oBtXz_hrA8TGxgHA/edit) |
| 📄 Project Document | [Open](https://docs.google.com/document/d/1tPP4Co8EasY7v4NasjJa791PLhc0jRni/edit) |
| 🐛 Jira Bug Reports | See `/bug-reports/` for screenshots + details |

---

## Tools

| Tool | Usage |
|------|-------|
| Jira | Bug lifecycle management |
| Chrome DevTools | Network tab, console, DOM inspection |
| Loom | Video walkthrough recording |
| Google Sheets | Test case documentation |

---

## Key Takeaway

Video walkthroughs eliminate ambiguity in defect reproduction. Instead of written steps alone, developers see exact mouse path, timing, and environment — reducing the back-and-forth cycle during triage.

---

## Author

**Gabriel Pérez Soto** — QA Engineer Jr.  
📍 Mérida, México · Remote-ready  
🔗 [LinkedIn](https://www.linkedin.com/in/gabriel-pérez-1922573a5) · [Portfolio](https://www.notion.so/363f58650a278157a041f3609ba6ca41)
