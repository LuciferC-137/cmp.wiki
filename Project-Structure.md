This project is developped using JavaFX, Gradle and JDK 21.

It is organised with the following structure:

```
cmp/
├── packaging/linux/            # Linux packaging resources
│   ├── resources/              # Other resources
│   ├── build-linux-package.sh  # Utility script to build .deb and .rpm packages
│   ├── cmp.desktop             # Desktop entry
│   ├── cmp.png                 # Application icon
│   ├── postinst                # Post-installation script
│   └── postrm                  # Post-removal script
├── src/
│   ├── main/java/              # Java source code
│   ....                        # See below for java code structure
│   └── main/resources/         # Resources (images, fxml, css, etc.)
├── build.gradle.kts            # Gradle build script
├── gradle.properties           # Gradle properties
└── settings.gradle.kts         # Gradle settings script
```


The Java source code is packaged in major functionnalities:

```
src/main/java/com/luciferc137/cmp/
├── MainApp.java        # Main class (entry point)
├── audio/              # Audio playback related classes
├── database/           # Data models
│   ├── dao/            # Data Access Objects (DAO) for database operations
│   ├── importer/       # Other app playlist importers (AIMP)
│   ├── model/          # Entity classes representing database table entries
│   └── sync/           # Synchronization logic for database and files
├── fetch/              # Fetching metadata from online sources
├── library/            # Music, Queue, Lists, and sorting logic
│   └── sorting/        # Filters, Tags, Column States
├── settings/           # User settings and preferences
└── ui/                 # JavaFX views (FXML files)
    ├── controllers/    # JavaFX controllers for FXML views
    ├── dialog/         # Simple dialog windows
    ├── handlers/       # Classes to handle logic for UI events
    ├── keyboard/       # Keyboard event handlers
    ├── lyrics/         # Lyrics window, handler, controller and dialog
    ├── settings/       # Settings window and controller
    └── utils/          # Utility classes for UI (Album, Theme, Custom Objects, etc.)
```

The FXML files are organized as follows:

```
src/main/resources/
├── icons/                   # Application icons
└── ui/
    ├── settings/            # Settings window
        └── settings.fxml
    ├── styles/              # Styles for the application
        └── dark-theme.css   # Default dark theme for the application
    ├── lyrics.fxml          # Lyrics window
    ├── metadata-editor.fxml # Metadata editor window
    └── playlists.fxml       # Right side panel for Queue and Playlists
```

## UI logic

The main logic for the application UI is to delegate every logic and operations
to singletons **Handlers**, all publicly accessible through the `Coordinator` class.
This allows to have a centralized access point, preventing sycnhronization issues.

Inputs from the UI are catched by **Controller** classes. Then they delegate the
logic to the appropriate handler.

Some Controllers and Handlers might not be directly present in `controllers/`
and `handlers/` folders, but in subfolders, like `lyrics/` or `settings/`.

## Database logic

The **DAO** (Data Access Objects) classes are responsible for interacting
with the SQLite database. They always return **Entity** objects that represent
lists of lines in the database tables. They interact with the database using the
`DatabaseManager` class.

Example: `MusicDao` exposes `findByAlbum(String album)` that returns
a `List<MusicEntity>`.

However, most methods used by the **Handlers** truly reside in the
`LibraryService` class, although they are mostly delegated
to the appropriate DAO classes.

Therefore, a typical flow of a database response is as follows:

```
DatabaseManager -> DAO -> LibraryService -> Entity -> Handler -> Controller
```
