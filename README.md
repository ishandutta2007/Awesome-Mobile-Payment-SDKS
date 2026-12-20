# Awesome-Mobile-Payment-SDKS

# Top Mobile Payment SDKs Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Native In-App Checkout Sheets, Apple Pay / Google Pay / UPI / Wallets, In-App Purchases (IAP) & Mobile Card Readers*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Mobile Payment SDKs**. These libraries and drop-in UI components embed PCI-compliant payment sheets, Apple Pay, Google Pay, UPI, 3D Secure (3DS2) authentication, in-app subscription paywalls, and Tap-to-Pay / Bluetooth card readers directly into iOS, Android, React Native, Flutter, and Kotlin Multiplatform apps.

**Examples** include Stripe Mobile SDKs, Braintree Mobile SDK, Adyen Mobile SDK, Square In-App Payments SDK, RevenueCat, Adapty, PayPal Mobile SDK, Razorpay Mobile SDK, Checkout.com Mobile SDK, and SumUp SDK (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for open-source multi-PSP mobile payment sheets (Hyperswitch), OpenIAP cross-platform in-app purchase engines, open-source native client SDKs, mobile card scanners, and receipt-validation backends — ideal for mobile developers and fintech engineers building customizable checkout flows without vendor lock-in.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Stripe Mobile SDKs (PaymentSheet & Terminal)](https://stripe.com)**  
  Native iOS, Android, React Native, and Flutter SDKs featuring prebuilt PaymentSheet UI, Apple Pay, Google Pay, Link, and Tap to Pay on mobile devices.

- **[Braintree Mobile SDK](https://braintreepayments.com)**  
  PayPal-owned mobile SDK providing Drop-in UI and custom integrations for cards, PayPal, Venmo, Apple Pay, Google Pay, and 3D Secure 2.

- **[Adyen Mobile SDK](https://adyen.com)**  
  Native iOS and Android Drop-in and Component SDKs supporting global cards, local payment methods, Apple Pay, Google Pay, and Tap to Pay.

- **[Square In-App Payments & Mobile Payments SDK](https://squareup.com)**  
  Mobile SDKs enabling in-app digital checkout alongside in-person Tap to Pay and Bluetooth reader acceptance on iOS, Android, and React Native.

- **[RevenueCat](https://revenuecat.com)**  
  In-app purchase and subscription infrastructure wrapping Apple StoreKit and Google Play Billing with remote paywalls, entitlements, and cross-platform analytics.

- **[Adapty](https://adapty.io)**  
  Mobile subscription growth and IAP management platform offering native SDKs, no-code A/B-tested paywalls, receipt validation, and cohort analytics.

- **[PayPal Mobile SDK](https://paypal.com)**  
  Native iOS and Android checkout SDKs integrating PayPal Express Checkout, Pay Later, Venmo, and card processing into mobile apps.

- **[Razorpay Mobile SDK](https://razorpay.com)**  
  Mobile checkout SDKs for Android, iOS, React Native, and Flutter supporting UPI Intent, cards, netbanking, wallets, and recurring mandates.

- **[Checkout.com Mobile SDK (Frames)](https://checkout.com)**  
  Mobile payment tokenization and UI components enabling PCI-compliant card capture, Apple Pay, Google Pay, and 3DS authentication on iOS and Android.

- **[SumUp Mobile SDK](https://sumup.com)**  
  iOS and Android SDKs enabling mobile apps to initiate card-present transactions through SumUp Bluetooth and standalone card readers.

## Open-Source GitHub Projects

- **[Hyperswitch Android SDK (`hyperswitch-sdk-android`)](https://github.com/juspay/hyperswitch-sdk-android)**  
  Apache 2.0 open-source native Android and Jetpack Compose PaymentSheet SDK connecting to the Hyperswitch multi-PSP orchestrator with Click to Pay and card scanning.

- **[Hyperswitch iOS SDK (`hyperswitch-sdk-ios`)](https://github.com/juspay/hyperswitch-sdk-ios)**  
  Open-source Swift payment switch SDK for iOS featuring customizable PaymentSheet UI, Apple Pay, 3DS2 (`Netcetera`), and card scanning.

- **[OpenIAP (`hyodotdev/openiap`)](https://github.com)**  
  Unified open-source In-App Purchase monorepo maintaining `react-native-iap` and `flutter_inapp_purchase` across Apple StoreKit, Google Play Billing, and Amazon Appstore.

- **[Stripe Android & iOS Open-Source SDKs (`stripe-android` / `stripe-ios`)](https://github.com/stripe/stripe-android)**  
  Open-source native Kotlin/Jetpack Compose and Swift client SDKs powering Stripe PaymentSheet, CustomerSheet, financial connections, and mobile wallets.

- **[Adyen Android & iOS Open-Source Components (`adyen-android` / `adyen-ios`)](https://github.com)**  
  MIT-licensed native Kotlin and Swift payment component libraries handling client-side encryption, 3DS2 challenges, and mobile wallet flows.

- **[Braintree Android & iOS Open-Source SDKs](https://github.com)**  
  Open-source native Android and iOS libraries implementing tokenization, PayPal/Venmo app-switch flows, Apple Pay, and Google Pay.

- **[Square Mobile Payments SDK Sample & React Native Plugin](https://github.com/square/mobile-payments-sdk-react-native)**  
  Apache-2.0 React Native plugin and native Android/iOS quickstart repositories with `MockReaderUI` for simulating physical mobile card readers.

- **[RevenueCat Open-Source Client SDKs (`purchases-ios` / `purchases-android`)](https://github.com/revenuecat/purchases-ios)**  
  MIT-licensed native Swift, Kotlin, Flutter, React Native, and Unity SDKs wrapping StoreKit and Google Play Billing with local entitlement caching.

- **[Adapty Open-Source Client SDKs (`AdaptySDK-iOS` / `AdaptySDK-Android`)](https://github.com)**  
  MIT-licensed native iOS and Android subscription SDKs providing SwiftUI/Jetpack Compose paywall rendering, trial tracking, and store billing wrappers.

- **[Apphud Open-Source SDK (`ApphudSDK`)](https://github.com/apphud/ApphudSDK)**  
  MIT-licensed native Swift, Kotlin, Flutter, and React Native SDKs for managing auto-renewable subscriptions and StoreKit/Play Billing purchases.

- **[Worldline Online Payments Android SDK (`sdk-client-android`)](https://github.com/Online-Payments/sdk-client-android)**  
  Open-source Android SDK establishing encrypted client-to-server payment channels, IIN lookups, and tokenized mobile checkout flows.

- **[Network International Payment SDK (`payment-sdk-android`)](https://github.com/network-international/payment-sdk-android)**  
  Open-source Kotlin/Java Android payment SDK supporting card payments, 3DS flows, Google Pay, and Samsung Pay integration.

- **[Mastercard Gateway iOS SDK (`gateway-ios-sdk`)](https://github.com/Mastercard-Gateway/gateway-ios-sdk)**  
  Open-source Swift package for direct mobile card tokenization and 3DS authentication against Mastercard Payment Gateway Services.

- **[Tap Payments goSellSDK (`goSellSDK-AndroidX`)](https://github.com/Tap-Payments/goSellSDK-AndroidX)**  
  MIT-licensed AndroidX payment sheet library covering card authorization, saved cards, and multi-currency mobile checkout.

- **[laravel-in-app-purchases (`imdhemy/laravel-in-app-purchases`)](https://github.com)**  
  Open-source PHP/Laravel backend library for validating Apple App Store and Google Play Billing receipts and handling real-time subscription webhooks.

- **[BTCPay Server Mobile & Greenfield SDKs](https://github.com)**  
  Self-hosted open-source cryptocurrency and Lightning Network payment processor with mobile POS and native client SDKs for zero-fee mobile checkout.

### Additional Strong Open-Source Options

- **[flutter_stripe (`flutter-stripe/flutter_stripe`)](https://github.com)** for community-maintained Dart bindings over native Android and iOS PaymentSheet SDKs.
- **[Card.io / BlinkCard Community Scanners](https://github.com)** for on-device mobile OCR camera scanning of credit and debit card numbers.
- **[Google Pay & Apple Pay PassKit Helpers](https://github.com)** for official open-source Android `wallet` and React Native/Flutter Pay button integrations.
- **[node-apple-receipt-verify & google-play-billing-validator](https://github.com/topics/in-app-purchase)** for self-hosted Node.js IAP receipt verification microservices.
- **[Ti.Paysheet (`centrevilletech/Ti.Paysheet`)](https://github.com/centrevilletech/Ti.Paysheet)** for cross-platform Titanium mobile wrappers around native iOS and Android PaymentSheet UIs.

**Frameworks for building custom systems**: Combine **Hyperswitch Mobile SDKs** (for multi-PSP card/wallet routing) with **OpenIAP (`react-native-iap` / `flutter_inapp_purchase`)**, **laravel-in-app-purchases** (for backend receipt validation), and **BTCPay Server** for a fully open, vendor-flexible mobile payment stack.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
