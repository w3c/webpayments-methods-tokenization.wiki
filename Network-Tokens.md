## Introduction to Network Tokens

Networks like MC, VISA etc. tokenize the credit card and debit cards. The intention is to make sure that user's credit card does not go into merchants environment. Merchants or PSP (Payment Service Provider) could use the tokens to process the payment along with some cryptographically generated data called as cryptogram which increases security. The other advantage is merchant or PSP does not need to be PCI compliant for processing tokens. 

Please refer this link for more details - https://www.emvco.com/emv-technologies/payment-tokenisation/ 

## Ecosystem

### Merchant

### Mediator

### Payment App Provider

### Acquirer



## Subsequent card usage of Network Token
![subsequent card flow](https://github.com/w3c/webpayments-methods-tokenization/blob/gh-pages/diagrams/tokenization.png)

# Add card

```webidl
dictionary TokenizationRequest {
    required DOMString                      merchantId;
    optional TokenProviderEnvironment       environment;
    equired DOMString                       cardData;
    optional Boolean                        oneTimeUse;
    optional DOMString                      tokenType;

};

dictionary TokenProviderResponse {
             DOMString       cardToken; // renamed to just paymentToken
             Boolean         oneTimeUse; // this flag will come always true
  optional   DOMString       tokenExpiryDate; // new
  optional   DOMString       cryptogram; // new
  optional   DOMString       lastFourOfFPAN; // new
  optional   DOMString       trid;  // new
};
```

# Subsequent checkout

```webidl
  //new
  enum CardType {
    "credit",
    "debit",
    "prepaid"
};

  enum supportedNetworks {
    "master"
    "discover"
    "visa"
    "amex"
    "unionpay"
    "jcb"

};




  dictionary NetworkTokenizedCardRequest {
             sequence<DOMString>       supportedNetworks;
             sequence<CardType>        supportedTypes;
             DOMString                 amount; // new in minor currency
             DOMString                 currency; // new ?? format
    required DOMString                 merchantPublicKey; // This will be used for encryption of network token
};

  dictionary NetworkTokenizedCardResponse {
             DOMString       cardholderName;
    required DOMString       cardToken; // renamed - This is DPAN
    required DOMString       tokenProviderURL; // new
    required DOMString       tokenExpiryDate;  // new required for Tokenized card- (MM-YY)
    required DOMString       cryptogram;   // new - required for Tokenized card
    required DOMString       lastFourOfFPAN;  // new - required for Tokenized card
    required DOMString       trid;   // new - required for Tokenized card
    required DOMString       typeOfCryptogram;   // required for Tokenized card -new - UCAF/ICC
};

```


Example Payment request from merchant -

```webidl
var supportedInstruments = [
  {
    supportedMethods: ['network-tokenized-card']
    data: {
      supportedNetworks: ['amex', 'discover', 'mastercard', 'visa'],
      supportedTypes: ['credit', 'debit'],
      amount : 250.00, 
      currency : 'USD,
      merchantPublicKey : 'https://merchant.com/publickey'
    }
  },
  ...,
];
```