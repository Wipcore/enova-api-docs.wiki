![Wipcore](https://github.com/Wipcore/enova-api-docs/blob/master/wipLogoAndText.png)

## Extending the API
There are several ways to modify or add to the functionality of the API. All modifications should be built as `.dll` files and placed in the `addin` folder (see [[Running the API|Running the API]]). This includes standard **Enova** class extensions; for example `WebFoundation.Core.Dll` would be placed in this folder if `WebFoundation` is being used, as well as any custom product/order/cart/etc. type libraries.  

To modify the API it is recommended to reference `Wipcore.Enova.Api.Abstractions` for access to the interfaces and models that are used throughout the solution. To change the behaviour of the API you might also need to reference `Wipcore.Enova.Api.Abstractions.Internal`.

### Adding a custom computed property
The easiest way to extend the API is to add a custom property, which could be used to provide non-standard functionality. This could be anything from address information that depends on non-standard fields, or prices that depend on non-standard links to suppliers/companies/other customers etc. To add such a property, implement the interface `IPropertyMapper` for retrieving and saving the property, and `ICmoProperty` to use the property for filtering and sorting.

### IPropertyMapper
Implement the interface by specifying the names of the handled properties (which might be several if the mapper handles more than one property), which **Enova** type it applies to, which priority it has (which can be used to override already written property-mappers), and if it maps to **Enova**, from **Enova** or both. Finally implement `MapFromEnovaProperty` and/or `MapToEnovaProperty` to specify the mapping logic. 
Compile the mapper into a .dll and place in addins as specified above, and the mapper will be loaded when the API restarts. 

### ICmoProperty
It is a bit more complicated to enable filtering and sorting of a custom property. Sorting and filtering must be done at cmo object level for optimal speed, which can be done by implementing the interface `ICmoProperty` (which resides in `Wipcore.Core`). This works much like `IPropertyMapper` except its logic is in the `GetProperty` method. 
Coding at cmo-level requires a firm understanding of **Enova**. Thus it might be a better idea to implement advanced filtering and sorting in another system, for example `ElasticSearch`.

### Modifying API behaviour
To change a certain aspect of the API, one can implement a specific interface and use that implementation instead of the default one. Implement `IFilterService` to change filtering behaviour, for example, or implement `IProductService` to change product logic, etc.  

As a rule, one cannot derive from the default classes and override its members, one must provide the full implementation in a new class. This is done to make the separation between base functionality and extension clearer, and to simplify future updates. It is possible to use the default `ProductService` in your own `ProductService` and pass on any calls to it when desired. 

### Creating new resources
To create a new resource, or a new implementation for a standard resource, one can create a new controller. It is recommended to derive from `EnovaApiController` as it handles context settings and exceptions, and to use `IContextService` to access an _EnovaContext_, but it is not strictly required. The custom controller can be given a path in the API with the route attribute:  

```csharp
[Route("api/[controller]")]
public class CustomProductController : EnovaApiController
```

The above controller will answer at `api/customproduct/`  
Place the new controller in the `addin folder as all other extension code.

### Changing Autofac registrations
By default, all types with names that end in Mapper, Model or Service, as well as all types that implement Controller, will be registered in `Autofac`. That includes types in `addin` folder. If one desires greater control over registrations one can implement `IEnovaApiModule` and write custom registration code. It is possible to specify a priority on these modules. A higher number on the priority property will mean that the module is loaded after other modules with lower priority, which makes it possible to overwrite previous registrations. The default module has a priority of 0. 

###### _Wipcore AB | Kilsgatan 4, SE-411 04 Göteborg | T: +46 31 762 30 00 | info@wipcore.se | www.wipcore.se_