## [3.2.3] - 2027-01-01

### Changed

- Updated the license year to 2027

## [3.2.2] - 2026-11-21

### Changed
- Example app now uses the standalone `material_ui` package (`^1.11.0`) instead of `package:flutter/material.dart`, and requires Dart `^3.13.0` and Flutter `>=3.47.0`.
- Publish workflow updated to `actions/checkout@v5`.
- Analyzer now excludes `build/**` in the package and `ios/**` in the example.
- Refreshed `pubspec.lock` files with the latest compatible transitive dependencies.

## [3.2.1] - 2026-08-02

### Changed
- Bumped `nylo_support` to ^7.27.4.
- Bumped `device_meta` to ^3.0.4.
- Bumped `dio` to ^5.11.0.

## [3.2.0] - 2026-06-01

### Added
- `getDeviceMeta()` on `LaravelNotifyFcm` returning the typed `DeviceMeta` singleton for direct field access (`uuid`, `model`, `name`, `platformType`, `version`) and helpers like `getMetaData<T>()`. `getDeviceMetaJson()` remains for callers that only need a plain `Map<String, dynamic>`.
- Re-export of `DeviceMeta` from the package's public API, so consumers can use the type without importing `device_meta` directly.

### Fixed
- `InterceptorNotifyFCM` is now registered unconditionally instead of only when `APP_DEBUG` is `true`. The `X-DMETA` header carries the device `uuid` the backend needs to find-or-create the device, so release builds with debug disabled previously sent no `uuid` and device registration silently failed.

### Deprecated
- The `syncDeviceMeta` parameter on `storeFcmDevice()` is deprecated and now ignored. Device metadata travels on the same `PUT /device` request via the `X-DMETA` header (persisted by the backend's `AppApiRequestMiddleware`), so the separate `PATCH /device/meta` call is no longer made. The flag will be removed in 4.0.0. The standalone `syncDeviceMeta()` method remains available for explicit meta syncs.

## [3.1.2] - 2026-05-27

### Changed
- Bumped `nylo_support` to ^7.27.0.

## [3.1.1] - 2026-05-23

### Changed
- Bumped `nylo_support` to ^7.26.1.

## [3.1.0] - 2026-05-23

### Added
- `syncDeviceMeta()` static method to push the latest device metadata (uuid, model, display name, platform, version) to Laravel via `PATCH /device/meta`.
- `syncDeviceMeta` named parameter on `storeFcmDevice()` to optionally sync device meta after the device is stored.
- `updateDeviceMeta()` method on `LaravelFcmApiService` backing the new endpoint.
- `lint: ^2.8.0` dev dependency and root `analysis_options.yaml`.

### Changed
- `init()` is now idempotent — subsequent calls are no-ops instead of overwriting state.
- `storeFcmDevice()` return type tightened from `Future<bool?>` to `Future<bool>`.
- `apiServiceFcm()` is now generic (`apiServiceFcm<T>`) and takes a strongly-typed `Future<T> Function(LaravelFcmApiService)` callback.
- Bumped `nylo_support` to ^7.26.0, `device_meta` to ^3.0.2, `dio` to ^5.9.2, `mockito` to ^5.7.0.

## [3.0.0] - 2026-02-06

### Added
- `LaravelNotifyFcmNotInitializedException` custom exception for clearer error handling when the package is not initialized.
- New test suite with unit, integration, API service, and interceptor tests.
- Proper type annotations on `apiServiceFcm` return type and interceptors getter.

### Changed
- **BREAKING**: `init()` no longer requires a `firebaseMessaging` parameter. The package no longer manages `FirebaseMessaging` internally -- consumers must manage Firebase directly.
- **BREAKING**: `storeFcmDevice()` now requires `fcmToken` as a positional parameter and returns `Future<bool?>` instead of `Future<NotificationSettings?>`.
- **BREAKING**: `enableFcmDevice()` and `disableFcmDevice()` now require `fcmToken` as a positional parameter and `sanctumToken` as a named parameter.
- **BREAKING**: Sanctum token is now passed per-call instead of being stored as instance state. Removed `getSanctumToken()` and `setSanctumToken()` methods.
- Authentication header (`Authorization: Bearer`) is now set at the API request level instead of via the interceptor.
- Interceptor now gracefully handles uninitialized state instead of throwing.
- Upgraded `nylo_support` to ^7.0.0, `device_meta` to ^3.0.0, `dio` to ^5.9.0.

### Removed
- **BREAKING**: `firebase_messaging` direct dependency. Consumers must add `firebase_messaging` to their own `pubspec.yaml` and pass the FCM token to this package.
- **BREAKING**: `getFirebaseMessaging()` method.
- **BREAKING**: `getFcmToken()` static method.
- **BREAKING**: `getSanctumToken()` and `setSanctumToken()` methods.
- CLI scaffolding system (`bin/main.dart`, `lib/cli_dialog/`, `lib/stubs/`, `lib/slate_laravel_notify_fcm.dart`, `lib/models/`).
- `pretty_dio_logger` dependency.

## [2.1.5] - 2025-12-17

* Add extra check to `getFcmToken` method to ensure token is not null
* pubspec.yaml update

## [2.1.4] - 2025-12-13

* pubspec.yaml update

## [2.1.3] - 2025-05-23

* pubspec.yaml update

## [2.1.2] - 2025-03-28

* Small tweak to `EnableNotificationsPage`

## [2.1.1] - 2025-03-27

* pubspec.yaml update

## [2.1.0] - 2025-02-05

* Add the ability to scaffold Notifications in your Nylo app
* Run `dart run laravel_notify_fcm:main install` to scaffold the necessary files for FCM notifications
* pubspec.yaml update
* Update Readme

## [2.0.0] - 2025-01-12

* Small Refactor
* Update Readme
* pubspec.yaml update.

## [1.0.2] - 2024-07-08

* pubspec.yaml update.

## [1.0.1] - 2024-06-15

* pubspec.yaml update.

## [1.0.0] - 2024-06-10

* Update README.md
* Fix bug with API Service and request headers.

## [0.0.4] - 2024-06-09

* Update README.md.
* pubspec.yaml update.

## [0.0.3] - 2024-06-08

* Update README.md.
* pubspec.yaml update.

## [0.0.2] - 2024-06-07

* Add example, update service.

## [0.0.1] - 2024-06-07

* Initial release.
