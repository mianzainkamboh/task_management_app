# Setup Guide - Task Management App

## Quick Start Guide

### Step 1: Verify Flutter Installation
```bash
flutter --version
```
You should see Flutter 3.0 or higher.

### Step 2: Navigate to Project Directory
```bash
cd task_management_app
```

### Step 3: Get Dependencies
```bash
flutter pub get
```

### Step 4: Run the App

#### On Android Emulator:
1. Open Android Studio
2. Start an Android Virtual Device (AVD)
3. Run:
```bash
flutter run
```

#### On Physical Device:
1. Enable Developer Options on your device
2. Enable USB Debugging
3. Connect device via USB
4. Run:
```bash
flutter run
```

#### On Chrome (Web):
```bash
flutter run -d chrome
```

### Step 5: Test the App

1. **Splash Screen**: Wait 3 seconds for automatic navigation
2. **Login Screen**: 
   - Email: test@example.com
   - Password: password123
   - Click "Login"
3. **Home Screen**: 
   - Click + button to add tasks
   - Check boxes to mark complete
   - Click delete icon to remove tasks
4. **Counter Screen**: 
   - Click calculator icon in app bar
   - Test increment/decrement/reset

## Troubleshooting

### Issue: "No devices found"
**Solution**: 
- Ensure emulator is running or device is connected
- Run `flutter devices` to see available devices

### Issue: "Gradle build failed"
**Solution**:
```bash
cd android
./gradlew clean
cd ..
flutter clean
flutter pub get
```

### Issue: "SharedPreferences not working"
**Solution**: 
- Ensure you ran `flutter pub get`
- Restart the app completely

## Project Features Checklist

### Week 1 ✅
- [x] Login screen with validation
- [x] Email format validation
- [x] Password required validation
- [x] Navigation to home screen
- [x] Forgot password button

### Week 2 ✅
- [x] Counter app with setState
- [x] SharedPreferences integration
- [x] Persistent counter value
- [x] To-do list functionality

### Week 3 ✅
- [x] Task management (add/delete/complete)
- [x] Data persistence
- [x] Custom app bar
- [x] Material icons
- [x] Splash screen (Bonus)

## Development Commands

### Run in debug mode:
```bash
flutter run
```

### Run in release mode:
```bash
flutter run --release
```

### Build APK:
```bash
flutter build apk
```

### Build for iOS:
```bash
flutter build ios
```

### Clean build:
```bash
flutter clean
flutter pub get
```

## File Structure Overview

```
lib/
├── main.dart                    # Entry point
├── models/
│   └── task.dart               # Task model with JSON serialization
├── screens/
│   ├── splash_screen.dart      # 3-second splash screen
│   ├── login_screen.dart       # Login with validation
│   ├── home_screen.dart        # Task management
│   └── counter_screen.dart     # Counter demo
└── services/
    └── storage_service.dart    # SharedPreferences wrapper
```

## Next Steps

1. ✅ Complete all Week 1-3 tasks
2. 📹 Record demo video showing:
   - App launch and splash screen
   - Login with validation
   - Adding tasks
   - Marking tasks complete
   - Deleting tasks
   - Counter functionality
   - App restart showing data persistence
3. 📤 Push to GitHub
4. 📝 Submit before deadline: March 23, 2026

## GitHub Setup

```bash
# Already initialized! Just add remote and push:
git remote add origin <your-github-repo-url>
git branch -M main
git push -u origin main
```

## Support

If you encounter any issues:
1. Check Flutter documentation: https://docs.flutter.dev/
2. Review error messages carefully
3. Try `flutter clean` and rebuild
4. Check that all dependencies are installed

## Congratulations! 🎉

You've successfully set up a complete Flutter task management app covering all Week 1-3 requirements plus bonus features!
