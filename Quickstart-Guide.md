## Quickstart Guide
This guide gives quick steps to implement a basic Beam flow of nonprofit selection > checkout > impact tracking.

### Pre-Styling to Reduce Dev Time
Note: Our integration is designed to be as lightweight as possible, and Beam’s development team can further reduce development time by sharing a custom, pre-packaged theme ID specific to only your brand. The theme will reflect all configurations to align the styling of each Beam widget to the custom UI/UX we’ve aligned on in advance. This eliminates the need for any development time on your team’s end for configuration and simplifies the development process to 3 steps, which can typically be implemented in just 1-2 days:

Please contact us at alex@beamimpact.com if you're interested in pursuing this approach. 

### 1. Get test or production credentials from your Beam contact. 
### 2. Add the [Nonprofit Widget](https://github.com/vivekah/beam_web_documentation/wiki/Nonprofit-Widget) to your cart page. 
 In the callback, you'll get the selected nonprofit information for possible CRM use. 

### 3. Register the transaction with Beam
  The minimum information needed to send is user email, cart total, order ID, and delivery zip code. You can register the transaction either from your js front end or from your api layer. Both are outlined in the [Transaction Processing](https://github.com/vivekah/beam_web_documentation/wiki/Transaction-Processing) page. 

### 4. Impact Tracking 
  Add the [Impact Overview Widget](https://github.com/vivekah/beam_web_documentation/wiki/Impact-Overview-Widget) to the Order Confirmation page. 

  Note: The transaction must be registered before the Impact Overview widget renders.
 
### (3 & 4) [Pre-Styled Thank You Flow](https://github.com/vivekah/beam_web_documentation/wiki/Thank-You-Page-Flow)
  To combine steps 3 & 4, simply use our pre-styled Thank You Script option. 
