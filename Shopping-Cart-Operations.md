The default Javascript shoppingCart can be retrieved through
`var shoppingCart = InitializeEcommerceService('ShoppingCart')`

This allows you to remove or update cart items, as well handling the cart totals.

## View-Component
The entire shopping cart, including all elements can be called in via this View-Component:
```csharp 
@await Component.InvokeAsync("Generic.Ecom.ShoppingCart")
```

You can customize the various views, outlined in the customization wiki page.  We will include individual sections though if you wish to have more control.

# updateTotals

This call updates the totals input elements.  By default, it looks for a block HTML element (div, span, section, etc) with id 'free-shipping-promotion' and one with 'cart-totals' to populate the content.


## JS Event
---

``` javascript
shoppingCart.updateTotals();
```

This is automatically called by default when an item is removed from the cart, the cart is updated from the checkout screen.

## Template/Views
The updateTotals ia integrated already, and the elements, within the [Generic.Ecom.ShoppingCart](https://github.com/HBSTech/GenericEcommerce/blob/master/EcommerceAreas/ShoppingCart/Views/Index.cshtml) template, and uses the views [_CartTotals.cshtml](https://github.com/HBSTech/GenericEcommerce/blob/master/EcommerceAreas/ShoppingCart/Views/_CartTotals.cshtml) and [_TotalTillFreeShipping.cshtml](https://github.com/HBSTech/GenericEcommerce/blob/master/EcommerceAreas/ShoppingCart/Views/_TotalTillFreeShipping.cshtml).

## View-Component
Using .Net Core, you can call the below view components to add the html elements to your rendering

``` csharp
@if (Model.RemainingAmountForFreeShipping > 0)
{
	<partial name="@EcommerceOptions.CartTillFreeShippingPartialView" />
}
```

``` csharp
<form action="@ecommerceOptions.CheckoutUrl()" method="post">
	<partial name="@EcommerceOptions.CartTotalsPartialView" />
</form>

```


# updateItem
This method are for when you want to update the quantity of a cart item.

## JS Event
---
``` javascript
var cartItemEvent = new CustomEvent("update-cart-item", {
	detail: {
		"ID": id, // COM_ShoppingCartItem.ShoppingCartItemID
		"SKUID": skuid, // COM_SKU.SKUID
		"Quantity": quantity,
		"priceEl": priceSelector // HTML element that the price value will be placed once updated
		}
});

shoppingCart.updateItem(cartItemEvent);
```

## Html Helpers
The shoppingCart has an `updateItemEvent(el: HTMLElement)` that is triggered on the change of the `.cart-item-units` input field.  It then looks to a parent `.cart-item` element, and grabs the child inputs with names `ID`, `SKUID`, and `Units`, along with the `.cart-item-subtotal span` to handle the update.

Your HTML should look like this if you wish to implement yourself:

``` html
<div class="cart-item">
        <input type="hidden" name="ID" value="142">
        <input type="hidden" name="SKUID" value="2">
        <div class="cart-item-image">
                ...
        </div>
        <div class="cart-item-info">
            ...
        </div>
        <div class="cart-item-amount">
            <span>Qty</span>
            <input type="number" min="0" step="1" name="Units" value="1" class="form-control cart-item-units">
        </div>

        <div class="cart-item-remove">
            <a href="#" class="btn btn-default cart-item-remove-btn" title="Remove">Remove</a>
        </div>

        <span class="field-validation-valid red" data-valmsg-for="142" data-valmsg-replace="true"></span>
    </div>
    <div class="cart-item-subtotal">
        <span>$15.00</span>
    </div>
</div>
```

## View-Component
You can call this view component to render out the proper structure.

``` csharp
@foreach (var cartItem in Model.CartItems)
{
	<partial name="@EcommerceOptions.CartItemPartialView" model="@cartItem" />
}
```


# removeItem
This method is for when you want to remove the quantity of a cart item.

## JS Event
---
``` javascript
var cartItemEvent = new CustomEvent("update-cart-item", {
	detail: {
		"ID": id, // COM_ShoppingCartItem.ShoppingCartItemID
		"SKUID": skuid, // COM_SKU.SKUID
		"Quantity": quantity,
		"priceEl": priceSelector // HTML element that the price value will be placed once updated
		}
});

shoppingCart.updateItem(cartItemEvent);
```

## Html Helpers
The shoppingCart has an `remoteItemEvent(el: HTMLElement)` that is triggered on the click of the `.cart-item-remove-btn` element field (or it's parent).  It then looks to a parent `.cart-item` element, and grabs the child input with names `ID` and uses it's value to create and handle the remove event.

Your HTML should look like this if you wish to implement yourself:

``` html
<div class="cart-item">
        <input type="hidden" name="ID" value="142">
        <input type="hidden" name="SKUID" value="2">
        <div class="cart-item-image">
                ...
        </div>
        <div class="cart-item-info">
            ...
        </div>
        <div class="cart-item-amount">
            <span>Qty</span>
            <input type="number" min="0" step="1" name="Units" value="1" class="form-control cart-item-units">
        </div>

        <div class="cart-item-remove">
            <a href="#" class="btn btn-default cart-item-remove-btn" title="Remove">Remove</a>
        </div>

        <span class="field-validation-valid red" data-valmsg-for="142" data-valmsg-replace="true"></span>
    </div>
    <div class="cart-item-subtotal">
        <span>$15.00</span>
    </div>
</div>
```

## View-Component
You can call this view component to render out the proper structure.

``` csharp
@foreach (var cartItem in Model.CartItems)
{
	<partial name="@EcommerceOptions.CartItemPartialView" model="@cartItem" />
}
```