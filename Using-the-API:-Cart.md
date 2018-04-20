![Wipcore](https://github.com/Wipcore/enova-api-docs/blob/master/wipLogoAndText.png)

## Using the API, Cart
### Request model
To create a cart, send a put request to `/api/carts`. A cart might look like this:

```json
{
"Identifier":"unittestcartNoSave",
"CustomerIdentifier":"69990002",
"ProductCartItems":[
{
       "ProductIdentifier":"GF_GPU_880",
       "Quantity":1,
       "MarkForDelete":false,
       "Comment":""
},
{
      "ProductIdentifier":"KarinkjolenArtikel",
      "Quantity":6,
      "MarkForDelete":false,
      "Comment":""
}
],
"NewShippingType":"OrdinaryShipment",
"NewPaymentType":"InvoicePaymentIdentifier",
"PromoCode":"kjol"
}
```

Most of these parameters are optional; there is no need to specify cart items that are not needed. Many carts might contain nothing but product rows. 

A request such as the one above could be to create a new cart, or it could mofidy an old cart. To remove a cart item from an already existing cart, use `MarkForDelete = true` for the row.

In response to the request above, the server might respond with the following:

```json
{
"Identifier":"unittestcartNoSave",
"CustomerIdentifier":"69990002",
"ProductCartItems":[
{
     "ID":0,
     "ProductID":443023,
     "Identifier":"",
     "ProductIdentifier":"GF_GPU_880",
     "PriceExclTax":5000,
     "PriceInclTax":6250,
     "PriceExclTaxString":"5 000,00 kr",
     "PriceInclTaxString":"6 250,00 kr",
     "TotalPriceExclTaxString":"5 000,00 kr",
     "TotalPriceInclTaxString":"6 250,00 kr",
     "Quantity":1,
     "Comment":"",
     "Name":"Geforce 880"
},
{
     "ID":0,
     "ProductID":5704,
     "Identifier":"",
     "ProductIdentifier":"KarinkjolenArtikel",
     "PriceExclTax":160,
     "PriceInclTax":200,
     "PriceExclTaxString":"160,00 kr",
     "PriceInclTaxString":"200,00 kr",
     "TotalPriceExclTaxString":"960,00 kr",
     "TotalPriceInclTaxString":"1 200,00 kr",
     "Quantity":6,
     "Comment":"",
     "Name":""
}
],
"PromoCartItems":[
{
     "ID":0,
     "PromoID":443005,
     "Identifier":"",
     "PromoIdentifier":"Kjol Promo",
     "PriceExclTax":-160,
     "PriceInclTax":-200,
     "PriceExclTaxString":"-160,00 kr",
     "PriceInclTaxString":"-200,00 kr",
     "TotalPriceExclTaxString":"-160,00 kr",
     "TotalPriceInclTaxString":"-200,00 kr",
     "Quantity":1,
     "Comment":"",
     "Name":""
}
],
"ShippingCartItem":{
     "ID":0,
     "ShippingID":5724,
     "Identifier":"",
     "ShippingIdentifier":"OrdinaryShipment",
     "PriceExlTax":50,
     "PriceInclTax":62.5,
     "PriceExclTaxString":"50,00 kr",
     "PriceInclTaxString":"62,50 kr",
     "Name":""
},
"PaymentCartItem":{
     "ID":0,
     "PaymentID":443131,
     "Identifier":"",
     "PaymentIdentifier":"InvoicePaymentIdentifier",
     "PriceExlTax":0,
     "PriceInclTax":0,
     "PriceExclTaxString":"0,00 kr",
     "PriceInclTaxString":"0,00 kr",
     "Name":""
},
"TotalPriceInclTax":7312.5,
"NewShippingType":"",
"NewPaymentType":"",
"PromoCode":""
}
```

As seen the server has applied the cart items, including payment, shipping and promos, and calculated the cost of each row and the full cart. It has also filled in more information such as the name of each cart item. 

Often there is a need to calculate the value of a cart without saving it to the database. Use the flag `calculateOnly=true` for this purpose. 

Retriving a cart is as simple as making a get request. By default `ProductItems` are returned, but it’s easy to get other cart rows as well by adding for example `PaymentCartItem` to the query string: `/api/carts/mycartidentifier?Properties=+PaymentCartItem`

###### _Wipcore AB | Kilsgatan 4, SE-411 04 Göteborg | T: +46 31 762 30 00 | info@wipcore.se | www.wipcore.se_