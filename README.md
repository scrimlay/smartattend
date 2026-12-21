# SmartAttend

A Flutter mobile prototype for recording attendance using QR codes and device location.

## How it works

1. Scan a QR code using the device camera.
2. Confirm attendance and grant location permission.
3. Capture the current GPS position and timestamp.
4. Store the attendance record in Cloud Firestore and display the result.

## Technology

Flutter, Dart 3.7.2+, Firebase Core, Cloud Firestore, Geolocator and QR Code Scanner.

## Local setup

Install Flutter, configure your own Firebase project for the target mobile platform, and enable the required camera and location permissions. Run `flutter pub get`, then `flutter run` on a compatible device.

## Engineering considerations

The prototype handles denied location permissions, unavailable GPS, write failures, loading state and camera disposal. Records contain QR data, a client timestamp and latitude/longitude.

## Limitations and next steps

This is a prototype, not a production attendance verification system. Authentication, server-side timestamps, QR validation, duplicate prevention, geofencing, restrictive Firestore rules and location-data retention controls are needed before real deployment. Use synthetic data for development. Live device and Firebase integration tests have not been verified in this portfolio review.