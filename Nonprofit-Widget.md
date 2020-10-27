## Constructor options: 
* **[[base widget options]](https://github.com/vivekah/beam_web_documentation/wiki/Widgets#to-initialize-a-widget)**
* **userDidMatchCallback** (function) - This callback function takes two arguments; matched (Whether or not the user matched donation) and amount (The donation amount matched. Defaults to zero if matched value is false)
selectedNonprofitCallback (function): This is a callback function called after a nonprofit is selected. This callback method takes the newly selected nonprofit and store as arguments. This is a perfect place to use one click feature. Posting and cancellation of transactions now support widget ID authentication. To post or cancel transactions in the frontend, you can use the function.
* **isPreCheckout** (bool) - This tells nonprofit widget whether or not it’s embedded on a page before the checkout page(pre-checkout). Defaults to false.
Note: If isPreCheckout is set to true and the requested data for rendering has last_nonprofit set to null, then nothing will be displayed.  

## Render method argument (object):
### Required field:
* cart_total (decimal, max decimal places 2) - The cart-level spend of the transaction

### Optional fields:
* store (string) - The ID of a store whose list of nonprofits to fetch
* user (string) - The Beam-specific ID of a user or email of customer whose impact and last supported nonprofit to fetch
* postal_code (string, max length 10) - The ZIP or postal code of the user, ignored if store is given
* country_code (string, max length 2) - The ISO country code of the given postal code, defaults to "US", ignored if store is given or if * postal_code is not given

## Widget properties
* transactionData (object) - Transaction data emitted by the widget.
* user - Beam specific user ID (optional if valid user info (Beam specific ID or email of customer) wasn’t provided as at the of rendering widget)
* nonprofit - Selected nonprofit (optional if nonprofit isn’t selected)
* store - Store ID (not optional)
* user_did_match - Whether or not user matched donation (true or false)
* user_match_amount - Amount matched (optional. Shows only when user_did_match is true)
* isNewUser (bool) - Whether or not a user is new (never made a donation before) or repeat (made at least one donation before) customer

## Example 

     <script src="https://[domain]/static/core/js/widgets.js"></script>
     <script>
            let widget = new beamApps.NonprofitWidget({
                widgetId: "3e58b83d075e486eb3980cfa27d6bce5",
                userDidMatchCallback: (matched, amount) => {
                    // callback logic here
                }
            });

            // get widget render arguments
            function getArgs() {
                let storeId = document.getElementById("store-id");
                let userId = document.getElementById("user-id");
                let postalCode = document.getElementById("postal-code");
                let countryCode = document.getElementById("country-code");
                let total = parseFloat(document.getElementById("cart-total"));
    
                return {
                    store: storeId,
                    user: userId,
                    postalCode: postalCode,
                    countryCode: countryCode,
                    cartTotal: total
                }
            }
           
            // initial call to render
            widget.render(getArgs());

            // any change in widget argos requires a render call
            document.getElementById("add-product-button").addEventListener("click", () =>     {
                // logic to add a product
                widget.render(getArgs());
            });

            // pass data to backend for posting transaction details to beam RESTful API
            document.getElementById("make-payment").addEventListener("click", () => {
               // get transaction details
               let data = widget.transactionData;
               // persist data for later posting 
            });
    </script>



