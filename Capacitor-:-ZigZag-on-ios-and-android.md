# Capacitor tutorial - ZIGZAG App

Note: tested only for iOS.

## I. Quick recap 

### Backend Commands
   ```bash
cd BACKEND/zigzag
python manage.py runserver 0.0.0.0:8000
   ```
Frontend Commands
   ```bash
cd FRONTEND/zigzag
npm run build
   ```
=> dist file

### Capacitor Commands

   ```bash
# Add iOS platform
npx cap add ios

# Sync files after modifications
npx cap sync

# Open Xcode
npx cap open ios

# Open Android Studio
npx cap open android

# Run with live reload
npx cap run ios --livereload
   ```

=> ios file

### System Commands:

   ```bash
ipconfig getifaddr en0
   ```

=> find ip address

### Logo :

App icon 

```bash
cp FRONTEND/zigzag/public/icon-1024.png \
   FRONTEND/zigzag/ios/App/App/Assets.xcassets/AppIcon.appiconset/AppIcon-512@2x.png
   ```

Splash Screens:
```bash
cp FRONTEND/zigzag/public/splash-2732x2732.png \
   FRONTEND/zigzag/ios/App/App/Assets.xcassets/Splash.imageset/splash-2732x2732.png

cp FRONTEND/zigzag/public/splash-2732x2732-2x.png \
   FRONTEND/zigzag/ios/App/App/Assets.xcassets/Splash.imageset/splash-2732x2732-1.png

cp FRONTEND/zigzag/public/splash-2732x2732-3x.png \
   FRONTEND/zigzag/ios/App/App/Assets.xcassets/Splash.imageset/splash-2732x2732-2.png
```
 Then sync with capacitor 

```bash
cd FRONTEND/zigzag
npx cap sync ios
```

## II. Prerequisites

- **Xcode** installed on macOS
- **Node.js** and **npm** installed
- **Python** and **Django** for the backend

## III. macOS Firewall Configuration

1. Open **System Preferences** > **Network** > **Firewall**
2. Temporarily disable the firewall for testing
3. Get your Mac's IP address :
   ```bash
   ipconfig getifaddr en0
   ```
   Example result: `192.168.1.13`

## IV. Django Backend Configuration

1. Navigate to the backend folder :
   ```bash
   cd BACKEND/zigzag
   ```

2. Modify the `settings.py` file to add your IP address :
   ```python
   ALLOWED_HOSTS = ['localhost', '127.0.0.1', '192.168.1.13']
   ```

3. Start the Django server :
   ```bash
   python manage.py runserver 0.0.0.0:8000
   ```

## V. Vite Frontend Configuration

1. Navigate to the frontend folder :
   ```bash
   cd FRONTEND/zigzag
   ```

2. Modify the API URL in `src/api/api.js` :
   ```javascript
   const API_URL = 'http://192.168.1.13:8000/api/';
   ```

3. Build the application :
   ```bash
   npm run build
   ```
   This creates the `dist/` folder with optimized files.

## VI. Capacitor Configuration

1. Add iOS platform :
   ```bash
   npx cap add ios
   ```
   This creates the `ios/` folder with Xcode configuration.

2. Modify the `capacitor.config.json` file :
   ```json
   {
     "appId": "com.yourcompany.zigzag",
     "appName": "ZIGZAG",
     "webDir": "dist",
     "plugins": {
          "StatusBar": {
          "overlaysWebView": false,
          "style": "DARK",
          "backgroundColor": "#2d6a4f"
          }
      },
     "server": {
       "androidScheme": "https"
     },
     "ios": {
       "contentInset": "automatic"
     }
   }
   ```

3. Sync files :
   ```bash
   npx cap sync
   ```

4. Open Xcode :
   ```bash
   npx cap open ios
   ```

## VII. Xcode Configuration

1. **Select the project** in the left navigator
2. **"Signing & Capabilities" tab** :
   - Check "Automatically manage signing"
   - Select your **Team** (your Apple ID account)
   - Enter your unique **Bundle Identifier** (e.g. `com.yourcompany.zigzag`)

3. **Enter your Mac password** multiple times if prompted

4. **Select the destination** :
   - **iOS Simulator** to test on the emulator
   - **Physical iPhone** connected via USB to test on the device

5. **Click the "Run" button** (▶️) or press `Cmd + R`

## VIII. Android Configuration (Bonus)

For Android 15, add in `capacitor.config.json` :
```json
{
  "android": {
    "overlaysWebView": false,
    "windowOptOutEdgeToEdgeEnforcement": true
  }
}
```
[Ressources for Android 15 and overlaysWebView](https://github.com/ionic-team/capacitor/issues/7846)


## IX. Safe Area Management

Capacitor automatically manages the **safe area** of iPhones (notch, Dynamic Island) thanks to the property :
```json
{
  "ios": {
    "contentInset": "automatic"
  }
}
```

## X. Troubleshooting

1. **API connection error** : Check that the IP address is correct and that the firewall is disabled
2. **Signing error** : Check that your Apple ID account is configured in Xcode
3. **App doesn't launch** : Check that `npm run build` properly created the `dist/` folder

## Important Notes

- Always run `npm run build` before `npx cap sync`
- The IP address may change, update it if necessary
- For production, use HTTPS URLs
- Test on a physical device for native functionality