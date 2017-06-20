# Tokenization using Token Providers

Merchants often choose to use token providers such as gateways to handle credit card payments. This increases security for end users, merchants and allows for multiple payment models for when the card is not present, as token providers often allow re-use of those cards.

The following diagram demonstrates a sequence of client and server-side interactions leading to the generation and storage of tokens on first time use.

![provider tokenization requests](https://user-images.githubusercontent.com/9365/27319956-dc476a9a-5548-11e7-8b9e-5f726fd4c126.png)


## Payment Method Declaration

In step 2 of the diagram, the merchant's backend responds to a user request with a checkout page containing token provider parameters.

These parameters contain information in addition to what's specified in [`basic-card`](https://www.w3.org/TR/payment-method-basic-card/):

* `merchantId`, required. Serves to identify the merchant at the token provider
* `tokenProviderURL`, required. API endpoint which will be invoked in order to obtain data to be returned to the merchant
* `publicKey`, required. A public key that will be used to encrypt card data sent to the token provider
* `environment`, optional. An optional parameter sent to the token provider used to denote a sandbox or live environment

An example token provider tokenized payment method specification which would be given to the payment request API:

```webidl
enum CardType {
    "credit",
    "debit",
    "prepaid"
};

enum TokenProviderEnvironment {
    "test",
    "production"
};

dictionary TokenProviderParameters {
    required DOMString                    merchantId;
    required DOMString                    publicKey;
    required DOMString                    tokenProviderURL;
    optional TokenProviderEnvironment     environment;
};

dictionary ProviderTokenizedCardRequest {
             sequence<DOMString>       supportedNetworks;
             sequence<CardType>        supportedTypes;
    required TokenProviderParameters   tokenProviderParameters;
};
```

This will materialize in Javascript as follows:

```javascript
var supportedInstruments = [
  {
    supportedMethods: ['provider-tokenized-card']
    data: {
      supportedNetworks: ['amex', 'discover','mastercard','visa'],
      supportedTypes: ['credit', 'debit'],
      tokenProviderParameters: {
        merchantId: 'ZWMQtaTEyVDb8]FKdNaVmVj2yy;rNG',
        publicKey: 'live_DmF7xVDZKAUpkY]sxjidtRg@6dVPLt',
        tokenProviderURL: 'https://my.payment-gateway.com/webpayment/tokenize',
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
Following steps 3, 4 and 5, assuming the user chooses a provider tokenized payment method, the `Payment Handler` will contact the token provider with the parameters provided in the payment method declaration configuring the token provider.

The `Payment Handler` will send a request to `tokenProviderURL`, passing the parameters `merchantId` and `environment`, but will also send a Base64-encoded encrypted hash, using the `publicKey` provided, of the `basic-card` information that would have been sent to the merchant as per the [`BasicCardResponse` specification](https://www.w3.org/TR/payment-method-basic-card/#basiccardresponse).

It would look something like:
```webidl
dictionary TokenizationRequest {
    required DOMString                      merchantId;
    optional TokenProviderEnvironment       environment;
    required DOMString                      cardData;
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

The token provider responds with a single parameter: an `instrumentToken`. The implementation of the generation of this `instrumentToken` is left to the token providers.

```webidl
dictionary TokenProviderResponse {
             DOMString       instrumentToken;
};
```

Upon receiving this `instrumentToken`, the `Payment Handler` should generate and store a `token-provider-merchant-identifier` for the combination of the:
* card
* token provider
* merchant checkout page origin

This `token-provider-merchant-identifier` will be persisted for subsequent use.

## Payment Request Response

This section describes steps 9, 10, 11, 12, 13 and 14 in the diagram.

After the `instrumentToken` is obtained and the `token-provider-merchant-identifier` generated, the payment request API returns data similar to what would be returned by `basic-card`.

```webidl
dictionary ProvifrtTokenizedCardResponse {
             DOMString       cardholderName;
    required DOMString       tokenizedCardId;
    optional DOMString       bankIdentificationNumber;
    optional DOMString       instrumentToken;
    required DOMString       tokenProviderURL;
             PaymentAddress? billingAddress;
};
```
In the diagram above, the merchant will then use the `instrumentToken` to obtain the token generated by the token provider via server to server interaction.

The implementation of this interaction will be up to the merchant and the token provider. The token provider could also send the actual token to the client if desired, although it would entail trusting the client's computer not to be compromised in the case of long lived tokens.

A response code will be sent to the merchant checkout page indicating success or failure, as per the Payment Request API.

## Subsequent card usage

When the `Payment Handler` finds the same card, token provider and merchant origin combination, it no longer needs to obtain an `instrumentToken` from the token provider.

In which case, the interactions will manifest as follows:

![tokenization provider subsequent requests](https://user-images.githubusercontent.com/9365/27319913-aa8da4ba-5548-11e7-83cc-3b7412fe8f58.png)

## Exceptions

In case either the token provider or the merchant encounter exceptions, they should be handled as one entity.

i.e. the error handling should be no different than the current implementation in Payment Request when there was only one network entity to be reached.

This will minimize UX issues