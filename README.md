# AURA Android — v1.0 starter project

Luxury Black & Gold Android app starter built with Kotlin, Jetpack Compose and Firebase.

## Included in this starter
- Email/password signup and login
- Phone number OTP login flow
- Dashboard with AURA service tiles
- Personal Wallet: save and sync income/expense entries to Cloud Firestore
- Logout and basic bottom navigation
- Placeholder screens for Shopping, Study, Photos, Video, Documents, Tasks and Tools

## Required setup before running
1. Install Android Studio (a recent stable version) and Android SDK 35.
2. Create a Firebase project at https://console.firebase.google.com/
3. Add an Android app with package name `com.aura.app`.
4. Download `google-services.json` and place it in the `app/` folder.
5. In Firebase Authentication, enable **Email/Password** and **Phone** sign-in providers.
6. In Firebase, create a Cloud Firestore database.
7. Configure authorized phone numbers / SMS region policy in Firebase Authentication as appropriate.
8. Sync Gradle and run on an Android device or emulator.

## Important Firestore security rules
Do not use open test rules in production. A starting user-isolation rule set:

```text
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```

## Current limitations
- The non-wallet service tiles are navigation placeholders, not completed services.
- Wallet currently records transactions; balance summaries, editing, deletion, export and budgets are future work.
- Phone OTP requires Firebase configuration, device/app verification and may incur SMS charges.
- Shopping and payment processing are not connected. The wallet is a personal income/expense tracker, not a bank account or stored-value payment wallet.
- Add privacy policy, data deletion flow, robust validation, error states and security review before public release.

## Build
Open the project folder in Android Studio, allow Gradle sync, then use Build > Build Bundle(s) / APK(s) > Build APK(s).
