It is proposed that we work on a solution that would allow the encrypted card process to work for all payment methods.

This could potentially be implemented by Payment Apps and/or by Mediators.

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

This model could be further expanded to allow for certain fields to be unencrypted, e.g. to allow intermediate routing. The choice of which fields to leave unencrypted would be the Payment Applications.

