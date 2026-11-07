# **BESTLINK COLLEGE OF THE PHILIPPINES**

1071 Bgy. Kaligayahan, Quirino Hi-Way, Novaliches, Quezon City  
**CENTER FOR RESEARCH AND DEVELOPMENT**

# **PROTOTYPE / SYSTEM TESTING FORM**

| Project information | Details |
|---|---|
| **Program** | Bachelor of Science in Information Technology (BSIT) |
| **Date of Testing** | ______________________________ |
| **Research Adviser** | Ronald G. Roldan Jr. |
| **Research Title** | Development and Implementation of a Supply Chain and Inventory Management System for Agencies with Smart Warehousing System and QR Scanner |
| **Researchers / Members** | Shan Cai O. Conag; Joella J. Gernale; Gerry Mae Joy T. Ramoso; Zarah Jane G. Sotto; Franie Joy A. Valiente |
| **Prototype / Version** | SCIM web prototype — record version or commit: ______________________________ |
| **Testing Environment** | Device/browser: ______________________________  Account/role: ______________________________ |
| **Tester(s)** | ______________________________ |

## Testing instructions

1. Run each case on the available prototype using an authorized test account and test data. Do not use real personal or confidential information.
2. Record what actually happened in **Actual Outcome**; do not mark a case Pass until it has been run and checked against its expected outcome.
3. Set **Status** to Pass, Fail, Blocked, or Not Tested. Record any failure or unexpected behavior in the defect log and reference its Issue ID in Remarks.
4. The cases below are derived from the manuscript’s scope and objectives and the modules currently present in the prototype. Camera access, integrations, role permissions, and persistence should be confirmed in the actual test environment; a visible screen or control alone does not establish that a workflow works end to end.

## **1. System Test Cases & Results**

| **Test ID** | **Feature / Function** | **Test Procedure / Input** | **Expected Outcome** | **Actual Outcome** | **Status** | **Remarks** |
|---|---|---|---|---|---|---|
| AUTH-01 | Sign in | Open the login page and submit valid test-user credentials. | Authorized user signs in and reaches the system; displayed identity and role are correct. | ____________________ | Not Tested | |
| AUTH-02 | Invalid sign-in | Submit an incorrect password or incomplete required fields. | Sign-in is refused with a clear message; protected system data is not shown. | ____________________ | Not Tested | |
| AUTH-03 | OTP / MFA verification | For an account with MFA enabled, enter a valid test OTP, then try an invalid or expired OTP. | Valid OTP completes verification; invalid/expired OTP is rejected and does not grant access. | ____________________ | Not Tested | Record availability/configuration of test MFA. |
| AUTH-04 | Role-based access | Sign in using test accounts with different roles; attempt to access a restricted module/action. | Each role can access only its authorized functions; restricted actions are unavailable or denied. | ____________________ | Not Tested | |
| INV-01 | Register inventory item | Add an item with required name, QR/asset code, category, value, and quantity. | Valid item is saved once and appears in inventory with the entered details. | ____________________ | Not Tested | |
| INV-02 | Required fields / invalid inventory input | Try saving an item with missing required fields, a duplicate code, or invalid quantity/value. | Invalid data is not saved; user receives useful validation feedback. | ____________________ | Not Tested | |
| INV-03 | Inventory search and filters | Search for an item by name/code and filter by category or status. | Matching records are shown; clearing search/filters restores the appropriate result set. | ____________________ | Not Tested | |
| INV-04 | Inventory totals and valuation | Compare visible inventory records and values with the dashboard/valuation view using known test data. | Counts and displayed valuation agree with the underlying test records and defined calculation. | ____________________ | Not Tested | Note test data and calculation basis. |
| INV-05 | Low-stock threshold | Set a test item’s minimum stock threshold and reduce its quantity to/below that threshold through a supported transaction. | Stock level changes correctly and the expected low-stock indication/alert is displayed, if enabled. | ____________________ | Not Tested | |
| INV-06 | Supply request submission | As a staff user, create a request with title, item(s), quantity, department, priority, needed-by date, and purpose; submit it. | Request is validated, recorded, and visible in the requester’s list with the correct initial status. | ____________________ | Not Tested | |
| INV-07 | Supply request approval / rejection | As an authorized approver, review a pending request and approve or reject it with remarks. | Decision and remarks are saved, status is updated, and the requester/authorized users can see the result. | ____________________ | Not Tested | |
| INV-08 | Issue requested stock | For an approved request, issue available test stock using the supported issue workflow. | Issued quantity/serials are recorded, stock is adjusted consistently, and request status reflects fulfillment or remaining quantity. | ____________________ | Not Tested | Do not issue real stock. |
| WH-01 | Warehouse zones and layout | View the occupancy grid; create a test zone with valid name, category, and capacity if permitted. | Zone details and occupancy are displayed accurately; invalid zone data is rejected. | ____________________ | Not Tested | |
| WH-02 | Generate QR/asset serials | Generate a small test batch for an item and inspect the resulting serials/labels. | Requested number of unique serials/QR labels is generated and displayed for the correct item; printing is available if supported. | ____________________ | Not Tested | Use test labels only. |
| WH-03 | QR scan / inventory intake | With camera permission and a test QR label, select Inventory Intake and scan/record the code. | A valid code is recognized and the correct asset/stock transaction is recorded once; invalid codes are handled safely. | ____________________ | Not Tested | Record camera/device limitation if blocked. |
| WH-04 | Asset movement / check-in / check-out | Use the applicable scan mode with a test asset; provide required staff/location details. | Asset status, assignment/location, and movement history update consistently with the selected action. | ____________________ | Not Tested | Test each action separately. |
| WH-05 | Purchase-order receipt scan | Use a test PO/receiving reference in PO Receipt mode and submit a valid receiving quantity. | Receipt is matched to the correct PO; received quantities and inventory are updated and traceable. | ____________________ | Not Tested | Coordinate with PO-01 to avoid duplicate test transactions. |
| WH-06 | Damaged item / return | Record a test damage or return transaction, including any required reason. | Required reason/details are enforced; asset condition/status and activity history reflect the action. | ____________________ | Not Tested | |
| PO-01 | Create purchase order | Create a test PO using a valid supplier, item lines, amount, and optional delivery details. | PO is saved with a unique reference, correct supplier/items/amount, and initial status. | ____________________ | Not Tested | Use test supplier/data only. |
| PO-02 | PO approval / status update | As an authorized user, approve/reject or update a test PO and provide a rejection reason when required. | Only permitted transitions are accepted; status and notes are recorded and shown in PO history. | ____________________ | Not Tested | |
| PO-03 | Partial and complete receiving | Receive part of a test PO’s ordered quantity, then receive the remaining quantity. | Partial receipt is recorded without exceeding ordered quantities; status remains open until complete and then reflects completion. | ____________________ | Not Tested | |
| SUP-01 | Supplier registration and search | Add a supplier with required details, then search/filter for that supplier. | Valid supplier is saved and can be found with correct details; invalid required fields are rejected. | ____________________ | Not Tested | |
| SUP-02 | Supplier profile / verification | Update a test supplier’s status, verification, or onboarding information using an authorized account. | Changes persist and the supplier profile reflects the saved information and permitted status. | ____________________ | Not Tested | |
| DOC-01 | Add and find a logistics document | Create a test document with type, owner, and relevant optional PO/item references; search for it. | Document is saved and searchable with correct metadata and linkage. | ____________________ | Not Tested | Use a non-sensitive test file/reference. |
| DOC-02 | Document status and traceability | Change or review a test document’s status and inspect the activity/audit view. | Status and related activity are visible and associated with the correct document, where supported. | ____________________ | Not Tested | |
| UI-01 | Navigation and responsive display | Navigate between SCIM modules; check the main workflow at desktop and mobile/tablet viewport sizes. | Navigation leads to the correct module; content and primary controls remain usable without unintended clipping. | ____________________ | Not Tested | Record browser/device and viewport. |
| DATA-01 | Persistence and refresh | Save a test record, refresh or revisit the relevant page, and search for the record. | Saved data remains available and does not create duplicates solely from refreshing. | ____________________ | Not Tested | Requires connected test environment. |

## **2. Defect / Issue Log**

| **Issue ID** | **Related Test ID** | **Bug / Issue Description** | **Severity** | **Corrective Action Needed** | **Status** |
|---|---|---|---|---|---|
| | | | | | Open |
| | | | | | Open |
| | | | | | Open |
| | | | | | Open |

### Severity guide

- **Critical:** Core system unavailable, data loss/corruption, or unauthorized access to protected data.
- **Major:** A key in-scope workflow fails or produces incorrect records/results with no reasonable workaround.
- **Minor:** Non-critical function or usability issue; a reasonable workaround exists.
- **Observation:** Suggestion or cosmetic issue that does not prevent task completion.

### **Overall System Status**

[  ] Approved without Modifications  
[  ] Approved subject to Minor Revisions  
[  ] Major Revisions Required (Re-test)  
[  ] Testing Incomplete / Blocked

**Summary of results:**  
Cases run: ______  Pass: ______  Fail: ______  Blocked: ______  Not Tested: ______  
Outstanding Issue IDs: __________________________________________________________

### **Verified / Conformed by**

**_____________________________________**  
Technical Adviser / Evaluator  

**_____________________________________**  
Research Adviser  

**Date:** ______________________________
