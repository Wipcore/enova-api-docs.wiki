![Wipcore](https://github.com/Wipcore/enova-api-docs/blob/master/wipLogoAndText.png)

## Running the API
### Folder structure
When published, the API will have a folder structure like this:

![image](https://github.com/Wipcore/enova-api-docs/blob/master/folderStructure.PNG)
 
**Addin** – This folder contains any extensions to the API. Se extension section.  

**Configs** – This folder contains all config files. Se configuration section below.  

**SwaggerDocs** – This folder contains .xml documents with code comments, that are used to document the API in swagger.  

**wwwroot** – Contains web.config, which is usually empty. This is the folder IIS should be pointed to.  

### Quick start
To quickly start the API one can run Wipcore.Enova.Api.WebApi.exe in the root folder. By default, this will launch the API at [http://localhost:5000](http://localhost:5000). This is useful for testing.
### IIS
To setup the API to run with IIS, create a site that points to the wwwroot folder. The application pool should be set to **No Managed Code**.

### Configurations
All configurations for the API resides in the config folder. These are:

**NLog.config** – Configurations for nlog, the logging framework.  

**marketConfiguration.json** – Settings for culture values which can be referenced in requests, see market parameter.  
Example:
```json
 {
  "default": {
    "language": "sv",
    "currency": "sek",
    "taxrule": "STANDARD_TAX",
    "thousandseparator": ",",
    "decimalseparator": "."
  },
  "sv": {
    "language": "sv",
    "currency": "sek",
    "taxrule": "STANDARD_TAX"
  },
  "eu": {
    "language": "en",
    "currency": "euro",
    "taxrule": "STANDARD_EN"
  }
}
```
Specifying **sv** as the market used will give the values of **sv** for language, **sek** for currency and **standard_tax** for taxation rules. These are identifiers for the relevant objects in Enova. Any new markets can be added to this list. Default is used when no market is specified. Note that values for language and currency can be overwritten by query parameters as well as any values saved on the logged in user.

**templateConfiguration.json** – This file contains settings for how queries to the API should be handled. First the type of object is specified, for example EnovaBaseProduct. When the API reads the configuration it will look first for the specific type it is handling, but if that is not found it will look for base types. Thus if handling WebfoundationProduct it will look first for settings for WebfoundationProduct and then for EnovaBaseProduct, and so on.  
Then the name of the template is specified, which matches the template query parameter. Default is used for when no template name is specified. Under this, settings for query parameters are specified, which will be used when no explicit parameters are given. See [Using the Api, Query](#using-the-api--query) for more information.   
Example:
```json
{
    "enovabaseproduct": {
        "default": {
        "properties": "Identifier,Name,DescriptionShort,PriceExclTax,PriceInclTax,
                        IsDiscounted,ListPriceInclTax"     
        },
        "price": {
        "properties": "Identifier,PriceExclTax,PriceInclTax,IsDiscounted,
                        ListPriceInclTax,ListPriceExclTax"
        }
    },
}
```
When querying products and asking for template price, the properties listed under price will be used. Other settings like sort, filter, page and size can also be specified, but are rarely as relevant as properties.  

**Systemsettings.xml** – This file contains settings for Enova, which in earlier versions were listed under the certificate in the registry.  

**Certificate** – The certificate is also placed here. The file is named by the key of the certificate.  

**Key-******.xml** – This is the key used to protect authentication cookies. If none exists a new key will be automatically generated.  

**Appsettings.json** – Settings for the API which are not covered by other files. Here the connection string to Enova is specified along with other Enova values such as log path. Other values:  
- `ApiSettings:PathToAddins` – Change the folder where addins reside.  
- `ApiSettings:PathToSwaggerDocs` – Change the folder where swaggerdocs reside.  
- `ApiSettings:UseSwagger` – True or false to enable or disable swagger. Defaults to true. 
- `EnovaSettings:NewShippingStatus` – Set the default new shipping status for new orders.  
- `Auth` – Settings for authentication, as described under authentication section.  
- `Cache` – Settings to enable or disable cache, as well as specify how long the cache should hold. Caching applies to all get requests for objects.   

**Localappsettings.json** – Settings in this file will override settings in appsettings.json and can be used to quickly change to a test environment, or to have different settings on a local development machine. This file should not be present in a production environment.  

**Customsettings.json** – Optional file. Add any settings here that are needed for addins to the API. 

### Diagnostics
When the system is running it is possible to get diagnostic information from it. 

Go to URL **/NodeInfo** for information about the EnovaNode/WipclusterPeer that the API is running. 

Go to **/IsEnovaAlive** to check Enova status – it returns true if the enova system has updated its heartbeat column in the WipClusterPeer database table during the last minute. 

Go to **/MonitorInfo** to get a list of performance data, such as total number of customer logins, number of sessions, number of SQL statements / second, and more. 

###### _Wipcore AB | Kilsgatan 4, SE-411 04 Göteborg | T: +46 31 762 30 00 | info@wipcore.se | www.wipcore.se_