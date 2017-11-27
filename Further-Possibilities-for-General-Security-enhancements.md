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
