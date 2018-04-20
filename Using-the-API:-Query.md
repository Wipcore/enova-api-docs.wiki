![Wipcore](https://github.com/Wipcore/enova-api-docs/blob/master/wipLogoAndText.png)

## Using the API, Query

### A simple example
The architecture of the API is straightforward; Enova types are mapped to resources that are easy to access. Products for example are mapped to /api/products, thus retrieving products can be done with a simple get request. Assuming the API is setup to answer under api.wipcore.se, this could be a request and response:
```
GET: http://api.wipcore.se/api/products
```
Response:
```
{
    Identifier: "JacketWomen_Wool",
    Name: "Jacka dam i Ull",
    DescriptionShort: "Jacka i dammodell med dragkedja och luva(Ull)",
    PrinceInclTax: 500,
    IsDiscounted: false,
    ListPriceInclTax: 500
},
{
    Identifier: "SlipInSandals_Cotton",
    Name: "Slip in-sandaler i Bomull",
    DescriptionShort: "Ett par sandaler i Bomull",
    PriceInclTax: 100,
    IsDiscounted: false,
    ListPriceInclTax: 100
},
{
    Identifier: "Jacket_Cotton",
...
```
To access **a single item**, write the identifier after the resource: 
 ```
 GET http://api.wipcore.se/api/products/slipinsandals_cotton
 ```
Response:
```
{
    Identifier: "SlipInSandals_Cotton",
    Name: "Slip in-sandaler i Bomull",
    DescriptionShort: "Ett par sandaler i Bomull",
    PriceInclTax: 100,
    IsDiscounted: false,
    ListPriceInclTax: 100
}
```

 
### Discoverability with Swagger
Other Enova resources can be accessed in a similar manner as products in the example above. To find out which requests are possible, go to URL api.wipcore.se/swagger/ . Swagger is a 3rd party component that documents the API. 

![image](https://github.com/Wipcore/enova-api-docs/blob/master/swaggerSnip.PNG)
 
Above one can see a list of resources. Opening one shows a list of operations. Opening an operation shows a list of parameters and a button to try a request. Many of the parameters are the same for all requests.

![image](https://github.com/Wipcore/enova-api-docs/blob/master/swaggerParameters.PNG)

### Filtering
The API provides a limited filtering capacity for simple requests; more advanced filters are better handled in specialized search engines, for example Elastic Search. Basic properties can be filtered on, example: **/api/products?filter=Name=jacket\*** will filter out all products with names that start with jacket. Nested properties can also be filtered upon: **/api/products?filter=DefaultSection.Name=Shoe\*** will filter out products that has a default section whose name starts with Shoe. The following operations can be used in a filter: **\>, \<, \>=, \<=, =, \<\>, \***.
Filters can be combined with AND or OR: **/api/products?filter=DefaultSection.Name=Shoe\* AND Name=NiceBoots**
Note: properties that exists on the item directly (for example as a column in the database) can be filtered on, while computed properties that are calculated for every request might not always work. See section about extensions, IPropertyMapper and ICmoProperty as well as special properties below.

### Sorting
Sorting works much like filters. For example **/api/products?sort=Name** sorts products according to name, while **/api/products?sort=Name desc** sort the products in the opposite order. **/api/products?sort=Name,Identifier** sorts first on Name, then on Identifier.

### Paging
If the response contains many products, paging might be needed. The **size** parameter specifies how many items should be returned in each chunk, while the **page** parameter specifies which numbered page to return. **/api/products?size=20&page=2** would return products 20-40 in a list, for example.  
The total number of objects, total number of pages, and links to the next/previous page of objects are included in the response headers.

### Selecting properties
The **properties** query parameter can be included to shape what data will be sent back in the response. **/api/products?properties=Name,Identifier,DescriptionShort** will return the three named properties. 
It is also possible to add more properties to the standard result by using the operator + in this way: **/api/products?properties=+DescriptionShort** which will include DescriptionShort as well as default properties in the response. 
To see all available properties, type: **properties=_all**  . Note: requesting this many properties might be slow, so it is only recommended for discovery purposes. 

### Special properties
Besides properties directly on the objects (like Name,Identifier etc.), there are also computed properties that can be used. Here follows a list of such properties, but note that more can be added through extensions as needed. Many of these properties can also be used when saving objects.

**IsDiscounted** – true if a product has a higher price on a pricelist marked as default, compared to the current price for the user.  

**ListPriceExclTax / ListPriceInclTax** – Price of a product on a pricelist marked as default, with or without tax.  

**PriceInclTax / PriceExclTax** – Price of a product for the current user, with or without tax.  

**Promos** – A dictionary of (identifier,name) of any promos directly related to a product. _NOTE: Cannot be used in a filter or for sorting_.  

**TotalStock** – Total stock of the product in all compartments. _NOTE: use URL /api/products/myproduct/stock for more stock information_.  

**TotalReserved** – Total reserved stock of the product in all compartments. _NOTE: use URL /api/products/myproduct/stock for more stock information_.  

**IsOwner** – True if a product is a variant family owner.  

**VariantOwner** – Identifier of any variant owner of a product.  

**Attributes** – Information of any attributes connected to the item. One can also use URL /api/products/myproduct/attributes for information about a products attributes. _NOTE: cannot be used in a filter or for sorting_.  

**SumInclTax** – The total price of a cart or order, with or without tax.  

**PricesInclTax / PricesExclTax** – Dictionary of (product-identifier, price) for all products on a pricelist, with or without tax.  

And many more.


### Language
There are several ways to set which language Enova will use when handling requests. Highest priority is given to the language parameter, where the desired language identifier can be specified like this: **/api/products?language=en** which will return products mapped with the English language.  
If the parameter is not set, then the language of the logged in user will be used. If no user is logged in, then the default language for the market will be used. See sections covering login and market configurations.

### Currency
Setting a currency works by the same rules as setting a language. **/api/products?currency=euro** would return products with prices given in euros.  

### Thousand Separator
This can be set to specify how thousands in a price string should be separated. Set it to ‘,’ for example to get a thousand as 1,000. Or set to ‘.’ To get 1.000.  

### Decimal Seperator
This works like the thousand separator, except it sets the separator for decimals instead. One and a half can be presented as 1,5 or 1.5, for example.


### Market
As noted above; language, currency and other culture information can also be specified by market. To select such a market configuration, add the identifier of the market to the query: **/api/products?market=sv**. The identifier matches the market specified in marketConfiguration.json. 

### Culture settings priority
As noted under the language section, when the API determines language, currency, etc., it prioritizes like this:
- If the setting is present in the request (I.E. language=sv), then use this setting.
- Otherwise, if a customer or admin is logged in, use the settings saved on that user.
- Otherwise, if a market is specified in request, use settings from that market.
- Otherwise, use settings from “default” in market configurations. 

### Request template
Often the same request is repeated many times. For example, every time someone goes to a certain product page, a similar request for products will likely be sent to the API. It is possible to save templates for such requests and refer to the identifier of that template, rather than specifying all parameters for every request. **/api/products?template=price** would select the price template, as specified in templateConfigurations.json.  

The template can specify many of the parameters described above, including **properties, filter, sort, page, size**.  

Note: If the parameter is explicitly given then it overrides any template. **/api/products?template=price&size=30** would always use size 30, regardless of what is written in the template.

### Cache
By default the API will cache identical requests until such a time as the data requested is changed. Asking for 20 products twice will return the response from the cache the second time, as an example. When a product is modified though, all cache for the product resource will be dropped so that the fresh result can be returned at the next request.  

If cache is not desired for a specific request it’s possible to turn it off by adding cache=false. I.e: /api/products?cache=false.  

“x-cache” in the response header notifies the client if the result was found in the cache or not.

###### _Wipcore AB | Kilsgatan 4, SE-411 04 Göteborg | T: +46 31 762 30 00 | info@wipcore.se | www.wipcore.se_