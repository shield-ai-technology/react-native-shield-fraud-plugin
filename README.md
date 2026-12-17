# React Native Shield Fraud Plugin

React Native Plugin for Shield Fraud (www.shield.com)

React Native Shield Fraud Plugin helps developers to assess malicious activities performed on mobile devices and return risk intelligence based on user's behaviour. It collects device's fingerprint, social metrics and network information. 

## Requirements

- React Native 0.75 or newer (`peerDependencies: react-native >= 0.75.0`).
- iOS: the native ShieldFraud SDK comes from Swift Package Manager ([shieldfraud-spm](https://github.com/shield-ai-technology/shieldfraud-spm)) through React Native's `spm_dependency`. Run `pod install` as usual; no Podfile changes are needed.
- Static and dynamic frameworks (`USE_FRAMEWORKS`) are both supported.

## Upgrading from 2.x

3.0.0 moves the iOS SDK from CocoaPods to Swift Package Manager (from iOS SDK 2.3.0, ShieldFraud is no longer published to CocoaPods).

- Apps on React Native 0.71–0.74 should stay on 2.6.x; with 3.0.0, `pod install` stops with "SHIELD SPM integration requires React Native 0.75 or newer."
- On 0.75 or newer, update the dependency to `^3.0.0` and run `pod install`.
