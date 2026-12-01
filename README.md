# PC16 Week 15 — Flutter Navigation and Forms

A standalone Flutter learning exercise implementing a two-screen registration form with validation, named routes, route arguments, and back navigation.

## Activity scope

- Registration Form route: `/`
- Confirmation route: `/confirmation`
- Full Name and Email Address `TextFormField` inputs
- `Form` with `GlobalKey<FormState>`
- `TextEditingController` instances, disposed in `dispose()`
- Specific validation errors for blank name, blank email, and malformed email
- `Navigator.pushNamed()` only after successful validation
- Typed `FormSubmission` route argument carrying name and email
- Confirmation screen displays both values and uses `Navigator.pop()` to return
- No backend, login, or database

## Run

```powershell
flutter pub get
dart format lib/main.dart
flutter analyze
flutter run -d chrome
```

If Chrome is unavailable, start an Android emulator in Android Studio Device Manager, run `flutter devices`, then `flutter run -d YOUR_DEVICE_ID`.

## Test cases

1. Submit both fields empty: show required-name and required-email errors; remain on `/`.
2. Enter a name and leave email empty: show the required-email error; remain on `/`.
3. Enter a name and malformed email such as `alex@`: show the email-format error; remain on `/`.
4. Enter sample data such as `Alex Sample` and `alex.sample@example.com`: navigate to `/confirmation` and display both values.
5. Press **Back to Form**: return to `/` without a crash.

Use fictional/sample data only. Do not enter passwords or sensitive personal information.

## Submission evidence

See the Week 15 activity handout. Submit separately:
1. Full Flutter project GitHub repository link or source files.
2. Route map PDF/image.
3. Form screenshot showing both fields.
4. Validation screenshot showing at least one specific error.
5. Confirmation screenshot showing submitted sample name and email.

Capture screenshots from your own running app. Screenshots do not replace the source code.
