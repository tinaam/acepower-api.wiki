product 

1 order <=> n payment source
some applications allow users to pay using multi sources, like cheque, credit card, gift cards

payment source tracks for multi-stages of payment, refer to paypal for example
https://www.paypal.com/us/selfhelp/article/What-does-the-status-of-my-sent-payments-mean-FAQ1211

so 
1 source <=> n transaction
transaction type => `authorised, debited, refund`
order status using pipeline to tracks

transaction status? =>check paypal status page, 
it's actually a list when payment processes in multi-stages


transaction for order and payment event for order line
in my acepower case, it's usually the same

but image that in a generic scenario, a user place an order to buy product from diff merchant 
then you will get the point for doing transaction and payment event

source, txn and event's `reference` should refer to the txn id of the payment gateway

PaymentEventType are pretty much like paypal payment status list

OrderSource in `transfer` section in django-oscar-accounts means PaymentSource 
since there is `order` in the context, I assume
just to keep track of money flow  


payment source `balance` how much to close this source
