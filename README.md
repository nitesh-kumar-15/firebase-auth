# Firebase Auth Activity (CSC 4360)

Flutter app for In-Class Activity 13:
- Register with email/password
- Sign in / Sign out
- Profile view with current email
- Change password with re-authentication

## Setup

1. Install dependencies:
   - `flutter pub get`
2. Configure Firebase for Android:
   - `flutterfire configure --project=<your-project-id> --platforms=android`
3. Enable Email/Password sign-in in Firebase Console.
4. Run app:
   - `flutter run`

## Security Notes

Firebase-generated secrets are intentionally not committed:
- `lib/firebase_options.dart`
- `android/app/google-services.json`
- `ios/Runner/GoogleService-Info.plist`

Example placeholders are included:
- `lib/firebase_options.example.dart`
- `android/app/google-services.example.json`
