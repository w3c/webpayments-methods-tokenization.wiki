Subsequent card usage of Network Token



---------------__SUBSEQUENT CHECKOUT _----------------------------------------
`//new`
`enum CardType {`
    `"credit",`
    `"debit",`
    `"prepaid"`
`};`

`enum CardBrand {`
    `"master"`
    `"discover"`
    `"visa"`
    `"amex"`
    `"unionpay"`
    `"jcb"`

`};`

`enum TokenProviderEnvironment {`
    `"test",`
    `"production"`
`};`

`dictionary TokenProviderParameters {`
    `required DOMString                    merchantId;`
    `optional DOMString                    publicKey;  // required to optional`
    `required DOMString                    tokenProviderURL;`
    `optional TokenProviderEnvironment     environment;`
`};`


`dictionary ProviderTokenizedCardRequest {`
             `sequence<DOMString>       supportedNetworks;`
             `sequence<CardType>        supportedTypes;`
             `sequence<CardBrand>       supportedCardBrand; // new`
             `DOMString                 amount // new in minor currency`
             `DOMString                 currency // new ?? format`
    `required TokenProviderParameters   tokenProviderParameters;`
`};`







dictionary ProviderTokenizedCardResponse {
             DOMString       cardholderName;
    optional DOMString       tokenizedCardId; // changed from required to optional
    optional DOMString       issuerIdentificationNumber; // not needed for network token
    optional DOMString       paymentToken; // renamed to just paymentToken
    required DOMString       tokenProviderURL; // new
    optional DOMString       tokenExpiryDate;  // new
    optional DOMString       cryptogram;   // new
    optional DOMString       lastFourOfFPAN;  // new
    optional DOMString       trid;   // new
    optional DOMString       typeOfCryptogram;   // new - UCAF/ICC

             PaymentAddress? billingAddress;
};
