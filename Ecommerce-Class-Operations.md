The default Javascript addToCart can be retrieved through
`var ecommerceClass= InitializeEcommerceService('EcommerceClass')`

This class is mainly a list of helper functions.

## Functions

* `ecommerceClass.tokenInput()` - returns the string "__RequestVerificationToken", used in the getPostHeaders to include the verification token
* `showAlert(alert: string)` - Logs the alert to the console, used as a fallback alert handler
* `showAlertEvent(message: string)` - Generates the `show-alert` custom event given the message.  Used in a wide variety of feedback calls that you can hook into.
* `getJSON(dict: any)` - Stringifies the given dictionary object to a JSON object.
* `getPostHeaders(name?: string)` - Creates the headers for a POST with the default `Content-Type: application/json` and the RequestVerificationToken
* `closest(elem: HTMLElement, selector: string)` - helper function to find the closest matching element.
* `serializeForm(form: HTMLFormElement)` - Serializes the given form into a dictionary of key values, used when submitting things like the billing addresses or the order itself
* `replaceForm(event: Event)` - Take's the `event.target` and does an ajax POST to the form's `action` , serializing the form and either alerting the response.message as an alert (error) or replaces the form's content with the retrieved response.text().  Used in things like the Checkout Cart
* `decodeHTML(encodedString: string)` - Decodes the content within the string.
* `applyDropdownList(selectId: string, list: ListItem[])` - Replaces the options in the given dropdown with the list items.  Used in various get methods such as getCountry, getState, etc.
* `bootstrapValidate(id: string)` - Applies bootstrap was-validated class
* `ajax(url: string, options?: { [key: string]: any }, message?:any)` - Ajax helper function for making ajax calls.  This also triggers the event `ajax-after` once complete.