# React Native Expo Boilerplate

Hangar2Apps standard React Native Expo dev-client boilerplate.

## Features

- Expo SDK 54 with dev-client
- Expo Router for navigation
- TypeScript with strict mode
- Environment variables setup
- Bundle ID: `com.appname.hangar2apps`
- EAS Build configuration
- Pre-configured folder structure

## Quick Start

### Clone & Setup

```bash
# Clone this repo
git clone <repo-url> MyApp
cd MyApp

# Install dependencies
npm install

# Update app name in:
# - app.json (name, slug, bundleIdentifier, package, scheme)
# - package.json (name)

# Update bundle identifier
# Replace "appname" with your app name (lowercase)
# com.appname.hangar2apps -> com.myapp.hangar2apps
```

### Environment Variables

1. Copy `.env` and update values:
```bash
API_URL=https://api.example.com
API_KEY=your_api_key
SUPABASE_URL=your_supabase_url
SUPABASE_ANON_KEY=your_supabase_anon_key
```

### Development

```bash
# Build dev-client
npm run ios
# or
npm run android

# Start dev server
npm start
```

## Project Structure

```
MyApp/
├── app/              # Expo Router screens
│   ├── _layout.tsx
│   ├── index.tsx
│   └── +not-found.tsx
├── components/       # Reusable components
├── constants/        # App constants
├── hooks/           # Custom hooks
├── services/        # API services
├── types/           # TypeScript types
├── assets/          # Images, fonts
├── app.json         # Expo config
├── eas.json         # EAS Build config
└── tsconfig.json    # TypeScript config
```

## Scripts

- `npm start` - Start dev server with dev-client
- `npm run ios` - Build and run on iOS device
- `npm run android` - Build and run on Android device
- `npm run prebuild` - Generate native folders
- `npm run prebuild:clean` - Clean rebuild native folders

## EAS Build

```bash
# Install EAS CLI
npm install -g eas-cli

# Login
eas login

# Build development client
eas build --platform ios --profile development
eas build --platform android --profile development
```

## Bundle Identifier Format

Always use: `com.AppName.hangar2apps`

Example:
- ConTrack: `com.contrack.hangar2apps`
- ScooperHero: `com.scooperhero.hangar2apps`

## Tech Stack

- React Native 0.81.5
- Expo SDK 54
- TypeScript
- Expo Router
- React Native Dotenv

## Notes

- Dev-client allows any native module (vs Expo Go limitations)
- Rebuild required after adding native modules
- iOS builds require macOS + Xcode
- Android builds require Android Studio + SDK
