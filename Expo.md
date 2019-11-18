https://expo.io

Toolchain built for RN app dev. 2 main parts:
1. **expo-cli**: CLI tool for creating project, viewing log, opening on device, publishing, etc.
2. **Expo** client: App on device to run project, supporting hot reload, no need for Xcode or Android Studio.

# Install
1. `$ npm install expo-cli -g`
2. Download Expo app.

# Create and Start
1. `$ expo init my-new-project`
2. `$ cd my-new-project`
3. `$ expo start`

Can also set `start` script `npm start` with `expo start`.

# Run App on Device
Starting project should open webpage with QR code (also in shell window). Scan with camera app on device to open it with Expo client. Any change is immediately reloaded.

# Run App in Simulator/Emulator
In Terminal where Expo started, press 'i' to start app in iOS Simulator. If Simulator is installed, will automatically launch. First time will install Expo app and need to tap on Expo app to start manually. Subsequent runs automatically launch app.

Similarly, to run in Android emulator, press 'a'.

If running into issues starting, open simulator/emulator first and try again.
