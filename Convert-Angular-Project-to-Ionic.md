## Overall Process
```
Existing Angular Project
          ↓
Install Ionic
          ↓
Add Ionic Framework
          ↓
Add Capacitor
          ↓
Convert UI to Ionic Components
          ↓
Build Mobile App
          ↓
Run on Android/iOS
```

## 1. Open Existing Angular Project
Open project in:
- WebStorm
- VS Code

## 2. Verify Angular Project Runs Properly
Run:
```
ng serve
```
>Make sure browser opens successfully.

Example:
```
http://localhost:4200
```

## 3. Install Ionic CLI
If not installed:
```
npm install -g @ionic/cli
```

Check:
```
ionic -v

7.2.1 (my current version)
```

## 4. Install Ionic Angular Package
Inside your Angular project:
```
npm install @ionic/angular
```

## 5. Add Ionic Styles
Open:
```
src/styles.css

OR

src/styles.scss
```

Add:
```css
@import '@ionic/angular/css/core.css';
@import '@ionic/angular/css/normalize.css';
@import '@ionic/angular/css/structure.css';
@import '@ionic/angular/css/typography.css';

@import '@ionic/angular/css/padding.css';
@import '@ionic/angular/css/float-elements.css';
@import '@ionic/angular/css/text-alignment.css';
@import '@ionic/angular/css/text-transformation.css';
@import '@ionic/angular/css/flex-utils.css';
@import '@ionic/angular/css/display.css';
```

## 6. Convert HTML to Ionic Components
Your old Angular HTML:
```html
<button>Save</button>
<input type="text">
```

Convert to Ionic:
```html
<ion-button>Save</ion-button>

<ion-input></ion-input>
```

## Common HTML Conversion

| Angular HTML | Ionic Version       |
| ------------ | ------------------- |
| button       | ion-button          |
| input        | ion-input           |
| div card     | ion-card            |
| ul/li        | ion-list + ion-item |
| navbar       | ion-toolbar         |
| header       | ion-header          |


## Example Conversion
### BEFORE
```html
<div class="container">

  <h1>Student Form</h1>

  <input type="text" placeholder="Name">

  <button>Submit</button>

</div>
```

### AFTER
```html
<ion-header>
  <ion-toolbar color="primary">
    <ion-title>
      Student Form
    </ion-title>
  </ion-toolbar>
</ion-header>

<ion-content class="ion-padding">

  <ion-item>
    <ion-label position="stacked">
      Name
    </ion-label>

    <ion-input></ion-input>
  </ion-item>

  <ion-button expand="block">
    Submit
  </ion-button>

</ion-content>
```

## 7. Install Capacitor
Capacitor converts Angular web app into mobile app.

Install:
```
npm install @capacitor/core @capacitor/cli
```

Initialize:
```
npx cap init
```

Example:
```
App Name: Student Management
Package ID: my.uum.studentapp
```

## 8. Build Angular Project
```
ng build

OR

ionic build
```

## 9. Add Android Platform
Install Android support:
```
npm install @capacitor/android
```

Add Android:
```
npx cap add android
```

## 10. Open Android Studio
```
npx cap open android

OR

ionic cap open android
```

## 11. Run Emulator
Inside Android Studio:
```
Run → Run App
```

## 12. Update Mobile App After Changes
Whenever Angular changes:

### Step 1
```
ng build
```

### Step 2
```
npx cap copy
```

### Step 3
```
npx cap open android
```

## Recommended Folder Structure
```
src/app/
 ├── pages/
 ├── services/
 ├── models/
 ├── guards/
 ├── shared/
 ```

## Add Mobile Features

Capacitor plugins:
| Feature      | Plugin                 |
| ------------ | ---------------------- |
| Camera       | @capacitor/camera      |
| GPS          | @capacitor/geolocation |
| Storage      | @capacitor/preferences |
| Notification | push notification      |
| File         | filesystem             |


Example install:
```
npm install @capacitor/camera
```

Sync:
```
npx cap sync
```

## Install Ionic Icons
```
npm install ionicons
```

Example:
```
<ion-icon name="home"></ion-icon>
```

## Mobile Navigation
Use Ionic routing:
```
<ion-router-outlet></ion-router-outlet>
```

## Create Ionic Pages
Generate page:
```
ionic g page dashboard
```

## Recommended UI Components

| Component | Purpose           |
| --------- | ----------------- |
| ion-card  | cards             |
| ion-grid  | responsive layout |
| ion-menu  | side menu         |
| ion-tabs  | bottom navigation |
| ion-modal | popup             |
| ion-alert | alert             |


## If Your Angular App Uses Angular Material
You can:
- keep Angular Material
  OR
- gradually replace with Ionic components

Recommended:
- use Ionic UI for mobile apps


## Daily Development Workflow
Run Web
```
ionic serve
```

Build Mobile
```
ng build
npx cap copy
npx cap open android
```

## Beginner Conversion Strategy
DO NOT convert everything immediately.
| Phase   | Task                |
| ------- | ------------------- |
| Phase 1 | Install Ionic       |
| Phase 2 | Add Capacitor       |
| Phase 3 | Convert Home Page   |
| Phase 4 | Convert Forms       |
| Phase 5 | Convert Navigation  |
| Phase 6 | Add Mobile Features |


## Common Problems
### Problem 1 — White Screen

Solution:
```
npx cap sync
```

### Problem 2 — Android Not Updated
Run:
```
ng build
npx cap copy
```

### Problem 3 — CSS Broken
Check:
```
@import '@ionic/angular/css/core.css';
```

