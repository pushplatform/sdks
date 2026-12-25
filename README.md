<div align="center">

<a href="https://pushpilot.ru">
  <img src="https://raw.githubusercontent.com/pushplatform/.github/HEAD/assets/pushpilot-banner.png" alt="PushPilot — push-уведомления для приложений и сайтов" width="100%">
</a>
<br/><br/>

[Быстрый старт](https://pushpilot.ru/docs/quick-start) &nbsp; • &nbsp; [Сайт](https://pushpilot.ru) &nbsp; • &nbsp; [Авторизация](https://pushpilot.ru/docs/quick-start#auth) &nbsp; • &nbsp; [Примеры](https://pushpilot.ru/docs/quick-start?platform=api#examples)

</div>

---

# SDK PushPilot

<a name="quickstart"></a>

1. В [кабинете](https://partner.pushpilot.ru/register) создайте приложение. Один Application ID подходит для iOS, Android и Web.
2. В разделе «Push-провайдеры» настройте APNs, FCM или Web Push.
3. Выберите SDK ниже и передайте Application ID в `initialize`. Запросите разрешение на уведомления и проверьте подписку в разделе «Пользователи и устройства».
4. Отправьте тест на свое устройство. Для [отправки по HTTP API](https://pushpilot.ru/docs/quick-start?platform=api) храните секрет из раздела «Ключ приложения» только на сервере.

## [Web · JS и TypeScript](https://pushpilot.ru/docs/quick-start?platform=web)

```sh
npm install @pushplatform/web-sdk@0.3.8
cp node_modules/@pushplatform/web-sdk/dist/service-worker.js public/pushpilot-sw.js
```

Опубликуйте worker по пути `/pushpilot-sw.js` на том же домене. Для новой подписки укажите публичный ключ VAPID. Запрашивайте разрешение по нажатию кнопки.

## [iOS · Swift](https://pushpilot.ru/docs/quick-start?platform=ios)

В Xcode откройте **File → Add Package Dependencies** и добавьте `https://github.com/pushplatform/pushpilot-sdk-ios.git`. Для версии 2.0.3 выберите продукт `PushPlatformSDK`. Если используете CocoaPods, подключите в основном target `pod 'PushPlatformSDK', '>= 2.0.0', '< 3.0'`.

Для подтверждения получения при закрытом приложении добавьте Notification Service Extension с продуктом `PushPlatformExtension` и настройте общую App Group. [Настройка расширения и пример Swift](https://github.com/pushplatform/pushpilot-sdk-ios#readme).

## [Android · Kotlin](https://pushpilot.ru/docs/quick-start?platform=android)

В `dependencyResolutionManagement.repositories` файла `settings.gradle.kts` добавьте репозиторий SDK рядом с `google()` и `mavenCentral()`.

```kotlin
maven {
    url = uri("https://raw.githubusercontent.com/pushplatform/pushpilot-sdk-android/maven/")
    content { includeModule("ru.pushplatform", "sdk-android") }
}
```

В `app/build.gradle.kts` подключите SDK и настройте Firebase Cloud Messaging.

```kotlin
dependencies {
    implementation("ru.pushplatform:sdk-android:[2.0.4,3.0)")
}
```

## [React Native](https://pushpilot.ru/docs/quick-start?platform=react-native)

```sh
npm install https://github.com/pushplatform/pushpilot-sdk-react-native/releases/download/v2.0.5/pushplatform-react-native-2.0.5.tgz
cd ios && pod install
```

В Android подключите Maven-репозиторий из пакета. Для iOS включите Push Notifications и передайте токен APNs в SDK. [Настройка нативных проектов](https://github.com/pushplatform/pushpilot-sdk-react-native/blob/main/docs/INSTALLATION.md).

## [Expo](https://pushpilot.ru/docs/quick-start?platform=expo)

```sh
npm install https://github.com/pushplatform/pushpilot-sdk-react-native/releases/download/v2.0.5/pushplatform-react-native-2.0.5.tgz
npx expo install expo-dev-client
```

Добавьте плагин `@pushplatform/react-native` в конфигурацию Expo, укажите Application ID и пересоберите приложение через prebuild или EAS. В Expo Go нативный модуль недоступен.

## [Flutter](https://pushpilot.ru/docs/quick-start?platform=flutter)

Добавьте пакет в `pubspec.yaml` и выполните `flutter pub get`. Плагин поддерживает Android и iOS.

```yaml
dependencies:
  push_platform_flutter:
    git:
      url: https://github.com/pushplatform/pushpilot-sdk-flutter.git
      ref: v2.0.5
```

<a name="documentation"></a>

## 📚 Документация

| Что подключаете | Где искать инструкцию | Пример |
| :--- | :--- | :--- |
| Нативное приложение для iOS | [iOS SDK README](https://github.com/pushplatform/pushpilot-sdk-ios#readme) | [Приложение iOS](https://github.com/pushplatform/pushpilot-sdk-ios/tree/main/Example) |
| Нативное приложение для Android | [Android SDK README](https://github.com/pushplatform/pushpilot-sdk-android#readme) | [Приложение Android](https://github.com/pushplatform/pushpilot-sdk-android/tree/main/example) |
| Приложение на React Native / Expo | [Установка Expo и bare React Native](https://github.com/pushplatform/pushpilot-sdk-react-native/blob/main/docs/INSTALLATION.md) | [Приложение Expo](https://github.com/pushplatform/pushpilot-sdk-react-native/tree/main/example/expo-app) |
| Приложение на Flutter | [Flutter SDK README](https://github.com/pushplatform/pushpilot-sdk-flutter#readme) | [Приложение Flutter](https://github.com/pushplatform/pushpilot-sdk-flutter/tree/main/example) |
| Сайт или веб-приложение | [Web SDK README](https://github.com/pushplatform/pushpilot-sdk-web#readme) | [npm и script tag](https://github.com/pushplatform/pushpilot-sdk-web/tree/main/example) |

Актуальные требования, параметры подключения и ограничения смотрите в документации конкретного SDK.

## 💬 Обратная связь

Нашли ошибку или хотите предложить улучшение? Создайте **Issue в репозитории соответствующего SDK**.

Укажите платформу, версию SDK, ожидаемый результат и шаги воспроизведения. Не прикладывайте API-ключи, provider credentials или токены устройств.

---

<div align="center">

[PushPilot](https://pushpilot.ru) &nbsp; • &nbsp; [GitHub](https://github.com/pushplatform) &nbsp; • &nbsp; [Все SDK](https://pushpilot.ru/docs/quick-start#install)

</div>
