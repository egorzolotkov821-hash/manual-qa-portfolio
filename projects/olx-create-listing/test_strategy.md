# Test Strategy

## Objective
To evaluate the quality of the OLX "Create Listing" flow and identify validation, usability, and functional issues.

## Test Approach
- Black-box testing
- UI validation
- Functional testing
- End-to-end scenario checks
- Exploratory testing of risky areas
- Basic client-server observation through browser DevTools
- Network-based observation of dynamic form behavior

## Test Design Focus
- Required fields
- Validation rules
- Field dependencies
- Error handling
- Edge cases
- User flow consistency
- frontend vs backend validation behavior
- dynamic data loading
- request-triggering user actions
- preview / publish flow behavior

## Main Technique Used
The page was decomposed into blocks, then into fields and UI elements.  
Observed behavior was used to derive requirements and build test coverage.
After UI decomposition, network activity was observed for key user actions to understand where validation and dynamic updates happen.