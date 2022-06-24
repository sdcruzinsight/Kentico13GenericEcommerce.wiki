In order to make this tool as universal as possible, almost all operations, messages, and interaction points are run through `CustomEvent`s that are dispatched on the document.body.  This allows you to trigger or hook into the various events and perform your own custom logic.

## Listening to Events
To add an event listener, simply perform the following JavaScript with the proper Listener name (list below)
```javascript
document.body.addEventListener("show-alert", function (ev) {
	// Do something here
	console.log(ev.detail);
}
```
## Dispatching Events
Likewise, to trigger an event, you simply need to perform the following JavaScript
```javascript
document.body.dispatchEvent(new CustomEvent("show-alert", { detail: "my message" }));
```
Most events however have a helper function in the ecommerce JavaScript repositories.  While they are outlined in the individual `Operations and Interfaces` pages, they mainly consist of the various operation+Event (example, `checkout.setCustomEvent(result: Customer)` returns the `CustomEvent` with type `set-customer` and details of the `Customer` object.

## Event List
### General Events
#### show-alert { detail: message: any }
Used to send messages, usually errors or alerts to operations completing.
* ecommerceClass.replaceForm (if POST returns a JSON with a *message* parameter)

If the API returns a JSON response with a *message* parameter, or if it returns an error with an *message* parameter for the following functions:
* addToCart.addItem
* shoppingCart.updateItem
* shoppingCart.removeItem
* shoppingCart.updateTotals
* checkout.createOrder
* checkout.setCustomer
* checkout.setBillingAddress
* checkout.setShippingAddress
* checkout.setShippingOption
* checkout.setPaymentOption
* checkout.redeemCoupon
* checkout.removeCoupon
* checkout.setOrderNote
* shoppingCart.updateItem
* shoppingCart.removeItem

If the API returns an error with a *message* parameter for the following functions:
* checkout.getOrder
* checkout.getShippingOptions
* checkout.getPaymentOptions
* checkout.getCountries
* checkout.getStates
* checkout.getPaymentForm
* checkout.getAddresses
* checkout.getAddress
* shoppingCart.updateTotals (both for the GetTotals and GetTotalTillFreeShipping API calls)

 ### Add To Cart Events (`addToCart`)
 **add-to-cart** : from `addToCart.addToCartEvent(el: HTMLElement)`
 ```javascript
{ 
	skuGUID: "db217eb2-4d45-4f96-8199-0f8784e5f0b1",
	quantity: 1, 
	customFields: { color: "red", size: "medium" }
}
```

### Shopping Cart Events (`shoppingCart`)
**update-cart-item** : from `shoppingCart.updateItemEvent(cartItem: { [key: string]: any })`
Update of the cart item.  While can technically contain anything, should contain a Quantity and ID field at minimum (passed as a key-value dictionary)
```javascript
{
	detail: {
		Quantity: 2,
		ID: 12 // ShoppingCartItemID
	}
}
```
 **remove-cart-item** : from `shoppingCart.removeCartItemEvent(ID: number)`
 Removes the given cart item.
 ```javascript
{
 	detail: { 
	 ID: 12 // ShoppingCartItemID
  } 
}
 ```
### Checkout Events (`checkout`)
** set-customer** : from `checkout.setCustomerEvent(result: Customer)`
For setting the given customer.
```javascript
{
	firstName: "bob",
	lastName: "larry",
	email: "someemail@blah.com"
}
```
**get-states** : from `checkout.getStatesEvent(selectId: string, countryId: Number)`
Getting states for the given CountryID, to populate the selector found at the selectID
```javascript
{
	detail: {
		selectId: "#myStateSelector",
		countryId: 123 // CountryID
	}
}
```

**get-address** : from `checkout.getAddressEvent(addressID: Number, addressType: Number)`
Gets the address, the AddressType is either 1 = billing, 2 = shipping.
```javascript
{
	detail: {
		addressID: 23, // AddressID
		addressType: 1
	}
}
```
**set-billing-address** : from `checkout.setBillingAddressEvent(result: Address)`
Sets the billing address
```javascript
{
	detail: {
    addressID: 23 // optional AddressID if the address exists already
    addressLine1: "123 Test St",
    addressLine2: "Apt 42",
    addressCity: "Somewhere",
    addressCountryID: 14, // CountryID
    addressStateID: 83, // StateID
    addressPostalCode: "54115"
	}
}
```
**set-shipping-address** : from `checkout.setShippingAddressEvent(result: Address)`
Sets the billing address
```javascript
{
	detail: {
    addressID: 23 // optional AddressID if the address exists already
    addressLine1: "123 Test St",
    addressLine2: "Apt 42",
    addressCity: "Somewhere",
    addressCountryID: 14, // CountryID
    addressStateID: 83, // StateID
    addressPostalCode: "54115"
	}
}
```
**set-shipping-option** : from `checkout.setShippingOption(result: number)`
Sets the shipping option (by ShippingOptionID)
```javascript
{
	detail: 5 // ShippingOptionID
}
```
**redeem-coupon** : from `checkout.redeemCouponEvent(coupon: string)`
Adds the coupon code to the order.
```javascript
{
	detail: "abc123" // Coupon / Gift Card code
}
```
**remove-coupon** : from `checkout.removeCouponEvent(coupon: string)`
Removes the coupon code to the order.
```javascript
{
	detail: "abc123" // Coupon / Gift Card code
}
```
**set-order-note** : from `checkout.setOrderNoteEvent(note: string)`
Sets the order note.
```javascript
{
	detail: "this is my order note"
}
```
**set-payment-option** : from `checkout.setPaymentOptionEvent(result: number)`
Sets the payment option by ID
```javascript
{
	detail: 4 // PaymentOptionID
}
```
**payment-result** : from `checkout.paymentResultEvent(result: object)`
The result from the payment method
```javascript
{
	detail: {
		paymentSuccessful: true,
		message: "message if payment fails",
		// Anything else
	}
}
```