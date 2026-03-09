# Client-Server Observations

## Objective
To observe client-server behavior of the OLX web "Create Listing" flow through browser DevTools and understand how dynamic fields, validation, preview, upload, and publish actions interact with backend-visible requests.

## Method
Network activity was observed in Chrome DevTools during normal user actions without modifying requests or performing intrusive testing.

## Observed Actions
- Title input
- Category selection
- Location input
- Photo upload
- Preview action
- Publish action

## Key Observations

### 1. Category selection
- Category selection triggers backend-visible requests.
- After category selection, category-specific parameters and dependent fields are loaded dynamically.
- The observed response included category-related configuration such as parameters and constraints.
- Changing category triggers new requests and updates the form structure.

### 2. Location behavior
- Location suggestions are loaded dynamically after user input reaches a threshold.
- For existing values, the UI may require selection from suggestions.
- Validation behavior was inconsistent across categories.
- In one observed case, arbitrary manual input was accepted as valid without selecting a value from suggestions.
- In preview, the system could display a default location instead of the value that appeared valid in the UI.
- The same behavior was also observed after listing creation: the final created listing showed the default location instead of the user-entered value.

### 3. Photo upload
- Valid image upload triggers backend-visible requests and results in successful display of the uploaded image in the UI.
- Unsupported file upload also sends a request to the backend.
- In the observed unsupported-file scenario, the backend returned HTTP 500.
- The UI remained in an infinite loading state after the failed upload.
- The invalid file was not shown in preview.
- The invalid file was also not shown in the created listing.
- After returning to the form, the broken upload state remained visible in the UI.

### 4. Preview behavior
- Preview action triggered multiple requests used to build the preview page.
- Observed responses contained listing-related information such as category and other form data.
- This indicates that preview is not only a local UI action and relies on client-server interaction.

### 5. Publish behavior
- When the form was invalid, final publish submission was blocked before the request was sent.
- This suggests that core publish-blocking validation is enforced on the frontend.
- When the form was valid, publish triggered a multi-request flow and the listing was created successfully.

## Validation-Related Findings
- Some validation behavior is enforced on the frontend before final submission.
- Some field behavior depends on backend-loaded data and category-specific logic.
- UI-visible validity does not always guarantee consistency in preview or final behavior.
- Location and upload behavior showed the strongest mismatch between UI state and backend-related behavior.

## Main Findings
- Dynamic category-specific form behavior depends on backend-loaded configuration.
- Location handling is inconsistent and may differ between UI state, preview, and final created listing.
- Unsupported file upload can reach the backend, return a server error, and leave the UI in a broken state, while the invalid file is not displayed in preview or in the created listing.
- Invalid publish is blocked on the frontend, while valid publish triggers a multi-request submission flow.

## Limitations
- No direct backend access was available.
- No API documentation was available.
- Observations were limited to browser-visible network activity.
- No destructive, load, or security testing was performed.
- Requests were not manually modified or replayed.