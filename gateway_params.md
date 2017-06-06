# Gateway Tokenization

Merchants often choose to use gateways to handle credit card payments. This increases security for end users, merchants and allows for multiple payment models for when the card is not present, as gateways often allow re-use of those cards.

The following diagram demonstrates a sequence of client and server-side interactions leading to the generation and storage of tokens on first time use.

![gateway tokenization requests 1](https://cloud.githubusercontent.com/assets/9365/26812915/8dcef2bc-4a2f-11e7-98c3-eea00ea5b178.png)

# Payment Method Declaration

In step 2 of the diagram, the merchant's backend responds to a user request with a checkout page containing gateway parameters.

These parameters contain information in addition to what's specified in [`basic-card`](https://www.w3.org/TR/payment-method-basic-card/):

* `merchantId`, required. Serves to identify the merchant at the gateway
* `gatewayURL`, required. API endpoint which will be invoked in order to obtain data to be returned to the merchant
* `publicKey`, required. A public key that will be used to encrypt card data sent to the gateway
* `environment`, optional. An optional parameter sent to the gateway used to denote a sandbox or live environment

An example gateway tokenized payment method specification which would be given to the payment request API:

```javascript
var supportedInstruments = [
  {
    supportedMethods: ['gateway-tokenized-card']
    data: {
      supportedNetworks: ['amex', 'discover','mastercard','visa'],
      supportedTypes: ['credit', 'debit'],
      gatewayParameters: {
        merchantId: 'ZWMQtaTEyVDb8]FKdNaVmVj2yy;rNG',
        publicKey: 'live_DmF7xVDZKAUpkY]sxjidtRg@6dVPLt',
        gatewayURL: 'https://my.payment-gateway.com/webpayment/tokenize',
        environment: 'test'
      }
    }
  },
  ...,
]
var payment = new PaymentRequest(
  supportedInstruments,
  details,
  options
);
```

# Response params
