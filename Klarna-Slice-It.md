Klarna Slice it is only till version 1.x.x available.

It allows your customers to order in your shop, and pay the amount in installments.


- [Configuration](#Configuration)
- [Workflow](#Workflow)
- [Shipping an order](#Shipping-an-order)

## Configuration
Klarna is a flexible payment solution, which allows your customers various, flexible, ways to pay.

With Mollie you can integrate Klarna: Slice it quickly and start processing payments right away.

Klarna Pay Slice it is integrated like every other payment method in OXID.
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

You mark a Klarna order as shipped as you would with every other order in OXID. Open the order and switch to the main tab. 
Enter the tracking code, save it and then click the "Ship now" button.
