![Wipcore](https://github.com/Wipcore/enova-api-docs/blob/master/wipLogoAndText.png)

## Using the API, Customer
Creating or updating a customer is as simple as sending a put request to **/api/customers** with a dictionary of properties and values. Example:
```json
{
  "Alias": "halfman",
  "Password": "precious",
  "Firstname": "Bilbo",
  "Lastname": "Baggins",
  "Street": "Bag End",
  "City" : "Shire"
}
```

Other common properties are Email, Phone, CountryName, PostalAddress, PostalCode, RegistrationNumber, CoAddress, CompanyName, etc. If an identifier is not specified, then one will be generated for the new customer. 

Note: A new (not logged in) user can create a new customer (registration), but a customer cannot update any customer object that is not the same as the customer they are logged in as. 
