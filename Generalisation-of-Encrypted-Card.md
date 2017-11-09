## Background

@oyiptong made a well received proposal at TPAC 2017 for Encrypted Card, it was proposed that we could investigate the generalisation of this for all payment methods and a group discussed this at a breakout session. The participants were Manu Sporny, Dave Longley, John Best and Andre Lyver. Further to this Cyril Vignet and Matt Saxon discussed a refinement of the data model that was amenable to delivery by Payment Application alone (with no changes to the PR or PH specs/implementation) and also easy componentisation in line with discussions at TPAC regarding avoiding a monolithic WebPayments API.

### Proposal

It is proposed that we work on a solution that would allow the encrypted card process to work for all payment methods.

This could potentially be implemented by Payment Apps and/or by Mediators.

It is recommended that a separate specification for this data security is created rather than adding to PR/PH.

## Full Encryption of Response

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
          plainData: {
            merchantIdentifier: "XXXX",
            bobPaySpecificField: true
          },
          dataSecurity: {
            responseEncryptionKey{...}
          }
        }
      }
    ];
 
The PaymentResponse.details object would be returned as usual, but inside an envelope as follows;

    {
      encryptedData: "..."
    }

### Implementation Details

If the mediator were to be responsible for the encryption, only the embedded data object would need passing to the Payment App via the Payment Handler interface. Payment Application could remain unchanged

## Partial Encryption of Response

This model could be further expanded to allow for certain fields to remain in plaintext, e.g. to allow intermediate routing. The choice of which fields to leave unencrypted would be the Payment Applications.
 
    {
      plainData: {},
      encryptedData: "..."
    }

In the above case, the encrypted response could contain all the fields, the plain response only the subset that is not sensitive. This is a trade-off to ease developer burden at the expense of a slight computational overhead.

### Implementation Details

To allow the Payment App to specify which data remains in the clear, it would need to be responsible for the encryption or the payment handler interface would need changing to deal with passing the details of these fields back to the mediator somehow.

## Tampering of the Encryption Key

### Rationale

Whilst the above models increase security, in particular allowing the merchant to reduce their PCI certification overhead (in the example of cards), it does not protect against a malicious actor removing the key or replacing it with their own.

To protect against this, it is proposed that a further extension is made to allow signing of the request data by a private key known to the merchant (or merchants processor).

This has further benefits for push payments where the tapering with the request data can subvert a payment, potentially without the merchant becoming aware until sometime later (e.g. during settlement reconcilation).

### Proposal

Each data object can optionally be signed separately using the merchants/processors private key. This may only be deemed necessary for certain payment methods, e.g. those that do push.

      {
        supportedMethods: "https://example.com/bobpay",
        data: {
          signedData: {
            merchantIdentifier: "XXXX",
            bobPaySpecificField: true
          },
          dataSecurity: {
            signature: "…",
            signatureCertPath: "\public.pem"
          }
        }
      }

If a given PMI's method data need signature validation this will be known to the PMI and be part of the specification for the PMI

Either Payment Application or the Mediator could verify the signature using the public key at the merchant origin stored as a PEM. The location of the PEM file with respect to the origin is be passed in the MethodData (the origin is already supplied in the Payment Handler interface).

If the mediator was to implement this, only the embedded data object would need to be passed to the Payment App.

### Implementation Details

If we choose the mediator to validate the signature, the PMI manifest would need to instruct the mediator of this necessity.

If we choose to implement this in Payment Apps, no change to the PMI manifest is necessary.

### Combining Encryption with Signatures

The above model only signs the data and not an encryption key. To achieve both in tandem we proceed as follows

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
            signature: "…",
            signatureCertPath: "\public.pem"
          }
        }
      }

## Implementation Details

The structures of the above data have been chosen to allow implementation by either the mediator or the payment applications. If the payment application implements, then there are no changes required to the mediator implementation (or the PR and PH specs), therefore it is recommended to implement it this way initially to gain some implementation experience.

Furthermore, the design allows for easy componenisation of the implementation and the functions that deal with the cryptography are easily delivered as libraries or polyfill.

## Further possibilities

### Encryption of request

The model described above can be simply extended to allow encryption of request data also as follows;

      {
        supportedMethods: "https://example.com/bobpay",
        data: {
          encryptedData: "..."
          }
        }
      }

The encyptedData would be the data object encrypted using the public key of the Payment Application as specified in its manifest file.

#### Using in tandem/recursively
The unencrypted data in the envelope could itself be signed and/or have responseEncrpytion specified within it.

Furthermore, these techniques could be embedded to an arbitrary depth. E.g. a signed envelope containing a signed document that specified response encryption. It should be noted that use cases for this level of cryptography have not yet been identified in Web Payments at this point.

## Implementation Considerations

1. The representation of the objects to allow for encryption/signing needs further consideration; use JOSE/JWS or JSON-LD Signatures and associated libraries need investigating. It's probably necessary to experiment with some basic implementations to decide on the exact structures.
