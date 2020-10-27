### Constructor options: 
* **[[base widget options]](https://github.com/vivekah/beam_web_documentation/wiki/Widgets#to-initialize-a-widget)**
* **userDidMatchCallback** (function) - This callback function takes two arguments; matched (Whether or not the user matched donation) and amount (The donation amount matched. Defaults to zero if matched value is false)
selectedNonprofitCallback (function): This is a callback function called after a nonprofit is selected. This callback method takes the newly selected nonprofit and store as arguments. This is a perfect place to use one click feature. Posting and cancellation of transactions now support widget ID authentication. To post or cancel transactions in the frontend, you can use the function.
* **isPreCheckout** (bool) - This tells nonprofit widget whether or not it’s embedded on a page before the checkout page(pre-checkout). Defaults to false.
Note: If isPreCheckout is set to true and the requested data for rendering has last_nonprofit set to null, then nothing will be displayed.
