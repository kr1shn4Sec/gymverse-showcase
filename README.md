<div align="center">

<img src="assets/logo.png" alt="GymVerse logo" width="110" />

# GYMVERSE

### Your fitness. Your world. Your GymVerse.

A complete gym platform: an Android app for members, a website, and a staff dashboard,<br/>
built around one idea: **show up, check in, keep your streak.**

<br/>

[![Website](https://img.shields.io/badge/Live_website-gymverse--official.vercel.app-F5B700?style=for-the-badge&logo=vercel&logoColor=black)](https://gymverse-official.vercel.app)
[![Download](https://img.shields.io/badge/Android_app-Download_APK-111111?style=for-the-badge&logo=android&logoColor=3DDC84)](https://gymverse-official.vercel.app/download)
[![Preview](https://img.shields.io/badge/Try_it-Interactive_preview-111111?style=for-the-badge&logo=googlechrome&logoColor=F5B700)](https://gymverse-official.vercel.app/mobile-preview)

![Expo](https://img.shields.io/badge/Expo_SDK_51-000020?style=flat-square&logo=expo&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js_14-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase_PostgreSQL-3ECF8E?style=flat-square&logo=supabase&logoColor=black)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

</div>

<br/>

<p align="center">
  <img src="screenshots/web/home.png" alt="GymVerse website home page" width="100%" />
</p>

---

## ✦ The app

<p align="center">
  <img src="screenshots/app-screens.png" alt="GymVerse app screens: welcome, sign in, home, QR check-in, membership, profile" width="100%" />
</p>

<p align="center"><sub>Screens from the interactive preview on the website, with demo data.</sub></p>

<table>
<tr>
<td width="50%" valign="top">

### For members
- 📷 **QR check-in** at the gym's reception screen
- 🔥 **Daily streaks** and a streak calendar
- 🎁 **Rewards** for consistency
- 💳 **Membership** status, plan and expiry at a glance
- 🏋️ **Weekly workout planner** and today's workout tag
- 🔔 **Notifications** from the gym
- 🔐 **Password-free sign in** with a one-time email code

</td>
<td width="50%" valign="top">

### For the gym
- 📊 **Staff dashboard** on the web and inside the app
- 👥 **Members, trainers and staff** with role-based permissions
- 🧾 **Desk payments and invoices** with receipt numbers that cannot be edited
- 📈 **Attendance, finance and expense reports**
- 🎨 **App Studio**: change the app's colours, logo and wording live, without a new app release
- 📣 **Announcements** to every member
- 🔄 **In-app updates** for new versions

</td>
</tr>
</table>

---

## ✦ The website

<table>
<tr>
<td width="50%"><img src="screenshots/web/download.png" alt="Download page" /></td>
<td width="50%"><img src="screenshots/web/about.png" alt="About page" /></td>
</tr>
<tr>
<td align="center"><sub>Download page with the latest Android release</sub></td>
<td align="center"><sub>About GymVerse</sub></td>
</tr>
</table>

---

## ✦ How it is built

```mermaid
flowchart LR
    A["📱 Android app<br/>Expo · React Native"] -->|HTTPS API| B
    W["🌐 Website & staff dashboard<br/>Next.js"] --> B
    K["🖥️ Reception kiosk<br/>live QR code"] --> B
    B["⚙️ API<br/>Next.js on Vercel"] -->|server-side only| D[("🗄️ PostgreSQL<br/>Supabase")]
    B --> S["🖼️ File storage<br/>photos · app releases"]
```

| Layer | Technology |
|---|---|
| Mobile app | Expo SDK 51, React Native 0.74, TypeScript, Zustand |
| Website and API | Next.js 14 (App Router), TypeScript, Tailwind CSS |
| Database | PostgreSQL on Supabase, SQL migrations, row-level security |
| Hosting | Vercel |

---

## ✦ Engineering highlights

- **Security-first.** Signed sessions, rate limits on sign-in, row-level security in the database, and server-side checks that stop one member from reading another member's data.
- **Money handled carefully.** Desk payments run inside database functions with idempotency keys and row locks, so a double tap or a retry never records a payment twice.
- **Check-ins that cannot be faked.** Signed, short-lived QR codes from the gym's own screen; check-in and streak are saved in one atomic database step.
- **Tested.** Hundreds of automated tests cover sign-in, permissions, payments, check-in and failure cases such as a database outage.
- **Resilient.** A health check endpoint and a circuit breaker in front of the database.

---

<div align="center">

### 🔒 Source code

The source code is private. This repository only shows what GymVerse is.

<br/>

**[Visit the website](https://gymverse-official.vercel.app)** · **[Download the app](https://gymverse-official.vercel.app/download)** · **[Try the preview](https://gymverse-official.vercel.app/mobile-preview)**

<br/>

<sub>Built by <a href="https://github.com/kr1shn4Sec">@kr1shn4Sec</a></sub>

</div>
