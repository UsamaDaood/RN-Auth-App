# User Authentication App (React Native)

A React Native + TypeScript authentication app implementing Login, Signup, and Logout functionality using React Context API for global state management.
The app demonstrates a complete authentication flow with form validation, persistent login, and clean UI using Material Icons.

## IOS Demo

https://drive.google.com/file/d/1WYD8TMd9j2DHu9IYyekqnXWkCS3U_7JK/view?usp=sharing

## Android Demo

https://drive.google.com/file/d/1IMR1rdek9GbWQQsD5AW36KijLSKgHUgs/view?usp=sharing

✨ Features

- 🔐 Login with email & password
- 📝 Signup with name, email, password & confirm password
- 👁 Password visibility toggle (eye icon)
- ⚠️ Form validation with clear error messages
- 🔄 Authentication state management using Context API
- 💾 Persistent login using AsyncStorage
- 🚪 Logout functionality
- 🧭 Navigation using React Navigation
- 🎨 Clean and modern UI with Material Icons
- 📱 Fully written in TypeScript

---

📱 Screens

- Login Screen

  - Email & password input
  - Password visibility toggle
  - Error handling for invalid credentials
  - Navigation to Signup screen

- Signup Screen

  - Name, email, password
  - Password validation (min 6 characters)
  - Confirm password matching
  - Navigation to Login screen

- Home Screen

  - Displays logged-in user’s name & email
  - Logout button

## Project Structure

```plaintext
src/
│
├── components/
│   └── InputField.tsx
│
├── context/
│   └── AuthContext.tsx
│
├── navigation/
│   └── AppNavigator.tsx
│
├── screens/
│   ├── LoginScreen.tsx
│   ├── SignupScreen.tsx
│   └── HomeScreen.tsx
│
└── App.tsx

```

---

## Setup

# Getting Started

> **Note**: Make sure you have completed the [Set Up Your Environment](https://reactnative.dev/docs/set-up-your-environment) guide before proceeding.

## Step 1: Start Metro

First, you will need to run **Metro**, the JavaScript build tool for React Native.

To start the Metro dev server, run the following command from the root of your React Native project:

```sh
# Using npm
npm start

# OR using Yarn
yarn start
```

## Step 2: Build and run your app

With Metro running, open a new terminal window/pane from the root of your React Native project, and use one of the following commands to build and run your Android or iOS app:

### Android

```sh
# Using npm
npm run android

# OR using Yarn
yarn android
```

### iOS

For iOS, remember to install CocoaPods dependencies (this only needs to be run on first clone or after updating native deps).

The first time you create a new project, run the Ruby bundler to install CocoaPods itself:

```sh
bundle install
```

Then, and every time you update your native dependencies, run:

```sh
bundle exec pod install
```

For more information, please visit [CocoaPods Getting Started guide](https://guides.cocoapods.org/using/getting-started.html).

```sh
# Using npm
npm run ios

# OR using Yarn
yarn ios
```

If everything is set up correctly, you should see your new app running in the Android Emulator, iOS Simulator, or your connected device.

This is one way to run your app — you can also build it directly from Android Studio or Xcode.
