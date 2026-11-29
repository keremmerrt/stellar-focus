# Stellar Focus

This is a focus timer for Android. Each finished session creates a new object in your own galaxy. The length of the session determines the size of the object.

[Get it on Google Play](https://play.google.com/store/apps/details?id=com.stellarfocus.app)

![The six Play Store screenshots side by side](docs/store-screens.png)

This is the documentation for Stellar Focus. The source code is not published.

## How it works

First you pick the length of the session and the object you want to place in your galaxy. Then you can start the timer. The length is set on a dial in 5-minute steps, from 5 minutes to 180 minutes. When a session is finished, the object is placed in your galaxy at a size corresponding to the length of the session. Objects from sessions under 21 minutes are of size 1, objects from sessions between 21 and 45 minutes are of size 2, objects from sessions between 46 and 89 minutes are of size 3, objects from sessions between 90 and 179 minutes are of size 4 and objects from sessions of 180 minutes are of size 5. Two objects are created for a session of 180 minutes.

If you leave a session early, the object collapses into a dead star. It will remain in your galaxy until you spend 30 Stardust to clear it.

Every session you finish earns you some Stardust, up to 720 per session. You can use this to unlock new objects, which you then pick when you set up a session. There are also daily and weekly missions as well as a list of achievements to aim for.

Friends are optional: you can add someone with a friend code, visit each other's galaxies and compare your focus week. There is also an optional weekly global board. Everything you share is switched off until you turn it on, and any name can be reported or blocked.

## Architecture

```mermaid
flowchart LR
  UI[Flutter screens] --> P[Riverpod providers]
  P --> DB[(SQLite via Drift)]
  P --> S[Sync service]
  S --> SB[(Supabase)]
  FS[Android foreground service] --> P
```

The real data for the app is stored on the phone. This includes the list of finished sessions, the objects the user owns, and the Stardust the user has earned. The app uses a local database, called Drift, on top of SQLite. This database stores all the sessions, owned objects, and Stardust ledger entries. The app is able to work offline because of this local database. The app needs Supabase to sign in the user, to back up the user's data so that they can restore their account on a new phone, to check sessions, and for friends, the global board and reports.

### Backend

Supabase is used for user authentication (email and Google sign-in) and for backing up data of the account. Row-level security is enabled on all tables, so users can only read and write data of their own rows. Friends and the global board are the two exceptions: they go through server functions that first check the friendship or the user's sharing choice. A database trigger checks if a write to the ledger is valid, i.e. if the write would be made by the app itself.

The two server functions for sessions work in the following way: the first function is called when a session is started. The second function is called when a session is finished. The check fails open on purpose: only an explicit rejection of a reward on the server side will remove the reward. This means that losing a finished session because of a connection failure is worse than allowing some possible cheat on the server side.

### Rendering

The galaxy is rendered on a Flutter Canvas. Since version 0.3.0, planets, stars and nebulae are drawn in a flat cartoon style by Dart painters, and every planet has its own motion. The older look with three GLSL fragment shaders is still in the project.

### Android

A foreground service is implemented in Kotlin to keep the timer running even when the app is in the background.

### State, navigation and tests

I used Riverpod for the state management and go_router for the routing. There are more than 500 automated tests for units and widgets.

## Why I built it this way

The local database is Drift, on top of SQLite. This was chosen over Isar because the data in the app is relational. Sessions have the objects that were produced during that session, and the Stardust ledger entries that were created as a result of that session. This means that I need to be able to do things like joins, sums and versioned migrations.

Supabase is better than Firebase for a focus app because the cloud copy of the data is the same as the local copy. This means that I can use the same Postgres database on the server as I use on the client. Row-level security on Supabase is also better because it allows each user to read and write only their own rows, without me having to write any code on the server side. Firebase Analytics is built for analytics and advertising, which is something that I do not want in a focus app.

Giving up on a session will result in a dead star in your galaxy. This dead star can be removed from your galaxy by spending 30 Stardust. No other progress is lost by giving up on a session.

Sign-up asks for a date of birth because accounts are for ages 13 and up. The check runs on the phone, and the date is never stored or sent.

## Privacy

[Privacy policy](https://keremmerrt.github.io/stellar-focus/) of Stellar Focus: what is saved on the phone, what is saved in the account and how to [delete your account](https://keremmerrt.github.io/stellar-focus/account_deletion.html). Usernames follow the [community rules](https://keremmerrt.github.io/stellar-focus/community.html).

## Status

Stellar Focus is live on Google Play since summer 2026. Version 0.3.0 came out on 29 November 2026. App blocking for Android is in development.

## How it is made

I decide what goes into each version and test every build before it reaches Google Play. I develop it with AI tools.

Made by Kerem Mert at Kerch Labs. [LinkedIn](https://www.linkedin.com/in/keremmert06/)
