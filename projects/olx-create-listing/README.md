# OLX Create Listing — Test Project

## Goal
Black-box testing of the OLX web "Create Listing" flow.

## Approach
The page was decomposed into main blocks and smaller UI elements.  
Requirements were derived from observed UI behavior, helper texts, validation messages, field restrictions, and basic client-server behavior observed through browser DevTools. 
Based on this, a checklist, test cases, bug reports, risk analysis, and a final summary were prepared.

## Scope
Covered areas:
- Title and category
- Photo upload
- Description
- Auto-renew toggle
- Location
- Contact details
- Preview and Publish actions
- End-to-end flow
- Basic client-server / network behavior observation

## Artifacts
- [Requirements and Scope](./notes/requirements_and_scope.md)
- [Test Strategy](./test_strategy.md)
- [Risk Analysis](./risk_analysis.md)
- [Client-Server Observations](./client_server_observations.md)
- [Checklist](./checklist/olx_create_listing_checklist.md)
- [Test Cases](./test-cases/olx_create_listing_test_cases.md)
- [Bug Reports](./bug-reports/olx_create_listing_bug_reports.md)
- [Test Summary Report](./test_summary_report.md)

## Final Result
The project resulted in structured test coverage of the main flow, documented defects, and a summarized assessment of key risks and product quality.

## Screenshot
![OLX Create Listing page](./docs/page-full.png)