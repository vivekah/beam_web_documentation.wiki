# Thank You Page Flow
On the thank you page after a customer has completed a transaction, the Beam thank you script can be easily integrated. If a customer has already selected a nonprofit in the cart, the thank you page will show the [Impact Overview Widget](https://github.com/vivekah/beam_web_documentation/wiki/Impact-Overview-Widget). If a customer has not selected a nonprofit, the customer will see the option to select a nonprofit using the [Nonprofit Widget](https://github.com/vivekah/beam_web_documentation/wiki/Nonprofit-Widget). Once the customer clicks submit, the transaction will be updated with the customer's nonprofit selection and the thank you page will show the [Impact Overview Widget](https://github.com/vivekah/beam_web_documentation/wiki/Impact-Overview-Widget).

The pre-styled thank you script also takes care of [Transaction Processing](https://github.com/vivekah/beam_web_documentation/wiki/Transaction-Processing)

## Implementation of our pre-styled Thank you script 

```sh
 <!--BEAM START-->
 
  <!--USE ONLY IF CUSTOM STYLE IS NEEDED -->
    <script type="text/javascript">
        const fontStyle = document.createElement("style");
        fontStyle.innerHTML = ` ... custom css here...`
        document.head.appendChild(fontStyle);
    </script>    
 <!-- USE ONLY IF CUSTOM STYLE IS NEEDED -->
 
  <script src="https://[domain]/static/core/js/[script-name-for-store].js"></script>
  <script defer>
    const cartTotal = "{{ checkout.line_items_subtotal_price | money }}";
    const beamUser = "{{ beam_meta.user }}".trim();
    const orderId = "{{checkout.order_id}}";
    const customerId = "{{ checkout.customer.id }}";
    const customerFirstName = "{{ checkout.customer.first_name }}";                     // (Optional)
    const customerLastName = "{{ checkout.customer.last_name }}";                       // (Optional)
    const customerEmail = "{{ checkout.customer.email }}";
    const customerPhone = "{{ checkout.customer.phone }}";                              // (Optional)
    const customerZipCode = "{{ checkout.customer.default_address.zip }}";              // (Optional)
    const customerCountryCode = "{{ checkout.customer.default_address.country_code }}"; // (Optional)
    execThankYouScript(cartTotal, beamUser, orderId, customerId, customerFirstName, 
    customerLastName, customerEmail, customerPhone, customerZipCode, 
    customerCountryCode);
  </script>
 
 <!--BEAM END -->
```

### Shopify Store Implementation 
Go to your 
Shopify store > Settings > Checkout > Order processing > Additional scripts and add the code snippet provided by the Beam Team (will resemble the above example)

### Non-Shopify Store Implementation 
Add the code snippet provided by the Beam Team (will resemble the above example) to the top of your thank you page
