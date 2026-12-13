# Nava

Nava is an Android music streaming and social application built as a mobile music and messaging app. It combines catalog discovery and playback with personal libraries, playlists, user profiles, and real-time conversations.

- **Project type** · Team final project

## What it does

- Streams music with background playback, media notifications, queue controls, and crossfade, using Media3 and ExoPlayer.
- Supports discovery, paginated catalog search, listening history, and personal library and playlist interactions.
- Includes profiles, follow relationships, real-time conversations, and track sharing.
- Provides Supabase migrations and storage policies for catalog and account data, with optional offline playback features controlled by the app and backend.

## Architecture

- `app/` contains the Kotlin and Jetpack Compose application, UI, view models, playback service, and integration tests.
- `supabase/migrations/` contains the PostgreSQL schema, authorization policies, and server-side functions.
- `supabase/seed.sql` initializes example catalog data.
- `supabase/tests/` verifies backend behaviors such as catalog availability and conversation authorization.
- `scripts/` contains supporting development utilities.

The Android app uses Media3 and ExoPlayer. The backend uses Supabase for authentication, storage, catalog and library queries, and real-time messages. Arvin's contributions include search and library pagination, player interactions, playlist flows, real-time conversation work, and Compose styling. Contributions from all teammates remain credited in Git. [Original team repository](https://github.com/AmirhosseinAghighi/Nava)

## Local development

Open the project in Android Studio and install the Android SDK declared in `app/build.gradle.kts`. Set `SUPABASE_URL` and `SUPABASE_PUBLISHABLE_KEY` in your local `local.properties`. Use a development Supabase project and follow [the backend setup guide](supabase/README.md) to apply migrations and configure storage before trying playback or social flows.

```sh
./gradlew :app:assembleDebug
./gradlew :app:testDebugUnitTest
```

A configured backend and test account are needed for end-to-end checks. Try catalog search, a playlist edit, playback, and a message between two test accounts.
