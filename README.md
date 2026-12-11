# Notes App 📝

A Flutter notes-app starter project. The current repository is an early UI scaffold and learning project.

## Current State

- Flutter application entry point
- Material 3 theme with a seeded color scheme
- A basic home screen titled **My Notes**
- Floating action button currently displays a “coming soon” message
- Hive Flutter is initialized; opening a notes box is not yet enabled
- Provider is included in the app setup, with note-state management planned but not wired in yet

This README intentionally describes the present implementation rather than advertising unfinished CRUD or persistence features.

## Tech Stack

- **Flutter / Dart**
- **Hive Flutter** — local storage foundation (box currently not opened)
- **Provider** — state-management dependency scaffold

## Run Locally

1. Install Flutter and configure an emulator or device.
2. Clone the repository:
   ```bash
   git clone https://github.com/Suhas056/Notes-App.git
   cd Notes-App
   ```
3. Fetch dependencies:
   ```bash
   flutter pub get
   ```
4. Launch:
   ```bash
   flutter run
   ```

## Planned Improvements

- Create, edit, and delete notes
- Persist notes locally with Hive
- Add state management through Provider
- Add search, categories, and a polished note editor

## Status

**Early-stage scaffold — features listed under Planned Improvements are not implemented yet.**

## Author

[Suhas056](https://github.com/Suhas056)
