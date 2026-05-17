## Main Ways to Create iOS Apps

| Method          | Language    | Difficulty | Best For              |
| --------------- | ----------- | ---------- | --------------------- |
| Native iOS      | Swift       | Medium     | High-performance apps |
| Ionic Framework | HTML/CSS/TS | Easier     | Web developers        |
| Flutter         | Dart        | Medium     | Beautiful UI          |
| React Native    | JavaScript  | Medium     | React developers      |


# Setup for our class

```
Angular + Ionic
        ↓
Capacitor
        ↓
Xcode
        ↓
iPhone Simulator / Real iPhone
```

## What You Need

### 1. Mac Computer
To build iOS apps officially, you need:
- MacBook
- iMac
- Mac Mini

because:
- Xcode only runs on macOS.

### 2. Install Xcode

Download:
- Xcode on App Store

Xcode includes:
- iOS SDK
- iPhone Simulator
- App signing tools

### 3. Install Node.js
Download:
- Node.js Official Website

Check installation:
```
node -v
npm -v
```

### 4. Install Ionic
```
npm install -g @ionic/cli
```

Check:
```
ionic -v
```

# Step-by-Step: Create Your First iOS App
## Step 1 — Create Ionic App
```
ionic start myApp blank --type=angular
```

Go inside the project:
```
cd myApp
```

## Step 2 — Run in Browser
```
ionic serve
```

This opens:
```
http://localhost:8100
```

## Step 3 — Add iOS Platform

Install Capacitor:
```
npm install @capacitor/core @capacitor/cli
```

Initialize:
```
npx cap init
```

Add iOS:
```
npx cap add ios
```

## Step 4 — Build Ionic Project
```
ionic build
```

## Step 5 — Copy Files to iOS Project
```
npx cap copy
```

## Step 6 — Open in Xcode
```
npx cap open ios
```

This opens:
- Xcode

## Step 7 — Run Simulator
Inside Xcode:

Choose a simulator:
- iPhone 16
- iPhone SE
- etc.
- Click ▶ Run
>Simulator launches automatically.


## Folder Structure
```
myApp/
 ├── src/
 ├── ios/
 ├── android/
 ├── capacitor.config.ts
 ```

 ## Example Simple Page
 ```html
<ion-header>
  <ion-toolbar>
    <ion-title>
      My First iOS App
    </ion-title>
  </ion-toolbar>
</ion-header>

<ion-content class="ion-padding">

  <h1>Welcome to Ionic SQM Class</h1>

  <ion-button expand="block">
    Click Me
  </ion-button>

</ion-content>
```

## Access Native Features
Using Capacitor:

| Feature           | Plugin                 |
| ----------------- | ---------------------- |
| Camera            | @capacitor/camera      |
| GPS               | @capacitor/geolocation |
| Storage           | Preferences            |
| Push Notification | Push plugin            |


## Example Camera Installation
```
npm install @capacitor/camera
```

Sync:
```
npx cap sync
```

## Real Device Testing
You can test on:
- iPhone
- iPad

Requirements:
- Apple ID
- USB cable
- Xcode signing setup


## Apple Developer Account
Free Account

Can:
- test on your own iPhone

Limitations:
- temporary app signing
- cannot publish to App Store

## Paid Account
Apple Developer Program

Cost:
- about USD99/year

Needed for:
- App Store publishing
- production apps

## Publish to App Store
Process:
```
Ionic App
    ↓
Build in Xcode
    ↓
Archive App
    ↓
App Store Connect
    ↓
Apple Review
    ↓
Published
```

## Recommended Learning Path
```
Angular
   ↓
Ionic
   ↓
Capacitor
   ↓
iOS Simulator
   ↓
Real iPhone Testing
   ↓
App Store Deployment
```
