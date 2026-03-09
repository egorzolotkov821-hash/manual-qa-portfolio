# OLX Create Listing — Test Cases

## TC-01

**Title:** Successful listing creation with all required valid data

**Preconditions:**  
- User is logged in  
- OLX “Create Listing” page is opened

**Environment:**  
- Windows 10 21H2 (OS Build 19044.6691)  
- Google Chrome 145.0.7632.160 (Official Build, 64-bit)

**Steps:**  
1. Enter a valid title with at least 16 meaningful characters.  
2. Select a valid category.  
3. Enter a valid description with at least 40 meaningful characters.  
4. Leave Auto-renew in any valid state.  
5. Select a valid location from suggestions.  
6. Verify contact details are filled correctly.  
7. Click **Publish**.

**Expected Result:**  
- The listing is created successfully  
- The user is redirected to the next valid page/state of the publishing flow  
- The listing is accepted for publication or moderation without validation errors

## TC-02

**Title:** Preview is blocked when required fields are invalid

**Preconditions:**  
- User is logged in  
- OLX “Create Listing” page is opened

**Environment:**  
- Windows 10 21H2 (OS Build 19044.6691)  
- Google Chrome 145.0.7632.160 (Official Build, 64-bit)

**Steps:**  
1. Leave the title field empty.  
2. Leave the description field empty.  
3. Leave the location field empty.  
4. Click **Preview**.

**Expected Result:**  
- Preview is not opened  
- The page scrolls to the first invalid required field  
- Validation messages are displayed for empty required fields  
- The listing is not previewed or created

## TC-03

**Title:** Listing creation attempt with invalid or empty required fields

**Preconditions:**  
- User is logged in  
- OLX “Create Listing” page is opened

**Environment:**  
- Windows 10 21H2 (OS Build 19044.6691)  
- Google Chrome 145.0.7632.160 (Official Build, 64-bit)

**Steps:**  
1. Enter an invalid title, for example fewer than 16 meaningful characters or spaces only.  
2. Select a valid category.  
3. Enter an invalid description, for example fewer than 40 meaningful characters.  
4. Enter an invalid or non-selected location.  
5. Click **Publish**.

**Expected Result:**  
- The listing is not created  
- Validation errors are displayed for all invalid required fields  
- The page scrolls to the first invalid field  
- Entered data remains on the page except for fields reset by built-in form logic

## TC-04

**Title:** Title is accepted with 16 meaningful characters

**Preconditions:**  
- User is logged in  
- OLX “Create Listing” page is opened

**Environment:**  
- Windows 10 21H2 (OS Build 19044.6691)  
- Google Chrome 145.0.7632.160 (Official Build, 64-bit)

**Steps:**  
1. Enter a title containing exactly 16 meaningful characters.  
2. Move focus out of the title field.

**Expected Result:**  
- The title field is accepted as valid  
- No validation error is displayed for the title field

## TC-05

**Title:** Title containing only spaces is rejected

**Preconditions:**  
- User is logged in  
- OLX “Create Listing” page is opened

**Environment:**  
- Windows 10 21H2 (OS Build 19044.6691)  
- Google Chrome 145.0.7632.160 (Official Build, 64-bit)

**Steps:**  
1. Enter only spaces into the title field.  
2. Move focus out of the title field.

**Expected Result:**  
- The title field is marked as invalid  
- A validation error is displayed  
- The title is not accepted as filled

## TC-06

**Title:** Title longer than 70 characters is rejected

**Preconditions:**  
- User is logged in  
- OLX “Create Listing” page is opened

**Environment:**  
- Windows 10 21H2 (OS Build 19044.6691)  
- Google Chrome 145.0.7632.160 (Official Build, 64-bit)

**Steps:**  
1. Enter a title longer than 70 characters.  
2. Move focus out of the title field.

**Expected Result:**  
- The title field is marked as invalid  
- A validation error about maximum length is displayed  
- The title is not accepted until its length is reduced to 70 characters or fewer

## TC-07

**Title:** User can upload up to 8 supported images

**Preconditions:**  
- User is logged in  
- OLX “Create Listing” page is opened

**Environment:**  
- Windows 10 21H2 (OS Build 19044.6691)  
- Google Chrome 145.0.7632.160 (Official Build, 64-bit)

**Steps:**  
1. Click **Add photo**.  
2. Select 8 valid image files in supported format.  
3. Wait until all images are uploaded.

**Expected Result:**  
- All 8 images are uploaded successfully  
- All uploaded images are displayed in the photo section  
- The user can reorder or remove uploaded images

## TC-08

**Title:** Unsupported file type is not accepted in photo upload

**Preconditions:**  
- User is logged in  
- OLX “Create Listing” page is opened

**Environment:**  
- Windows 10 21H2 (OS Build 19044.6691)  
- Google Chrome 145.0.7632.160 (Official Build, 64-bit)

**Steps:**  
1. Click **Add photo**.  
2. Select an unsupported file type, for example `.pdf` or `.txt`.

**Expected Result:**  
- The file is not uploaded  
- A clear validation error or rejection message is displayed  
- The page remains responsive

## TC-09

**Title:** Description is accepted with 40 meaningful characters

**Preconditions:**  
- User is logged in  
- OLX “Create Listing” page is opened

**Environment:**  
- Windows 10 21H2 (OS Build 19044.6691)  
- Google Chrome 145.0.7632.160 (Official Build, 64-bit)

**Steps:**  
1. Enter a description containing exactly 40 meaningful characters.  
2. Move focus out of the description field.

**Expected Result:**  
- The description field is accepted as valid  
- No validation error is displayed for the description field

## TC-10

**Title:** Location must be selected from suggestions before publishing

**Preconditions:**  
- User is logged in  
- OLX “Create Listing” page is opened

**Environment:**  
- Windows 10 21H2 (OS Build 19044.6691)  
- Google Chrome 145.0.7632.160 (Official Build, 64-bit)

**Steps:**  
1. Enter a location manually without selecting a value from suggestions.  
2. Fill all other required fields with valid data.  
3. Click **Publish**.

**Expected Result:**  
- The listing is not created  
- The location field is marked as invalid  
- A validation error is displayed for the location field  
- Publishing is blocked until a valid suggested location is selected