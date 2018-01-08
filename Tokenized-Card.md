# Tokenized Card Payment Method

Status: Draft

## Overview

Payment networks such as Mastercard, Visa, and American Express provide tokenization services for credit cards and debit cards. The intention of tokenization is to ensure that a consumer's primary account number (PAN) is not exposed to potentially insecure merchant environments. To increase the security of payment processing, merchants &mdash;or their Payment Service Providers (PSPs)&mdash; may use tokens along with cryptographically generated dynamic data.

This document describes a payment method that provides EMV-_like_ security in a BasicCard-_like_ payment request flow. The payment handler does so by leveraging _Payment Networks_, _Token Service Providers_ and _Tokenized Payment Method Credentials_. For more information about these concepts, see [EMVCo on Payment Tokenization](https://www.emvco.com/emv-technologies/payment-tokenisation/).

> The term `Network Token` is still being discussed and may be replaced with a more informative and indicative term like `Tokenized Card`.

## Payment Method Identifier

The [standardized payment method identifier](https://www.w3.org/TR/payment-method-id/#standardized-payment-method-identifiers) for this specification is `tokenized-card`



## Payment Method Properties

Given that the this payment method provides `Network Tokenized` payment credentials, there are certain key considerations for the various participants:

* Payment handlers MUST be able to access the services of one or more Token Service Providers.
* Payment handlers MAY provide add-card functionality.
* Browser (or other mediator) add-card functionality MAY be used if available.
* Browsers MAY discover and install default payment handlers based on [supportedNetworks](https://www.w3.org/TR/payment-method-basic-card/#dom-basiccardrequest-supportednetworks).
* Tokenized payment credentials MUST be encrypted.
* Token Service Providers MAY require KeyProviders to register/onboard.
* Payment handler implementations MAY provide out-of-band _provisioning_ functionality.

## `TokenizedCardRequest` dictionary

The `TokenizedCardRequest` dictionary shares `supportedNetworks` and `supportedCardTypes` with [`basic-card`](https://www.w3.org/TR/payment-method-basic-card/).

```webidl
dictionary TokenizedCardRequest{
             sequence<DOMString>       supportedNetworks; // Defined in Basic Card
             sequence<CardType>        supportedCardTypes; // Defined in Basic Card
    required DOMString                 keyProviderURL; //Defined via the encryption specification
};
```
### `Total Amount`
A total [PaymentCurrencyAmount](https://www.w3.org/TR/payment-request/#dom-paymentcurrencyamount) will be taken from the [total](https://www.w3.org/TR/payment-request/#dom-paymentdetailsinit-total) provided in the [PaymentDetailsInit](https://www.w3.org/TR/payment-request/#dom-paymentdetailsinit) dictionary provided in [PaymentRequest interface](https://www.w3.org/TR/payment-request/#paymentrequest-interface).


### `KeyProvider`

As is visible from the definition above, `keyProviderURL` is required in `tokenized-card`. This defines a key URL that will expose a public key trusted by the Token Service Provider. The `keyProvider`, therefore, becomes the effective _requestor_ of the `tokenized-card` from a _Token Service Provider_'s perspective.

While out of this document's scope, each token service provider may require on-boarding for _KeyProviders_ to cover:
* Mechanisms to establish trust
* Mechanisms to establish supported cryptogram format
* Any other program specific requirements





## `TokenizedCardResponse`


```webidl
dictionary TokenizedCardResponse {
  required   DisplayData              displayData;           
             EncryptedTokenizedCard   encryptedTokenizedCard
};

dictionary DisplayData{
//At least one of the following two should be available
conditional DOMString       maskedCard;   //Provider-specific masked format using (*) for mask
conditional DOMString       displayLast4; //Most common display requirement

required    DOMString       expiryMonth;  //actual expiry month of the card - fit for display
required    DOMString       expiryYear;   //actual expiry year of the card - fit for display
required    DOMString       network;      //actual network of the card - fit for display
};


dictionary EncryptedTokenizedCard{
  required  DOMString     encryptedTokenizedCard //encrypted TokenizedCard
};

//Data inside the encryptedTokenizedCard will be in the following format

dictionary TokenizedCard {
  required DOMString       cardNumber;    //token. this is not FPAN - not fit for display
  required DOMString       expiryMonth;   //may be dynamic - not fit for display
  required DOMString       expiryYear;    //may be dynamic - not fit for display
  required DOMString       cryptogram;    //dynamic data
  optional DOMString       eci;           //electronic commerce indicator
  optional DOMString       trid;          // new - some TSPs may send this value
  optional DOMString       typeOfCryptogram;   // required for Tokenized card -new - UCAF/IC
};

```

### Example

```Javascript
const currencyAmount = {
  currency: 'USD',
  value: 250.00
};

const methodData = [{
  supportedMethods: ["tokenized-card"],
  data: {
    supportedNetworks: ['mastercard','visa', 'amex', 'discover', 'jcb','unionpay'],
    supportedTypes: ['credit','debit'],
    keyProviderURL: 'https://pspKeyProvider.com/tokenizedCardPublicKey',
  }
}];

const details = ...

new PaymentRequest(methodData, details);



```

### Flow: Checkout with Registered Payment Handler

[[images/tokenizedCardCheckout.png]]

## Notes
-----
### Note on Encryption

Encryption is a REQUIRED feature of this payment method and will follow a subset of the emerging [web payments encryption specification](https://github.com/w3c/webpayments-crypto/wiki)

Discussions on key-providers for tokenized payment credentials are still underway. However, it may be necessary for the key-provider to hold separate keys for each TSP or Payment Network by onboarding with each TSP or Payment Network. Each TSP or Payment Network may have their own mechanisms and processes that the key-provider will need to adhere to. As an example, a TSP or Payment Network may require that the key be signed by the TSP or Payment Network's Certificate Authority.

> This construct is still under discussion and may evolve to be materially different from what is presented above.

### Note on PCI Scope
While recommendations around PCI compliance are out of scope for this document, the list below provides some indication of the impact that using this spec may have on your PCI compliance. _Please review with your organization's compliance officers for the final word_

* Payment handlers are deemed to be within the Cardholder Data Environment (CDE). Therefore, payment handler implementations MUST be PCI-DSS compliant.
* Merchants receiving tokenized payment credentials MAY NOT need to be PCI-DSS compliant.
* Merchants receiving encrypted tokenized payment credentials DO NOT need to be PCI-DSS compliant.
* Key-providers for encryption MUST BE PCI-DSS compliant.

More about PCI scope in relation to Tokenization can be found in [Tokenization Guidelines Supplement](https://www.pcisecuritystandards.org/documents/Tokenization_Guidelines_Info_Supplement.pdf)
