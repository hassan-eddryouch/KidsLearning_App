# 🎓 Kids Learning App

A beautiful, interactive educational Android app for children to learn Arabic and French alphabets through games, drawing, and fun activities.

![Version](https://img.shields.io/badge/version-1.0.0-blue)
![Platform](https://img.shields.io/badge/platform-Android-green)
![Language](https://img.shields.io/badge/language-Kotlin-purple)
![Min SDK](https://img.shields.io/badge/min%20sdk-24-orange)

---

## ✨ Features

### 📚 Alphabet Learning
- **Arabic Alphabet**: 28 letters with pronunciation and emoji examples
- **French Alphabet**: 26 letters with French words and emojis
- Interactive letter cards with smooth animations
- Tap to hear pronunciation (TTS ready)

### ✏️ Drawing Practice
- Large letter display for tracing
- Multi-color drawing palette (6 colors)
- Finger drawing with smooth lines
- Clear and Done buttons
- Celebration animations

### 🎮 Interactive Games

#### Memory Game 🧠
- 16 cards with 8 fruit emoji pairs
- Flip animation
- Move counter
- Win celebration

#### Quiz Game ❓
- 5 letter recognition questions
- Multiple choice format
- Score tracking
- Instant feedback

#### Coloring Book 🎨
- Interactive house scene
- 8 colorable sections
- 10-color palette
- Success animation

---

## 🏗️ Architecture

### Tech Stack
- **Language**: Kotlin
- **UI**: Jetpack Compose
- **Architecture**: MVVM
- **Database**: Room
- **Async**: Coroutines & Flow
- **Navigation**: Navigation Component
- **Design**: Material Design 3

## 📱 Screenshots

### Home Screen
Beautiful gradient header with 6 animated menu cards for different learning activities.

### Arabic Alphabet
28 Arabic letters displayed in a grid with emojis and examples.

### Drawing Canvas
Interactive drawing screen with color palette and letter tracing.

### Memory Game
Card matching game with flip animations and move tracking.

### Quiz Game
Multiple choice questions with instant feedback and scoring.

### Coloring Book
Interactive coloring scene with tap-to-color functionality.

---

## 🎨 Design

### Color Palette
- **Primary**: Purple (#8B5CF6)
- **Secondary**: Blue (#3B82F6)
- **Accent Pink**: #FF6B9D
- **Accent Green**: #10B981
- **Background**: #F8F9FF

### Animations
- Spring animations for interactions
- Fade transitions between screens
- Scale effects for celebrations
- Rotation for card flips

---

## 💾 Database

### Room Database Schema

#### Progress Table
Tracks learning progress for each letter
```kotlin
- id: Int (Primary Key)
- letter: String
- language: String (arabic/french)
- attempts: Int
- completed: Boolean
- lastAttemptDate: Long
```

#### Game Scores Table
Stores game performance
```kotlin
- id: Int (Primary Key)
- gameType: String (memory/quiz/coloring)
- score: Int
- totalScore: Int
- completionTime: Long
- playedDate: Long
```

#### Settings Table
User preferences
```kotlin
- id: Int (Primary Key, always 1)
- soundEnabled: Boolean
- musicEnabled: Boolean
- vibrationEnabled: Boolean
- difficulty: String (easy/medium/hard)
```


---

## 🎯 Key Components

### ViewModels
- `KidsLearningViewModel`: Main app state
- `DrawingViewModel`: Drawing canvas state
- `MemoryGameViewModel`: Memory game logic
- `QuizViewModel`: Quiz state management
- `ColoringViewModel`: Coloring state
- `StatisticsViewModel`: App statistics

### Screens
- `SplashScreen`: Animated splash with logo
- `HomeScreen`: Main menu with cards
- `ArabicAlphabetScreen`: Arabic letters grid
- `FrenchAlphabetScreen`: French letters grid
- `DrawLetterScreen`: Drawing canvas
- `MemoryGameScreen`: Card matching game
- `QuizGameScreen`: Quiz questions
- `ColoringScreen`: Interactive coloring

---

## 👨‍💻 Development

### Built With
- Android Studio
- Kotlin
- Jetpack Compose
- Room Database
- Material Design 3


## 🎉 Acknowledgments

- Material Design for UI guidelines
- Jetpack Compose for modern UI
- Room for database management
- Kotlin Coroutines for async operations

---

## 🌟 Features Summary

✅ **54 Letters**: 28 Arabic + 26 French  
✅ **3 Games**: Memory, Quiz, Coloring  
✅ **Drawing Canvas**: Multi-color with animations  
✅ **Database**: Progress tracking with Room  
✅ **Beautiful UI**: Gradients and animations  
✅ **Child-Friendly**: Large buttons and simple navigation  
✅ **Offline**: Works without internet  
✅ **Modern**: Jetpack Compose + Material 3  

---

**Made with ❤️ for kids learning**
**Version**: 1.0.0 
