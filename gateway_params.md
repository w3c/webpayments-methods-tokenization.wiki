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

```webidl
enum CardType {
    "credit",
    "debit",
    "prepaid"
};

enum GatewayEnvironment {
    "test",
    "production"
};

dictionary GatewayParameters {
    required DOMString                merchantId;
    required DOMString                publicKey;
    required DOMString                gatewayURL;
    optional GatewayEnvironment       environment;
};

dictionary GatewayTokenizedCardRequest {
             sequence<DOMString>       supportedNetworks;
             sequence<CardType>        supportedTypes;
    required object                    gatewayParameters;
};
```

This will materialize in Javascript as follows:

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
];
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
```webidl
dictionary TokenizationRequest {
    required DOMString                merchantId;
    optional GatewayEnvironment       environment;
    required DOMString                cardData;
};
```

Where cardData is a base-64 encoded string of encrypted data of the following data structure:

```webidl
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

```webidl
dictionary GatewayResponse {
             DOMString       nonce;
};
```

Upon receiving this `nonce`, the browser should generate and store a `gateway-merchant-identifier` for the combination of the:
* card
* gateway
* merchant checkout page origin

This `gateway-merchant-identifier` will be persisted for subsequent use.

## Payment Request Response

This section describes steps 9, 10, 11, 12 and 13 in the diagram.

After the `nonce` is obtained and the `gateway-merchant-identifier` generated, the payment request API returns data similar to what would be returned by `basic-card`.

```webidl
dictionary GatewayTokenizedCardResponse {
             DOMString       cardholderName;
    required DOMString       tokenizedCardId;
    optional DOMString       bankIdentificationNumber;
    optional DOMString       gatewayNonce;
    required DOMString       gatewayURL;
             PaymentAddress? billingAddress;
};
```

The merchant will then use the nonce to obtain the token generated by the gateway via server to server interaction.

A response code will be sent to the merchant checkout page indicating success or failure, as per the Payment Request API.

## Subsequent card usage

When the browser finds the same card, gateway and merchant origin combination, it no longer needs to obtain a nonce from the gateway.

In which case, the interactions will manifest as follows:

![gateway tokenization subsequent requests](https://cloud.githubusercontent.com/assets/9365/26814371/fbc0892a-4a39-11e7-8dac-06bed65bff7f.png)

## Exceptions

In case either the gateway or the merchant encounter exceptions, they should be handled as one entity.

i.e. the error handling should be no different than the current implementation in Payment Request when there was only one network entity to be reached.

This will minimize UX issues