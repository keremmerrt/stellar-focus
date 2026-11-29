# Stellar Focus

This is an Android focus timer. When you complete a session, a new object is created in your personal galaxy. The size of the object is determined by the length of the session.

[Get it on Google Play](https://play.google.com/store/apps/details?id=com.stellarfocus.app)

![The six Play Store screenshots side by side](docs/store-screens.png)

This is the documentation for Stellar Focus. The source code is not available.

## How it works

The length of a session is represented by a dial, with increments of 5 minutes up to 180 minutes. Users can set the dial to any number from 5 to 180. To begin a session, users must first select the length and choose the object they would like to place in their galaxy. Once the session is complete, the object is placed in their galaxy and is represented by its size based on the length of the session. There are 5 different size objects. Size 1, 2, 3, 4, 5 represent session lengths of under 21 minutes, 21-45 minutes, 46-89 minutes, 90-179 minutes and 180 minutes respectively. A session of 180 minutes creates two objects.

Sessions left incomplete collapse into a dead star. Dead stars remain in the user's galaxy until 30 Stardust is used to remove them.

Completing sessions will earn you up to 720 Stardust each. Stardust is used to unlock new objects that you then choose when you start a session. There are also daily and weekly missions and a list of achievements to be completed.

Friends are optional and can be used to compare focus weeks. Anyone can be blocked, and names can be reported. Everything you share is switched off until you turn it on.

## Architecture

```mermaid
flowchart LR
  UI[Flutter screens] --> P[Riverpod providers]
  P --> DB[(SQLite via Drift)]
  P --> S[Sync service]
  S --> SB[(Supabase)]
  FS[Android foreground service] --> P
```

The actual data is stored on the phone. This includes the finished sessions, the objects owned, and the Stardust earned. The app uses a local database called Drift, built on top of SQLite, to store this information. As long as this local database is present the app can function offline. When the app needs to perform actions such as sign in users, back up user data, check user sessions, add friends, create the global board, or create a report, it relies on Supabase.

### Backend

Supabase is also used for user authentication and to create a copy of the user's data to be restored in the event that the user signs in on a new device. Row level security is enabled for the tables, therefore users can only read and write data pertaining to them. The exceptions to this are the friends and global board functions. To implement these functions Supabase requires server side functions which, first, verify the friendship and, second, determine the user's preference to share data with the group. Supabase also employs a database trigger that rejects ledger writes that the app itself would never make.

The two server functions for sessions work as follows: the first function is called when a session begins, and the second is called when the session ends. The check fails open on purpose: a reward is removed only if the server explicitly rejects it. Losing a finished session because of a connection failure is worse than allowing an occasional cheat.

### Rendering

The galaxy is rendered using a Flutter Canvas. Starting in version 0.3.0, parts of the galaxy including planets, stars, and nebulae are drawn in a flat cartoon style by Dart painters and each planet has its own animation. The three GLSL fragment shader files, representing the older look, remain in the project.

### Android

A foreground service is implemented using Kotlin to keep the timer running when the app is in the background.

### State, navigation and tests

I used Riverpod for the state management and go_router for routing. There are more than 500 automated tests covering both widgets and units.

## Why I built it this way

I use Drift as my local database on top of SQLite. I prefer Drift over Isar as the data in the app is relational. Sessions contain objects that are created as a result of the session, and the ledger entries that represent the transaction. As such, I need the ability to perform joins and sum aggregations, as well as do versioned migrations.

Supabase is better than Firebase for focus apps as the cloud data copy is similar to the local copy. The cloud copy has the same tables as the local copy, so Postgres on the server fits the SQLite data on the phone. Supabase's row level security lets each user read and write only their own rows without server side logic. Firebase Analytics, on the other hand, is used for advertising and analysis, both of which are not needed for a focus app.

When a session is abandoned, a 'dead star' is created in the user's galaxy. To remove the dead star the user must use 30 Stardust. Giving up on a session results in no other penalties.

Accounts are restricted to those 13 years of age and older, as indicated by the sign-up requirement of a date of birth. This check is performed locally on the phone and the date of birth is neither saved nor transmitted.

## Privacy

The [privacy policy](https://keremmerrt.github.io/stellar-focus/) of Stellar Focus covers what is saved on the user's phone, saved on the user's account and how to [remove your account](https://keremmerrt.github.io/stellar-focus/account_deletion.html). Usernames must follow the [community rules](https://keremmerrt.github.io/stellar-focus/community.html).

## Status

Stellar Focus was launched on Google Play in summer 2026. Version 0.3.0 was released on 29 November 2026. Blocking apps for Android is currently in development.

## How it is made

I have full control over the content of each update to the app and perform tests on each build before releasing to Google Play. I create the app using AI tools.

Made by Kerem Mert at Kerch Labs. [LinkedIn](https://www.linkedin.com/in/keremmert06/)
