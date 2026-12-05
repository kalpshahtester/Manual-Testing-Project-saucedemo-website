# SauceDemo — Manual E-commerce Website Testing

**Independent Manual QA practice project** · Functional testing · Negative scenarios · Test design · Defect reporting

**Application under test:** [SauceDemo](https://www.saucedemo.com/) (public training site). This is portfolio work and **not** a client engagement or employment at Sauce Labs.

## Project snapshot

| Documented measure | Project record |
| --- | ---: |
| Test scenarios | 47 |
| Test cases | 62+ |
| Execution records | 282 (matrix across six demo accounts) |
| Recorded findings | 7 |

These are project-document figures, not a claim of full production coverage. The **severity and reproducibility of each finding** should be evaluated in the defect workbook. Several SauceDemo demo users deliberately exhibit faults; those expected training behaviors must not automatically be classified as critical production defects.

## What was tested?

- Login with normal, locked-out and special demo accounts.
- Product browsing, inventory details and sorting.
- Shopping-cart changes and cart state.
- Checkout form validation and order flow.
- Positive and negative inputs, UI consistency and regression observations.

## Open the original test evidence

| QA deliverable | File |
| --- | --- |
| Test plan | [TEST PLAN – SAUCEDEMO WEBSITE.docx](./01_Test_Plan/TEST%20PLAN%20%E2%80%93%20SAUCEDEMO%20WEBSITE.docx) |
| High-level requirements | [HLR – SAUCEDEMO WEBSITE.docx](./02_High_Level_Requirements/HLR%20-%20SAUCEDEMO%20WEBSITE.docx) |
| Test scenarios | [TEST SCENARIOS – SAUCEDEMO WEBSITE.xlsx](./03_Test_Scenarios/TEST%20SCENARIOS%20%E2%80%93%20SAUCEDEMO%20WEBSITE.xlsx) |
| Detailed test cases | [TEST CASE – SAUCEDEMO WEBSITE.xlsx](./04_Test_Cases/TEST%20CASE%20%E2%80%93%20SAUCEDEMO%20WEBSITE.xlsx) |
| Execution summary (Excel) | [TEST SUMMARY REPORT.xlsx](./05_Execution_Results/TEST%20SUMMARY%20REPORT%20-%20SAUCEDEMO%20WEBSITE.xlsx) |
| Bug report | [Bug Report.xlsx](./06_Bug_Report/Bug%20Report%20-%20SAUCEDEMO%20WEBSITE.xlsx) |
| Requirements traceability | [RTM.xlsx](./07_RTM/RTM%20-%20SAUDEMO%20WEBSITE.xlsx) |
| Final summary (Word) | [TEST SUMMARY REPORT.docx](./08_Final_Summary/TEST%20SUMMARY%20REPORT%20-%20SAUCEDEMO%20WEBSITE.docx) |

## Demonstrated test design approach

1. Analyze application behavior and documented testing requirements.
2. Create test scenarios and positive / negative cases.
3. Execute against the six provided demo account variants.
4. Record status, expected result and actual result with supporting evidence.
5. Log findings with reproduction steps, context, severity and priority.
6. Check traceability and summarize execution outcomes.

**Sample focus:** The `problem_user` account can display unexpected product images. Compare the observed result with a normal account before recording a reproducible product-image finding.

## Tools and limitations

Tools: Microsoft Excel, Microsoft Word, browser DevTools and screenshot capture.

- Manual testing only; no automated code or continuous test runner is included in this repository.
- The test suite reflects an educational snapshot. The demo application's behavior may change.
- `282 execution records` does not mean 282 unique test cases.
- A coverage percentage is not asserted without independently verifying the defined requirement set.
- Special demo-user defects may be deliberately seeded by the application's authors.

**Prepared by:** Kalp Shah · Manual QA Tester

[Read the portfolio case study](https://kalpshahtester.github.io/projects/saucedemo.html) · [Portfolio homepage](https://kalpshahtester.github.io/)
