# Orcinus_orca

A React Native iOS app with tab-based navigation featuring Navigation, Anchor, and Settings tabs.

## Features

- **Tab Navigation**: Bottom tab bar with three main sections
  - 🧭 **Navigation**: Navigation-related items and features
  - ⚓ **Anchor**: Anchor-related functionality
  - ⚙️ **Settings**: App settings and configuration
- **List Views**: Each tab displays a scrollable list of items
- **Detail Screens**: Tap any item to view its full-screen detail
- **iPad Support**: Responsive design that adapts to larger screens
- **Dark Mode**: Automatic adaptation to system appearance

## Getting Started

### Prerequisites

- Node.js (v16 or later)
- React Native CLI
- Xcode (for iOS development)
- CocoaPods

### Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd Orcinus_orca
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Install iOS dependencies:
   ```bash
   cd ios && pod install && cd ..
   ```

### Running the App

1. Start the Metro bundler:
   ```bash
   npm start
   ```

2. Run on iOS simulator:
   ```bash
   npm run ios
   ```

   Or build and run directly:
   ```bash
   cd ios
   xcodebuild -workspace OrcinusApp.xcworkspace -scheme OrcinusApp -destination 'platform=iOS Simulator,name=iPhone 15' build
   ```

## Project Structure

```
OrcinusApp/
├── App.tsx                 # Main app component with tab navigation
├── ios/                    # iOS-specific files
│   ├── OrcinusApp/        # iOS app source
│   ├── Podfile            # CocoaPods dependencies
│   └── OrcinusApp.xcworkspace
├── android/               # Android-specific files
├── node_modules/          # Node.js dependencies
└── package.json           # Project configuration
```

## Development

The app uses a custom tab navigation implementation built with React Native's core components, avoiding external navigation dependencies for better stability and performance.

### Key Components

- **TabButton**: Custom tab button component
- **ListItem**: Reusable list item component
- **DetailScreen**: Full-screen detail view
- **ListScreen**: Tab-specific list view

## Building for Production

1. Build the iOS app:
   ```bash
   cd ios
   xcodebuild -workspace OrcinusApp.xcworkspace -scheme OrcinusApp -configuration Release build
   ```

## License

This project is licensed under the MIT License.




