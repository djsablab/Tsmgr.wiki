
# == Welcome to the Wiki for Tsmgr == 

This wiki will provide everything you need to know about the installation and preparition of this app. Scroll more for in-depth details.

## ⚠️ Before begining, you need to do some patches:
I assume that you already completed the basics of the installation. In this app, I used `@react-native-community/datetimepicker` with version `8.4.3` to pick date and time. However, Android side of app requires a patch that wasn't applied yet. Otherwise this app will fail picking either date or time! If you want to overcome from this situation, you may either use different date-time picker package which may need additional changes or follow these steps to patch it;

In the root of this working directory, paste this command to apply changes:

```bash
cp ./components/DateTimePickerAndroid.android.js ./node_modules/@react-native-community/datetimepicker/src
```
This will patch `DateTimePickerAndroid.android.js` file inside `node_modules/@react-native-community/datetimepicker/src/DateTimePickerAndroid.android.js` 

If the script doesn't work, then find the file manually and overwrite the `DateTimePickerAndroid.android.js` by yourself. The patch is located inside of the `components` folder.

 # 🚀 Configuring the Firebase:
Firebase is the crucial back of this app. Without Firebase, you cannot use Firebase Auth to do authentication, user registration, logging and Firestore DB for storing tasks.
To connect the app to Firebase:

- Visit [Firebase Console](https://console.firebase.google.com/) and create a new project.
- Once the project is created, click **Add App +** and select the **Web** platform (</>).
- Name your app (nickname is sufficient).
- Copy **only** the `firebaseConfig` object from the Firebase setup screen and paste it inside the `services/firebaseConfig.js` file like this:

```js
const firebaseConfig = {
  apiKey: "",
  authDomain: "",
  projectId: "",
  storageBucket: "",
  messagingSenderId: "",
  appId: "",
  measurementId: ""
};
```

# 🧪 Tweaking Firestore DB Rules
Rules are the most important part of this app to let users create, delete and edit etc. Without rules, users may experience unintended experiences.

- Click **Firestore Database** at the right section to open Firestore DB.
- Look for **Rules** tab to navigate to Rules.
- Copy these rules and paste these inside of rule editor:
```js
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    /// Put your other rules here if you want :3

    match /users/{userId}/tasks/{taskId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }

    match /users/{userId} {
      allow read: if request.auth != null;
      allow write: if request.auth != null && request.auth.uid == userId;
    }
    
  }
}

```

 # 🧩 Creation of the collections
 Developer side don't need any creation inside of the collection(s). Once users start using app, it will create everything automatically.

 # ✅ Done!

Once you've set up Firebase and added the necessary data, RN Hotel app is ready to run and work flawlessly. Users can view hotels, explore available rooms, and make bookings directly within the app.