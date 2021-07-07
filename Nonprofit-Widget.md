During or after the checkout process, the nonprofit widget allows the customer to choose a nonprofit from a set of nonprofits pre-curated by the brand, which can be tailored to be local to the customer’s location using a location identifier. The nonprofit widget has two states: (a) nonprofit favoriting, on a customer's first order, and (b) repeat ordering, where a customer’s favorite nonprofit is preselected, and the customer can change to an alternative, if they so choose. 

As an optional gamification feature, brands can let customers contribute their own money (i.e., “match” the brand’s donation) when they’ve achieved a certain amount of progress in order to reach goals faster.

## Constructor options: 
* **[[base widget options]](https://github.com/vivekah/beam_web_documentation/wiki/Widgets#to-initialize-a-widget)**
* **userDidMatchCallback** (function) - This callback function takes two arguments; matched (Whether or not the user matched donation) and amount (The donation amount matched. Defaults to zero if matched value is false)
* **selectedNonprofitCallback** (function): This is a callback function called after a nonprofit is selected. This callback method takes the newly selected nonprofit and store as arguments. This is where transactions should be posted. [Transaction Processing](https://github.com/vivekah/beam_web_documentation/wiki/Transaction-Processing)
* **isPreCheckout** (bool) - This tells nonprofit widget whether or not it’s embedded on a page before the checkout page(pre-checkout). Defaults to false.
Note: If isPreCheckout is set to true and the requested data for rendering has last_nonprofit set to null, then nothing will be displayed.  

###### Theme config options
* **tileBorderRadius** (string) - This sets the border radius of the nonprofit tile. Defaults to `"10px"`.
* **tileBackgroundColor** (string) - This sets the background colour of the nonprofit tile. Specifying this value will remove nonprofit image.
* **tileTextColor** (string) - This sets the text colour of the nonprofit tile. Defaults to `"#fff"`.
* **tileCauseFontSize** (string) - This sets the font size of the nonprofit cause text found at the top left corner of the tile. Defaults to `"x-small"`.
* **tileNameFontSize** (string) - This sets the font size of the nonprofit name text. Defaults to `"medium"`.
* **tileDescriptionFontSize** (string) - This sets the font size of the nonprofit impact description text. Defaults to `"small"`.
* **tilePercentageFontSize** (string) - This sets the font size of the impact percentage text of nonprofit. Defaults to `"medium"`.
* **selectedTileBackgroundColor** (string) - This sets background color of the selected nonprofit tile (Favorited view). Specifying this value will remove selected nonprofit image.
* **selectedTileDescriptionFontSize** (string) - This sets the font size of the goal description text of the selected nonprofit tile. Defaults to `"0.95em"`.
* **selectedTileTextColor** (string) - This sets the text color of the selected nonprofit tile texts. Defaults to `"#fff"`.

###### Theme config options (Minimal UI specific)
* **headerTextPadding** (string) - This sets the padding around the header text of the nonprofit widget. Defaults to `"10px 0"`.
* **headerTextBorder** (string) - This sets the border style of the header text of the nonprofit widget.
* **headerTextMargin** (string) - This sets the margin around the header text of the nonprofit widget.
* **HeaderText** (string) - This sets the header text of the nonprofit widget (can style with html/css).
* **tileBorderThickness** (string) - This sets the border thickness selected nonprofit card. Defaults to `"1px"`.
* **tileBorderColor** (string) - This sets the border color of the selected nonprofit card. Defaults to `"#000"`.
* **poweredByPadding** (string) - This sets the padding at the top-right of the `Powered By Beam` text found at the top right corner of the selected nonprofit card. Defaults to `"15px"`.


## Render method argument (object):
### Required field:
* cartTotal (decimal, max decimal places 2) - The cart-level spend of the transaction

### Optional fields:
* store (string) - The ID of a store whose list of nonprofits to fetch
* user (string) - The Beam-specific ID of a user or email of customer whose impact and last supported nonprofit to fetch
* postalCode (string, max length 10) - The ZIP or postal code of the user, ignored if store is given
* countryCode (string, max length 2) - The ISO country code of the given postal code, defaults to "US", ignored if store is given or if **postalCode** is not given
* showCommunityImpact (bool) - If true, progress bars will show the community impact instead of personal impact. 
* lastNonprofitID (Int) - If not null, renders the widget with a nonprofit already selected

## Widget properties
* transactionData (object) - Transaction data emitted by the widget. This is posted to transaction endpoint to complete checkout flow.
  - user - Beam specific user ID (optional if valid user info (Beam specific ID or email of customer) wasn’t provided as at the of rendering widget)
  - nonprofit - Selected nonprofit (optional if nonprofit isn’t selected)
  - store - Store ID (not optional)
  - cart_total - Cart total (not optional)
  - user_did_match - Whether or not user matched donation (true or false)
  - user_match_amount - Amount matched (optional. Shows only when user_did_match is true)
* isNewUser (bool) - Whether or not a user is new (never made a donation before) or repeat (made at least one donation before) customer

## Available Themes 
* default-nonprofit
* minimal-ui-nonprofit (forceMobileView must be true)

### Theme Configs for theme 'default-nonprofit'
* noWrap (bool) - Will show all nonprofits in horizontal line. Default is false and shows two nonprofits on top of two nonprofits
* tileBorderRadius (String) -  Gives corner radius to the nonprofit cards (i.e. "0" means no corner radius)

## Example 

     <script src="https://[domain]/static/core/js/widgets.js"></script>
     <script>
            let widget = new beamApps.NonprofitWidget({
                widgetId: "3e58b83d075e486eb3980cfa27d6bce5",
                themeConfig: {
                    id: "default-nonprofit",
                    textColor: "#000000",
                    fontFamily: "inherit",
                    gradientColors: ["#F05F65"],
                    progressBarColors: [
                      { color: "#F05F65", offset: "100%" }
                    ]
                }
                userDidMatchCallback: (matched, amount) => {
                    // callback logic here
                }
            });


            // initial call to render
            widget.render({
                    store: storeId,
                    user: userId,
                    postalCode: postalCode,
                    countryCode: countryCode,
                    cartTotal: total
                });

            // any change in widget argos requires a render call
            // pass data to backend for posting transaction details to Beam RESTful API
            document.getElementById("make-payment").addEventListener("click", () => {
               // get transaction details
               let data = widget.transactionData;
               // persist data for later posting 
            });
    </script>


## Example Screenshots
**Minimal UI**
![Minimal UI Screenshot](https://beam-documentation-screenshots.s3-us-west-2.amazonaws.com/Screen+Shot+2020-10-27+at+2.52.57+PM.png)
![Minimal UI with customizations screenshot](https://beam-documentation-screenshots.s3.us-west-2.amazonaws.com/Rainbo+Mushrooms+selection.gif)

**Default UI with customizations**
![Default UI with customizations screenshot](https://beam-documentation-screenshots.s3.us-west-2.amazonaws.com/Screen+Shot+2021-07-07+at+1.01.46+PM.png)
![Default UI with customizations screenshot](https://beam-documentation-screenshots.s3-us-west-2.amazonaws.com/Screen+Shot+2020-10-27+at+3.05.02+PM.png)