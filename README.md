# ⭐ StarWars

An Android application built with Kotlin that presents a Star Wars-themed player leaderboard and match history.

The app calculates player points from locally stored match data and lets users view the results of individual players.

## 🚀 Features

- Display a leaderboard of Star Wars characters.
- Calculate points from match results (3 points for a win, 1 point for a draw).
- Sort players by points, with alphabetical ordering for ties.
- View match history for an individual player.
- Display opponent details, scores, and match outcomes (Win/Loss/Draw).
- Load player and match data from local JSON assets.

## 🛠️ Tech Stack

| Component | Technology |
|---|---|
| Language | Kotlin, Java |
| Platform | Android |
| Architecture | MVVM |
| UI | XML Layouts, ViewBinding |
| Lists | RecyclerView |
| Data Handling | Gson, JSON Assets |
| Image Loading | Glide |
| Lifecycle | ViewModel, LiveData |
| Testing | JUnit, Espresso |

## 📁 Project Structure

```text
StarWars/
├── StarWarsApp/
│   ├── app/
│   │   └── src/
│   │       ├── main/
│   │       │   ├── assets/
│   │       │   │   ├── StarWarsPlayers.json
│   │       │   │   └── StarWarsMatches.json
│   │       │   ├── java/com/example/testprojects/
│   │       │   │   ├── activity/
│   │       │   │   ├── adapter/
│   │       │   │   ├── data/
│   │       │   │   ├── utils/
│   │       │   │   └── viewmodel/
│   │       │   └── res/
│   │       ├── test/
│   │       └── androidTest/
│   ├── gradle/
│   ├── build.gradle.kts
│   ├── settings.gradle.kts
│   ├── gradlew
│   └── gradlew.bat
├── .gitignore
└── README.md
```

## ⚙️ Getting Started

### Prerequisites

- Android Studio
- Android SDK 34 or later

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/aksk8021/StarWars.git
   ```

2. Open the `StarWarsApp` directory in Android Studio.
3. Allow Gradle to sync.
4. Connect an Android device or start an emulator.
5. Build and run the application.

## 🧪 Testing

Run unit tests from the `StarWarsApp` directory:

```bash
./gradlew test
```

Run instrumented Android tests:

```bash
./gradlew connectedAndroidTest
```

On Windows, use `gradlew.bat` instead of `./gradlew`.

## 👤 Author

**aksk8021**

GitHub: [@aksk8021](https://github.com/aksk8021)

---

*May the Force be with you.*
