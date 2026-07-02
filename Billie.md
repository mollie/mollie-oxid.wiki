Grow your revenue offering business customers the best checkout experience with their preferred payment methods and flexible terms while you enjoy upfront payment and zero risk, with the leading Buy Now, Pay Later solution for B2B.


- [Configuration](#Configuration)
- [Workflow](#Workflow)
- [Shipping an order](#Shipping-an-order)

## Configuration
With Mollie you can integrate Billie quickly and start processing payments right away.

Billie is integrated like every other payment method in OXID.
So you can set anything you would also configure for other payments.

So start by activating the payment method in OXID.


## Workflow
When a user starts a checkout with Klarna, the Mollie Plugin will send the whole order information (customer + line items) to Klarna for further verification.

This means, there is a chance, that Klarna declines the customer due to some risk and identity checks!

If the customer and order is approved by Klarna, your OXID shop will get the status "authorized" for the payment.

**So why "authorized" and not "paid"?**

Klarna works a bit different.

It starts with "authorized". 

To get the money as a merchant from Klarna, you need to mark your order as "shipped". 
This will trigger the rest of the payment workflow which includes the transitioning to "paid" and that you get your money.


## Shipping an order
We learned that you need to mark your order as "shipped" to continue with the order flow.

You mark a Billie order as shipped as you would with every other order in OXID. Open the order and switch to the main tab. 
Enter the tracking code, save it and then click the "Ship now" button.

### API Methods
With this payment method you can choose which Mollie API you want to use:

- [Payment API](https://docs.mollie.com/payments/overview)
- [Order API](https://docs.mollie.com/orders/overview) only till version 1.x.x available

For more information about the APIs just click the links above.