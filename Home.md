This is the home of the Tokenization Task Force of the Web Payments Working Group.

The task force meets weekly; see the [tokenization task force call information](https://www.w3.org/2017/04/tokenization-tf.ics). The task force meets on #wpwg on irc.w3.org.

# Mission

**STATUS**: This is a draft mission statement. Questions? Ian Jacobs <ij@w3.org>

Tokens in use for card payments today include:
* Tokens issued by payment service providers to merchants. After the merchant (or their Payment Service Provider (“PSP”)) has collected user credentials, the credentials are stored in a secure vault and the merchant receives a token for subsequent business activities. These are often called Security Tokens in the Payments Industry (also known as Merchant Tokens or Acquirer Tokens).
* Payment Tokens as defined by the EMVCo Payment Tokenisation Specification – Technical Framework. 

While these mechanisms increase security, there are a number of limitations in today's ecosystem, including:
* Tokens stored on physical cards or proprietary mobile apps are not readily available for commerce on the Web.
* Security Tokens offered by PSPs for tokenization require bilateral arrangements with merchants. Small merchants may not be willing to invest in these services. Diversity of these APIs can increase integration costs, especially for those merchants those who engage in commerce in many countries or who wish to make use of multiple PSPs within any given country. Without a standard way to communicate with PSPs, there is also a high cost to switching Security Token providers.

# Goals

At the same time that the Web Payments Working Group is working on deployment of the Basic Card Payment method specification, it is looking to offer more secure payment options for use with Payment Request API. The Tokenization Task Force aims to achieve this by:
* Eliminating the exposure of cardholder PANs in payment flows (replacing them with opaque tokens) to reduce fraud and reduce the scope of merchant PCI DSS compliance.
* Leveraging existing tokenization solutions supported by networks, merchants, issuers, acquirers and PSPs, and making it easier for merchants and PSPs to process payments using these existing solutions.


# Opportunities

Developing secure payment options for Merchants generates key opportunities - 
* **PCI DSS**: Tokens generated through payment apps (which are, for example, backed by vault services) and authorized by users can be transmitted to the merchant or PSP. This can reduce PCI DSS compliance scope by eliminating merchant exposure to PANs.
* **SECURITY**: We can increase level of security and authentication which can lead to benefits for the merchants, consumers and issuers (e.g. reduced fraud, protection of Personally Identifiable Information (“PII”), liability shift, etc.)
* **EASIER INTEGRATION**: A standard for specifying how tokens are communicated to the merchant (through the Payment Request API) can make it easier for merchant and Acquirer/PSP integrated with the merchant to use the token to process a payment. 

The Task Force expects to produce a Tokenized Card Payment Method specification enabling these benefits by making it easier to use tokenization solutions on the Web.


# Who Benefits from this Effort

* Consumers: Consumers will benefit from reduced fraud and increased privacy protection.
* Merchants: This is expected to reduce fraud and PCI DSS scope and increase competition among Payment Service Providers.
* Payment Service Providers: This is expected to reduce fraud by expanding the use and access to tokenization solutions and scale business by making it easier to interact with more merchants.
* Payment Systems/Payment Networks: Broader adoption of tokenization solutions may help reduce fraud.
* Issuers: Issuers may benefit from the reduced fraud due to broader adoption of tokenization solutions. 

Note that the **end user experience** is not expected to change materially when switching from traditional card payments to tokenized card payments.

# Discussion Topics

## Scope

* The task force is looking at both gateway tokens and network tokens. There is still an open discussion about how many payment methods and how many specifications we may end up with.
* Is there any need to treat "virtual cards" in a special way?

## Out of Scope

* Tokens that represent anything other than payment credentials.

## When to use Basic Card

* When a tokenization scheme (such as network tokenization) results in data that looks just like Basic Card data (e.g., dynamic CVV or dynamic expiry, format of the token = format of a card number), should a payment app that provides this sort of data label it Basic Card? Or is there a need for an additional signal to the merchant or their PSP?

## Gateway tokens

Value proposition of gateway tokens.
* In scope: make it easier to get a token
* Out of scope (initially): (1) reusable tokens across gateways (2) merchant to gateway back end communication protocol.
* What are common needs across different gateway token providers?
* What metadata is required in response data to enable party that receives token to route it or use it?

# FAQ

## Does this work mean merchants will not need business relationships with PSPs?

No, we expect merchants will still have business relationships with PSPs and need to manage backend integration. This task force seeks to make it easier for merchants and PSPs to work together by reducing the friction of communicating tokens on the Web.

## What is the relationship to EMVCo standards?

This task force is focused on making it easier to bring tokenization for payments to the Web, including EMV Payment Tokens. This task force does not plan to define a token format and takes into account the [EMVCo Payment Tokensiation Specification – Technical Framework](https://www.emvco.com/specifications.aspx?id=263).
A payment token based upon EMVCo Specifications is a reversible token generated at the issuer level. This means that the reversible token can be securely mapped back to its original card account number by the provider of the payment token and authorised entities only. It is used as part of the payment chain and, when submitted in a transaction to the payment system, would cause a payment to occur.

The tokenization process happens in the background in a manner that is typically invisible to the consumer and transacting merchant. Such tokens could be used by merchants or digital wallet operators, and can be stored in EMV chip cards, NFC devices and on cloud. The payment tokens may be restricted to specific domains. For example, a token may be usable only within the e-commerce acceptance channel at a specific merchant. An additional payment token capability is the ability to unlink the token from the original card account number in case that token is either no longer needed, or a mobile device or card has been reported as lost or stolen. Payment tokens will be of particular value in card-not-present transactions, as well as in mobile devices and other form factors.


## What is the relationship to PCI?

See: [Additional Security Requirements for Token Service Providers (EMV Payment Tokens)](https://urldefense.proofpoint.com/v2/url?u=https-3A__www.pcisecuritystandards.org_documents_FAQs-5Ffor-5FTSP-5FRequirements-5Fv1.pdf&d=DwIFaQ&c=uc5ZRXl8dGLM1RMQwf7xTCjRqXF0jmCF6SP0bDlmMmY&r=SBvc3OSB46CItHx4ro7Bo0RfCmg-Vy1vSyomQyrploSd-zO3dm80-BBAsow4cBHv&m=a_NjGeVekp0-GzJyY-HHWdqcQqslYXKO0qo2uk_ypFM&s=iGm64Zub7_RWi9W9n-xXiozKh96HQbu84AN9NZoDXz8&e=)

# Related Conversations

## Strong Authentication

Beyond reducing merchant PCI DSS scope, there is some interest in fostering strong authentication to achieve transaction approval rates on the Web similar to "card present rates". This will involve strong authentication technologies, such as the work of the Web Authentication Working Group. The task force may continue to discuss how to make use of a payment method specification to enable merchants to favor payments by systems that can demonstrate they have performed strong authentication of the user.

## 3DS in Payment Apps

The task force has also mused about whether Payment Request API could enable 3-D Secure (“3DS”) authentication on the user side, from a user's payment app. 

# Resources

* [Tokenized Card Payment draft](https://w3c.github.io/webpayments-methods-tokenization/index.html)
* [Spreadsheet comparing tokenization methods](https://docs.google.com/spreadsheets/d/1v1BPvR7Z7apBrxSNgTF-ifYJAvLEECYh7tHW-cpSUq4/edit#gid=0)
* [Noodling on request/response data for gateway tokens](https://github.com/w3c/webpayments-methods-tokenization/wiki/gateway_params)

# Meetings

* [8 August](https://www.w3.org/2017/08/08-wpwg-minutes.html)
* [25 July](https://www.w3.org/2017/07/25-wpwg-minutes.html)
* [18 July](http://www.w3.org/2017/07/18-wpwg-minutes.html)
* [11 July](https://www.w3.org/2017/07/11-wpwg-minutes.html)
* [20 June](https://www.w3.org/2017/06/20-wpwg-minutes)
* [6 June](https://www.w3.org/2017/06/06-wpwg-minutes)
* [30 May on gateway tokens](https://www.w3.org/2017/05/30-wpwg-minutes)
* [23 May](https://www.w3.org/2017/05/23-wpwg-minutes.html)
* [16 May](https://www.w3.org/2017/05/16-wpwg-minutes.html)
* [9 May](https://www.w3.org/2017/05/09-wpwg-minutes.html)
* [2 May](https://www.w3.org/2017/05/02-wpwg-minutes.html)