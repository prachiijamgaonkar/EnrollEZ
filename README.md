# EnrollEZ – College Admission & Exam Registration App

An Android app that moves college admission and exam registration online. Students fill in multi-step forms, upload signatures and pay fees, and all data syncs in real time through Firebase.

**Tech stack:** Java · Android SDK (min 24, target 34) · Firebase Realtime Database · Firebase Storage · Gradle

## Features
- Student login and new-user registration
- Five-step admission form with eligibility checks
- Regular exam form and backlog exam form (tabbed, multi-page)
- Student and parent signature upload to Firebase Storage
- Fee payment screen
- Approval status tracking
- Session management to keep students logged in

## Project structure
```
app/src/main/java/com/example/admissionexamform/
├── Activity_*.java   # Login, New User, Admission Form, Exam Form, Backlog Exam Form, Payment
├── adapters/         # Tab adapters for the multi-page forms
├── model/            # Firebase data models
└── classes/          # SessionManager, AppConstant, AppClass
```

## Run locally
1. Clone the repo and open it in Android Studio.
2. Create a Firebase project, enable Realtime Database and Storage, and put your own `google-services.json` in `app/`.
3. Sync Gradle, then run the app on an emulator or a device (Android 7.0+).
