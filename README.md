<p align="center">
  <img src="assets/icons/Light.png" width="112" alt="Contactly app icon">
</p>

<h1 align="center">Contactly</h1>

<p align="center">
  <b>Your contacts, with the context: what you talked about, and when to get in touch again.</b><br>
  A small personal CRM for the phone that keeps working without a connection.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Expo-SDK%2054-000020?logo=expo&logoColor=white" alt="Expo SDK 54">
  <img src="https://img.shields.io/badge/React%20Native-0.81-61DAFB?logo=react&logoColor=black" alt="React Native 0.81">
  <img src="https://img.shields.io/badge/Supabase-auth-3FCF8E?logo=supabase&logoColor=white" alt="Supabase auth">
  <img src="https://img.shields.io/badge/SQLite-offline-003B57?logo=sqlite&logoColor=white" alt="SQLite offline">
</p>

---

## What it does

The phone's address book stores a number. Contactly adds what is around it: a category, notes, past calls
and meetings, and a reminder for the next one.

- **Contacts** from the phone's address book, with categories (Family, Work, Friends, Clients or your own)
  and notes.
- **Activity timeline** for each contact: calls, messages, meetings, e-mails and notes.
- **Reminders** with notifications an hour before, 15 minutes before and at the time of the activity.
- **Calendar view** of everything planned, with export to the phone's calendar.
- **Sharing and export** of your data, including PDF.
- **Sign-in** with e-mail or Google, and an optional Face ID or fingerprint lock.
- **Light and dark theme**, and a short introduction on the first start.

## How offline works

```mermaid
flowchart LR
  UI[Screens] --> DB[(SQLite<br>on the phone)]
  UI --> OM[Offline manager]
  OM -- online --> SB[(Supabase)]
  OM -- offline --> Q[Saved queue]
  Q -- connection is back --> SB
```

- Contacts, activities and categories are stored on the phone, separately for each user.
- Changes made offline that belong on the server wait in a queue that survives a restart, and are sent
  when the connection returns. A failed item stays in the queue instead of being lost.
- The signed-in session is kept on the device, so the app opens without a connection too.

## Tech stack

| Area | Tools |
|---|---|
| App | Expo SDK 54, React Native 0.81, Expo Router, TypeScript |
| Local data | expo-sqlite, expo-secure-store, AsyncStorage |
| Backend | Supabase (accounts, profiles, push tokens) |
| Device | expo-contacts, expo-notifications, expo-calendar, expo-local-authentication |

## Getting started

```bash
git clone https://github.com/mprtenjaca/contactly.git
cd contactly
npm install
cp .env.example .env
```

Create a project on [Supabase](https://supabase.com), turn on e-mail sign-in, and put its address and
public key into `.env`:

```env
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_ANON_KEY=your-anon-key
```

Then build and run it on a device or an emulator:

```bash
npm run android
npm run ios          # macOS; needs your own GoogleService-Info.plist in the project root
```

The SQLite database is created on the first start.

## Project structure

```
app/            routes: sign-in and onboarding, tabs (contacts, recents, reminders, profile), contact page
components/     screens, modals and illustrations
services/       database, sign-in, sync queue, notifications, biometrics
context/        signed-in user and theme
```
