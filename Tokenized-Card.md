# Tokenized Card Payment Handler

## Overview

This document describes a proposal for a payment handler that provides EMV-_like_ security in a BasicCard-_like_ payment request flow. The payment handler leverages _Payment Networks_ and _Token Service Providers_, and uses _Tokenized Payment Method Credentials_ to accomplish its remit.

> The term `Network Token` is still being discussed and may be replaced with a more informative and indicative term like `Tokenized Card`.

## Tokenization Overview

Payment networks like Mastercard, Visa, American Express etc. provide tokenization services for credit cards and debit cards. The intention of tokenization is to ensure that a consumer's primary account number (PAN) is not exposed to potentially insecure merchant systems environments. Merchants or their Payment Service Providers (PSPs) may use tokens to process a payment along with  cryptographically generated dynamic data which increases security.

For more information, see [EMVCo on Payment Tokenization](https://www.emvco.com/emv-technologies/payment-tokenisation/)

## PCI Scope

* Payment handlers are deemed to be within the Cardholder Data Environment (CDE). Therefore, payment handler implementations MUST be PCI-DSS compliant.
* Merchants receiving tokenized payment credentials MAY NOT need to be PCI-DSS compliant.
* Merchants receiving encrypted tokenized payment credentials DO NOT need to be PCI-DSS compliant.
* Key-providers for encryption MUST BE PCI-DSS compliant.

More about PCI scope in relation to Tokenization can be found in [Tokenization Guidelines Supplement](https://www.pcisecuritystandards.org/documents/Tokenization_Guidelines_Info_Supplement.pdf)

## Payment Method Identifier

The [standardized payment method identifier](https://www.w3.org/TR/payment-method-id/#standardized-payment-method-identifiers) for this specification is `tokenized-card`



## Payment Method Properties

Given that the this payment method provides `Network Tokenized` payment credentials, there are certain key considerations for the various participants:

* Payment handler implementations MUST provide connectivity with one or more Token Service Providers.
* Payment handler implementations MAY provide add-card functionality.
* Mediator's add-card functionality MAY be used if available.
* Mediators MAY discover and install default payment handlers based on [supportedNetworks](https://www.w3.org/TR/payment-method-basic-card/#dom-basiccardrequest-supportednetworks)
* Tokenized payment credentials MAY additionally be encrypted (similar to encrypted card).
* Payment handler implementations MAY provide out-of-band _provisioning_ functionality.


### Note on Encryption

Encryption MAY become a REQUIRED feature of this payment method (instead of being an option as currently stated). Encryption will follow similar structure to what is being discussed in the `encrypted_card` payment method.

Discussions on key-providers for tokenized payment credentials are still underway. However, it may be necessary for the key-provider to hold separate keys for each TSP or Payment Network by onboarding with each TSP or Payment Network. Each TSP or Payment Network may have their own mechanisms and processes that the key-provider will need to adhere to. As an example, a TSP or Payment Network may require that the key be signed by the TSP or Payment Network's Certificate Authority.

> This construct is still under discussion and may evolve to be materially different from what is presented above.


## `TokenizedCardRequest`

The payment handler can be specified using similar syntax as `EncryptedCard`. __There is only two additional data element requirement for this payment method__

 Please see [`basic-card`](https://www.w3.org/TR/payment-method-basic-card/).

```webidl
dictionary TokenizedCardRequest{
             sequence<DOMString>       supportedNetworks; // Defined in Basic Card
             sequence<CardType>        supportedCardTypes; // Defined in Basic Card
             sequence<TokenType>       supportedTokenTypes; //new - see description below
     required by most TSPs for generating dynamic data       
    optional DOMString                 keyProviderURL; //Defined in Encrypted Card
};
```
__Changes of note__

* `keyProviderURL` is optional in `tokenized-card`. _This may change to be `required`_.
* A total [PaymentCurrencyAmount](https://www.w3.org/TR/payment-request/#dom-paymentcurrencyamount) will be take from the [total](https://www.w3.org/TR/payment-request/#dom-paymentdetailsinit-total) provided in the [PaymentDetailsInit](https://www.w3.org/TR/payment-request/#dom-paymentdetailsinit) dictionary provided in [PaymentRequest interface](https://www.w3.org/TR/payment-request/#paymentrequest-interface).
* There are a few Token formats that are available and merchants may choose to support one or more of those formats. As an example some merchants may support full cryptogram as defined in UCAF or ICC, while some merchants may support a more familiar form of dynamic data like dynamic CVC. The TSP will respond with the format of their choice out of the list supplied by the merchant. If the TSP doesn't support any - it will respond back with an error (or return false for `canMakePayment`).




## `TokenizedCardResponse`




```webidl
dictionary TokenizedCardResponse {
  required   DisplayData              displayData;           

             //AT LEAST and ONLY one of the following 2 data elements should be present
             TokenizedCard            tokenizedCard;
             EncryptedTokenizedCard   encryptedTokenizedCard

};

dictionary DisplayData{
          DOMString       last4;
          DOMString       expiryMonth;
          DOMString       expiryYear;
          DOMString       network;
};

dictionary TokenizedCard {
  required DOMString       cardNumber; //token. this is not FPAN - not fit for display
  required DOMString       expiryMonth; //may be dynamic - not fit for display
  required DOMString       expiryYear; //may be dynamic - not fit for display
  required DOMString       cryptogram; //dynamic data to be sent in DE-48
           DOMString       eci; //electronic commerce indicator
  required DOMString       trid;   // new - required for Tokenized card
           DOMString       typeOfCryptogram;   // required for Tokenized card -new - UCAF/IC
};

dictionary EncryptedTokenizedCard{
  required  DOMString     encryptedTokenizedCard //encrypted TokenizedCard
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
    currencyAmount: currencyAmount
  }
}];

const details = ...

new PaymentRequest(methodData, details);



```

### Flow: Checkout with Registered Payment Handler

[[images/tokenizedCardCheckout.png]]
