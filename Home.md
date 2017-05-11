This is the home of the tokenization task force of the Web Payments Working Group.

The task force meets weekly; see the [tokenization task force call information](https://www.w3.org/2017/04/tokenization-tf.ics). The task force meets on #wpwg on irc.w3.org.

# Mission

**STATUS**: This is a draft mission statement. Questions? Ian Jacobs <ij@w3.org>

To reduce fraud and merchant liability (PCI/DSS), there is interest in reducing or eliminating the exposure of card holder PANs in payment flows and replacing them with opaque tokens. Tokens in use today include:

* Tokens issued before payment authorization:
  * Tokens stored in physical cards that are communicated via point of sale devices.
  * Tokens stored or generated in user devices and returned by native mobile payment apps. 
* Tokens issued after payment authorization
  * After the merchant (or their PSP) has collected user credentials, the credentials are stored in a secure vault and the merchant receives a token for subsequent business activities (e.g., customer tracking).

While these mechanisms increase security, there are a number of limitations in today's ecosystem:

* Tokens stored on physical cards or proprietary mobile apps are not readily available for commerce on the Web
* Vault services require bilateral arrangements with merchants. Small merchants may not be willing to invest in these services. Diversity of these APIs can increase integration costs, especially for those merchants those who engage in commerce in many countries or who wish to make use of multiple PSPs within any given country (for resiliency). Without a standard way to communicate with PSPs, there is also a high cost to switching vault service providers.

The Web Payments Working Group has made clear its goal of supporting basic card payments, but also "deprecating" them in favor of more secure card payments. Because Payment Request API moves credential management "upstream" to the user environment (via the user's payment apps), there are several opportunities:

* Enable pre-authorization tokenization by vault services. If credentials are captured on the user side and only tokens returned through Payment Request API, the merchant would have no exposure to PANs.
* Harmonize how all upstream tokens are communicated to the merchant (or their PSP) through Payment Request API.

The Task Force expects to produce a Tokenized Card Payment Method specification enabling these benefits by making it easier to use tokenization technologies on the Web.

# Who Benefits from this Effort

* Merchants: This is expected to reduce fraud and PCI/DSS exposure and increase competition among Payment Service Providers.
* Payment Service Providers: This is expected to reduce fraud and make it easier to interact with more merchants.
* Card Networks: This will reduce fraud.
* Banks: Banks should find new opportunities to provide vault services. They will not need to establish bilateral relationships with different merchants.

Note that for end users there will be little to know affect on user experience compared to basic card payments.

# Related Conversations

## Strong Authentication

Beyond reducing merchant PCI/DSS burden, there is some interest in fostering strong authentication to achieve "card present rates" on the Web. This will involve strong authentication technologies, such as the work of the [Web Authentication Working Group](https://www.w3.org/Webauthn/). The task force may continue to discuss how to make use of a payment method specification to enable merchants to favor payments by systems that can demonstrate they have performed strong authentication of the user.

## 3DS in Payment Apps

The task force has also mused about whether Payment Request API could enable 3DS authentication on the user side, from a user's payment app. 