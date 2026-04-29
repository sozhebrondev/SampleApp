# SampleApp 📱

A cross-platform mobile app built with [Expo](https://expo.dev) and React Native.

## Getting Started

### Prerequisites
- Node.js (v18+)
- [Expo Go](https://expo.dev/go) app on your phone, or iOS Simulator / Android Emulator

### Installation

```bash
# Install dependencies
npm install

# Start the development server
npx expo start
```

### Running on Simulators

```bash
# iOS Simulator (requires Xcode)
npm run ios

# Android Emulator (requires Android Studio)
npm run android

# Web browser
npm run web
```

## Tech Stack

- **Framework:** React Native + Expo SDK 53
- **Language:** TypeScript
- **Navigation:** Expo Router (file-based)
- **Styling:** StyleSheet API

## Project Structure

```
SampleApp/
├── app/                # Screens (file-based routing via Expo Router)
│   ├── (tabs)/         # Tab navigator screens
│   └── _layout.tsx     # Root layout
├── components/         # Reusable UI components
├── constants/          # Colors, config
├── hooks/              # Custom React hooks
└── assets/             # Images, fonts
```

## Git Workflow

```bash
# Create a new feature branch
git checkout -b feature/my-feature

# Commit your changes
git add -A && git commit -m "feat: description"

# Push to GitHub
git push origin feature/my-feature
```

## License

MIT
