<p align="center">
<img src="https://apphud.com/images/logo-header.svg" alt="Apphud" width="50%" height="50%"/>
 </p>

## Greetings!

Apphud SDK is an open-source library for iOS and Android to manage [auto-renewable subscriptions](https://apphud.com/blog/swift-tutorial-auto-renewable-subscriptions-in-ios) and other in-app purchases in your app.

Apphud has SDKs in [iOS (Swift)](https://github.com/apphud/ApphudSDK), [Android (Kotlin)](https://github.com/apphud/ApphudSDK-android), and cross-platform SDKs: [React Native](https://github.com/apphud/ApphudSDK-react-native) and [Flutter](https://github.com/apphud/ApphudSDK-flutter).
<p align="center">
<img src="https://apphud.com/images/greetings.webp" width="30%" height="30%" />
</p>

## What is Apphud?

Apphud is all-in-one infrastructure for your [app growth](https://apphud.com/blog/5-growth-cases-white-paper). Apphud helps marketing and product management teams to make right decisions based on the data and tools.

## Subscriptions Infrastructure

Integrate in-app purchases and subscriptions in your mobile app in 2 lines of code. No server code required. Apphud works with all apps on iOS, iPadOS, MacOS, tvOS, watchOS and Android. Cross-platform support out of the box.
<p align="center">
<img src="https://apphud.com/images/easy-2.webp" width="50%" height="50%" />
</p>

## Real-time Revenue Analytics

 View key subscription metrics in our [dashboard](https://docs.apphud.com/docs/dashboard) and [charts](https://docs.apphud.com/docs/charts), like [MRR](https://apphud.com/blog/what-is-mrr), Subscriber Retention (Cohorts), [Churn rate](https://apphud.com/blog/churn-rate), [ARPU](https://apphud.com/blog/how-arpu-arppu), Trial Conversions, Proceeds, Refunds, etc.

<p align="center">
<img src="https://apphud.com/images/why.webp"  width="35%" height="35%" />
</p>
  
## Integrations

Send subscription events to your favorite third party platforms with automatic currency conversion. Choose from 18 integrations, including: AppsFlyer, Adjust, Branch, Firebase, Amplitude, Mixpanel, OneSignal, Facebook, TikTok, and more. Custom Server-to-Server webhooks and APIs are also available.

<p align="center">
<img src="https://apphud.com/images/integrations.webp"  width="35%" height="35%" />
</p>

## A/B Experiments

Test different in-app purchases and [paywalls](https://apphud.com/blog/best-performing-paywallls). Run experiments to find the [best combination of prices and purchase screen parameters](https://apphud.com/blog/best-practices-for-paywall-ab-tests) that maximize ROI.

<p align="center">
<img src="https://apphud.com/images/ab_tests.webp"  width="35%" height="35%" />
</p>

## Web-to-App (iOS)

[Web-to-App](https://apphud.com/blog/web-to-app) solution overcomes IDFA limitations in the post iOS 14.5 era. Using this solution you can run paid campaigns in Facebook or TikTok and get real-time attribution with nearly 100% accuracy.
<p align="center">
<img src="https://1612099904-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-LpcBgCSJyU0DTawIxFp%2Fuploads%2FY9kRJOi4QaGn2Rp0Wksz%2Fweb-to-app.png?alt=media&token=9d851fc0-34a3-4035-8a3d-03b728e313e0"  width="50%" height="50%" />
</p>

## Rules (iOS & Android)

Apphud may win back lapsed subscribers, [reduce churn rate](https://apphud.com/blog/reduce-churn), get cancellation insights, send push notifications and many more using the mechanics below. This mechanics are called Rules. Choose between manual, scheduled and automated rule. Manual rules will be performed manually, scheduled rule will be performed on a certain time, automated rule will be triggered after certain event. Rules can present Figma paywall screens or legacy HTML screens.
<p align="center">
<img src="https://apphud.com/images/rules.webp"  width="35%" height="35%" />
</p>

### Flutter integration

1. Call `Apphud.setRuleListener(...)` to receive rule lifecycle events (appear, purchase, dismiss, survey). Screens are shown automatically.
2. Optionally call `Apphud.checkRules()` to poll for unread rules immediately.
3. Submit the push token after `Apphud.start()` via `Apphud.submitPushNotificationsToken(...)`, and forward push payloads with `Apphud.handlePushNotification(...)`.
   - **iOS**: APNs token / `userInfo` (see the example `AppDelegate`).
   - **Android**: FCM token / `message.data` (must include `rule_id` for Apphud rules; see the example `ExampleFirebaseMessagingService`).
4. Use `Apphud.pendingRule()` / `Apphud.showPendingRuleScreen()` when you need pending-rule metadata or to present a delayed screen.

## Why Apphud?

**Complete mobile in-app purchases stack with no extra costs.** Don’t waste time and money on building your own in-app purchases infrastructure. Use Apphud for free until your app revenue increases $10,000 per month.

**Focused on data accuracy.** Apphud provides the [highest accuracy on app revenue tracking](https://apphud.com/blog/apphud-data-accuracy-research). Analyze all important app metrics with a confidence.

**Trusted by thousands of mobile apps worldwide.** From small apps earning a few thousands per month to a leading mobile-focused companies.

**Support that really cares**. With Apphud you can be sure you’re not alone with in-app subscription growth challenges. We proud of our zero-ignored tickets support – answering to every request in minutes! Customers success and priority support for Enterprise clients.

**Retain users and grow revenue**. Use our Rules to engage and re-engage subscribers with no code required. Run [A/B pricing experiments](https://apphud.com/blog/ab-testing-with-apphud) to find a better price.

## Installation

Create your account at [Apphud for free](https://app.apphud.com/sign_up?utm_source=github&utm_medium=article&utm_campaign=github). Please feel free to read our [SDK Integration Guide](https://docs.apphud.com/docs/quickstart).

### iOS: CocoaPods and Swift Package Manager

The iOS part of the plugin supports both Swift Package Manager and CocoaPods.

**Swift Package Manager** (Flutter 3.24+ with SPM enabled, the default since Flutter 3.44): no extra setup is required.

**CocoaPods** (older Flutter versions, or SPM disabled): add this line to the `Runner` target in `ios/Podfile`:

```ruby
pod 'ApphudSDK', :git => 'https://github.com/apphud/ApphudSDK.git', :tag => '4.9.1'
```

Then run this in the `ios` folder. In a project without a `Podfile.lock`, run `pod install` instead:

```sh
pod update ApphudSDK
```

The line is required because the CocoaPods registry no longer accepts new versions, and the latest ApphudSDK there is 4.7.2. Without it, `pod install` cannot find ApphudSDK 4.9.1. If you switch to Swift Package Manager later, remove the line: otherwise the app contains ApphudSDK twice. When you update the plugin, update the tag to the iOS SDK version given in the [changelog](CHANGELOG.md).

## Identity V2

The plugin uses native iOS SDK 4.9.1 and Android SDK 3.8.1. Existing calls keep
**V1 by default**. Opt in to V2 explicitly:

```dart
await Apphud.start(
  apiKey: 'YOUR_API_KEY',
  identityVersion: ApphudIdentityVersion.v2,
);
final installation = await Apphud.installationId();
final anonymous = await Apphud.anonymousId();
await Apphud.updateUserID('signed-in-user');
```

The native SDK creates and stores the IDs. `installationId()` stays the same
across logout; `anonymousId()` changes on logout and is kept during Identify.
Both getters return null in V1 and before initialization. The identity model is
read once per launch: changing it requires restarting the app.

Wrappers use standalone identity only. They do not accept host-supplied
installation or anonymous IDs, or a replacement anonymous ID on logout.
`startManually(deviceID: ...)` remains available for legacy V1 integrations;
V2 rejects a supplied `deviceID`. To adopt V2, use `start` without custom device
IDs and let the native SDK migrate its saved legacy identity.

In V2 a reinstall creates a new anonymous customer. Recover previous
subscriptions with `restorePurchases()`. Purchases and automatic checks do not
transfer subscriptions between accounts; only an explicit Restore does.
**Log out before switching users** and start again with V2:

```dart
await Apphud.logout();
await Apphud.start(
  apiKey: 'YOUR_API_KEY',
  userID: 'next-user',
  identityVersion: ApphudIdentityVersion.v2,
);
// User-initiated action: the result includes the transferred entitlement.
final restored = await Apphud.restorePurchases();
```

`deviceID()` is deprecated. It remains the legacy device ID in V1 and an alias
of the installation ID in V2. Prefer `installationId()` for new V2 integrations.

## Having a question?

If you have any questions or troubles with SDK integration feel free to contact us. We are online.

https://apphud.com/contacts

*Like Apphud? Place a star at the top 😊*
