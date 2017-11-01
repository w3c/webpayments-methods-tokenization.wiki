## Introduction to Network Tokens

Networks like Mastercard, VISA etc. tokenization services for credit cards and debit cards. The intention of tokenization is to ensure that card numbers are not exposed to potentially insecure merchant systems environments. Merchants or PSPs (Payment Service Provider) may use tokens to process a payment along with some cryptographically generated data called as cryptogram which increases security. Merchant or PSPs supporting network tokenization may not necessarily need to be PCI compliant in order to process payments using tokens. 

Please refer this link for more details - https://www.emvco.com/emv-technologies/payment-tokenisation/ 

## Ecosystem - Participants

### Merchant

Merchant offers shopping experience to the customer. Merchant invokes the payment request to the mediator after checking eligibility of the browser. E.g. Walmart 

### Mediator

Mediator is where merchant's application is running and receives the payment request. This is browser like Chrome. Mediator on receiving checks which supported payment application are there for given payment method. Then invokes the payment application.  


### Payment Application

Payment Application is store value of payment instrument and is responsible for the authentication of the user. It is mobile application installed on the mobile device. On receiving payment request from mediator, Payment application authenticates user and sends payment request response to mediator. This can be bank or wallet. For E.g.  CapitalOne, MasterPass

### Payment Application Provider

Payment Application Provider is provider for the payment application. It hosts the backend for the payment application which is optional for some payment application. 

### Acquirer or PSP

Acquirer or PSP processes the payment using the payment instrument shared by the payment application provider. 

## Checkout with Payment Application that contains payment instrument
![subsequent card flow](https://github.com/w3c/webpayments-methods-tokenization/blob/gh-pages/diagrams/tokenization.png)

### Request Parameters

| Name              | Description        |   Required/Optional | 
|-------------------| -------------------|---------------------|
| supportedNetworks | Network of the card| Yes                 |
| supportedTypes    | Type of Card E.g. credit | Yes           |
| amount | Amount in minor currency | Yes |
| currency | Currency of Amount. Format ISO 4217| Yes |
| publicKeyProviderURL | URL to fetch Certificate signed by CA.
                         Used in encryption of response. | Yes


## Request and Response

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
    required DOMString                 publicKeyProviderURL; // This will be used for encryption of payment credential
};

  dictionary PaymentTokenCardResponse {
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