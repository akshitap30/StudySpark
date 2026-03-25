# StudySpark 📚✨

![Flutter](https://img.shields.io/badge/Flutter-3.x-blue?logo=flutter)
![Dart](https://img.shields.io/badge/Dart-3.x-blue?logo=dart)
![Android](https://img.shields.io/badge/Android-5.0+-green?logo=android)
![License](https://img.shields.io/badge/License-MIT-yellow)

**StudySpark** is a production-ready Flutter mobile app that transforms study materials into smart summaries and interactive flashcards using Google Gemini AI.

> Turn your notes into smart summaries and flashcards

---

## 🎯 Features

### 📖 Smart Summaries
- Extract key points from study material
- Identify important concepts, names, dates
- Highlight formulas and equations
- Clean, organized presentation

### 🎴 Interactive Flashcards
- Auto-generate question-answer pairs
- Beautiful 3D flip animations
- Swipe through cards easily
- Perfect for memorization

### 🎨 Beautiful UI
- Material 3 design
- Gradient backgrounds
- Smooth animations
- Responsive for phones & tablets

### 🔐 User Authentication
- Login/Signup flow
- Session management
- Ready for real auth integration

---

## 📱 Screenshots

*(Add screenshots here after testing on device)*

---

## 🚀 Getting Started

### Prerequisites

- Flutter SDK 3.x or higher
- Android Studio / VS Code
- Java JDK 17
- Android device or emulator (API 21+)

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/studyspark.git
cd studyspark
```

2. **Install dependencies**
```bash
flutter pub get
```

3. **Add your Gemini API key**

Edit `lib/services/ai_service.dart`:
```dart
static const String _apiKey = "YOUR_GEMINI_API_KEY_HERE";
```

Get your free API key at: https://makersuite.google.com/app/apikey

4. **Run the app**
```bash
flutter run
```

5. **Build APK**
```bash
flutter build apk --release
```

---

## 🏗️ Architecture

```
lib/
├── main.dart                 # App entry point
├── pages/                    # Screen pages
│   ├── landing_page.dart     # Welcome screen
│   ├── auth_page.dart        # Login/Signup
│   └── dashboard_page.dart   # Main app screen
├── widgets/                  # Reusable widgets
│   ├── flashcard_widget.dart # Animated flashcard
│   ├── primary_button.dart   # Button component
│   └── input_area.dart       # Text input area
├── models/                   # Data models
│   ├── summary_result.dart   # Summary data structure
│   └── flashcard.dart        # Flashcard model
├── services/                 # Business logic
│   └── ai_service.dart       # Google Gemini API
└── state/                    # State management
    └── auth_state.dart       # Authentication state
```

---

## 🔧 Configuration

### Android Build

**Package Name**: `com.studyspark.studyspark`  
**Min SDK**: 21 (Android 5.0)  
**Target SDK**: 34 (Android 14)  
**Compile SDK**: 34  
**Java Version**: 17

All Gradle files use **Groovy syntax** (not Kotlin DSL) for maximum compatibility.

### Dependencies

```yaml
dependencies:
  flutter:
    sdk: flutter
  cupertino_icons: ^1.0.8
  http: ^1.1.0  # For API calls

dev_dependencies:
  flutter_test:
    sdk: flutter
  flutter_lints: ^6.0.0
```

---

## 🤖 AI Integration

### Google Gemini API

The app uses Google Gemini 1.5 Flash for:
- Generating structured summaries
- Creating flashcard pairs
- Extracting key information

**API Endpoint**: `https://generativelanguage.googleapis.com/v1beta/models/gemini-1.5-flash:generateContent`

**Features**:
- Structured JSON prompts
- Error handling with fallbacks
- Response parsing and validation

---

## 🎨 Design System

### Colors

- **Primary**: Blue (#2196F3)
- **Secondary**: Purple (#9C27B0)
- **Gradients**: Blue → Purple

### Typography

- **Headers**: Bold, large
- **Body**: Regular, 14-16px
- **Captions**: Light, 12px

### Components

- **Buttons**: Rounded (12px), elevated
- **Cards**: Rounded (16px), shadowed
- **Inputs**: Filled, labeled

---

## 📱 User Flow

1. **Landing Page** → Choose Login or Sign Up
2. **Authentication** → Enter credentials (fake auth for now)
3. **Dashboard** →
   - Paste study material
   - Generate summary or flashcards
   - View results
   - Navigate through flashcards

---

## 🧪 Testing

Run tests:
```bash
flutter test
```

Run analyzer:
```bash
flutter analyze
```

---

## 📦 Building

### Debug Build
```bash
flutter build apk --debug
```

### Release Build
```bash
flutter build apk --release
```

APK location: `build/app/outputs/flutter-apk/app-release.apk`

---

## 🔮 Roadmap

### Upcoming Features

- [ ] Real authentication (Firebase)
- [ ] File upload (PDF, DOCX)
- [ ] Cloud storage for study materials
- [ ] Study history
- [ ] Favorite flashcards
- [ ] Export summaries (PDF, TXT)
- [ ] Dark mode
- [ ] Multiple languages
- [ ] Voice input
- [ ] Spaced repetition algorithm
- [ ] Study statistics
- [ ] Share flashcard decks
- [ ] Offline mode
- [ ] iOS support
- [ ] Web version

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

---

## 👨‍💻 Author

**Your Name**
- GitHub: [@yourusername](https://github.com/yourusername)
- Email: your.email@example.com

---

## 🙏 Acknowledgments

- Flutter team for the amazing framework
- Google Gemini AI for powerful language models
- Material Design for design guidelines
- Flutter community for packages and support

---

## 📞 Support

If you have any questions or issues, please open an issue on GitHub or contact us at support@studyspark.com

---

## ⭐ Star Us!

If you find this project useful, please consider giving it a star ⭐

---

**Made with ❤️ using Flutter**
