![Wipcore](https://github.com/Wipcore/enova-api-docs/blob/master/wipLogoAndText.png)

## Authentication
Many resources in the API are protected and require a valid login before they can be accessed. For example, listing customers and orders can only be done as an administrator, while a customer can only see orders, carts and other information that belongs to itself.

### Login
Login to the API by sending a post request to the Account controller. A login-request returns a status message and (if successful) the identifier of the user that has been logged in. It will also return the default language and currency of this user. In addition, it will return an **accesstoken** which can be resent by other applications for subsequent authorization.   

**LoginAdmin** – Login an EnovaAdministrator by alias and password.  

**LoginCustomer** – Login an EnovaCustomer by alias and password.   
Example:  
`POST /account/LoginCustomer`
```json
{
  "Alias": "Gollum",
  "Password": "precious"
}
```

**LoginCustomerWithAdminCredentials** – Login an EnovaCustomer by specifying the identifier of the customer and the username and password of an administrator.  

**Logout** by posting to /Account/Logout.  

**IsLoggedInAs** – Get information about the currently logged in user.  

### Authentication cookie
A successful login request will add an authentication cookie to the response header. This cookie should be sent back to the server on each request. If using a .NET http-client to login for example, then this client should be reused for subsequent requests for easy resending of the cookie. 
It is possible (but not necessary) to modify the settings for this cookie by adding values under “Auth” section in appsettings.json.  

**CookieName** – Change the name of the cookie.  

**CookieDomain** – Change the domain of the cookie.  

**SlidingExpiration** – Set true to enable sliding expiration for the cookie.  

**ExpireTimeMinutes** – Number of minutes before the cookie expires. Defaults to 120 minutes.  

**CookiePath** – Path of the cookie.  

**CookieSecure** – Set to true to deny any cookies sent without https. Recommended in   
**production** environment.   

**CookieHttpOnly** – Set to try to deny cookie access in javascript.   

**UseDpapiProtection** – Protects the encryption key so that it can only be read by the  
 windows user who generated it. Requires windows 2012 or later. Set to false to disable this security.

###### _Wipcore AB | Kilsgatan 4, SE-411 04 Göteborg | T: +46 31 762 30 00 | info@wipcore.se | www.wipcore.se_