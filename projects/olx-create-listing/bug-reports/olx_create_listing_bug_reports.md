# OLX Create Listing — Bug Reports

## BUG-01

**Title:** Title character counter is inconsistent with validation logic when spaces are entered

**Environment:**  
- Windows 10 21H2 (OS Build 19044.6691)  
- Google Chrome 145.0.7632.160 (Official Build, 64-bit)

**Preconditions:**  
- User is logged in  
- OLX “Create Listing” page is opened

**Steps to Reproduce:**  
1. Open the title field.  
2. Enter only spaces into the field.  
3. Observe the character counter and validation message.  
4. Add meaningful characters after spaces.

**Actual Result:**  
- Spaces increase the character counter  
- Spaces are not counted by validation as meaningful characters  
- The field may show a short-title validation message while the counter already shows a higher total number of entered characters

**Expected Result:**  
- Character counter behavior and validation logic should be consistent  
- If spaces are ignored for validation, this should be clearly reflected in the counter or explained to the user

**Severity:** Minor  
**Priority:** Medium

## BUG-02

**Title:** Title field may appear valid even when entered length exceeds 70 characters

**Environment:**  
- Windows 10 21H2 (OS Build 19044.6691)  
- Google Chrome 145.0.7632.160 (Official Build, 64-bit)

**Preconditions:**  
- User is logged in  
- OLX “Create Listing” page is opened

**Steps to Reproduce:**  
1. Enter 16 meaningful characters into the title field.  
2. Add spaces after the valid title until the total counter exceeds 70 characters.  
3. Move focus out of the field.

**Actual Result:**  
- The field may appear valid even though the displayed counter exceeds the maximum allowed length  
- Example: the counter may display 86/70 while the field still appears valid

**Expected Result:**  
- The field must remain invalid while the total entered title length exceeds 70 characters  
- A validation error for maximum length must be displayed

**Severity:** Major  
**Priority:** High

## BUG-03

**Title:** Unsupported file upload returns HTTP 500 and leaves photo slot in infinite loading state

**Environment:**  
- Windows 10 21H2 (OS Build 19044.6691)  
- Google Chrome 145.0.7632.160 (Official Build, 64-bit)

**Preconditions:**  
- User is logged in  
- OLX “Create Listing” page is opened

**Steps to Reproduce:**  
1. Click **Add photo**.  
2. Select an unsupported file type, for example `.pdf` or `.txt`.  
3. Observe upload behavior.

**Actual Result:**  
- The unsupported file is not uploaded successfully  
- The interface shows endless loading instead of a clear rejection message
- backend returns HTTP 500
- invalid file is not shown in preview and created order
- returning back from perview to form keeps the broken loading state

**Expected Result:**  
- Unsupported file types must be rejected immediately  
- A clear validation message must be displayed  
- The upload process must not remain in an infinite loading state

**Severity:** Major  
**Priority:** High

## BUG-04

**Title:** Location field accepts arbitrary input and may be replaced by default location in preview and created order

**Environment:**  
- Windows 10 21H2 (OS Build 19044.6691)  
- Google Chrome 145.0.7632.160 (Official Build, 64-bit)

**Preconditions:**  
- User is logged in  
- OLX “Create Listing” page is opened

**Steps to Reproduce:**  
1. Enter an arbitrary non-existing value into the location field, for example `Ламборгіні`.  
2. Do not select any value from suggestions.  
3. Fill all other required fields with valid data.  
4. Click **Publish**.

**Actual Result:**  
- The manually entered arbitrary value is accepted as a valid location  
- Publishing is not blocked
- preview and created order may show default location instead of user-entered value 

**Expected Result:**  
- The location field must accept only values selected from suggestions  
- Arbitrary manual input must be rejected with a validation error

**Severity:** Major  
**Priority:** High

## BUG-05

**Title:** Category selection modal shows too few visible results and is hard to use on desktop

**Environment:**  
- Windows 10 21H2 (OS Build 19044.6691)  
- Google Chrome 145.0.7632.160 (Official Build, 64-bit)  
- Screen resolution: 1920x1080  
- Browser zoom: 100%

**Preconditions:**  
- User is logged in  
- OLX “Create Listing” page is opened

**Steps to Reproduce:**  
1. Open category selection.  
2. Enter any search query in the category search field.  
3. Observe the visible result area in the modal.

**Actual Result:**  
- The result area is too small on desktop  
- Only about one visible category item may be shown at a time  
- Browsing and selecting categories becomes inconvenient

**Expected Result:**  
- The category selection modal should display a usable amount of search results on desktop resolution  
- Category browsing should not require excessive scrolling in a very small result area

**Severity:** Minor  
**Priority:** Medium