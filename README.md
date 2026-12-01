# MeetSpot

**Finds fair places for friends to meet, using live Google Maps Platform data.**

Built at the **Google Student AI Hackathon** at Google's London office, where I was one of 52
participants selected from more than 900 applicants. My part was the **native Android app**,
built in Kotlin and Jetpack Compose ([`android/`](android/)).

**Stack:** Kotlin · Jetpack Compose · Firebase (Auth, Firestore) · Google Maps Platform (Places, Routes, Weather) · Gemini · Node.js · Next.js

[Live web app](https://meetspot--meetspot-production.us-east4.hosted.app/)

<a href="https://mideyy7.github.io/assets/meetspot-android-demo.mp4">
  <img src="android/docs/meetspot-android-demo-poster.jpg" alt="Watch the MeetSpot Android demo" width="360">
</a>

*▶ [Watch the Android demo](https://mideyy7.github.io/assets/meetspot-android-demo.mp4): a live
two-person search against the production backend.*

## The problem

Two friends in different parts of a city want to meet. Picking the halfway point on a map doesn't work,
because travel time depends on transport links, not distance. MeetSpot takes both starting points and
what you're looking for, finds real places, works out both journeys, and suggests the fairest options.

## How it picks a fair place

1. **Geocode** both starting points and find the midpoint.
2. **Search for real places** near the midpoint (Places API) and get the forecast (Weather API).
3. **Calculate both journeys** to every candidate at once with a Routes matrix.
4. **Drop places** that are too far for either person.
5. **Score the rest** (lower is better): `2 × longest journey + 1.5 × gap between journeys − 3 × rating`,
   adjusted for rain, cold and wind.
6. **Gemini makes a group pick** from the top options and explains the trade-off.

## The Android app

The Android app has the same features as the web app: the two-person search, real-time group rooms and
a profile with Google sign-in. It uses the same backend and Firebase project, with no changes to either.

- **Architecture**: Compose screens, each with one ViewModel that exposes a single `StateFlow<UiState>`.
  Networking uses Retrofit, OkHttp and kotlinx.serialization, and dependencies are wired by hand.
- **Firebase**: the official Auth and Firestore SDKs. Google sign-in goes through Credential Manager,
  the current replacement for the deprecated `GoogleSignInClient`.
- **One document format on both platforms**: Firestore documents are read and written as plain maps
  through explicit mapping functions, so the Android and web apps share exactly the same document shape
  and the database security rules didn't need to change.
- **Location history stays on the phone**: a Google Timeline export is a detailed record of everywhere
  someone has been. I ported its processing to Kotlin, so the file is parsed entirely on the device and
  only a small summary (visit counts and top places) is saved.
- **Tests**: the ViewModels are tested against fake repositories, the networking layer against
  MockWebServer, and the Firestore mapping and Timeline processing as pure JVM unit tests.

Setup and build instructions are in [android/README.md](android/README.md).

## Running the web app

```bash
cp .env.example .env     # add a server key with Places (New), Routes and Weather enabled
npm install
npm start                # http://localhost:3000
```
