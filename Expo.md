https://expo.io

Toolchain built for RN app dev. 2 main parts:
1. **expo-cli**: CLI tool for creating project, viewing log, opening on device, publishing, etc.
2. **Expo** client: App on device to run project, supporting hot reload, no need for XCode or Android Studio.

# Install
1. `$ npm install expo-cli -g`
2. Download Expo app.

# Create and Start
1. `$ expo init my-new-project`
2. `$ cd my-new-project`
3. `$ expo start`

Can always set `start` script `npm start` with `expo start`.

# View App
Starting project should open webpage with QR code (also in shell window). Scan with camera app on device to open it with Expo client. Any change is immediately reloaded.
