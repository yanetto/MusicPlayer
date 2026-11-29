# MusicPlayer

MusicPlayer is a native Android application for browsing and
playing local audio files and music previews from the Deezer API.
Built with Kotlin and Jetpack Compose, it features a modular
architecture, background audio playback, and media session
management using AndroidX Media3.

## Screenshots

<p align="center">
  <img src="tracks.png" alt="Tracks screen" width="250"/>
  <img src="player.png" alt="Player screen" width="250"/>
</p>

## Features

- Browse and play local audio files using Android MediaStore
- Discover popular tracks through the Deezer API
- Search local and remote music catalogs
- Load tracks incrementally with pagination
- Play Deezer audio previews
- Control playback, seek within tracks, and skip between tracks
- Support background audio playback using MediaSessionService
- Display track metadata and album artwork

## Tech Stack

- Kotlin
- Coroutines and Flow
- Jetpack Compose
- Navigation Compose
- AndroidX Media3 (ExoPlayer, MediaSession, MediaController)
- Android MediaStore
- Dagger Hilt
- Retrofit
- OkHttp
- kotlinx.serialization
- Coil
- Deezer API

## Project Structure

The application follows the MVVM pattern and uses feature-based
Gradle modularization. UI and playback state are managed with
ViewModel and StateFlow. Local and remote audio sources share
a common repository interface and reusable presentation logic.

Audio playback is handled by a MediaSessionService backed by
ExoPlayer, with a shared playback controller connecting the
service to the UI.

- `app` — Application entry point and navigation
- `common_model` — Shared track model and repository interface
- `common_tracks` — Reusable track list UI and ViewModel
- `local_tracks` — Local audio discovery and permission handling
- `remote_tracks` — Deezer API integration
- `music_player` — Audio playback, media session, and player UI
