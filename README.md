# SoundLog (iOS) 🎧

SoundLog is a SwiftUI iOS app for tracking what you listen to (songs, albums, playlists), rating it, and seeing simple listening stats over time.

## Features
- Log listening entries (song/album/playlist)
- Rating + notes + tags
- Browse entries by date
- Basic stats (streak, averages, top items)
- Clean SwiftUI UI states (empty, loading, error)

## Screenshots
> Add screenshots here after Day 29  
- Log List  
- Add Entry  
- Entry Detail  
- Stats

## Tech Stack
- Swift
- SwiftUI
- MVVM (lightweight)
- Persistence: UserDefaults (v1)  
  - Planned: SwiftData or Core Data
- Networking: URLSession + Codable (for future enrichment)

## Architecture
**MVVM**
- `Views/` SwiftUI screens
- `ViewModels/` screen state + actions
- `Models/` data types (`ListeningEntry`, etc.)
- `Services/` (optional) networking/persistence helpers

## Getting Started
1. Clone the repo
2. Open `SoundLog.xcodeproj` (or `.xcodeworkspace`) in Xcode
3. Run on iPhone Simulator (iOS 17+ recommended)

## Roadmap
- [ ] Replace UserDefaults with SwiftData
- [ ] Add search + filters
- [ ] Add charts in Stats
- [ ] Export entries (CSV)
- [ ] Optional: Apple Music enrichment (metadata/artwork)

## What I learned
- Swift fundamentals (optionals, structs, error handling)
- SwiftUI state management
- MVVM organization
- Concurrency basics (async/await)
- Debugging + Git workflow

## License
MIT (or choose another)
