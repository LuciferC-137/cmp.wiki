## 🎵 Audio Playback
- **Multi-format support**: MP3, M4A, FLAC, OGG, WAV, AAC, WMA, AIFF
- **VLC-powered playback**: Uses VLCJ for reliable audio playback
- **Waveform visualization**: Visual representation of the audio track with progress indicator
- **All basic audio player functionnalities**: Play, Pause, Stop, Seek, Volume control

## 📚 Library Management
- **SQLite database**: Local database to store your music library metadata
- **Folder synchronization**: Scan a folder to import music and extract metadata automatically
- **Metadata extraction & edition**: Uses JAudioTagger to read and edit all common metadata

## 🏷️ Organization
- **Tags**: Create custom tags and assign them to any track
- **Ratings**: Rate your music from 1 to 5 stars
- **Playlists**: Organize your music into playlists

## 🔍 Advanced Filtering & Sorting
- **Column sorting**: Click on Title, Artist, Album, or Duration column headers to sort
  - Cycles through: Unsorted → Ascending (▲) → Descending (▼)
  - Only one sort column active at a time
- **Tag filtering**: Click the Tags column header to open filter popup
  - Tri-state filter: Irrelevant (○) → Include (✓) → Exclude (✗)
  - Include: Only show tracks with this tag
  - Exclude: Hide tracks with this tag
  - Multiple tag filters work together (AND logic)
- **Rating filtering**: Filter by rating using the Rating column header dropdown
- **Search**: Text search across title, artist, and album fields

## ⚙️ Settings
- **Music folder selection**: Choose which folder to scan for music
- **Session restoration**: Resume playback and queue from last session
- **Settings stored in**: `~/.cmp/settings.json`
- **Database stored in**: `~/.cmp/library.db`
