# Risk Analysis

## High-Risk Areas
- Title validation inconsistency
- Location validation inconsistency
- Unsupported file handling in photo upload
- Category change resets entered data
- Invalid publish scenarios
- location validation inconsistency across categories
- Preview may use default location instead of user-visible entered value
- Unsupported file upload can trigger backend error and leave UI in broken state
- Dynamic category parameters may create inconsistent behavior if frontend and backend are out of sync
- Publish flow depends on multiple requests and may fail partially

## Why These Areas Matter
- These issues may lead to invalid listings, poor user experience, data loss, or inconsistent form behavior.
- may lead to invalid listings
- may mislead users with false-valid UI state
- may cause broken media upload behavior
- may create inconsistency between what user sees and what system actually processes

## Priority Focus
The highest attention was given to validation logic, field dependencies, and publish-blocking scenarios.