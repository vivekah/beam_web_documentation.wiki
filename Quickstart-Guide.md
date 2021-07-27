## Quickstart Guide
This guide gives quick steps to implement a basic Beam flow of nonprofit selection > checkout > impact tracking. 

### 1. Get test or production credentials from your Beam contact. 
### 2. Add the [Nonprofit Widget](https://github.com/vivekah/beam_web_documentation/wiki/Nonprofit-Widget) to your cart page. 
 In the callback, save the id of the nonprofit selected in local storage. 

### 3. Register the transaction with Beam
  The minimum information needed to send is user ID, cart total, nonprofit ID, store ID. You can register the transaction either from your js front end or from your api layer. Both are outlined in the [Transaction Processing](https://github.com/vivekah/beam_web_documentation/wiki/Transaction-Processing) page. 

### 4. Impact Tracking 
  Add the [Impact Overview Widget](https://github.com/vivekah/beam_web_documentation/wiki/Impact-Overview-Widget) to the Order Confirmation page. 

  Note: The transaction must be registered before the Impact Overview widget renders.
 
### (3 & 4) [Pre-Styled Thank You Flow](https://github.com/vivekah/beam_web_documentation/wiki/Thank-You-Page-Flow)
  To combine steps 3 & 4, simply use our pre-styled Thank You Script option. 