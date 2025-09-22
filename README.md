# Orcinus React Native App

A React Native application created in the Orcinus folder.

## Prerequisites

Before running this app, make sure you have the following installed:

- Node.js (version 16 or higher)
- npm or yarn
- React Native CLI
- Android Studio (for Android development)
- Xcode (for iOS development, macOS only)
- CocoaPods (for iOS development, macOS only)

### Installing CocoaPods

If you don't have CocoaPods installed, you can install it using Homebrew:

```bash
# Install Homebrew first (if not already installed)
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Add Homebrew to your PATH
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zshrc
source ~/.zshrc

# Install CocoaPods
brew install cocoapods
```

## Installation

1. Navigate to the app directory:
   ```bash
   cd OrcinusApp
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. For iOS, install CocoaPods dependencies:
   ```bash
   cd ios && pod install && cd ..
   ```

## Running the App

### Android

1. Start the Metro bundler:
   ```bash
   npm start
   ```

2. In a new terminal, run the Android app:
   ```bash
   npm run android
   ```

### iOS

**Note**: iOS development requires CocoaPods. If you haven't installed it yet, see the Prerequisites section above.

1. Install CocoaPods dependencies:
   ```bash
   cd ios && pod install && cd ..
   ```

2. Start the Metro bundler:
   ```bash
   npm start
   ```

3. In a new terminal, run the iOS app:
   ```bash
   npm run ios
   ```

### Running Without CocoaPods (Android Only)

If you want to start developing immediately without setting up iOS:

1. Navigate to the app directory:
   ```bash
   cd OrcinusApp
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Run on Android:
   ```bash
   npm run android
   ```

## Project Structure

```
OrcinusApp/
├── android/                 # Android-specific code
├── ios/                     # iOS-specific code
├── src/                     # Source code (create this folder)
├── App.tsx                  # Main app component
├── index.js                 # Entry point
├── package.json             # Dependencies and scripts
└── README.md               # This file
```

## Available Scripts

- `npm start` - Start the Metro bundler
- `npm run android` - Run on Android device/emulator
- `npm run ios` - Run on iOS device/simulator
- `npm test` - Run tests
- `npm run lint` - Run ESLint

## Development

This is a standard React Native project. You can start developing by:

1. Modifying `App.tsx` to change the main screen
2. Adding new components in the `src` folder
3. Adding new screens and navigation as needed

## Troubleshooting

### Common Issues

1. **Metro bundler issues**: Clear cache with `npx react-native start --reset-cache`
2. **Android build issues**: Clean and rebuild with `cd android && ./gradlew clean && cd ..`
3. **iOS build issues**: Clean build folder in Xcode or run `cd ios && xcodebuild clean`

### Getting Help

- [React Native Documentation](https://reactnative.dev/docs/getting-started)
- [React Native Community](https://github.com/react-native-community)
- [Stack Overflow](https://stackoverflow.com/questions/tagged/react-native)

## License

This project is open source and available under the [MIT License](LICENSE).
