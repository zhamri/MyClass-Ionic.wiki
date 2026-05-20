## Install Capacitor
Capacitor converts Angular web app into mobile app.

### Install:
```
npm install @capacitor/core @capacitor/cli
```

### Initialize:
```
npx cap init
```

### Example:
```
App Name: Super MAIK
Package ID: my.maik.wakaf
```
`capacitor.config.ts` will be created

## Update `capacitor.config.ts`
```ts
import type { CapacitorConfig } from '@capacitor/cli';

const config: CapacitorConfig = {
  appId: 'my.maik',
  appName: 'maik',
  // webDir: 'www'
  webDir: 'dist/<project-name>/browser'
};