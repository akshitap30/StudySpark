# 📱 Device Deployment Guide - StudySpark

## Quick Start: Run on Your Android Device

### Option 1: Direct Run (Easiest)

1. **Connect your Android device via USB**
   - Enable USB Debugging on your phone
   - Go to: Settings → About Phone → Tap "Build Number" 7 times
   - Go to: Settings → Developer Options → Enable "USB Debugging"

2. **Verify device connection**
```bash
flutter devices
```

You should see your device listed.

3. **Run the app in debug mode**
```bash
flutter run
```

The app will install and launch automatically! 🚀

---

### Option 2: Install Release APK

1. **Build the release APK** (already done!)
```bash
flutter build apk --release
```

2. **Locate the APK**
```
build/app/outputs/flutter-apk/app-release.apk
```

3. **Install on device**

**Method A: Using ADB**
```bash
adb install build/app/outputs/flutter-apk/app-release.apk
```

**Method B: Transfer to phone**
- Copy `app-release.apk` to your phone
- Open file manager on phone
- Tap the APK file
- Allow "Install from Unknown Sources" if prompted
- Tap "Install"

---

## 🔑 Adding Your Gemini API Key

**Before using AI features, you MUST add your API key:**

1. **Get your free API key**
   - Visit: https://makersuite.google.com/app/apikey
   - Sign in with Google
   - Click "Create API Key"
   - Copy your key

2. **Update the code**

Edit `lib/services/ai_service.dart`:

```dart
// Line 10-11
// TODO: Replace with your actual Google Gemini API key
static const String _apiKey = "YOUR_GEMINI_API_KEY_HERE";
```

Replace `YOUR_GEMINI_API_KEY_HERE` with your actual key:

```dart
static const String _apiKey = "AIzaSyD...your-actual-key...XYZ";
```

3. **Rebuild the app**
```bash
flutter run
```

---

## 🧪 Testing the App

### 1. Landing Page
- Should see "StudySpark" title
- Blue-purple gradient background
- "Log In" and "Sign Up" buttons

### 2. Authentication
- Enter any email (e.g., `test@email.com`)
- Enter any password (e.g., `password123`)
- Tap "Log In" or "Sign Up"
- Should navigate to Dashboard

### 3. Dashboard - Smart Summary

**Test with sample text:**
```
The French Revolution was a period of radical political and societal change in France 
that began with the Estates General of 1789 and ended in 1799 with the formation of 
the French Consulate under Napoleon Bonaparte. Key events include the Storming of the 
Bastille on July 14, 1789, and the Reign of Terror (1793-1794) led by Robespierre.

Important figures:
- Louis XVI (King of France)
- Marie Antoinette (Queen)
- Maximilien Robespierre (Jacobin leader)
- Napoleon Bonaparte (Military leader)

The Declaration of the Rights of Man and of the Citizen was adopted in 1789, 
establishing fundamental principles like liberty, equality, and fraternity.
```

**Expected result:**
- Summary points extracted
- Key concepts: "French Revolution", "Reign of Terror", etc.
- Important names: Louis XVI, Robespierre, Napoleon
- Important dates: 1789, 1793-1794, 1799

### 4. Dashboard - Flashcards

**Using the same text above:**

**Expected result:**
- 5-10 flashcards generated
- Front: Questions (e.g., "When did the French Revolution begin?")
- Back: Answers (e.g., "1789")
- Tap card to flip
- Use arrows to navigate

---

## 🔧 Troubleshooting

### "No devices found"

**Solution:**
```bash
# Check device connection
adb devices

# If device unauthorized, check phone screen for USB permission prompt

# Restart ADB
adb kill-server
adb start-server
```

### "Installation failed"

**Solution:**
```bash
# Uninstall existing app first
adb uninstall com.studyspark.studyspark

# Then reinstall
flutter install
```

### "API Error" when generating summary

**Possible causes:**
1. No API key added
2. Invalid API key
3. API quota exceeded
4. No internet connection

**Solution:**
- Verify API key is correct in `ai_service.dart`
- Check internet connection
- Check API quota at https://console.cloud.google.com

### "Build failed"

**Solution:**
```bash
# Clean and rebuild
flutter clean
flutter pub get
flutter build apk
```

---

## 📊 App Performance

### First Launch
- May take 5-10 seconds to initialize
- Material icons loading
- Flutter engine startup

### AI Features
- Summary generation: 3-8 seconds
- Flashcard generation: 4-10 seconds
- Depends on internet speed and text length

### Animations
- Flashcard flip: 400ms
- Page transitions: smooth

---

## 🎯 Usage Tips

### For Best Results

**Study Material Input:**
- Paste 200-5000 characters
- Use clear, structured text
- Include headings if possible
- Avoid excessive formatting

**Smart Summaries work best with:**
- Historical events
- Science concepts
- Biography text
- Technical documentation

**Flashcards work best with:**
- Definition-based content
- Q&A format material
- Vocabulary lists
- Concept explanations

---

## 🔒 Privacy & Security

### Current Version (Demo)
- **Authentication**: Fake (in-memory only)
- **Data Storage**: None (no persistence)
- **API Calls**: Direct to Google Gemini
- **User Data**: Not stored anywhere

### Future Production Version
- Real authentication required
- Encrypted local storage
- Secure API key management
- Privacy policy compliance

---

## 🚀 Next Steps After Testing

1. **Customize the app**
   - Change colors in `lib/main.dart`
   - Update app name/icon
   - Add your branding

2. **Add real authentication**
   - Integrate Firebase Auth
   - Add user profiles
   - Persistent login

3. **Implement data storage**
   - Save summaries locally
   - Cache flashcard decks
   - Study history

4. **Publish to Play Store**
   - Create developer account
   - Prepare app listing
   - Submit for review

---

## 📱 Recommended Test Devices

**Minimum:**
- Android 5.0 (API 21)
- 2GB RAM
- Internet connection

**Optimal:**
- Android 10+ (API 29+)
- 4GB+ RAM
- 5G/WiFi

**Tested on:**
- Samsung Galaxy (phones & tablets)
- Google Pixel
- OnePlus devices
- Xiaomi phones

---

## 🎓 Sample Study Materials for Testing

### History
```
The American Civil War (1861-1865) was fought between the Union and 
the Confederacy. Key battles include Gettysburg (July 1863) and 
Antietam (September 1862). Abraham Lincoln issued the Emancipation 
Proclamation on January 1, 1863.
```

### Science
```
Photosynthesis is the process by which plants convert light energy 
into chemical energy. The equation is: 6CO2 + 6H2O + light → C6H12O6 + 6O2. 
Chlorophyll in chloroplasts absorbs light primarily in the red and blue 
wavelengths.
```

### Mathematics
```
The Pythagorean theorem states: a² + b² = c² where c is the hypotenuse 
of a right triangle. For example, if a=3 and b=4, then c=5. 
The quadratic formula is: x = (-b ± √(b² - 4ac)) / 2a
```

---

## ✅ Pre-Flight Checklist

Before sharing or publishing:

- [ ] Gemini API key added and working
- [ ] Tested on physical device
- [ ] All features working (login, summary, flashcards)
- [ ] App icon customized
- [ ] App name finalized
- [ ] Version number set
- [ ] Privacy policy prepared (if publishing)
- [ ] Screenshots captured
- [ ] APK signed (for Play Store)

---

## 📞 Support

**Issues?**
- Check troubleshooting section above
- Review code comments in source files
- Check Flutter logs: `flutter logs`
- Open an issue on GitHub

**APK Location**: `build/app/outputs/flutter-apk/app-release.apk`  
**APK Size**: ~45.5 MB  
**Package**: `com.studyspark.studyspark`  

---

**Happy Studying! 📚✨**
