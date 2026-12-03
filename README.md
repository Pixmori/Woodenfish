# Woodenfish

A Flutter digital wooden fish with tap-triggered sounds and a counter.

![Woodenfish](assets/muyu.png)

## Run on Android

Install Flutter 3.41.2, JDK 17 or 21, and the Android SDK. Check the setup with `flutter doctor`.

```sh
flutter pub get
flutter run
flutter build apk --debug
```

For a signed release, create an ignored `android/keystore.properties` with your own `storeFile`, `storePassword`, `keyAlias`, and `keyPassword`.

## License

Pixmori-owned source code is available under the [MIT License](LICENSE). Third-party code, dependencies, and media assets retain their original terms.
