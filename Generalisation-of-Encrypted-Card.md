## Background

@oyiptong made a well received proposal at TPAC 2017 for Encrypted Card, it was proposed that we could investigate the generalisation of this for all payment methods and a group discussed this at a breakout session. Other participants were Manu Sporny, Dave Longley, John Best and Andre Lyver.

### Proposal

It is proposed that we work on a solution that would allow the encrypted card process to work for all payment methods.

This could potentially be implemented by Payment Apps and/or by Mediators.

## Full Encryption of Response

Given the standard example MethodDetails, adding the additional object of responseEncryptionKey would instruct the Payment Application or Mediator to encrypt the response.

    const methodData = [
      {
        supportedMethods: "basic-card",
        data: {
          supportedNetworks: ["visa", "mastercard"],
          supportedTypes: ["debit", "credit"],
        },
      },
      {
        supportedMethods: "https://example.com/bobpay",
        data: {
          merchantIdentifier: "XXXX",
          bobPaySpecificField: true,
        },
        responseEncryptionKey{...}
      },
    ];
 
The response would be returned as usual, but inside an envelope as follows;

    {
      encryptedResponse: "..."
    }

## Partial Encryption of Response

This model could be further expanded to allow for certain fields to remain in plaintext, e.g. to allow intermediate routing. The choice of which fields to leave unencrypted would be the Payment Applications.
 
    {
        plainResponse: "...",
        encryptedResponse: "..."
    }

In the above case, the encrypted response could contain all the fields, the plain response only the subset that is not sensitive. This is a trade-off to ease developer burden at the expense of a slight computational overhead.

The 2nd model would require changes to the Payment Handler interface to allow specification of which fields should be encrypted, so is is recommended as a subsequent phase of implementation.

## Tampering of the Encryption Key

### Rationale

Whilst the above two models increase security, in particular allowing the merchant to reduce their PCI certification overhead (in the example of cards), it does not protect against a malicious actor removing the key or replacing it with their own.

To protect against this, it is proposed that a further extension is made to allow signing of the request data by a private key known to the merchant (or merchants processor).

This has further benefits for push payments where the tapering with the request data can subvert a payment, potentially without the merchant becoming aware until sometime later (e.g. during settlement reconcilation).

### Proposal

Each data object can optionally be signed separately using the merchants/processors private key. This may only be deemed necessary for certain payment methods, e.g. those that do push.

      {
        supportedMethods: "https://example.com/bobpay",
        data: {
          merchantIdentifier: "XXXX",
          bobPaySpecificField: true,
        },
        signature: "…"
        signaturePublicKeyPath: "\public.pem"
      }

If a given PMI's method data need signature validation this will be known to the PMI and be part of the specification for the PMI (or perhaps the Payment Application)

Either Payment Application or the Mediator could verify the signature using the public key at the merchant origin stored as a PEM. The location of the PEM file with respect to the origin is be passed in the MethodData (the origin is already supplied in the Payment Handler interface).

It is thought preferable that the mediator would verify the signature.

### Implementation Details

If we choose the mediator to validate the signature, the PMI or Payment App manifest can instruct the mediator of this need.

If we choose to implement this in Payment Apps, either the path or the contents of the private key could be passed through the Payment Handler interface.

### Combining Encryption with Signatures

The above model only signs the data and not an encryption key. To achieve both in tandem there are a couple of options.

#### Create a wrapper signature object

      {
        supportedMethods: "https://example.com/bobpay",
        signedContent: {
            data: {
              merchantIdentifier: "XXXX",
              bobPaySpecificField: true,
            }
            responseEncryptionKey{...}
        }
        signature: "…"
        signaturePublicKeyPath: "\public.pem"
      }

#### Move encryption key into the data object as a well known field

      {
        supportedMethods: "https://example.com/bobpay",
        data: {
          merchantIdentifier: "XXXX",
          bobPaySpecificField: true,
          responseEncryptionKey{...}
        },
        signature: "…"
        signaturePublicKeyPath: "\public.pem"
      }

The 1st option is recommended, though this does represent a more comprehensive API change.

### Considerations

1. The serialisation of the object to allow for signing needs further consideration.
2. There may be other, already defined algorithms, protocols, patterns that can achieve what is being described. The preference would be to reuse these if they can be identified.
3. Should the payment application be responsible for signature verification and encryption or the mediator? This has implications for effort to implement and security.