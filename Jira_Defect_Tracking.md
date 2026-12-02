# Jira Defect Tracking – SauceDemo

## Jira project details

| Field | Value |
|---|---|
| Jira space/project | QA Testing |
| Project key | KAN |
| Board | QA Testing board |
| Application under test | https://www.saucedemo.com/ |

## Existing Jira record

| Jira key | Type | Summary | Related record | Purpose |
|---|---|---|---|---|
| [KAN-5](https://vihini-1793752654534.atlassian.net/browse/KAN-5) | Task | [INVESTIGATION] POT-001 – Verify locked-out account login message | POT-001 / TC_LOGIN_008 | Retest and verify the previously recorded login observation |

**Important status note:** KAN-5 was shown in the Jira board's **Done** column immediately after creation. The investigation had not yet been completed at that point. Correct the Jira workflow status to **To Do** (or the equivalent active status) before treating the work as complete. Do not describe POT-001 as a confirmed defect until it is reproduced and supported by fresh evidence.

## Potential issue register mapping

| Existing ID | Test case | Observation in original register | Jira reference | Current QA disposition |
|---|---|---|---|---|
| POT-001 | TC_LOGIN_008 | Execution notes report a generic authentication error instead of the expected locked-out-user message | KAN-5 | Investigation task created; retest and capture fresh evidence |
| POT-002 | TC_PROD_006 | Execution notes say an Add to Cart error occurred for one product, but do not identify the product or exact behaviour | Not created | Retest first; do not log as a confirmed bug yet |

## POT-002 – Jira investigation task content (copy when ready)

**Issue type:** Task (the current Jira create menu did not offer a Bug issue type)

**Summary:**

`[INVESTIGATION] POT-002 – Verify Add to Cart behaviour for affected product`

**Description:**

### Objective
Re-test the Add to Cart behaviour noted in the existing SauceDemo execution record and identify the product and actual application response.

### Related test case
TC_PROD_006

### Preconditions
- User is logged in to SauceDemo.
- User is on the Products inventory page.

### Steps to reproduce
1. Review the original execution evidence to identify the product, if possible.
2. Locate that product on the Products page.
3. Click its Add to Cart button once.
4. Record the button label after clicking.
5. Record whether the cart badge updates.
6. Open the cart and verify whether the correct product appears.
7. Capture screenshots showing the product, button state and cart contents.

### Expected result
The selected product should be added to the cart, the button should change to Remove, and the cart badge should reflect the updated item count.

### Previously reported result
The supplied execution register contains the note “Error in one product” but does not identify the product or describe the exact observed behaviour.

### Required action
- Identify the affected product.
- Repeat the test and record the exact actual result.
- Capture fresh evidence.
- Update the existing defect register.
- If the issue is reproducible and differs from the expected result, raise a confirmed defect with an appropriate severity and priority.

**Labels:** `saucedemo`, `investigation`, `retest` (add as three separate labels).

**Priority:** Medium initially; reassess after impact is understood.

## Jira workflow and evidence rules

1. Use Task for investigation records while the current Jira space does not offer a Bug issue type.
2. Prefix investigation summaries with `[INVESTIGATION]`.
3. Keep each label as a separate label; Jira labels cannot contain spaces.
4. Do not assign severity or final priority until impact and reproducibility are understood.
5. Attach fresh screenshots to the relevant Jira issue. Do not use old or unrelated screenshots as proof of a retest.
6. Update this document and the Excel register with the actual Jira key after creating an issue.
7. Only mark an investigation Done after the retest, evidence capture and register update are complete.

## Evidence checklist

- [ ] Fresh screenshot of the relevant page before the action
- [ ] Screenshot of the observed result
- [ ] Exact actual-result text recorded
- [ ] Product/account/test data recorded where relevant (never include real passwords or secrets)
- [ ] Jira issue key added to the Excel register
- [ ] Retest outcome and final disposition documented
