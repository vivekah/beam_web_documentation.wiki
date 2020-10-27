
## Javascript Transaction Processing 
> base url wprod.sdk.beamimpact.com  
> Authentication Header: X-WIDGET-ID (Use widget ID as value for this HTTP header)

## API Transaction Processing
> base url prod.sdk.beamimpact.com  
> Authorization Header: Authorization: Api-Key <chain_api_key>  
> **NB:** The API Key should be in the form <prefix>.<hashed_key>, not be revoked, and be associated with a Chain that is not marked as deleted. Any attempt to access the endpoint with an (even un-revoked) API Key associated with a Chain that has been deleted or a revoked API Key will result in an HTTP 403 Permission Denied error.

## Endpoint
POST: [base url]api/v1/nonprofits/transaction/  

### Request Body(JSON): 
**Required fields:**
* store (string) - The ID of the store where the transaction took place
* cart_total (decimal, max decimal places 2) - The cart-level spend of the transaction
**Optional fields:**
* user (string, max length 25) - The Beam-specific ID of an existing user who made the transaction
* email (string, email field) - The email address of the user
* nonprofit (int) - The ID of the nonprofit the user selected to support with this transaction
* user_did_match (boolean, defaults to False) - A boolean denoting whether or not the user chose to match the chain's donation to the nonprofit, ignored if nonprofit not given
* user_match_amount (decimal, max decimal places 2, defaults to 0.00) - The amount the user chose to match, ignored if user_did_match is False, required if user_did_match is True, ignored if nonprofit not given

### Response Body(JSON):
* transaction (int) - The ID of the transaction registered
* user (string) - The Beam-specific ID of the new user created, if no user given
