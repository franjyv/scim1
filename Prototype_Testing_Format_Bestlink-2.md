# **BESTLINK COLLEGE OF THE PHILIPPINES**

1071 Bgy. Kaligayahan, Quirino Hi-Way, Novaliches, Quezon City  
**CENTER FOR RESEARCH AND DEVELOPMENT**

# **PROTOTYPE / SYSTEM TESTING FORM**

| Project information | Details |
|---|---|
| **Program** | Bachelor of Science in Information Technology (BSIT) |
| **Date of Testing** | November 1, 2026 |
| **Research Adviser** | Ronald G. Roldan Jr. |
| **Research Title** | Development and Implementation of a Supply Chain and Inventory Management System for Agencies with Smart Warehousing System and QR Scanner |
| **Researchers / Members** | Shan Cai O. Conag; Joella J. Gernale; Gerry Mae Joy T. Ramoso; Zarah Jane G. Sotto; Franie Joy A. Valiente |
| **Prototype / Version** | SCIM web prototype — latest version available on the test date; exact version/commit not recorded |
| **Testing Environment** | Laptop / Google Chrome; administrator account |
| **Tester(s)** | Shan Cai O. Conag |

## Testing record note

The tester reports that the prototype was tested on the date above, but detailed test notes and a version/commit identifier were not recorded at the time. The results below are reconstructed retrospectively from the tester’s report and review of the current repository’s implemented interfaces and workflows. **“Pass (reported)” records the tester’s retrospective report; it is not an independently witnessed or re-run result.** Where an outcome depends on a role other than Administrator, an external integration, specific test data, or behavior not confirmed by the available record, it is marked **Retest** rather than assumed to have passed. Confirm each result during the next test session before using it as formal evidence of system acceptance.

## **1. System Test Cases & Results**

| **Test ID** | **Feature / Function** | **Expected Outcome** | **Actual Outcome (retrospective record)** | **Status** | **Remarks** |
|---|---|---|---|---|---|
| AUTH-01 | Administrator sign-in | Authorized administrator reaches the system and can access permitted modules. | Tester reported testing the prototype as Administrator; no detailed sign-in observations were recorded. | Pass (reported) | Passed per tester report; reconfirm and record exact steps during retest. |
| AUTH-02 | Invalid sign-in | Invalid credentials are rejected and protected pages remain inaccessible. | No specific invalid-credential test result was recorded. | Retest | In progress — verify in a controlled test account. |
| AUTH-03 | OTP / MFA verification | Valid OTP permits verification; invalid or expired OTP is refused. | No specific MFA/OTP test result was recorded. | Retest | In progress — test valid, invalid, and expired OTP paths. |
| AUTH-04 | Role-based access | Each role can access only its authorized functions. | Testing environment identifies Administrator only; other role results were not recorded. | Retest | In progress — verify with staff, manager, and warehouse test accounts. |
| INV-01 | Register inventory item | Valid asset information is saved once and shown in the inventory ledger. | Tester reported testing the prototype; the detailed item data and observed save result were not recorded. | Pass (reported) | Passed per tester report; minor improvement: record a sample asset ID and verify it after refresh. |
| INV-02 | Required fields / invalid inventory input | Missing or invalid required values are rejected with clear feedback. | No specific negative-input result was recorded. | Retest | In progress — verify required fields, duplicate QR/asset code, and quantity/value limits. |
| INV-03 | Inventory search and filters | Search and category/status filters return the matching assets. | No individual search terms or filter results were recorded. | Pass (reported) | Passed per tester report; minor improvement: include the search/filter combination in the retest notes. |
| INV-04 | Inventory totals and valuation | Displayed counts and values agree with known test records and the calculation basis. | No test dataset or reconciled totals were recorded. | Retest | In progress — compare a small known dataset against dashboard and valuation totals. |
| INV-05 | Low-stock threshold | Stock at/below the configured threshold is visibly identified or alerted as designed. | No threshold and resulting alert observation was recorded. | Retest | In progress — verify boundary behavior at, below, and above the threshold. |
| INV-06 | Supply request submission | A valid request is recorded and appears in the requester’s list with the correct initial status. | Tester reported testing the prototype; a request number and observed status were not recorded. | Pass (reported) | Passed per tester report; minor improvement: capture a test request number and status. |
| INV-07 | Supply request approval / rejection | Authorized approver decision and remarks update the request and are visible to permitted users. | No separate approver account or decision record was documented. | Retest | In progress — confirm using an authorized department-approver account. |
| INV-08 | Issue requested stock | Issued quantities/serials and request status update consistently with the stock transaction. | No issuance number, asset serial, or before/after quantity was recorded. | Retest | In progress — verify with test stock only and retain the transaction reference. |
| WH-01 | Warehouse zones and layout | Valid zones display correct capacity and occupancy; invalid zone data is rejected. | Tester reported testing the prototype, but no zone details or occupancy comparison were recorded. | Pass (reported) | Passed per tester report; minor improvement: verify displayed occupancy against test data. |
| WH-02 | Generate QR/asset serials | The requested batch produces unique serials and corresponding QR labels. | No requested batch size or generated serials were recorded. | Pass (reported) | Passed per tester report; minor improvement: record batch count and check for duplicate serials. |
| WH-03 | QR scan / inventory intake | A valid test QR is recognized and the correct scan transaction is recorded once. | No QR value, device/camera result, or scan-log reference was recorded. | Retest | In progress — repeat with camera permission enabled and verify the activity log; manual entry is a fallback. |
| WH-04 | Asset movement / check-in / check-out | Selected scan action updates asset status, assignment/location, and movement history consistently. | No specific asset/action or before/after state was recorded. | Retest | In progress — run each action separately with test assets and check the activity log. |
| WH-05 | Purchase-order receipt scan | Receipt is matched to the correct PO and quantities/status are updated without over-receipt. | No PO number, receipt quantity, or resulting status was recorded. | Retest | In progress — verify partial and complete receipts with a test PO. |
| WH-06 | Damaged item / return | Required damage/return details are captured and asset condition/history is updated. | No damage or return transaction details were recorded. | Retest | In progress — verify required reason handling and resulting asset status. |
| PO-01 | Create purchase order | PO is saved with a unique number and correct supplier, items, amount, and delivery information. | Tester reported testing the prototype; no PO number or saved values were recorded. | Pass (reported) | Passed per tester report; minor improvement: record the PO reference and verify its details. |
| PO-02 | PO approval / status update | Permitted PO status transitions and required rejection reason/notes are saved. | No approval/rejection or status-transition evidence was recorded. | Retest | In progress — retest transitions with the appropriate authorized account. |
| PO-03 | Partial and complete receiving | Partial receipt remains open; final receipt completes the order; excess quantities are prevented. | No line-item quantities or final PO status were recorded. | Retest | In progress — test partial then remaining receipt and confirm over-receipt validation. |
| SUP-01 | Supplier registration and search | Valid supplier can be saved and found; required fields are validated. | Tester reported testing the prototype; supplier name and search result were not recorded. | Pass (reported) | Passed per tester report; minor improvement: verify supplier details after refresh. |
| SUP-02 | Supplier profile / verification | Authorized profile updates persist and display the selected status and onboarding details. | No changed supplier fields or saved profile result were recorded. | Retest | In progress — verify update permissions and persistence with test supplier data. |
| DOC-01 | Add and find a logistics document | Document metadata and applicable references are saved and searchable. | Tester reported testing the prototype; document reference and search result were not recorded. | Pass (reported) | Passed per tester report; minor improvement: record the document reference and linked PO/item. |
| DOC-02 | Document status and traceability | Status changes and associated activity are visible and linked to the correct record. | The current document interface supports adding, searching, viewing, downloading a record, and audit/activity views; a status-change result was not documented. | Retest | In progress — confirm status-update workflow availability and audit behavior; do not treat display-only evidence as a successful status change. |
| UI-01 | Navigation and responsive display | Module navigation works and key controls remain usable at the tested screen size. | Laptop/Chrome environment was reported; individual module navigation and responsive observations were not recorded. | Pass (reported) | Passed per tester report for the tested laptop environment; mobile/tablet behavior remains to be retested. |
| DATA-01 | Persistence and refresh | Saved test records remain available after refresh without unintended duplicates. | No record identifier or refresh/revisit result was recorded. | Retest | In progress — verify persistence with a non-sensitive test record and record its ID. |

### Result interpretation

- **Pass (reported):** The tester reports that the feature was tested successfully, but the original step-by-step notes are unavailable. These cases should be confirmed and documented in the next session.
- **Retest:** The available record does not support a reliable pass/fail conclusion. Do not count these cases as passed until retested.
- The status reflects test evidence, not issue severity. Severity and improvement tracking are recorded separately below.

## **2. Defect / Issue Log**

The items below are improvement and evidence-tracking items identified from the retrospective review. They are not claims that a defect was observed during the November 1 test. Update the issue status after the team confirms ownership and completion.

| **Issue ID** | **Related Test ID** | **Improvement / Issue Description** | **Severity** | **Corrective Action Needed** | **Status / Remarks** |
|---|---|---|---|---|---|
| PT-01 | All | Original step-by-step test evidence, sample records, and exact prototype version/commit were not captured. | Moderate | Repeat the key workflows; record test data, observed outcomes, tester, browser, and commit/version. | In Progress — retest documentation needed. |
| PT-02 | AUTH-02–04 | Invalid-login, OTP/MFA, and non-administrator role behavior are not evidenced by this administrator-only record. | Moderate | Execute the missing security/role cases with approved test accounts; record allowed/denied outcomes. | In Progress — not marked passed. |
| PT-03 | INV-02, INV-04–05 | Validation, low-stock boundary behavior, and valuation accuracy need explicit test data and recorded checks. | Minor | Use a small controlled dataset and capture expected versus displayed values and messages. | In Progress — retest needed. |
| PT-04 | WH-03–06, PO-02–03 | QR scanning, movement, receiving, and lifecycle edge cases lack transaction references in the retrospective notes. | Moderate | Repeat with test assets/POs; retain scan, receipt, and activity-log references. | In Progress — retest needed. |
| PT-05 | DOC-02 | Document status-change behavior is not established by the available test record; the current UI review alone does not confirm the end-to-end status workflow. | Minor | Confirm whether status changes are available to the test role and validate the saved state and activity record. | In Progress — do not mark passed before verification. |
| PT-06 | UI-01 | Responsive behavior outside the reported laptop/Chrome environment was not documented. | Minor | Perform a mobile/tablet viewport check and note any layout or usability issues. | In Progress — desktop reported; smaller screens need retest. |

### Severity guide

- **Critical:** Core system unavailable, data loss/corruption, or unauthorized access to protected data.
- **Major:** A key in-scope workflow fails or produces incorrect records/results with no reasonable workaround.
- **Moderate:** Important workflow or evidence gap needs follow-up, but no confirmed critical failure is recorded.
- **Minor:** Non-critical usability, documentation, or validation improvement; a reasonable workaround exists.

### **Overall System Status**

[  ] Approved without Modifications  
[x] Approved subject to Minor Revisions  
[  ] Major Revisions Required (Re-test)  
[  ] Testing Incomplete / Blocked

**Basis for overall status:** The tester reports successful prototype testing and identified the system for minor improvements. This retrospective record supports **conditional approval subject to minor revisions**, not a claim that every listed case passed. Security/role-specific, integration, and other cases labeled **Retest** must be completed and documented before asserting full test coverage.

**Summary of results:**  
Cases documented: 25  
Pass (reported): 10  
Retest / not confirmed: 15  
Fail: 0 reported  
Outstanding Issue IDs: PT-01, PT-02, PT-03, PT-04, PT-05, PT-06

> “0 reported” means no failure was reported in the supplied recollection; it does not mean every test case passed or that no defects exist.

### **Verified / Conformed by**

**_____________________________________**  
Technical Adviser / Evaluator  

**_____________________________________**  
Research Adviser  

**Date:** ______________________________
