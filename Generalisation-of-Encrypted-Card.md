## Background

@oyiptong made a well received proposal at TPAC 2017 for [Encrypted Card](https://github.com/w3c/webpayments-methods-tokenization/wiki/encrypted_card). It was proposed that we could investigate the generalisation of this for all payment methods and a group discussed this at a breakout session. The participants were Manu Sporny, Dave Longley, John Best and Andre Lyver. Further to this Cyril Vignet and Matt Saxon discussed a refinement of the data model that was amenable to delivery by a Payment Handler alone (with no changes to the PR or PH specs/implementation) and also easy componentisation in line with discussions at TPAC regarding avoiding a monolithic WebPayments API.

### Proposal

It is proposed that we work on a solution that would allow the encrypted card process to work for all payment methods.

This could potentially be implemented by Payment Apps and/or by Mediators.

It is recommended that a separate specification for this data security is created rather than adding to PaymentRequest or PaymentHandler.

### Rationale for encryption of PaymentResponse

The encryption proposed is to guard against a very specific threat, and that is that the data in the response payment could be intercepted and used maliciously. The proposal assists in creating an end to end encryption from the Payment App to the Payment Processor, the data being encrypted on its journey through the Browser's DOM (protecting against man in the browser attacks (MITB)) and the Merchant interception (aiding in PCI certification for card payments)

It is not designed to replace TLS encryption or other transport encryption which occurs from the browser to the merchant and from the browser to the Payment App.

##  Full Encryption of Response

Given the standard example MethodDetails, adding the additional object of responseEncryption would instruct the implementation to encrypt the response.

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
          [method data],
          dataSecurity: {
            responseEncryptionKey: {...}
          }
        }
      }
    ];
 
The PaymentResponse.details object would be returned as usual, but inside an JOSE JWE envelope as follows;

    {
      encryptedData: {...}
    }

### Implementation Details

If the mediator were to take responsibility for the encryption, only the embedded data object would need passing to the Payment App via the Payment Handler interface. The Payment App could remain unchanged. However it should be noted that, at least for initial PoC, this is not required and the Payment App should deal with the encryption. This could then be generalized with the creation of standard libraries to aide implementation.

## Partial Encryption of Response

This model could be further expanded to allow for certain fields to remain in plaintext, e.g. to allow intermediate routing. The choice of which fields to leave unencrypted would be the Payment App.
 
    {
      plainData: {...},
      encryptedData: {...}
    }

In the above case, the encrypted response could contain all the fields, the plain response only the subset that is not sensitive. This is a trade-off to ease developer burden at the expense of a slight computational overhead.

### Implementation Details

To allow the Payment App to specify which data remains in the clear, it would need to be responsible for the encryption or the payment handler interface would need changing to deal with passing the details of these fields back to the mediator somehow. Initially it is suggested that the entire response is encrypted, certainly at PoC stage.

## Tampering of Request

### Rationale

Whilst the above models increase security, in particular allowing the merchant to reduce their PCI certification overhead (in the example of cards), it does not protect against a malicious actor tampering with the request as that data is passed in the clear.

An example of this would be tampering with a the request data of a push payment to subvert a payment, potentially without the merchant becoming aware until sometime later (e.g. during settlement reconciliation). This may only be deemed necessary for certain payment methods, e.g. those that do push.

To protect against this, it is proposed that a further extension is made to allow signing of parts of the request by a private key known to the merchant (or merchant's processor).

### High Level Proposal

* A Payment Method defines which (if any) request fields must be signed.
* These fields are signed by the requestor with a private key; the corresponding public key is provided in the request.
* Each data object may be be signed with a different key.

### Example
     {
      { 
        supportedMethods: "https://example.com/bobpay",
        data: {
          signedData: {
            merchantIdentifier: "XXXX",
            bobPaySpecificField: true
          },
          plainData: {...},
          dataSecurity: {
            signature: {...},
            signatureCertPath: "public-for-bob.pem"
          }
        }
      },
      {
        supportedMethods: "https://example.com/alicepay",
        data: {
            signedData: {
            alicePaySpecificField: "stuff"
          },
          plainData: {...},
          dataSecurity: {
            signature: {...},
            signatureCertPath: "public-for-alice.pem"
          }
        }
      }
    }

### Data Model
* The signedData object includes those fields that must be signed according to the payment method.
* The plainData object includes the fields that are not signed. This list should be mutually exclusive of signedData.
* The value of the signature field is a JOSE JWS signature.
* The value of the signatureCertPath designates the requestor's public key. It is a (URL) path relative to the origin of the requestor (whether merchant or provider).

### Signature Validation
Either the Payment App or the Mediator could verify the signature using the public key at the merchant origin stored as a PEM. 

If the mediator were to implement this, only the embedded data object would need to be passed to the Payment App.

### Certificate Authority

The above approach provides a chain of trust based on the merchant origin being protected by TLS and this serves the public key for signature validation, which could be self provisioned.

An additional level of trust could be provided by using a certificate that is granted by a 3rd party authority, this would allow the Payment App to provide the user with details of what payment entity provided the data.

Furthermore this provider could be verified as a [Swift Legal Entity Identifier](https://www.swift.com/standards/data-standards/lei) which could provide further comfort. The details of how this chain of trust could be established is currently being considered.

### Implementation Details

If we choose the mediator to validate the signature, the Payment Method Manifest would need to instruct the mediator of this necessity.

If we choose to implement this in Payment Apps, no change to the Payment Method Manifest is necessary.

### Tampering of the Encryption Key (Combining Encryption with Signatures)

Looking closely at the previous model, it only allows signing of the data and the encryption key. To achieve signing of the encryption key we wrap the encryption in a signature as follows;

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
          dataSecurity: {
            signature: {...},
            signatureCertPath: "\public.pem"
          }
        }
      }

## Implementation Details

The structures of the above data have been chosen to allow implementation by either the mediator or the Payment Apps. If the Payment App implements, then there are no changes required to the mediator implementation (or the PR and PH specs), therefore it is recommended to implement it this way initially to gain some implementation experience.

Furthermore, the design allows for easy componentisation of the implementation and the functions that deal with the cryptography are easily delivered as libraries or polyfill.
