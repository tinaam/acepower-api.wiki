Welcome to the acepower-api wiki!

# Some notes for oscar modeling

## order 
order lines (no order lines for the time being)
https://stackoverflow.com/questions/10367206/what-is-a-order-line

## line price
### attribute
> attribute is an extra on the model without changing db
### option 
> option is just for specifying its value ranges
### AttributeOptionGroup as an attribute to a product for choice field
## discount
discount => offer + voucher (usually precisely to the amount)

both apply to basket stage
* voucher active
* offer passive 


## Payment event
for three types => paid, failed, refunded,

## headersessionmiddleware
after login need to store the session-id in the storage

after place order get a payment callback url
this url will go through the wx document 

## a reasonable order processing example
http://django-oscar.readthedocs.io/en/releases-1.5/howto/how_to_set_up_order_processing.html#example

## payment
refer to another link

## event
utilize shipping event for countdown

## basket stratety
subclass strategy selector for stockrecord and product
sku in stockrecord as room num

## partner.PartnerAsset
partner.asset as an order line attribute
```sh
    serial_num
    state
    cost
    purchased_at
    expiring_at
    maintainer
    maintainer_phone
    partner
    stockrecord
```

partner_code + sn => asset
