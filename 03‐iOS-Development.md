## iOS Development
iOS 15+ is supported. Xcode 26.0+ is required (see Environment Setup). Capacitor uses `WKWebView`, not the deprecated UIWebView.

## 1. Build an Angular Project
```
ng build
```

## 2. Adding the iOS Platform
First, install the @capacitor/ios package.
```
npm install @capacitor/ios
```

Then, add the iOS platform.
```
npx cap add ios
```

## 3. Opening the iOS Project
To open the project in Xcode, run:
```
npx cap open ios
```

Alternatively, you can open Xcode manually by running:
```
open ios/App/App.xcworkspace
```

## 4. Running Your App
You can either run your app on the command-line or with Xcode.

### Running on the Command-Line
To run the project on a device or simulator, run:
```
npx cap run ios
```

>The command will prompt you to select a target.


## References:
1. https://ionicframework.com/docs/developing/ios
1. https://capacitorjs.com/
1. https://capacitorjs.com/docs/ios
1. https://capacitorjs.com/docs/getting-started/environment-setup#ios-requirements
