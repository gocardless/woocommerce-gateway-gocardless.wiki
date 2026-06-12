### Theme Compatibility
Twenty Twenty-Four

---

### Can activate the plugin without any error
The plugin should be installed and activated without any error or trouble.

**Pre-requisites**

Download and Install the [Woocommerce extension](https://woo.com/download/)

**Test Steps**
1. Download the Plugin zip from Woo account or [Github](https://github.com/woocommerce/woocommerce-gateway-gocardless/releases) 
2. Install the plugin zip in the Plugin Uploader screen of the store

**Expected Result**
1. After installation the Gocardless setting will appear under WooCommerce Setting > Payments > Direct Debit (GoCardless) 
2. Gateway‐Gocardless requires WooCommerce to be installed and active. You can download [WooCommerce](https://woocommerce.com/) here.
3. Without WooCommerce, the Gateway‐Gocardless extension cannot be activated. It throws an error Like: "This plugin cannot be activated because required plugins are missing or inactive."
---


### Register or Sign in at GoCardless

**Test Steps**

2. Go to: [Sandbox](https://manage-sandbox.gocardless.com/)
3. Select Sign Up Now.
4. Complete all fields (required).
5. Select Create Your Account.


**Expected Result**
Account should be created and work with WordPress site.

---

### Supported Country and Currency

**Test Steps**
1. Goto wp-admin dashboard
2. Goto Woocommerce > Setting > General > Country / State
3. Goto Woocommerce > Setting > General > Currency options > Currency


**Expected Result**

Direct Debit (GoCardless) only appears as a payment method if the customer’s billing country is in:

| Country        |
|----------------|
| Australia      |
| Austria        |
| Belgium        |
| Bulgaria       |
| Canada         |
| Cyprus         |
| Czech Republic |
| Denmark        |
| Estonia        |
| Eurozone       |
| Finland        |
| France         |
| Germany        |
| Greece         |
| Hungary        |
| Iceland        |
| Ireland        |
| Italy          |
| Latvia         |
| Liechtenstein  |
| Lithuania      |
| Luxembourg     |
| Malta          |
| Monaco         |
| Netherlands    |
| New Zealand    |
| Norway         |
| Poland         |
| Portugal       |
| Romania        |
| San Marino     |
| Slovakia       |
| Slovenia       |
| Spain          |
| Sweden         |
| Switzerland    |
| United Kingdom |
| United States  |
|Andorra|
|Aland Islands|
|French Guiana|
|Guadeloupe|
|Martinique|
|Mayotte|
|Saint Barthélemy|
|Saint Martin (French part)|
|Réunion|
|Saint Pierre and Miquelon|
|Vatican City State|
|Gibraltar|
|Guernsey|
|Jersey|
|Isle of Man|

---

### Setup and Configuration

After activating the GoCardless extension, the Configuration setting should appear.

**Test Steps**
1. Goto wp-admin dashboard
2. Goto Woocommerce > Setting > Payments > Direct Debit (GoCardless)
3. Use the toggle under Enabled to select Direct Debit (GoCardless).
4. Select Set Up. You are taken to Direct Debit (GoCardless) settings
5. Log in to your GoCardless account. If you haven’t yet created an account, select Sign Up.
6. If successful, an authentication notice will appear.
7. Select the That’s My Site – Redirect Me button.


**Expected Result**

1. GoCardless Configuration settings should be functional and connected to GoCardless. 
2. The store owner can Disconnect from GoCardless by clicking the Disconnect from GoCardless button. 

<details>
  <summary>Screenshot</summary>


![Screenshot 2023-09-04 at 12 24 19 PM](https://github.com/woocommerce/woocommerce-gateway-gocardless/assets/67687255/31adac77-8fd3-4e7e-b2e5-e44ee06a08b3)

![image](https://github.com/woocommerce/woocommerce-gateway-gocardless/assets/67687255/28fc40c1-2ba5-4581-b278-63204d8b8b6e)

![image](https://github.com/woocommerce/woocommerce-gateway-gocardless/assets/67687255/9c7968b3-fe9b-4467-a38b-126355cdb01e)

</details>

Note:
Sandbox Test transactions using [GoCardless test credentials](https://href.li/?https://developer.gocardless.com/getting-started/developer-tools/scenario-simulators/).
* In the UK, use the sort code 200000 and the account number 55779911
* In Sweden, use the clearingnummer (branch code) 5527 and the kontonummer (account number) 1234512
* Everywhere else, use the IBAN GB60 BARC 2000 0055 7799 11

---

### **Gocardless Settings**

**Gocardleess Setting > Connect**

**Test steps:**
1. Navigate to WordPress Dashboard > Woocommerce > Payments > Select Direct Debit (GoCardless)
2. Clik on "Connect with Gocardless" (for the Live site)
3. For sandbox click on "Not ready to accept live payments? Click here to connect using sandbox mode"
4. Login with GoCardless credentials and connect with your site.

**Expected Result:**
1.  After establishing a connection with GoCardless, the extension should now establish a connection with the GoCardless.
2. The "Disconnect from GoCardless" button can be found.

<details>
  <summary>Screenshot</summary>

<img width="1195" alt="image" src="https://github.com/user-attachments/assets/ab32270f-3eb5-4b3e-9fae-e4a9c09e7bc6" />

<details>

---

### **Gocardleess Setting > Enable / Disable**

**Test Steps:**
1. Goto WP Dashboard
2. Navigate to WordPress Dashboard > Woocommerce > Payments > Select Direct Debit (GoCardless)
3. Click on the check box for Enable / Disable GoCardless payment Getaway
4. Save the setting

**Expected Result:**
If GoCardless is enabled (checkbox is checked):
1.  GoCardless payment will be available for customers to use during the checkout process.
2.  Customers will see GoCardless as a payment option at checkout.

If GoCardless is disabled (checkbox is unchecked):
1. GoCardless will not be available as a payment option during checkout.
2. GoCardless will not appear in the list of payment gateways for customers to choose from.


---

### **Gocardleess Setting > Title and Description**

**Test Steps:**
1. Goto WP Dashboard
2. Navigate to WordPress Dashboard > Woocommerce > Payments > Select Direct Debit (GoCardless)
3. Enter the title and Description


**Expected Result:**
1. Both the title and description text will be visible to customers during the checkout process

---

### Webhook Secret Configuration

**Test Steps:**
1. Goto Woocommerce > Setting > Payments > Direct Debit (GoCardless)
2. Navigate to GoCardless Sync > Click on Setup sync > and copy the URL.
3. Goto  [GoCardless Dashboard](https://manage-sandbox.gocardless.com/developers/webhook-endpoints)
4. Goto Developer tab and [create a Webhook endpoint](https://manage-sandbox.gocardless.com/developers/webhook-endpoints)
4. Enter info in the Create Webhook Endpoint screen.
    * Name: Give your webhook a descriptive name so you recognize it in the future
    * URL: Paste the URL from step 2.
    * Secret: Goto Setup 2 and copy Secret key.
    * Webhook client certificate: Can be de-selected
5. Select the Create Webhook Endpoint button.
6. Close the GoCardless webhooks endpoints window.
7. Return to the Direct Debit (GoCardless) settings screen at your store.
8. Enter the secret string from step 4 for Webhook Secret.
9. Save changes.


**Expected Result:**

1. The webhook URL can be configured in the GoCardless plugin settings.
2. The plugin successfully registers and configures the webhook endpoint with the GoCardless API.
3. Webhook events triggered from the GoCardless sandbox environment are delivered to the configured URL.
4. The plugin processes different types of webhook events correctly, triggering the appropriate actions.


<details>
  <summary>Screenshot</summary>

![image](https://github.com/woocommerce/woocommerce-gateway-gocardless/assets/67687255/5ea234f8-1f95-464c-b31a-75e0c31e7d99)

![May-24-2024 22-17-32](https://github.com/woocommerce/woocommerce-gateway-gocardless/assets/10613171/56d468a7-5bd7-4eca-9d3b-83b9c224d307)

</details>

---

### Saved Bank Accounts

**Enable Payment via Saved Bank Accounts**

**Test steps:**

1. Goto Woocommerce > Setting > Payments > Direct Debit (GoCardless)
2. Navigate to Saved Bank Accounts
3. Click on the check box for Enable / Disable

**Expected Result:**

1. If the checkbox is enabled, the Saved Bank Accounts for Payment list is displayed.
2. If the checkbox is disabled, Save Bank Account for Payment will not appear.

---

### Direct Debit Scheme

### Automatically detected from the customer’s bank account

**Test steps:**

1. Goto Woocommerce > Setting > Payments > Direct Debit (GoCardless)
2. Navigate to Direct Debit Scheme
3. Select a scheme. Default is: Automatically detected from the customer’s bank account

**Expected Result**
The chosen scheme will be applied to the GoCardless payment method.


### ACH

**Test steps:**

1. Goto Woocommerce > Setting > Payments > Direct Debit (GoCardless)
2. Navigate to Direct Debit Scheme
3. Select "ACH" from drop down 
4. Save changes
5. Goto WooCommerce > Settings > General
6. Change Country / State to "United States"
7. Change Currency - "United States (US) dollar ($)"
8. Save changes
9. Goto Shop page and add any product to the cart and process for checkout
10. Use a new payment method
12. A direct debit popup will open 
13. Set up an ACH Debit Authorization popup that will open 
14. Verify Country, Personal details should be as per checkout detail

**Expected Result:**

The chosen ACH scheme will be successfully applied to the GoCardless payment method, and the checkout process should proceed smoothly. The mandate creation should be successful, and the payment method should function as expected.


### Autogiro

**Test steps:**

1. Goto Woocommerce > Setting > Payments > Direct Debit (GoCardless)
2. Navigate to Direct Debit Scheme
3. Select "Autogiro" from drop down 
4. Save changes
5. Goto WooCommerce > Settings > General
6. Change Country / State to "Sweden"
7. Change Currency - "Swedish Krona"
8. Save changes
9. Goto Shop page and add any product to the cart and process for checkout
10. Use a new payment method
12. A direct debit popup will open 
13. Set up an ACH Debit Authorization popup that will open 
14. Verify Country, Personal details should be as per checkout detail

**Expected Result:**

The chosen ACH scheme will be successfully applied to the GoCardless payment method, and the checkout process should proceed smoothly. The mandate creation should be successful, and the payment method should function as expected.


### BACS

**Test steps:**

1. Goto Woocommerce > Setting > Payments > Direct Debit (GoCardless)
2. Navigate to Direct Debit Scheme
3. Select "BACS" from drop down 
4. Save changes
5. Goto WooCommerce > Settings > General
6. Change Country / State to "United Kingdom"
7. Change Currency - "Pound sterling"
8. Save changes
9. Goto Shop page and add any product to the cart and process for checkout
10. Use a new payment method
12. A direct debit popup will open 
13. Set up an ACH Debit Authorization popup that will open 
14. Verify Country, Personal details should be as per checkout detail

**Expected Result:**

The chosen ACH scheme will be successfully applied to the GoCardless payment method, and the checkout process should proceed smoothly. The mandate creation should be successful, and the payment method should function as expected.


### BECS

**Test steps:**

1. Goto Woocommerce > Setting > Payments > Direct Debit (GoCardless)
2. Navigate to Direct Debit Scheme
3. Select "BECS" from drop down 
4. Save changes
5. Goto WooCommerce > Settings > General
6. Change Country / State to "Australia"
7. Change Currency - "Australian Dollor"
8. Save changes
9. Goto Shop page and add any product to the cart and process for checkout
10. Use a new payment method
12. A direct debit popup will open 
13. Set up an ACH Debit Authorization popup that will open 
14. Verify Country, Personal details should be as per checkout detail

**Expected Result:**

The chosen ACH scheme will be successfully applied to the GoCardless payment method, and the checkout process should proceed smoothly. The mandate creation should be successful, and the payment method should function as expected.


### Betalingsservice

**Test steps:**

1. Goto Woocommerce > Setting > Payments > Direct Debit (GoCardless)
2. Navigate to Direct Debit Scheme
3. Select "Betalingsservice" from drop down 
4. Save changes
5. Goto WooCommerce > Settings > General
6. Change Country / State to "Denmark"
7. Change Currency - "Danish Krone"
8. Save changes
9. Goto Shop page and add any product to the cart and process for checkout
10. Use a new payment method
12. A direct debit popup will open 
13. Set up a Debit Authorization popup that will open 
14. Verify Country, Personal details should be as per checkout detail

**Expected Result:**

The chosen ACH scheme will be successfully applied to the GoCardless payment method, and the checkout process should proceed smoothly. The mandate creation should be successful, and the payment method should function as expected.


### PAD (Pre-Authorized Debit)

**Test steps:**

1. Goto Woocommerce > Setting > Payments > Direct Debit (GoCardless)
2. Navigate to Direct Debit Scheme
3. Select "Betalingsservice" from drop down 
4. Save changes
5. Goto WooCommerce > Settings > General
6. Change Country / State to "United Kingdom"
7. Change Currency - "Pound Sterling"
8. Save changes
9. Goto Shop page and add any product to the cart and process for checkout
10. Use a new payment method
12. A direct debit popup will open 
13. Set up a Debit Authorization popup that will open 
14. Verify Country, Personal details should be as per checkout detail

**Expected Result:**

The chosen ACH scheme will be successfully applied to the GoCardless payment method, and the checkout process should proceed smoothly. The mandate creation should be successful, and the payment method should function as expected.

### SEPA Core

**Test steps:**

1. Goto Woocommerce > Setting > Payments > Direct Debit (GoCardless)
2. Navigate to Direct Debit Scheme
3. Select "SEPA Core" from drop down 
4. Save changes
5. Goto WooCommerce > Settings > General
6. Change Country / State to "Germany"
7. Change Currency - "Euro"
8. Save changes
9. Goto Shop page and add any product to the cart and process for checkout
10. Use a new payment method
12. A direct debit popup will open 
13. Set up a Debit Authorization popup that will open 
14. Verify Country, Personal details should be as per checkout detail

**Expected Result:**

The chosen ACH scheme will be successfully applied to the GoCardless payment method, and the checkout process should proceed smoothly. The mandate creation should be successful, and the payment method should function as expected.

---

### Checkout flow

**Test Steps:**
1. Add to cart product and checkout with GoCardless
2. Use a new payment method
3. Craete a mandate, add necessary details, and click on continue 
4. Add the account holder name and bank details and click on continue
5. After adding all the details Click on "Set up this direct debit"
6. Order received

**Expected Result:**
Once the customer confirms the order, they are redirected to your site and shown the standard WooCommerce order confirmation:

**Note:**
Gocardless compatible with WooCommerce cart and checkout block

<details>
  <summary>Screenshot</summary>

![image](https://github.com/woocommerce/woocommerce-gateway-gocardless/assets/67687255/8d2bd6ca-88c1-4342-848b-84a16ac1a841)

![image](https://github.com/woocommerce/woocommerce-gateway-gocardless/assets/67687255/949184c7-8b3e-4f5e-8292-cf553773a0cb)

</details>

---

### Sandbox Simulate a scenario

After placing an order with GoCardless, a scenario must be simulated. 

Test Steps:
1. Place order using GoCardless
2. Go to GoCardless [Dashboard](https://manage-sandbox.gocardless.com/payments) > Customer
3. Select Customer > Select Bank account
4. Click on Mandates
5. Copy the Mandates number
6. Go to the Developer menu > Simulate a scenario
7. Scenario > Mandate active > add Mandate ID which we have copy at steps 5 > click on Simulate a scenario
8. Scenario > Payment confirm > add Payment ID from WordPress order (screenshot is below) > Simulate a scenario

**Expected Result**
1. Manate should activate and Confirm the payment 
2. Gocardless webhook events, payment regarding status notes is available in WordPress order. 

<details>
  <summary>Screenshot/Video</summary>

![Screenshot 2023-09-04 at 5 51 49 PM](https://github.com/woocommerce/woocommerce-gateway-gocardless/assets/67687255/35eaafca-f4f0-492a-b5d0-539a8c10d442)

https://github.com/woocommerce/woocommerce-gateway-gocardless/assets/67687255/323ac9e0-ed2b-4cab-bc40-f8e4aeb39f21

</details>

---
### Refund
Verify the successful refund process for orders paid through Gocarddless

**Test Steps**
1. Open an order made through Gocardless from WooCommerce > Orders
2. Click on the Refund button
3. Enter the refund amount and a reason(optional)
4. Click on Refund via Direct Ddebit (Gocarrdless)
5. Simulate a scenario to confirm the payment.
6. Observe the order note message
7. Cross verify the refund amount and message in the Gocardless Dashboard under Transactions.

**Expected Result**
The refund process for orders paid through the Gocardless payment gateway can be initiated successfully.
Verify that the order note contains the refund ID and refund reference information.

Note:
The refund endpoint should be enabled for the refund; by default, it is disabled.

<details>
  <summary>Screenshot/Video</summary>

![image](https://github.com/woocommerce/woocommerce-gateway-gocardless/assets/67687255/671c53af-7dee-4bb5-a1d9-509067f78bdb)
![image](https://github.com/woocommerce/woocommerce-gateway-gocardless/assets/67687255/112ac244-0431-4b02-a60c-a340f6ab7472)
![image](https://github.com/woocommerce/woocommerce-gateway-gocardless/assets/67687255/c1477dd3-a67b-404c-8b34-e59abe3454af)

</details>


---

### Cross check Subscription flow

**pre-requisite**
[WooCommerce Subscriptions](https://woocommerce.com/products/woocommerce-subscriptions/) (separate plugin)

**Test Steps:**
1. Add Subscription product to cart and process to checkout with GoCardless
2. Goto My account > Subscription > Renew the product Subscription with GoCardless

**Expected Result:**
Subscriptions can be purchased successfully, with recurring payments processed with Gocardless

Note:
How to create and checkout with GoCardless in relation to the WooCommerce Subscription extension is available [here](https://github.com/woocommerce/woocommerce-gateway-gocardless/wiki/Testing-instructions-for-critical-flows-WooCommerce-Gateway%E2%80%90Gocardless/#supported-version-and-plugins).

---

### Payment Method

1. Save payment method during Checkout

**Test steps:**

1. Goto Shop page and add to the cart product
2. Process for checkout
3. Select GoCardless as a payment method
4. Select Use a new payment method
5. Checkmark on "Save to account"

**Expected Result:**

1. Payment method should be saved under the My account > Payment method
2. Customer Can use a previously saved payment method to place order.
3. The customer should delete a payment method.

---

### Supported version and Plugins


**WooCommerce Subscriptions**

**Test steps:**
1. Goto WP Dashboard
2. Download and Install [WooCommerce Subscriptions](https://woocommerce.com/products/woocommerce-subscriptions/) extension
3. Navigate to Product > Add a new product 
4. Goto Product data > Select Simple Subscription
5. Add required details like (Price, Subscription time period Day,week,month,year)
6. Publish a product
7. Goto shop and add to cart pre-order product
8. Check out with GoCardless

**Expected Result:**
1. The WooCommerce Subscriptions extension work seamlessly with GoCardless as the payment method.
2. Customers are able to purchase a subscription product, and the subscription Renewal process is initiated correctly through the GoCardless gateway

Note:
More detail related to [WooCommerce Subscriptions](https://woocommerce.com/products/woocommerce-subscriptions/)

---

**WooCommerce Pre-Orders**

**Test steps:**
1. Download and Install [WooCommerce Pre-Orders](https://woocommerce.com/products/woocommerce-pre-orders/) extension
2. Goto WP Dashboard
3. Navigate to Product > Add a new product 
4. Goto Product data > and Select the Pre-order tab
5. Enable pre-orders and add required details like (Availability date/time , Pre-order Fee ($))
6. Select When to Charge like (Upon release Or upfront)
7. Publish the product
8. Goto shop and add to cart pre-order product
9. Check out with GoCardless

**Expected Result:**
1. The WooCommerce Pre-Orders extension work seamlessly with GoCardless as the payment method for pre-order products
2. The payment is processed according to the selected "When to Charge" option, whether upon release or upfront.

Note:
More detail related to [WooCommerce Pre-Orders](https://woocommerce.com/products/woocommerce-pre-orders/)

---

### WooCommerce Checkout Block

**Test steps:**

1. Download and Install [WooCommerce checkout block](https://wordpress.org/plugins/woo-gutenberg-products-block/) extension
2. Goto WP Dashboard
3. Edit a cart page and add Cart block > and Update 
4. Edit a cart page and add Checkout block > and Update 
5. Add Product to Cart and proceed to checkout
6. The GoCardless payment option should be available on the checkout page.

**Expected Result:**
1. The WooCommerce WooCommerce checkout block extension works seamlessly with GoCardless
2. Verify that the GoCardless payment option is displayed as a payment method on the checkout page.
3. Check the order confirmation page to ensure that the payment method is listed as GoCardless.

---

### Email - Email Confirmation for Merchant After Successful Order


**Test Steps:**
1. Checkout any product with the GoCardless payment gateway
2. Check the Merchant's Email Inbox

**Expected Result:**
1. An email confirmation should be received in the Merchant's inbox
2. The payment method mentioned in the email, such as "GoCardless," should match the one selected during checkout.
3. The email should serve as a confirmation of the successful order and payment processing with GoCardless.
4. Payment method name, which we have set in the title [here](https://github.com/woocommerce/woocommerce-gateway-gocardless/wiki/Testing-instructions-for-critical-flows-WooCommerce-Gateway%E2%80%90Gocardless#gocardleess-setting--title-and-description), should be used as the mail-in payment method option.

<details>
  <summary>Screenshot</summary>

![image](https://github.com/woocommerce/woocommerce-gateway-gocardless/assets/67687255/dd6854e0-6abb-4c9c-a923-7b5539336bcd)

![image](https://github.com/woocommerce/woocommerce-gateway-gocardless/assets/67687255/81b38453-cd8d-4f77-9fe3-d890c5d0b275)
 
</details>

---

### Email - Email Confirmation for Customer After Successful Order

**Test Steps:**
1. Checkout any product with the GoCardless payment gateway
2. Check the Customer's Email Inbox


**Expected Result:**
1. The payment method mentioned in the email, such as "GoCardless," should match the one selected during checkout.

---

### Add support for the Success+ (Intelligent retries)

**Test steps:**
1. Enable Success+ on the GoCardless Dashboard. (Follow steps from docs [here](https://developer.gocardless.com/success-plus/overview#how_to_use_success))
1. Go to the WooCommerce store front-end, add a product to the cart, and place an order.
1. Go to the GoCardless dashboard and simulate a scenario to make the order payment failed.


**Expected Result:**
1. Confirm that GoCardless automatically retries the payment for the failed order.
1. Check the WooCommerce edit order screen to ensure that the order status is set to On-Hold and that webhook logs are generated.
Validate that the retry mechanism is functioning as expected, ensuring successful payment processing for the order.

<details>
  <summary>Screenshot</summary>

![retry payment](https://github.com/woocommerce/woocommerce-gateway-gocardless/assets/67687255/ce651642-c7b0-4f9a-9be6-de0bc77e5cd1)

</details>

Note:
Related [PR](https://github.com/woocommerce/woocommerce-gateway-gocardless/pull/291) 

---

### Add support for One Off Instant Bank Pay (Open Banking)

With the support of Instant Bank Pay, we now offer three options for the payment collection flow:

* Instant Bank Pay only.
* Instant Bank Pay and Direct Debit (mandate) setup for recurring payments.
* Mandate only.

**Instant bank pay only:**

**Test steps:**

1. Set the WooCommerce store currency to "GBP".
1. Add a simple product to the cart and proceed to the checkout page.
1. Fill out the billing address based in the UK and click "Place Order."
1. The GoCardless JS drop-in model should be displayed, showing the Instant Bank Pay steps.
1. Complete the process of the drop-in model and verify that the order is successfully placed.
1. Verify that the order status is updated to "Processing" after some time, as Instant Bank Pay provides instant payment confirmation.
1. Set the WooCommerce store currency to "EUR."
1. Add a simple product to the cart and proceed to the checkout page.
1. Fill out the billing address based in DE and click "Place Order."
1. Complete the payment process and ensure that the order status is updated accordingly using Instant Bank Pay.
1. Test with various banks: GoCardless drop-in provides various banks in the dropdown with different statuses. Try making payments with each bank option and ensure that it works as expected.
1. Place an order with a Pre-orders product (upfront payment) and verify that it works as expected.

**Expected Result:**

1. After configuring the WooCommerce store currency to "GBP," proceed to the checkout page and ensure that the GoCardless JS drop-in model is displayed for Instant Bank Pay.
2. Successfully complete the Instant Bank Pay process for a product with a UK billing address, and verify that the order is placed without issues.
3. Confirm that the order status changes to "Processing" promptly after completing the payment, as Instant Bank Pay provides instant payment confirmation.
4. Change the WooCommerce store currency to "EUR" and repeat the checkout process with a product and billing address based in Germany (DE).
5. Ensure that Instant Bank Pay functions smoothly with the new currency and billing address, updating the order status accordingly.
Test the payment process with various banks provided in the GoCardless drop-in model.

<details>
  <summary>Screenshot</summary>

https://github.com/woocommerce/woocommerce-gateway-gocardless/assets/67687255/2cdd4468-51d3-4a28-b44c-728452781365

</details>


**Instant bank pay and DD setup:**

**Test steps:**

1. Set the WooCommerce store currency to "GBP" or "EUR."
1. Add a subscription product to the cart and proceed to the checkout page.
1. Fill out the billing address and click "Place Order."
1. The GoCardless JS drop-in model should be displayed, showing the steps for Instant Bank Pay and mandate setup.
1. Complete the process of the drop-in model and verify that the order is successfully placed.
1. Add a simple product to the cart and proceed to the checkout page.
1. Check the "Save payment method" checkbox to save the payment for future use.
1. The GoCardless JS drop-in model should be displayed, showing the steps for Instant Bank Pay and mandate setup.
1. Complete the process of the drop-in model and verify that the order is successfully placed.

**Expected Result:**

1. Verify that the subscription was created successfully and that subscription-related processes (such as renewal) work correctly.
1. Verify that the new payment method is added to the customer's account.
1. Place an order using the saved payment method and ensure that it works as expected.

<details>
  <summary>Screenshot</summary>

https://github.com/woocommerce/woocommerce-gateway-gocardless/assets/67687255/523c7b83-b5e3-4d77-adc2-2548d84085f1

</details>

**Mandate only:**

**Test steps:**

1. Set up the store currency to "USD" or any other currency not supported by Instant Bank Pay.
1. Add a simple product to the cart and proceed to the checkout page.
1. Fill out the billing address and click "Place Order."
1. The GoCardless JS drop-in model should be displayed, showing the mandate setup steps.
1. Complete the process of the drop-in model and verify that the order is successfully placed.
1. Place an order with a Pre-orders product (pay upon release) and verify that it works as expected.
1. Go to my account > Subscriptions, Click on any active subscription to view it
1. Click "Change Payment", complete process there and make sure it works as expected.

**Expected Result:**

1. Complete the mandate setup process for the product, ensuring that the order is placed without any issues.
1. Verify that the mandate setup process works seamlessly for Pre-orders products, particularly for pay upon release scenarios.
1. Navigate to "My Account" > "Subscriptions," select any active subscription, and click on "Change Payment" to modify the payment method and it should work.

<details>
  <summary>Screenshot</summary>

https://github.com/woocommerce/woocommerce-gateway-gocardless/assets/67687255/4613edb9-5a24-4c0d-9f35-e9a8bc658d84

</details>

---

### mandate "cancelled", "expired", "failed", webhook events

**Test steps:**

1. Place an order using GoCardless with the "Save payment method" checkbox checked.
1. Ensure that the payment method is saved to the customer's account and is working as expected.
1. Go to the GoCardless dashboard and cancel the mandate.
1. Notice that the saved payment method is removed from the customer's account.
1. Place an order using GoCardless with the "Save payment method" checkbox checked and ensure that the payment method is saved to the customer's account.
1. Go to the GoCardless dashboard and simulate a scenario to make the mandate "expired" or "failed".


**Expected Result:**

1. Notice that the saved payment method is removed from the customer's account.

<details>
  <summary>Screenshot</summary>

https://github.com/woocommerce/woocommerce-gateway-gocardless/assets/67687255/42d957c1-fda1-403d-8b11-560d6c2a2ed5

</details>

---

### Enable/Disable Instant Bank Pay

**Test steps:**
1. Go to "WooCommerce" > "Settings" > "Payments" > "Bank pay (open banking and direct debit via GoCardless)"
1. Verify that the "Instant Bank Pay" checkbox option is there and by default it is unchecked.
1. Visit the store, add the product to the cart, Go to the checkout page, and add address details where IBP is supported (eg: country: UK and currency: GBP)
1. Place an order using the GoCardless payment method and verify the payment is collected via DD setup, not Instant Bank Pay.
1. Go to GoCardless settings and Enable "Instant Bank Pay" by checking the checkbox
1. Visit the store, add the product to the cart, Go to the checkout page, and add address details where IBP is supported (eg: country: UK and currency: GBP)
1. Place an order using the GoCardless payment method and verify the payment is collected via the Instant Bank Pay.
1. Verify that Payment collected properly with Instant Bank Pay only, Instant Bank Pay and Direct Debit (mandate) setup and Mandate only based on IBP support when "Instant Bank Pay" is enabled. Detailed testing steps can be found in PR

**Expected:**

Instant Bank Pay Disabled:

GoCardless payment method, the payment should be collected via Direct Debit setup only.

Instant Bank Pay Enable:

GoCardless payment method, the payment should be collected via Instant Bank Pay.

<details>
  <summary>Screenshot</summary>

https://github.com/user-attachments/assets/c3dd1998-461a-4968-906b-a0279e3b6dc9

</details>

---

### Guest user Creation and Payment Processing via GoCardless During Checkout

**Preconditions:**

A subscription extension is installed and the subscription product is created in WooCommerce.

**Scenario 1: Guest user creation During Checkout for simple Products**

**Test Steps:**

1. Go to WooCommerce > Settings > Accounts & Privacy.
1. Disable Guest Checkout.
1. Account creation > Enable Allow customers to create an account during checkout.
1. Open an incognito browser window.
1. Visit the WooCommerce store and add a simple product to the cart.
1. Proceed to checkout and use an email address that is not associated with any existing user account on the site.
1. Choose GoCardless as the payment method.
1. Complete the checkout process.

**Expected Result:**

1. Ensure that the order is placed successfully.
1. Confirm that a new user account is created with the provided email.
1. Verify that GoCardless-related data (e.g., Payment ID, Mandate ID) is recorded correctly in the order note.


**Scenario 2: Guest user creation During Checkout for Subscription Products**

**Test Steps:**

1. Go to WooCommerce > Settings > Accounts & Privacy.
1. Disable Guest Checkout.
1. Account creation > Enable Allow customers to create an account during checkout.
1. Ensure a subscription product is available in your WooCommerce store.
1. Open an incognito browser window.
1. Visit the WooCommerce store and add the subscription product to the cart.
1. Proceed to checkout and use an email address that is not associated with any existing user account on the site.
1. Choose GoCardless as the payment method.
1. Complete the checkout process.

**Expected Result:**

1. Ensure that the subscription is created successfully.
1. Confirm that a new user account is created with the provided email.
1. Verify that GoCardless-related data (e.g., Payment ID, Mandate ID) is recorded correctly in the order note.

<details>
  <summary>Screenshot</summary>

<img width="1204" alt="image" src="https://github.com/user-attachments/assets/11732cc4-3636-4887-b290-0ffc86f252b1">


**Scenario 1: Guest user creation During Checkout for simple Products**

https://github.com/user-attachments/assets/c1a47bde-074c-45a7-9403-b8a197b2622b


**Scenario 2: Guest user creation During Checkout for Subscription Products**

https://github.com/user-attachments/assets/633a0964-f1a3-47c1-b9ca-f09764b6d461

</details>

---

### Guest customers when a default customer location is not set

**Test Steps:**

1. Go to "WooCommerce" > "Settings" > "General" and select "No location by default" in the Default customer location setting.
1. Go to WooCommerce > Settings > Accounts & Privacy 
1. Navigate to Guest checkout > Make sure to enable > Allow customers to place orders without an account
1. Visit the store in Incognito mode to place the order as a guest user.
1. Add an item to the cart and Go to the checkout page.
1. Fill out address details, place an order using GoCardless, and verify it works perfectly.

**Expected Result:**
1. Ensure that the order is placed successfully.
1. Confirm that a new user account should not created with the provided email.
1. The guest user’s data is recorded under WooCommerce > Customers but without creating an associated user account.

---

### Validate GoCardless Account Token Expiry Across Multiple Sites

**Preconditions:**

1. GoCardless plugin installed and active on both Site A and Site B.
2. A valid GoCardless account available for testing.
3. Payment > Gocardless > Enable > Log debug messages

Test Steps:
1.Connect a GoCardless account on Site A.
2.Place an order on Site A and verify the payment works successfully.
3.Connect the same GoCardless account on Site B.
•This action should invalidate the token on Site A.
4.On Site A, attempt to place an order.
5.The order fails due to a token error.
6.Refresh the checkout page on Site A.
7.The GoCardless payment gateway is no longer available.
8.Log in to wp-admin of Site A.
7.Navigate to WooCommerce > Settings > Payments > GoCardless.
8.Refresh the settings page multiple times.
9.Go to WooCommerce > Status > Logs and open the GoCardless logs.
10.No repeated /creditors API calls with 401 failures are present.
11.Reconnect the GoCardless account on Site A.
12.Place a new order.
13.Order completes successfully using GoCardless.

**Expected Result:**
1. When the same GoCardless account is connected on a different site, the token on the first site becomes invalid.
1. The first site shows a reconnect notice in wp-admin.
1. No infinite/repeated failed API calls should occur.
1. After reconnecting, payments should work as expected.

[PR](https://github.com/gocardless/woocommerce-gateway-gocardless/pull/94)

---

### PayTo Payment 

**Preconditions:**

* WooCommerce active with AUD currency
* GoCardless sandbox connected with PayTo enabled
* fallback_enabled = ON

**Steps:**

1. Go to WooCommerce → Settings → Payments → GoCardless
2. Enable PayTo, set title/description, and save
3. Go to Checkout (AU customer, AUD cart)
4. Verify PayTo appears as a separate option
5. Place order using PayTo and complete payment flow
6. Check order status and payment details
7. Save payment method and reuse for second order
8. Test negative cases:
    * Non-AU country
    * Non-AUD currency
    * PayTo disabled
9. Perform refund (full & partial) from admin

**Expected Result:**

* PayTo is configurable under GoCardless settings
* Visible only for AU + AUD + enabled account
* Order completes successfully with correct payment ID
* Saved PayTo method reusable and labelled correctly
* Subscriptions / Pre-orders work correctly
* Refund process successfully
* PayTo is not available in invalid scenarios (Non-Australia countries)

[Related PR](https://github.com/gocardless/woocommerce-gateway-gocardless/pull/141)
