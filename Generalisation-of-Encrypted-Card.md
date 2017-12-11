## Proposal 1: Encryption

This is a proposal for a mechanism to encrypt payment method response data for any payment method. End-to-end encryption from payment handler to processor can help address several use cases:

* Encryption of payment handler data can protect against man-in-the-browser (MITB) attacks.
* Encryption of data leaving the browser can lower PCI-DSS assessment burden (for card payments).

### High-Level Proposal

* The party that calls Payment Request API (whether the merchant or their processor) provides a public key to be used by the payment handler to encrypt the entire response.
* Only the party who has the corresponding private key (e.g., the gateway) can decrypt the response.
* Each payment method defines which response fields are not sensitive. Those fields are returned in the response **along with** the encryption of the full response.

###  Example

    const methodData = [
      {
        supportedMethods: "basic-card",
        data: {
          supportedNetworks: ["visa", "mastercard"],
          supportedTypes: ["debit", "credit"]
        }
      },
      {
        supportedMethods: "https://example.com/bobpay",
        data: {
          [...method data...],
          dataSecurity: {
            responseEncryptionKey: {...}
          }
        }
      }
    ];
 
The response data would include:

* an encrypted PaymentResponse.details object inside of a JOSE JWE envelope, and
* any payment-method defined non-sensitive fields, returned unencrypted.

<pre>
   {
      encryptedData: {...},
      plainData: {...}
   }
</pre>

Note that the merchant does not determine which fields the payment handler should return in plainData; that determination is made in a standard fashion by the payment method definition.

### Data model

* `dataSecurity` is a container for security-related information from the requestor. (It is reused in the proposal to protect against tampering.)
* `encryptedData` is the PaymentResponse.details object inside of a JOSE JWE envelope
* `plainData` is an unencrypted list of payment-method defined, non-sensitive response fields.

### Additional Considerations

* The data model described above has been conceived to enable experimentation with these ideas without requiring changes to the Payment request API or Payment Handler API specifications. 
* Encryption could be done either within a payment handler or by the mediator.
* If the mediator were to take responsibility for the encryption, only the embedded data object would need passing to the payment handler. The payment handler could remain unchanged. However it should be noted that, at least for initial PoC, this is not required and the payment handler should deal with the encryption. This could then be generalized with the creation of standard libraries to aide implementation.
* This is not a proposal to replace TLS encryption or other transport encryption which occurs from the browser to the merchant and from the browser to the payment handler.

## Proposal 2: Preventing Tampering

### Rationale

Whilst the above models increase security, in particular allowing the merchant to reduce their PCI certification overhead (in the example of cards), it does not protect against a malicious actor tampering with the request as that data is passed in the clear.

An example of this would be tampering with a the request data of a push payment to subvert a payment, potentially without the merchant becoming aware until sometime later (e.g. during settlement reconciliation). This may only be deemed necessary for certain payment methods, e.g. those that do push.

To protect against this, we propose to allow signing of parts of the request by a private key known to the merchant (or merchant's processor). Signatures may be validated by payment handlers.

### High Level Proposal

* Each payment method defines which request fields (if any) must be signed.
* These fields are signed by the requestor with a private key; the corresponding public key is provided in the request.

### Example
      { 
        supportedMethods: "https://example.com/bobpay",
        data: {
          signedData: {
            merchantIdentifier: "XXXX",
            bobPaySpecificField: true
          },
          unsignedData: {...},
          dataSecurity: {
            signature: {...},
            signatureCertPath: "public.pem"
          }
        }
      }

Note that any changes to signedData would result in an invalid signature.

### Data Model
* `signedData` includes those request fields that must be signed according to the payment method.
* `unsignedData` includes the request fields that are not signed. This list should be mutually exclusive of signedData.
* `signature` is a JOSE JWS signature.
* `signatureCertPath` designates a certificate that includes the requestor's public key. It is a (URL) path relative to the origin of the requestor (whether merchant or provider).

### Additional Considerations

* Each data object may be be signed with a different key.
* The model may be extended to allow payment methods to define that some response fields must be signed by payment handlers.
* Payment handlers could display the identity of the certificate issuer to enhance user confidence. 
* Payment handlers could alert users when the certificate issuer does not fulfill some trust criterion. For example, if not a registered issuer verified as a [Swift Legal Entity](https://www.swift.com/standards/data-standards/lei).
* While the details of signature and encryption lie outside the scope of this proposal, the proposal has been designed to faciliate reuse of libraries.

### Preventing Tampering of the responseEncryptionKey

To prevent tampering of the responseEncryptionKey we use a "double envelope" approach:

      {
        supportedMethods: "https://example.com/bobpay",
        data: {
          signedData: {
            plainData: {
              merchantIdentifier: "XXXX",
              bobPaySpecificField: true
            },
            dataSecurity: {
              responseEncryptionKey{...}
            }
          },
          unsignedData: {...},
          dataSecurity: {
            signature: {...},
            signatureCertPath: "public.pem"
          }
        }
      }

## Background and Acknowledgments

@oyiptong made a well received proposal at TPAC 2017 for [Encrypted Card](https://github.com/w3c/webpayments-methods-tokenization/wiki/encrypted_card). It was proposed that we could investigate the generalisation of this for all payment methods and a group discussed this at a breakout session. The participants were Manu Sporny, Dave Longley, John Best and Andre Lyver. Further to this Cyril Vignet and Matt Saxon discussed a refinement of the data model that was amenable to delivery by a Payment Handler alone (with no changes to the PR or PH specs/implementation) and also easy componentisation in line with discussions at TPAC regarding avoiding a monolithic WebPayments API.
