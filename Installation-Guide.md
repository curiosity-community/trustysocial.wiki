# Installation Guide

This guide will walk you through the process of setting up Trusty on your local development environment.

## Prerequisites

Before you begin, ensure you have the following installed:
- Flutter SDK (>=2.12.0)
- Dart (>=2.12.0)
- Firebase CLI
- Git

## Step-by-Step Installation

### 1. Clone the Repository

```bash
git clone https://github.com/CanGoymen/trustysocial.git
cd trustysocial
```

### 2. Install Dependencies

```bash
flutter pub get
```

### 3. Configure Firebase

1. Create a new Firebase project in the [Firebase Console](https://console.firebase.google.com/)
2. Set up your configuration files:
   ```bash
   cp .env.template .env
   cp ios/Runner/Info.template.plist ios/Runner/Info.plist
   cp google-services.template.json google-services.json
   cp GoogleService-Info.template.plist ios/Runner/GoogleService-Info.plist
   ```
3. Update the configuration files with your Firebase credentials

### 4. Set Up Firebase Emulators (Optional)

For local development, you can use Firebase Emulators:

```bash
firebase init
```

Select and configure the following emulators:
- Authentication Emulator
- Functions Emulator
- Database Emulator
- Storage Emulator

Set environment variables:
```bash
export FIREBASE_AUTH_EMULATOR_HOST="localhost:9099"
export FIREBASE_DATABASE_EMULATOR_HOST="localhost:9000"
export FIREBASE_STORAGE_EMULATOR_HOST="localhost:9199"
```

### 5. Run the Application

```bash
flutter run
```

## Troubleshooting

Common issues and their solutions:

1. **Firebase Configuration Issues**
   - Ensure all configuration files are properly set up
   - Verify Firebase project settings match your app

2. **Build Errors**
   - Clean the project: `flutter clean`
   - Get dependencies again: `flutter pub get`

## Next Steps

- Read the [Configuration Guide](Configuration-Guide) for detailed setup instructions
- Check out the [Development Setup](Development-Setup) for best practices
- Review the [Contributing Guidelines](Contributing-Guidelines) if you want to contribute

## Need Help?

If you encounter any issues during installation:
1. Check the [FAQ](FAQ) section
2. Search existing [Issues](https://github.com/curiositytech/trusty/issues)
3. Create a new issue if your problem isn't already reported