# Kwizzles

An adaptive-difficulty quiz game for iOS, built with SwiftUI. Answer general-knowledge questions — the game gets harder (or easier) based on how well you are doing.

## Features

- Adaptive difficulty — four levels (Beginner, Intermediate, Pro, Master), start at Beginner, level up/down at checkpoints based on share of available points earned
- 20-question games, random unused question per level pool, no repeats
- 15-second timer per question with circular progress and tick sound, auto-advances on timeout
- Instant feedback with sound and green/red highlight
- Points per level — Beginner 10, Intermediate 15, Pro 25, Master 40
- Score screen "Game Over!" with total score and Play Again
- Sound — looping background music with mute toggle, plus correct/incorrect/tick/fanfare sounds
- Offline — all questions bundled, no network

## Tech

- SwiftUI (Swift 5.0), 100% SwiftUI
- MVVM — GameViewModel and WelcomeViewModel
- Data — bundled local JSON (`Kwizzles/Repository/Kwizzles2.0.json`, 103 questions, 4 options each, tagged by level/points), QuizManager singleton loads/decodes, QuizDataFactory picks next random unused question
- SoundManager wraps AVAudioPlayer for bundled MP3s
- Design system — shared enums for fonts/colours/sizes/paddings, custom modifiers, reusable components
- No third-party dependencies

## Project structure

- `KwizzlesApp.swift`, `ContentView.swift`
- Views (Welcome, Game, Score)
- ViewModels
- Entities
- DataFactories
- Managers
- Repository (`Kwizzles2.0.json`, Sounds)
- BaseComponents
- Enums
- Extensions
- Modifiers
- `KwizzlesTests`, `KwizzlesUITests`

## How to Run

Open `Kwizzles.xcodeproj`, select an iPhone/iPad simulator (iOS 16.1 target), Cmd+R. No setup or API keys needed.

## Tests

Run with Cmd+U. The test targets exist but currently contain only default Xcode template tests — no app-specific test cases yet.
