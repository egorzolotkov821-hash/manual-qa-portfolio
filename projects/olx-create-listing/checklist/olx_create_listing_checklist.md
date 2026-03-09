# OLX Create Listing — Checklist

## Block 1. Title and Category

### Title
- [ ] Verify validation of empty title field
- [ ] Verify validation of title containing only spaces
- [ ] Verify minimum title length: 15 meaningful characters
- [ ] Verify minimum title length: 16 meaningful characters
- [ ] Verify maximum title length: 70 characters
- [ ] Verify behavior when entering more than 70 characters
- [ ] Verify paste of long text into title field
- [ ] Verify validation when more than 3 special symbols are entered consecutively
- [ ] Verify title containing only special symbols
- [ ] Verify title containing only digits
- [ ] Verify title containing only letters
- [ ] Verify title containing Unicode / emoji / non-Latin characters
- [ ] Verify validation message when multiple rules are violated at the same time
- [ ] Verify validation after clearing a previously valid title
- [ ] Verify consistency between character counter and validation logic

### Category
- [ ] Verify category is required
- [ ] Verify category search by keyword
- [ ] Verify category search results are displayed correctly
- [ ] Verify scroll behavior and usability of category selection list
- [ ] Verify form updates correctly after category selection
- [ ] Verify behavior when category is changed after title is entered
- [ ] Verify behavior when categories are selected in quick succession
- [ ] Verify dependent fields are updated correctly after repeated category selection

## Block 2. Photo Upload

- [ ] Verify maximum number of uploaded photos is 8
- [ ] Verify single photo upload
- [ ] Verify multiple photo upload in one action
- [ ] Verify behavior when uploading more than 8 photos at once
- [ ] Verify the cover photo is assigned correctly
- [ ] Verify photo order can be changed via drag-and-drop
- [ ] Verify uploaded photo can be deleted
- [ ] Verify the same photo can be uploaded more than once
- [ ] Verify supported file formats are accepted (.jpg, .jpeg, .png)
- [ ] Verify unsupported file formats are handled correctly
- [ ] Verify upload size restriction message is shown according to tooltip (up to 5 MB)
- [ ] Verify loading indicator is shown during upload
- [ ] Verify behavior when upload fails
- [ ] Verify photo rotation works correctly
- [ ] Verify uploaded photos are reset after category change

## Block 3. Description

- [ ] Verify validation of empty description field
- [ ] Verify validation of description containing only spaces
- [ ] Verify minimum description length: 39 meaningful characters
- [ ] Verify minimum description length: 40 meaningful characters
- [ ] Verify minimum description length: 41 meaningful characters
- [ ] Verify maximum description length: 9000 characters
- [ ] Verify behavior when entering more than 9000 characters
- [ ] Verify paste of long text into description field
- [ ] Verify links are rejected in description
- [ ] Verify phone numbers are accepted in description
- [ ] Verify emoji are accepted in description
- [ ] Verify validation when more than 3 special symbols are entered consecutively
- [ ] Verify validation is triggered on input
- [ ] Verify error message is cleared after valid input
- [ ] Verify consistency between character counter and validation logic

### Block 4. Auto-renew

- [ ] Verify auto-renew toggle can be enabled
- [ ] Verify auto-renew toggle can be disabled
- [ ] Verify toggle state is preserved after validation errors on the form
- [ ] Verify auto-renew does not make any other field required
- [ ] Verify helper text changes correctly depending on toggle state

## Block 5. Location

- [ ] Verify location field is required
- [ ] Verify helper text instructs the user to select a city from suggestions
- [ ] Verify existing city can be selected from suggestions
- [ ] Verify form cannot be published when typed city is not selected from suggestions
- [ ] Verify behavior for non-existing city name
- [ ] Verify behavior for numeric input in location field
- [ ] Verify behavior for special characters in location field
- [ ] Verify manually entered arbitrary text is not accepted as a valid location
- [ ] Verify selected location can be cleared and replaced
- [ ] Verify validation message for empty location

## Block 6. Contact Details

- [ ] Verify contact name field is required
- [ ] Verify validation of empty contact name
- [ ] Verify contact name can be changed if multiple profiles are available
- [ ] Verify email field is prefilled and read-only
- [ ] Verify phone field accepts valid phone number
- [ ] Verify invalid phone number format is handled correctly
- [ ] Verify contact details remain unchanged after validation errors on other fields

## Block 7. Preview and Publish

- [ ] Verify Preview button behavior when required fields are empty
- [ ] Verify Publish button behavior when required fields are empty
- [ ] Verify page scrolls to the first invalid field on submit
- [ ] Verify validation messages are shown for all invalid required fields
- [ ] Verify Preview is available only for valid form
- [ ] Verify Publish succeeds when all required fields are valid
- [ ] Verify double click on Publish does not create duplicate submission

## Block 8. Api

- [ ] Verify category-specific location validation behavior is consistent
- [ ] Verify preview displays the same location that was entered/selected by the user
- [ ] Verify unsupported file upload does not leave UI in endless loading state after server-side failure

## Block 9. End-to-End

- [ ] Verify successful listing creation with all required valid data
- [ ] Verify successful listing creation with valid title, valid description, valid location, valid contact details, and no photos
- [ ] Verify successful listing creation with valid data and 1 photo
- [ ] Verify successful listing creation with valid data and 8 photos
- [ ] Verify successful listing creation with selling option "Sell" and valid price
- [ ] Verify form cannot be published with invalid title
- [ ] Verify form cannot be published with invalid description
- [ ] Verify form cannot be published with empty required location
- [ ] Verify form cannot be published with invalid manually entered location
- [ ] Verify form state after category change with previously entered title, description, and photos
- [ ] Verify Preview is unavailable or blocked when required fields are invalid
- [ ] Verify Publish does not create duplicate listing on double click