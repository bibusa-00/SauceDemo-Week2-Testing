# SauceDemo Manual Testing — Week 2

## Project Overview

This repository contains my Week 2 manual testing project for the SauceDemo web application. It focuses on bug reporting, regression testing, retesting reported defects, and documenting test results.

## Objectives

- Document six reported bugs.
- Assign severity and priority with justifications.
- Prepare a regression testing checklist.
- Record regression test execution results.
- Retest previously reported defects.
- Maintain screenshots as testing evidence.

## Test Environment

- **Application:** SauceDemo
- **Website:** https://www.saucedemo.com/
- **Testing Type:** Manual Testing and Regression Testing
- **Operating System:** Windows
- **Browser:** Microsoft Edge

## Repository Contents

| File or Folder | Description |
|---|---|
| `Week2_Bug_Tracker.xlsx` | Bug reports, severity, priority, status, evidence references, and retest results |
| `Week2_Regression_Checklist.pdf` | Regression checklist and test execution summary |
| `Evidence.zip` | Screenshots supporting reported bugs |

## Bugs Reported

| Bug ID | Bug Title | Retest Result |
|---|---|---|
| BUG_001 | Incorrect Product Image Displayed | Fail |
| BUG_002 | Checkout Proceeds With Empty Cart | Fail |
| BUG_003 | Unexpected Text in Sauce Labs Backpack Description | Fail |
| BUG_004 | Unexpected Red T-Shirt Product Name | Fail |
| BUG_005 | Zip/Postal Code Accepts Letters and Symbols | Fail |
| BUG_006 | Selected Sort Order Resets After Returning From Product Details | Fail |

## Regression Testing Summary

| Result | Count |
|---|---:|
| Passed | 4 |
| Failed | 6 |
| Blocked | 0 |
| Not Run | 0 |
| **Total** | **10** |

### Passed Checks

- User login
- Adding a product to the cart
- Removing a product from the cart
- Completing checkout with valid information

### Failed Checks

- Product image display
- Backpack description
- Red T-shirt product name
- Sort order persistence
- Empty-cart checkout validation
- Zip/Postal Code validation

## Retesting Results

All six reported issues were retested. All six failed retesting according to the recorded results.

No application code fixes were performed as part of this exercise. The reported bugs remain open with the status **New**.

## Tools Used

- SauceDemo
- Microsoft Edge
- Microsoft Excel
- Microsoft Word
- GitHub

## Conclusion

This task provided practical experience in manual testing, bug documentation, regression testing, and retesting. The recorded results show four passed checks and six failed checks requiring further investigation.
