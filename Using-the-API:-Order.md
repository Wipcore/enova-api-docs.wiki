![Wipcore](https://github.com/Wipcore/enova-api-docs/blob/master/wipLogoAndText.png)

## Using the API, Order
To create an order, make a put request to `/api/carts/createorder` with the model of your order, as specified under the cart section above. This request will return the `id` of your new order. This `id` can then be used to retrive the order with a get request: `/api/orders/mynewid`

Updates to already existing orders are limited; it is not possible to change what rows are included on the order. Instead the old order should be scrapped and a new order created, since this will preserve a copy of the original order. It is possible to update the order status of the order by the status property though. Example put:

```
{
  "Identifier" : "myorder",
  "ShippingStatus" : "MyNewShippingStatus",
  ...
}
```

If a status is not specified when the order is first created, then the status `New_Internet` will be used. To change the default status, set the config value `EnovaSettings:NewShippingStatus` in `appsettings.json` (see section covering configurations).

It is also possible to update other direct properties on an order, such as `FirstName`. 

###### _Wipcore AB | Kilsgatan 4, SE-411 04 Göteborg | T: +46 31 762 30 00 | info@wipcore.se | www.wipcore.se_