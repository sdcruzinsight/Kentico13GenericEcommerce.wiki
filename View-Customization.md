A common customization point is the view rendering of the Generic Ecommerce.  The default implementation has it's views compiled in the projects Razor Class Library, meaning that you can't directly modify them.  However, every place that calls a view gets the view path from the [EcommerceOptions](https://github.com/HBSTech/GenericEcommerce/blob/master/EcommerceOptions.cs) static strings.

During the startup, you can set these static strings on this class to point to your own custom view paths, which will then adjust all renderings to use that new view path.

## Steps to implement custom Views

1. Create your new View you want to overwrite (you can start with the existing view and modify from there if you wish)
2. In your `Startup`'s `Configure(IApplicationBuilder app)` method, set the EcommerceOptions.[TheViewYouWantToOverwrite] to your view path.

```csharp

public Startup {
	...
	public void Configure(IApplicationBuilder app) {
		...
		// Set to custom Views
		EcommerceOptions.CartItemPartialView = "~/Views/Ecommerce/_CartItem.cshtml";
		EcommerceOptions.CheckoutCartPartialView = "~/Views/Ecommerce/_CheckoutCart.cshtml";
		EcommerceOptions.CheckoutView = "~/Views/Ecommerce/CheckoutContainer.cshtml";
	}
}
```