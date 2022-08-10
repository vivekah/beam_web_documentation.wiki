# API Transaction Processing
> base url prod.sdk.beamimpact.com  
> Authorization Header: Authorization: Api-Key <chain_api_key>  
> **NB:** The API Key should be in the form <prefix>.<hashed_key>, not be revoked, and be associated with a Chain that is not marked as deleted. Any attempt to access the endpoint with an (even un-revoked) API Key associated with a Chain that has been deleted or a revoked API Key will result in an HTTP 403 Permission Denied error.


## Post Transaction

      window
      .fetch("staging.sdk.beamimpact.com/api/v1/transaction/", {
          method: "POST",
          headers: {
            "Content-Type": contentType,
            "Authorization": "Api-Key YourPublicKey.YourPrivateKey",
          },
          body: JSON.stringify({
            cart_total: cartTotal,
            user_details: {email: "REPLACE_WITH_TEST_EMAIL@yourcompany.com"}
            default_to_last_nonprofit: false,
            store: storeID
            nonprofit: nonprofitID
          }),
      })
        .then(async (response) => {
          if (response.ok) {
              // Show Impact Overview Widget     
          }
        }

## Updating a Transaction (i.e. changing cart total) 
PATCH https://staging.sdk.beamimpact.com/api/v1/transaction/update/

    Updates a given transaction with the data provided.

    Requires parameters:

    transaction (int) - The ID of the transaction to update
    Takes optional parameters:

    cart_total (decimal, max decimal places 2) - The cart-level spend of the transaction
    user_match_amount (decimal, max decimal places 2) - The amount the user chose to match, only valid if the user originally chose to match for this transaction
    redeemed_today (boolean, defaults to False) - A boolean denoting whether the transaction's redeemed_at should be set to now, True value only valid if redeemed_at not given and this transaction has a selected nonprofit
    redeemed_at (string-datetime, format YYYY-MM-DDThh:mm[:ss[.uuuuuu]]) - The date and time the redemption took place, only valid if redeemed_today is False and this transaction has a selected nonprofit
    postal_code (string, max length 10) - The ZIP or postal code of the transaction
    country_code (string, max length 2) - The ISO country code of the given postal code, defaults to "US" if postal_code given
    Returns:

    status 200 OK

    "Transaction successfully updated."


## Cancelling a Transaction 

PATCH /transaction/cancel/
      Cancels a given transaction and removes the associated donation, does not currently update a user's last_nonprofit.

      Requires parameters:

      transaction (int) - The ID of the transaction to cancel
      Returns:

      status 200 OK

      "Transaction successfully canceled."


# Javascript Transaction Processing 
> base url ppc.sdk.beamimpact.com  
> Authentication Header: X-WIDGET-ID (Use widget ID as value for this HTTP header)

## Register a Transaction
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


## Example
      The Brand site should have a way of posting transactionData property to the RESTful API POST /transaction/ endpoint after a successful 
      checkout of purchased products or services. These details can be persisted and retrieved for posting after a successful checkout. 

     def post_transaction(self, request):
         data = json.loads(request.body)
         //add user email to transaction data if present
         if self.current_user:
             data['email'] = self.current_user.email
        token = request.GET.get('token', None)
        response = requests.post('https://[domain]/api/v1/nonprofits/transaction/', json=data, headers={'Authorization': self.get_api_key()})
        if response.status_code == 200:
             return JsonResponse(response.json())
        return HttpResponse(status=response.status_code)

## Updating or Redeeming a Transaction
PATCH: [base url]api/v1/nonprofits/transaction/redeem/

### Request Body(JSON): 
**Required fields:**
* transaction (int) - The ID of the transaction whose donation to redeem
* nonprofit (int) - The ID of the nonprofit the user selected to support with this transaction
**Optional fields:**
* nonprofit_position (non-negative int) - The zero-indexed position of the selected nonprofit in the list given to the user
* promo (int) - The ID of a promo to apply to this purchase, must be valid for the given nonprofit and timestamp
* user_did_match (boolean, defaults to False) - A boolean denoting whether or not the user chose to match the chain's donation to the nonprofit
* user_match_amount (decimal, max decimal places 2, defaults to 0.00) - The amount the user chose to match, ignored if user_did_match is False, required if user_did_match is True


## Error Codes on Transaction APIs

* 401 - Authorization Invalid
* 400 - Object not found - Invalid request data
* 500 - Server error


