# Task Management App

A comprehensive Flutter application developed as part of a 3-week internship program, covering fundamental Flutter concepts including UI development, navigation, state management, and persistent storage.

## 📱 Features

### Week 1: Basic Flutter Development and UI Building
- ✅ Login screen with email and password validation
- ✅ Form validation (email format and required fields)
- ✅ Navigation between screens using Navigator
- ✅ Responsive UI using Column, Row, and Container widgets

### Week 2: Data Management and Persistent Storage
- ✅ Counter app demonstrating setState for state management
- ✅ SharedPreferences for persistent data storage
- ✅ To-do list functionality with local storage
- ✅ Add, display, and save tasks

### Week 3: Final Project - Task Management
- ✅ Complete task management system
- ✅ Add, delete, and mark tasks as complete
- ✅ Data persistence using SharedPreferences
- ✅ Custom app bar with action buttons
- ✅ Material Design icons for visual appeal
- ✅ **Bonus**: Splash screen with app branding

## 🚀 Getting Started

### Prerequisites
- Flutter SDK (3.0 or higher)
- Android Studio or VS Code with Flutter extensions
- Android Emulator or physical device

### Installation

1. Clone the repository:
```bash
git clone <your-repository-url>
cd task_management_app
```

2. Install dependencies:
```bash
flutter pub get
```

3. Run the app:
```bash
flutter run
```

## 📂 Project Structure

```
lib/
├── main.dart                    # App entry point
├── models/
│   └── task.dart               # Task data model
├── screens/
│   ├── splash_screen.dart      # Splash screen (Bonus feature)
│   ├── login_screen.dart       # Login with validation
│   ├── home_screen.dart        # Main task management screen
│   └── counter_screen.dart     # Counter app (Week 2)
└── services/
    └── storage_service.dart    # SharedPreferences wrapper
```

## 🎯 Learning Objectives Achieved

### Week 1
- [x] Understand Flutter's basic structure
- [x] Build simple and responsive user interfaces
- [x] Learn navigation between screens
- [x] Implement form validation

### Week 2
- [x] Understand basic state management with setState
- [x] Save and retrieve data locally using SharedPreferences
- [x] Create a functional to-do list app

### Week 3
- [x] Combine all learned concepts into a functional app
- [x] Test and debug the application
- [x] Enhance UI with custom app bar and icons
- [x] Implement complete CRUD operations for tasks

## 🎨 App Flow

1. **Splash Screen** → Displays app logo and name for 3 seconds
2. **Login Screen** → Email and password validation
3. **Home Screen** → Task management with add, complete, and delete functionality
4. **Counter Screen** → Accessible from home screen app bar

## 🔑 Key Concepts Demonstrated

- **Widgets**: StatelessWidget, StatefulWidget, Column, Row, Container, ListView
- **Navigation**: Navigator.push(), Navigator.pushReplacement()
- **State Management**: setState()
- **Forms**: TextFormField, Form, GlobalKey<FormState>
- **Validation**: Email regex validation, required field validation
- **Storage**: SharedPreferences for persistent data
- **JSON**: Serialization and deserialization
- **Material Design**: Icons, Cards, FloatingActionButton, AppBar

## 📝 Usage

### Login
- Enter any valid email format (e.g., user@example.com)
- Enter any non-empty password
- Click "Login" to proceed to the home screen

### Task Management
- Click the **+** button to add a new task
- Check the checkbox to mark a task as complete
- Click the delete icon to remove a task
- All tasks are automatically saved and persist across app restarts

### Counter App
- Click the calculator icon in the app bar to access the counter
- Use **+** and **-** buttons to increment/decrement
- Click **Reset** to set counter to zero
- Counter value persists across app restarts

## 🧪 Testing

The app has been tested for:
- ✅ Proper navigation flow
- ✅ Form validation accuracy
- ✅ Data persistence across app restarts
- ✅ Task CRUD operations
- ✅ UI responsiveness

## 🛠️ Technologies Used

- **Flutter**: 3.38.5
- **Dart**: 3.10.4
- **Packages**:
  - shared_preferences: ^2.2.2
  - cupertino_icons: ^1.0.8

## 📹 Demo Video

[Link to demo video will be added here]

## 👨‍💻 Developer

Developed as part of the Flutter Internship Program (Week 1-3)

**Deadline**: March 23, 2026

## 📄 License

This project is created for educational purposes as part of an internship program.

## 🙏 Acknowledgments

- Flutter documentation and community
- Internship program mentors and coordinators
