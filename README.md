![Awesome Mobile Payment SDKs](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Mobile-Payment-SDKS/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Mobile-Payment-SDKS?style=flat-square" alt="GitHub_Stars"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Mobile-Payment-SDKS/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Mobile-Payment-SDKS?style=flat-square" alt="GitHub forks"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 💳 Awesome Mobile Payment SDKs

> **Curated List of SaaS Products & Open-Source GitHub Projects**  
> *Focused on Native In-App Checkout Sheets, Apple Pay / Google Pay / UPI / Wallets, In-App Purchases (IAP) & Mobile Card Readers*  
> **Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Mobile Payment SDKs**. These libraries and drop-in UI components embed PCI-compliant payment sheets, Apple Pay, Google Pay, UPI, 3D Secure (3DS2) authentication, in-app subscription paywalls, and Tap-to-Pay / Bluetooth card readers directly into iOS, Android, React Native, Flutter, and Kotlin Multiplatform apps.

**Open-source emphasis**: This list includes major active projects for open-source multi-PSP mobile payment sheets (Hyperswitch), OpenIAP cross-platform in-app purchase engines, open-source native client SDKs, mobile card scanners, and receipt-validation backends — ideal for mobile developers and fintech engineers building customizable checkout flows without vendor lock-in.

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🔓 Open-Source GitHub Projects](#-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The global mobile payments and in-app checkout SDK market is estimated at **$120B+ in annual transaction-enabled software and processing value** (within a multi-trillion-dollar mobile payment volume ecosystem) and continues to grow at ~20%+ CAGR driven by Tap-to-Pay, UPI, and mobile-first subscriptions. The sector is **moderately concentrated** at the top—dominated by global PSPs like Stripe, PayPal, Adyen, and Block (Square)—while remaining **fragmented** across regional payment rails (e.g., UPI in India, local wallets in MENA/EU) and specialized vertical layers like in-app subscription infrastructure (RevenueCat, Adapty).

---

## ☁️ SaaS / Hosted Platforms

*Sorted descending by company size (revenue / valuation).*

| Platform | Description | Pricing (Starting Tier) | Free Tier / Trial Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[PayPal Mobile SDK](https://paypal.com)** | Native iOS and Android checkout SDKs integrating PayPal Express Checkout, Pay Later, Venmo, and card processing into mobile apps. | **2.99% + $0.49** per standard card/PayPal checkout transaction | **Free forever** sandbox & developer account; **$0/mo** monthly fee (pay-per-transaction only) | **~$31.8B** annual revenue (~$85B market cap) |
| **[Braintree Mobile SDK](https://braintreepayments.com)** | PayPal-owned mobile SDK providing Drop-in UI and custom integrations for cards, PayPal, Venmo, Apple Pay, Google Pay, and 3D Secure 2. | **2.59% + $0.49** per standard card/digital wallet transaction | **Free forever** sandbox environment; **$0/mo** platform fee (pay-per-transaction only) | **~$31.8B** parent revenue (PayPal subsidiary) |
| **[Stripe Mobile SDKs](https://stripe.com)** | Native iOS, Android, React Native, and Flutter SDKs featuring prebuilt PaymentSheet UI, Apple Pay, Google Pay, Link, and Tap to Pay. | **2.9% + $0.30** per successful card charge (Integrated plan) | **Free forever** test mode & API access; **$0/mo** base fee (pay-as-you-go) | **~$91.5B** valuation |
| **[Square Mobile SDKs](https://squareup.com)** | Mobile SDKs enabling in-app digital checkout alongside in-person Tap to Pay and Bluetooth reader acceptance on iOS, Android, and React Native. | **2.6% + $0.10** (in-person) / **2.9% + $0.30** (in-app) | **Free forever** Square POS & sandbox; **$0/mo** for Free plan | **~$24B+** annual revenue (Block, Inc.) |
| **[Adyen Mobile SDK](https://adyen.com)** | Native iOS and Android Drop-in and Component SDKs supporting global cards, local payment methods, Apple Pay, Google Pay, and Tap to Pay. | **$0.13 + Interchange++** (processing fee) with **$120/mo** minimum invoice | **Free test account** (no time limit for sandbox testing before live onboarding) | **~€45B+** market cap (~€2.0B+ net revenue) |
| **[Checkout.com Mobile SDK](https://checkout.com)** | Mobile payment tokenization and UI components enabling PCI-compliant card capture, Apple Pay, Google Pay, and 3DS authentication. | **2.9% + $0.30** starting blended rate (or Interchange++ for volume) | **Free sandbox** developer account with full API/SDK testing | **~$11B–$40B** valuation |
| **[SumUp Mobile SDK](https://sumup.com)** | iOS and Android SDKs enabling mobile apps to initiate card-present transactions through SumUp Bluetooth and standalone card readers. | **1.69%–2.75%** per card-present transaction (region dependent) | **Free forever** SumUp account; **$0/mo** mandatory fee on Pay-as-you-go | **~€8B** valuation |
| **[Razorpay Mobile SDK](https://razorpay.com)** | Mobile checkout SDKs for Android, iOS, React Native, and Flutter supporting UPI Intent, cards, netbanking, wallets, and recurring mandates. | **2.0% + GST** per domestic card/UPI/wallet transaction | **Free forever** test mode & **$0/mo** platform maintenance fee | **~$7.5B** valuation |
| **[RevenueCat](https://revenuecat.com)** | In-app purchase and subscription infrastructure wrapping Apple StoreKit and Google Play Billing with remote paywalls and entitlements. | **$0/mo** up to $2.5k MTR, then **1%** of Monthly Tracked Revenue (MTR) | **Free forever** up to **$2,500** Monthly Tracked Revenue (MTR) | **~$500M+** valuation |
| **[Adapty](https://adapty.io)** | Mobile subscription growth and IAP management platform offering native SDKs, no-code A/B-tested paywalls, and receipt validation. | **$99/mo** (Pro plan starting tier) | **Free forever** up to **$10,000** Monthly Tracked Revenue (MTR) | **~$20M+** raised (~$10M+ ARR) |

---

## 🔓 Open-Source GitHub Projects

*Sorted descending by GitHub Stars_Count.*

- **[BTCPay Server (`btcpayserver/btcpayserver`)](https://github.com/btcpayserver/btcpayserver)** [![GitHub_Stars](https://img.shields.io/github/stars/btcpayserver/btcpayserver?style=social&color=white)](https://github.com/btcpayserver/btcpayserver/stargazers)  
  Self-hosted open-source cryptocurrency and Lightning Network payment processor with mobile POS and native client SDKs for zero-fee mobile checkout.

- **[react-native-iap (`dooboolab-community/react-native-iap`)](https://github.com/dooboolab-community/react-native-iap)** [![GitHub_Stars](https://img.shields.io/github/stars/dooboolab-community/react-native-iap?style=social&color=white)](https://github.com/dooboolab-community/react-native-iap/stargazers)  
  Community-driven React Native In-App Purchase library supporting Apple StoreKit, Google Play Billing, and Amazon Appstore.

- **[RevenueCat iOS SDK (`revenuecat/purchases-ios`)](https://github.com/revenuecat/purchases-ios)** [![GitHub_Stars](https://img.shields.io/github/stars/revenuecat/purchases-ios?style=social&color=white)](https://github.com/revenuecat/purchases-ios/stargazers)  
  MIT-licensed native Swift SDK wrapping StoreKit 1 & 2 with local entitlement caching and subscription management.

- **[Stripe iOS SDK (`stripe/stripe-ios`)](https://github.com/stripe/stripe-ios)** [![GitHub_Stars](https://img.shields.io/github/stars/stripe/stripe-ios?style=social&color=white)](https://github.com/stripe/stripe-ios/stargazers)  
  Open-source native Swift client SDK powering Stripe PaymentSheet, CustomerSheet, Apple Pay, and Financial Connections on iOS.

- **[Stripe Android SDK (`stripe/stripe-android`)](https://github.com/stripe/stripe-android)** [![GitHub_Stars](https://img.shields.io/github/stars/stripe/stripe-android?style=social&color=white)](https://github.com/stripe/stripe-android/stargazers)  
  Open-source native Kotlin/Jetpack Compose client SDK powering Stripe PaymentSheet, Google Pay, and 3DS2 on Android.

- **[flutter_stripe (`flutter-stripe/flutter_stripe`)](https://github.com/flutter-stripe/flutter_stripe)** [![GitHub_Stars](https://img.shields.io/github/stars/flutter-stripe/flutter_stripe?style=social&color=white)](https://github.com/flutter-stripe/flutter_stripe/stargazers)  
  Community-maintained Dart bindings over native Android and iOS Stripe PaymentSheet SDKs for Flutter apps.

- **[Braintree iOS SDK (`braintree/braintree_ios`)](https://github.com/braintree/braintree_ios)** [![GitHub_Stars](https://img.shields.io/github/stars/braintree/braintree_ios?style=social&color=white)](https://github.com/braintree/braintree_ios/stargazers)  
  Open-source native iOS library implementing tokenization, PayPal/Venmo app-switch flows, and Apple Pay.

- **[RevenueCat Android SDK (`revenuecat/purchases-android`)](https://github.com/revenuecat/purchases-android)** [![GitHub_Stars](https://img.shields.io/github/stars/revenuecat/purchases-android?style=social&color=white)](https://github.com/revenuecat/purchases-android/stargazers)  
  MIT-licensed native Kotlin SDK wrapping Google Play Billing and Amazon Appstore with local entitlement caching.

- **[Adapty iOS SDK (`adaptyteam/AdaptySDK-iOS`)](https://github.com/adaptyteam/AdaptySDK-iOS)** [![GitHub_Stars](https://img.shields.io/github/stars/adaptyteam/AdaptySDK-iOS?style=social&color=white)](https://github.com/adaptyteam/AdaptySDK-iOS/stargazers)  
  MIT-licensed native iOS subscription SDK providing SwiftUI paywall rendering, trial tracking, and StoreKit wrappers.

- **[Braintree Android SDK (`braintree/braintree_android`)](https://github.com/braintree/braintree_android)** [![GitHub_Stars](https://img.shields.io/github/stars/braintree/braintree_android?style=social&color=white)](https://github.com/braintree/braintree_android/stargazers)  
  Open-source native Android library implementing card tokenization, PayPal/Venmo flows, and Google Pay.

- **[laravel-in-app-purchases (`imdhemy/laravel-in-app-purchases`)](https://github.com/imdhemy/laravel-in-app-purchases)** [![GitHub_Stars](https://img.shields.io/github/stars/imdhemy/laravel-in-app-purchases?style=social&color=white)](https://github.com/imdhemy/laravel-in-app-purchases/stargazers)  
  Open-source PHP/Laravel backend library for validating Apple App Store and Google Play Billing receipts and handling subscription webhooks.

- **[Apphud iOS SDK (`apphud/ApphudSDK`)](https://github.com/apphud/ApphudSDK)** [![GitHub_Stars](https://img.shields.io/github/stars/apphud/ApphudSDK?style=social&color=white)](https://github.com/apphud/ApphudSDK/stargazers)  
  MIT-licensed native Swift SDK for managing auto-renewable subscriptions and StoreKit purchases.

- **[Adyen iOS Components (`adyen/adyen-ios`)](https://github.com/adyen/adyen-ios)** [![GitHub_Stars](https://img.shields.io/github/stars/adyen/adyen-ios?style=social&color=white)](https://github.com/adyen/adyen-ios/stargazers)  
  MIT-licensed native Swift payment component library handling client-side encryption, 3DS2 challenges, and Apple Pay.

- **[OpenIAP (`hyodotdev/openiap`)](https://github.com/hyodotdev/openiap)** [![GitHub_Stars](https://img.shields.io/github/stars/hyodotdev/openiap?style=social&color=white)](https://github.com/hyodotdev/openiap/stargazers)  
  Unified open-source In-App Purchase specification and tooling across Apple StoreKit, Google Play Billing, and cross-platform frameworks.

- **[Adyen Android Components (`adyen/adyen-android`)](https://github.com/adyen/adyen-android)** [![GitHub_Stars](https://img.shields.io/github/stars/adyen/adyen-android?style=social&color=white)](https://github.com/adyen/adyen-android/stargazers)  
  MIT-licensed native Kotlin payment component library handling client-side encryption, 3DS2 challenges, and Google Pay.

- **[Mastercard Gateway iOS SDK (`Mastercard-Gateway/gateway-ios-sdk`)](https://github.com/Mastercard-Gateway/gateway-ios-sdk)** [![GitHub_Stars](https://img.shields.io/github/stars/Mastercard-Gateway/gateway-ios-sdk?style=social&color=white)](https://github.com/Mastercard-Gateway/gateway-ios-sdk/stargazers)  
  Open-source Swift package for direct mobile card tokenization and 3DS authentication against Mastercard Payment Gateway Services.

- **[Square Mobile Payments React Native (`square/mobile-payments-sdk-react-native`)](https://github.com/square/mobile-payments-sdk-react-native)** [![GitHub_Stars](https://img.shields.io/github/stars/square/mobile-payments-sdk-react-native?style=social&color=white)](https://github.com/square/mobile-payments-sdk-react-native/stargazers)  
  Apache-2.0 React Native plugin with `MockReaderUI` for simulating physical mobile card readers.

- **[Hyperswitch Android SDK (`juspay/hyperswitch-sdk-android`)](https://github.com/juspay/hyperswitch-sdk-android)** [![GitHub_Stars](https://img.shields.io/github/stars/juspay/hyperswitch-sdk-android?style=social&color=white)](https://github.com/juspay/hyperswitch-sdk-android/stargazers)  
  Apache 2.0 open-source native Android and Jetpack Compose PaymentSheet SDK connecting to the Hyperswitch multi-PSP orchestrator.

- **[Network International Payment SDK (`network-international/payment-sdk-android`)](https://github.com/network-international/payment-sdk-android)** [![GitHub_Stars](https://img.shields.io/github/stars/network-international/payment-sdk-android?style=social&color=white)](https://github.com/network-international/payment-sdk-android/stargazers)  
  Open-source Kotlin/Java Android payment SDK supporting card payments, 3DS flows, Google Pay, and Samsung Pay.

- **[Hyperswitch iOS SDK (`juspay/hyperswitch-sdk-ios`)](https://github.com/juspay/hyperswitch-sdk-ios)** [![GitHub_Stars](https://img.shields.io/github/stars/juspay/hyperswitch-sdk-ios?style=social&color=white)](https://github.com/juspay/hyperswitch-sdk-ios/stargazers)  
  Open-source Swift payment switch SDK for iOS featuring customizable PaymentSheet UI, Apple Pay, and 3DS2.

- **[Tap Payments goSellSDK (`Tap-Payments/goSellSDK-AndroidX`)](https://github.com/Tap-Payments/goSellSDK-AndroidX)** [![GitHub_Stars](https://img.shields.io/github/stars/Tap-Payments/goSellSDK-AndroidX?style=social&color=white)](https://github.com/Tap-Payments/goSellSDK-AndroidX/stargazers)  
  MIT-licensed AndroidX payment sheet library covering card authorization, saved cards, and multi-currency mobile checkout.

- **[Ti.Paysheet (`centrevilletech/Ti.Paysheet`)](https://github.com/centrevilletech/Ti.Paysheet)** [![GitHub_Stars](https://img.shields.io/github/stars/centrevilletech/Ti.Paysheet?style=social&color=white)](https://github.com/centrevilletech/Ti.Paysheet/stargazers)  
  Cross-platform Titanium mobile wrapper around native iOS and Android PaymentSheet UIs.

- **[Worldline Online Payments Android SDK (`Online-Payments/sdk-client-android`)](https://github.com/Online-Payments/sdk-client-android)** [![GitHub_Stars](https://img.shields.io/github/stars/Online-Payments/sdk-client-android?style=social&color=white)](https://github.com/Online-Payments/sdk-client-android/stargazers)  
  Open-source Android SDK establishing encrypted client-to-server payment channels, IIN lookups, and tokenized mobile checkout flows.

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

---

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Mobile-Payment-SDKS&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Mobile-Payment-SDKS&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Mobile-Payment-SDKS&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Mobile-Payment-SDKS&type=date&legend=top-left)

---

## 💖 Support

Thank you for checking out **Awesome Mobile Payment SDKs**! 🙏  
If you find this curated list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new SDKs
- 📢 **Sharing** it with fellow mobile & fintech developers

☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
