# Quick Start - Run the App in 3 Steps

## Step 1: Install Dependencies
```bash
cd task_management_app
flutter pub get
```

## Step 2: Check Available Devices
```bash
flutter devices
```

## Step 3: Run the App
```bash
flutter run
```

That's it! The app will launch on your connected device or emulator.

---

## What to Expect

1. **Splash Screen** (3 seconds)
   - Blue background with app logo
   - Automatically navigates to login

2. **Login Screen**
   - Try: `test@example.com` / `password123`
   - Or any valid email format and non-empty password

3. **Home Screen**
   - Click **+** to add tasks
   - Check boxes to mark complete
   - Click trash icon to delete
   - Click calculator icon for counter app

4. **Counter Screen**
   - Use **+** and **-** buttons
   - Click **Reset** to zero
   - Value persists after restart

---

## Quick Commands

### Run on specific device:
```bash
flutter run -d <device-id>
```

### Run in release mode:
```bash
flutter run --release
```

### Build APK:
```bash
flutter build apk
```

### Hot reload while running:
Press `r` in terminal

### Hot restart while running:
Press `R` in terminal

### Quit app:
Press `q` in terminal

---

## Troubleshooting

**No devices found?**
- Start Android emulator
- Or connect physical device with USB debugging

**Build errors?**
```bash
flutter clean
flutter pub get
flutter run
```

**Need help?**
- Check SETUP_GUIDE.md for detailed instructions
- Check README.md for project overview

---

## Test Data Persistence

1. Add some tasks
2. Mark some as complete
3. Close the app completely
4. Reopen the app
5. Your tasks should still be there! ✅

Same works for the counter value.

---

**Enjoy the app!** 🚀
