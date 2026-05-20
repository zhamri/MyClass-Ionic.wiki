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