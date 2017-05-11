# Background

In order to reduce fraud and merchant liability (PCI/DSS), there is interest in minimizing the exposure of card holder PANs in payment flows and replacing them with opaque tokens. Tokens in use today include:

* Before payment authorization:
  * Tokens stored in physical cards that are communicated via point of sale devices
  * Tokens stored or generated in user devices and returned by native mobile payment apps. 
* After payment authorization
  * After the merchant (or their PSP) has collected user credentials, the credentials are stored in a secure vault and the merchant receives a token for subsequent business activities (e.g., customer tracking).

While these mechanisms increase security, there are a number of limitations in today's ecosystem:

* Tokens stored on physical cards or proprietary mobile apps are not readily available for commerce on the Web
* Vault services require bilateral arrangements with merchants. This imposes costs on merchants who engage in commerce in many countries and who often require multiple PSPs. In addition, merchants may want to use multiple PSPs (for service resiliency), further increasing costs. Finally, without a standard way to communicate with PSPs, there is a high cost to switching vault service providers.
