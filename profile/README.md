<p align="center">
  <a href="https://heysada.com"><img src="https://raw.githubusercontent.com/heysada/.github/main/profile/banner.svg" alt="Heysada SDKs: one core, every platform" width="100%"></a>
</p>

<p align="center">
  <a href="https://heysada.com"><b>Website</b></a> ·
  <a href="https://heysada.com/#developers"><b>Developers</b></a> ·
  <a href="mailto:info@heysada.com"><b>Contact</b></a>
</p>

The client SDKs of the Heysada products. Every product's SDK stands on one shared core (identity,
consent, events, the design that renders its screens) and ships for Flutter, the web, Android and
Kotlin Multiplatform, and iOS.

## Products

| | Product | SDKs |
|:-:|---|---|
| <img src="https://raw.githubusercontent.com/heysada/.github/main/profile/marks/sanad.svg" width="44" height="44" alt=""> | **[Sanad](https://sanad.heysada.com/docs)**<br>Support that reaches out first | [Flutter](https://github.com/heysada/sada-flutter/tree/main/heysada_sanad) · [Android & KMP](https://github.com/heysada/sada-kmp/tree/main/sanad) · [iOS](https://github.com/heysada/sada-ios) · [Web](https://github.com/heysada/sada-web/tree/main/sanad) |
| <img src="https://raw.githubusercontent.com/heysada/.github/main/profile/marks/nida.svg" width="44" height="44" alt=""> | **[Nida](https://nida.heysada.com/docs)**<br>The right message, inside your app | [Flutter](https://github.com/heysada/sada-flutter/tree/main/heysada_nida) · [Android & KMP](https://github.com/heysada/sada-kmp/tree/main/nida) · [iOS](https://github.com/heysada/sada-ios) · [Web](https://github.com/heysada/sada-web/tree/main/nida) |
| <img src="https://raw.githubusercontent.com/heysada/.github/main/profile/marks/athar.svg" width="44" height="44" alt=""> | **[Athar](https://athar.heysada.com/docs)**<br>Every error, explained, with the fix to paste | [Flutter](https://github.com/heysada/sada-flutter/tree/main/heysada_athar) · [Android & KMP](https://github.com/heysada/sada-kmp/tree/main/athar) · [iOS](https://github.com/heysada/sada-ios) · [Web](https://github.com/heysada/sada-web/tree/main/athar) |
| <img src="https://raw.githubusercontent.com/heysada/.github/main/profile/marks/rafiq.svg" width="44" height="44" alt=""> | **[Rafiq](https://rafiq.heysada.com/docs)**<br>A chatbot that does the task, safely | [Flutter](https://github.com/heysada/sada-flutter/tree/main/heysada_rafiq) · [Android & KMP](https://github.com/heysada/sada-kmp/tree/main/rafiq) · [iOS](https://github.com/heysada/sada-ios) · [Web](https://github.com/heysada/sada-web/tree/main/rafiq) |

## Install

**iOS** (Swift Package Manager): available now.

```swift
.package(url: "https://github.com/heysada/sada-ios", from: "0.1.0")
```

Then add the library you need: `HeysadaCore` `HeysadaSanad` `HeysadaNida` `HeysadaAthar` `HeysadaRafiq`.

**Flutter, web, Android and KMP**: the first registry releases are on the way. The source is here today.

```sh
flutter pub add heysada_sanad          # pub.dev: `heysada_sanad` `heysada_nida` `heysada_athar` `heysada_rafiq`
npm install @heysada/sanad             # npm: `@heysada/sanad` `@heysada/nida` `@heysada/athar` `@heysada/rafiq`
```

```kotlin
implementation("com.heysada:sanad:0.1.0")   // Maven Central: `com.heysada:sanad` `com.heysada:nida` `com.heysada:athar` `com.heysada:rafiq`
```

## Repositories

| Repository | Platform | Packages |
|---|---|---|
| [heysada/sada-flutter](https://github.com/heysada/sada-flutter) | Flutter | pub.dev `heysada_core` + one per product |
| [heysada/sada-web](https://github.com/heysada/sada-web) | Web | npm `@heysada/core` + one per product |
| [heysada/sada-kmp](https://github.com/heysada/sada-kmp) | Android & Kotlin Multiplatform | Maven Central `com.heysada:core` + one per product |
| [heysada/sada-ios](https://github.com/heysada/sada-ios) | iOS | Swift package `HeysadaKit` |

<sub>Security reports and questions: <a href="mailto:info@heysada.com">info@heysada.com</a></sub>
