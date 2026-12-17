# bbchess mobile

Мобильный клиент шахматного клуба bbchess на Kotlin Multiplatform и Compose Multiplatform. Android и iOS используют общие нативные экраны зала, бронирования, задач, игры со Stockfish и профиля. Онлайн-экраны работают через JSON API клуба.

При первом запуске укажите HTTPS-адрес работающего сайта bbchess без пути. Чтобы сменить адрес, нажмите «Сервер». [Исходники и инструкция запуска сервера](https://github.com/unmakame/chess_club).

В разделе «Офлайн» доступны три задачи на мат, вилку и связку. Для них не нужны сеть и аккаунт. Без настроенного сервера приложение открывает этот раздел при запуске.

## Android

Откройте папку проекта в Android Studio с JDK 17 и Android SDK 36. Запустите модуль `mobile` на устройстве или эмуляторе. Сборка APK и тесты из PowerShell:

```powershell
.\gradlew.bat :mobile:assembleDebug :mobile:testDebugUnitTest
```

APK появится в `mobile/build/outputs/apk/debug/`.

## iOS

На Mac с Xcode 26, JDK 17 и XcodeGen выполните из корня проекта:

```sh
cd iosApp
xcodegen generate
open bbchess.xcodeproj
```

В Xcode выберите схему `bbchess` и симулятор iPhone. Для запуска на iPhone выберите устройство и команду подписи в Signing & Capabilities.

Для релизной сборки задайте постоянный HTTPS-адрес клуба переменной сборки `BBCHESS_SERVER_URL` в Build Settings. Адрес приложения попадёт в `BBChessServerURL`; на первом запуске откроется зал.

## CI

GitHub Actions собирает Android APK, запускает тесты адреса сервера и проверяет сборку приложения для симулятора iOS без подписи.
