This is the home of the tokenization task force of the Web Payments Working Group.

The task force meets weekly; see the [tokenization task force call information](https://www.w3.org/2017/04/tokenization-tf.ics). The task force meets on #wpwg on irc.w3.org.

# Mission

**STATUS**: This is a draft mission statement. Questions? Ian Jacobs <ij@w3.org>

Tokens in use for card payments today include:
* Tokens issued by payment service providers to merchants. After the merchant (or their Payment Service Provider (“PSP”)) has collected user credentials, the credentials are stored in a secure vault and the merchant receives a token for subsequent business activities. These are often called Security Tokens in the Payments Industry (also known as Merchant Tokens or Acquirer Tokens)
* Payment Tokens as defined by the EMVCo Payment Tokenisation Specification – Technical Framework. 

While these mechanisms increase security, there are a number of limitations in today's ecosystem:
* Tokens stored on physical cards or proprietary mobile apps are not readily available for commerce on the Web
* Security Tokens offered by PSPs for tokenization require bilateral arrangements with merchants. Small merchants may not be willing to invest in these services. Diversity of these APIs can increase integration costs, especially for those merchants those who engage in commerce in many countries or who wish to make use of multiple PSPs within any given country. Without a standard way to communicate with PSPs, there is also a high cost to switching Security Token providers.

# Goals

As per today the Web Payments Working Group is only supporting basic card payments, the longer term goal is to provide more secure payment options to merchants. The Tokenisation Taskforce aims to achieve this by 
* Eliminating the exposure of cardholder PANs in payment flows (replacing them with opaque tokens) to reduce fraud and reduce the scope of merchant PCI DSS compliance.
* Leveraging existing tokenisation solutions and supported by networks, merchants, issuers, acquirers and PSPs, and make it easier for merchants and PSPs to process payments using these existing solutions.


# Opportunities

Developing secure payment options for Merchants generates key opportunities - 
* Tokens generated through payment apps (e.g. by vault services) and authorized by users can be transmitted to the merchant or PSP (to reduce PCI DSS compliance scope by eliminating merchant exposure to PANs).
* Increase level of security and authentication which can lead to benefits for the merchants, consumers and issuers (e.g. reduced fraud, protection of Personally Identifiable Information (“PII”), liability shift, etc.)
* Specify how tokens are communicated to the merchant (through the Payment Request API) so that it is easier for merchant and Acquirer/PSP integrated with the merchant to use the token to process a payment. 

The Task Force expects to produce a Tokenized Card Payment Method specification enabling these benefits by making it easier to use tokenization solutions on the Web.


# Who Benefits from this Effort

* Consumers: Consumers will benefit from reduced fraud and increased protection of their PII.
* Merchants: This is expected to reduce fraud and PCI DSS scope and increase competition among Payment Service Providers.
* Payment Service Providers: This is expected to reduce fraud by expanding the use and access to tokenization solutions and scale business by making it easier to interact with more merchants.
* Payment Systems/Payment Networks: Broader adoption of tokenization solutions may help reduce fraud 
* Issuers: Issuers may benefit from the reduced fraud from the broader adoption of tokenization solutions 

Note that for end users there will limited effect on user experience compared to traditional payments processes.

# Discussion Topics

## Scope

* Focus on Security Tokens only, or a mix of Security Tokens /EMVCo Payment Tokens?
* Focus on EMVCo Payment Tokens only? 
* Is there any need to treat "virtual cards" in a special way?


## When to use Basic Card

* When a tokenization scheme (such as network tokenization) results in data that looks just like Basic Card data (e.g., dynamic CVV or dynamic expiry), should a payment app that provides this sort of data label it Basic Card? Or is there a need for an additional signal to the merchant or their PSP?

## Gateway tokens

* Value proposition of gateway tokens.
* In scope: make it easier to get a token
* Out of scope (initially): (1) reusable tokens across gateways (2) merchant to gateway back end communication protocol.
* What are common needs across different gateway token providers?
* What metadata is required in response data to enable party that receives token to route it or use it?

# FAQ

## Does this work mean merchants will not need business relationships with PSPs?

No, we expect merchants will still have business relationships with PSPs and need to manage backend integration. This task force seeks to make it easier for merchants and PSPs to work together by reducing the friction of communicating tokens on the Web.

## What is the relationship to EMVCo standards?

This task force is focused making it easier to bring tokenization to the Web, including EMV tokens. This task force does not plan to define a token format.

## What is the relationship to PCI?

See:
  * [Additional Security Requirements for Token Service Providers (EMV Payment Tokens)](https://www.pcisecuritystandards.org/documents/FAQs_for_TSP_Requirements_v1.pdf).

# Related Conversations

## Strong Authentication

Beyond reducing merchant PCI/DSS burden, there is some interest in fostering strong authentication to achieve "card present rates" on the Web. This will involve strong authentication technologies, such as the work of the [Web Authentication Working Group](https://www.w3.org/Webauthn/). The task force may continue to discuss how to make use of a payment method specification to enable merchants to favor payments by systems that can demonstrate they have performed strong authentication of the user.

## 3DS in Payment Apps

The task force has also mused about the relationship of Payment Request API to 3DS authentication. What can we accomplish via PR API if a payment app does strong authentication? Manash to look into this.

# Resources

* [Tokenized Card Payment draft](https://w3c.github.io/webpayments-methods-tokenization/index.html)
* [Spreadsheet comparing tokenization methods](https://docs.google.com/spreadsheets/d/1v1BPvR7Z7apBrxSNgTF-ifYJAvLEECYh7tHW-cpSUq4/edit#gid=0)
* [Noodling on request/response data for gateway tokens](https://github.com/w3c/webpayments-methods-tokenization/wiki/gateway_params)

# Meetings

* [6 June](https://www.w3.org/2017/06/06-wpwg-minutes)
* [30 May on gateway tokens](https://www.w3.org/2017/05/30-wpwg-minutes)
* [23 May](https://www.w3.org/2017/05/23-wpwg-minutes.html)
* [16 May](https://www.w3.org/2017/05/16-wpwg-minutes.html)
* [9 May](https://www.w3.org/2017/05/09-wpwg-minutes.html)
* [2 May](https://www.w3.org/2017/05/02-wpwg-minutes.html)