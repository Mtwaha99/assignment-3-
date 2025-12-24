# StudyNotes & Quiz App

A comprehensive, Material 3-based Android application designed for efficient and modern note-taking. This app leverages modern Android development practices, including the MVVM architecture and the Room Persistence Library, to provide a seamless and robust user experience.

---

## 🚀 Key Features

### 📝 Advanced Note Management
- **Categorize with Tags**: Organize your notes by assigning categories like "Personal," "Work," or "Study" using a simple dropdown menu. Each category is visually distinct in the notes list.
- **Voice-to-Text Notes**: Create notes hands-free! Just tap the microphone icon and speak; the app will transcribe your voice into text and place it in the input field, ready to be saved.
- **Robust Search**: Instantly find any note with the built-in search functionality. The search filters your notes in real-time by matching text in either the note's content or its category.

### 🎨 Modern UI & UX
- **Material Design 3 (M3)**: Built with the latest Material components, including Cards, Spinners, and a `SearchView`, for a clean and intuitive interface.
- **Dark Theme Support**: First-class support for Dark Mode using semantic theme attributes. Text and backgrounds adapt automatically for high readability in any lighting condition.
- **State Preservation**: Uses Android `ViewModel` to ensure your data is preserved during screen rotations or other configuration changes.

### 🧠 (Removed) Interactive Quiz System
- The original quiz feature has been replaced to focus on providing a more powerful and streamlined note-taking experience.

---

## 🛠 Technical Stack

- **Language**: Java
- **Architecture**: MVVM (Model-View-ViewModel) for clean separation of concerns.
- **Database**: **Room Persistence Library** (Abstraction over SQLite) for local data storage.
- **Android APIs**:
    - **SpeechRecognizer**: For integrating native voice-to-text capabilities.
    - **Filterable Interface**: Implemented in `RecyclerView.Adapter` for efficient, real-time search.
- **Components**:
    - `LiveData`: To observe data changes and update the UI reactively.
    - `ViewModel`: To manage UI-related data in a lifecycle-aware way.
    - `RecyclerView`: To efficiently render large, filterable lists of data.
    - `Material Components`: For standard-compliant and modern design elements.

---

## 📁 Project Structure & File Guide

The project is organized following clean architecture principles:


```text
D:/Notes/
├── app/
│   ├── src/main/
│   │   ├── java/com/example/notes/
│   │   │   ├── database/             # Data Layer (Room)
│   │   │   │   ├── AppDatabase.java  # Singleton DB instance
│   │   │   │   ├── Note.java         # Entity representing a Note table
│   │   │   │   └── NoteDao.java      # Interface for DB operations (CRUD)
│   │   │   ├── ui/                   # View Layer (Activities & Adapters)
│   │   │   │   ├── MainActivity.java # Primary UI for note management
│   │   │   │   ├── QuizActivity.java # Interactive quiz interface
│   │   │   │   └── NoteAdapter.java  # Controller for Note items in RecyclerView
│   │   │   └── viewmodel/            # Logic Layer
│   │   │       └── NoteViewModel.java# Bridges DB operations and UI
│   │   ├── res/                      # Resource Files
│   │   │   ├── layout/               # XML Layout Definitions
│   │   │   │   ├── activity_main.xml # Main dashboard layout
│   │   │   │   ├── activity_quiz.xml # Quiz screen layout
│   │   │   │   └── note_item.xml     # Single note card layout
│   │   │   ├── values/               # Colors, Strings, and Themes
│   │   │   └── values-night/         # Dark Mode overrides
│   │   └── AndroidManifest.xml       # App manifest and activity declarations
├── build.gradle.kts                  # Project-level build configuration
├── settings.gradle.kts               # Module and repository configuration
└── gradle/libs.versions.toml         # Version Catalog for dependencies
```

---


---

## 📖 Installation & Usage

1.  **Clone**: `git clone https://github.com/your-username/your-repo-name.git`
2.  **Open**: Launch Android Studio and open the project.
3.  **Build**: Go to `Build > Make Project`.
4.  **Usage**:
    *   **Save Note**: Type your note, select a category, and hit "Save Note."
    *   **Voice Note**: Tap the microphone button, speak your note, and then save.
    *   **Search**: Use the search bar at the top to filter notes by content or category.

---

## 🛡️ License

This project is licensed under the MIT License - see the LICENSE file for details.
