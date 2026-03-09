# Requirements and Scope

## Preconditions
- User is authorized
- OLX "Create Listing" page is opened

## In Scope
- Validation of required and optional fields
- Field dependencies and UI behavior
- Preview and Publish actions
- End-to-end flow behavior

## Out of Scope
- Payment flows
- Admin panel / moderation back-office
- Performance and load testing
- Security / penetration testing

## Observed Requirements
- Title is required
- Title minimum length is 16 meaningful characters
- Title maximum length is 70 characters
- Description minimum length is 40 characters
- Maximum number of uploaded photos is 8
- Location is expected to be selected from suggestions
- Some additional fields depend on category and selling option
- Category selection loads dynamic category-specific parameters from backend
- Category response includes constraints such as available parameters and maximum number of photos
- Location suggestions are loaded dynamically after user input reaches a threshold
- Publish is blocked on frontend when required fields are invalid
- Some location behavior depends on selected category
- Preview / publish flow relies on client-server interaction, not only local UI rendering