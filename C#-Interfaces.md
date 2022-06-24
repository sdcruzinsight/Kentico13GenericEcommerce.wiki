As with any good design, all of the operations in the GenericEcommerce system are done through dependency injection, with Interfaces you yourself can implement and overwrite.

Since all source code is available as well, you can very easily copy one of the implementations and adjust as needed.  To use your own implementation, after you initialize the services (defaults), just implement your own:

```csharp
public  class Startup
{
	public  void ConfigureServices(IServiceCollection services)
	{
		...
		services.RegisterEcommerceServices(new EcommerceServiceConfiguration() { CheckoutUrl = "/Products/Checkout", ThankYouUrl = "/Products/Thank-You", UseCustomProductFields = true });

		// Implement your own
		services.AddScoped<ICartRepository, MyCustomCartRepository>();
		...
	}

}
```
## Available Interfaces
Available to you are:
* [ICartRepository](https://github.com/HBSTech/GenericEcommerce/blob/master/RepositoryLibrary/Interfaces/ICartRepository.cs) [[default implementation](https://github.com/HBSTech/GenericEcommerce/blob/master/RepositoryLibrary/Implementations/CartRepository.cs)]
* [ICheckoutRepository](https://github.com/HBSTech/GenericEcommerce/blob/master/RepositoryLibrary/Interfaces/ICheckoutRepository.cs) [[default implementation](https://github.com/HBSTech/GenericEcommerce/blob/master/RepositoryLibrary/Implementations/CheckoutRepository.cs)]
* [ISKURepository](https://github.com/HBSTech/GenericEcommerce/blob/master/RepositoryLibrary/Interfaces/ISKURepository.cs) [[default implementation](https://github.com/HBSTech/GenericEcommerce/blob/master/RepositoryLibrary/Implementations/SKURepository.cs)]
* [ICartService](https://github.com/HBSTech/GenericEcommerce/blob/master/ServiceLibrary/Interfaces/ICartService.cs) [[default implementation](https://github.com/HBSTech/GenericEcommerce/blob/master/ServiceLibrary/Implementations/CartService.cs)]
* [ICheckoutService](https://github.com/HBSTech/GenericEcommerce/blob/master/ServiceLibrary/Interfaces/ICheckoutService.cs) [[default implementation](https://github.com/HBSTech/GenericEcommerce/blob/master/ServiceLibrary/Implementations/CheckoutService.cs)]
* [IEcommerceServiceOptions](https://github.com/HBSTech/GenericEcommerce/blob/master/ServiceLibrary/Interfaces/IEcommerceServiceOptions.cs) [[default implementation](https://github.com/HBSTech/GenericEcommerce/blob/master/ServiceLibrary/Implementations/EcommerceServiceOptions.cs)]