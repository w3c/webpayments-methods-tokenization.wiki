# Gateway Tokenization

Merchants often choose to use gateways to handle credit card payments. This increases security for end users, merchants and allows for multiple payment models for when the card is not present, as gateways often allow re-use of those cards.

The following diagram demonstrates a sequence of client and server-side interactions leading to the generation and storage of tokens on first time use.

![gateway tokenization requests 1](https://cloud.githubusercontent.com/assets/9365/26812915/8dcef2bc-4a2f-11e7-98c3-eea00ea5b178.png)

## Payment Method Declaration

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

## Tokenization

### Request
Following steps 3, 4 and 5, assuming the user chooses a gateway tokenized payment method, the browser will contact the gateway with the parameters provided in the payment method declaration configuring the gateway.

The browser will send a request to `gatewayURL`, passing the parameters `merchantId` and `environment`, but will also send a Base64-encoded encrypted hash, using the `publicKey` provided, of the `basic-card` information that would have been sent to the merchant as per the [`BasicCardResponse` specification](https://www.w3.org/TR/payment-method-basic-card/#basiccardresponse).

It would look something like:
```javascript
dictionary TokenizationRequest {
    required DOMString       merchantId;
             DOMString       environment;
    required DOMString       cardData;
}
```

Where cardData is a base-64 encoded string of encrypted data of the following data structure:

```javascript
dictionary TokenizedCard {
             DOMString       cardholderName;
    required DOMString       cardNumber;
             DOMString       expiryMonth;
             DOMString       expiryYear;
             DOMString       cardSecurityCode;

             PaymentAddress? billingAddress;
};
```
### Response

This section describes steps 7, and 8.

The gateway responds with a single parameter: a `nonce`. The implementation of the generation of this `nonce` is left to the gateways.

```javascript
dictionary GatewayResponse {
             DOMString       nonce;
}
```

Upon receiving this `nonce`, the browser should generate and store a `gateway-merchant-identifier` for the combination of the:
* card
* gateway
* merchant checkout page origin

This `gateway-merchant-identifier` will be persisted for subsequent use.

## Payment Request Response
