## Step 1 — Build Angular Project
Open Terminal inside your project folder.

Run:
```
ng build
```

OR if using Ionic build:
```
ionic build
```

Purpose:
- compile Angular/Ionic source code
- generate latest web assets


## Step 2 — Sync Changes to iOS Project

Run:
```
npx cap sync ios
```

Purpose:
- copy latest build files into iOS project
- update Capacitor plugins

## Step 3 — Open Xcode

Run:
```
npx cap open ios
```
>This opens the iOS project in Xcode

## Step 4 — Select iPhone Simulator
Inside Xcode:

At the TOP toolbar:
- choose simulator device

Example:
- iPhone 16 Pro
- iPhone 15
- iPhone SE

## Step 5 — Run the Application
Inside Xcode, click:
▶ Run

Xcode will:
- build native app
- open iPhone simulator
- install app
- launch app

## Complete Daily Workflow
```
Modify Code
     ↓
ng build
     ↓
npx cap sync ios
     ↓
npx cap open ios
     ↓
Click ▶ Run in Xcode
```

## Faster Alternative Workflow
After first setup, you can use:
```
ionic cap run ios -l --external
```

Benefits:
- live reload
- automatic refresh
- no need to manually press Run repeatedly

