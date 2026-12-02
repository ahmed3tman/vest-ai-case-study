<div align="center">

<h1>Vest AI</h1>

<h3>An AI closet organizer that plans outfits from your own wardrobe, the weather and the occasion</h3>

<p>
  <img src="https://img.shields.io/badge/Platform-iPhone-000000?style=for-the-badge&logo=apple&logoColor=FFFFFF" alt="Platform" /> <img src="https://img.shields.io/badge/Platform-iPad-000000?style=for-the-badge&logo=apple&logoColor=FFFFFF" alt="Platform" /> <img src="https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=FFFFFF" alt="Platform" /> <img src="https://img.shields.io/badge/Stack-React%20Native-61DAFB?style=for-the-badge&logo=react&logoColor=000000" alt="Stack" /> <img src="https://img.shields.io/badge/Stack-AI%20+%20Vision-6E40C9?style=for-the-badge" alt="Stack" /> <img src="https://img.shields.io/badge/Status-iOS%20build%20ready-F9A825?style=for-the-badge" alt="Status" /> <img src="https://img.shields.io/badge/Status-Android%20coming%20soon-F9A825?style=for-the-badge" alt="Status" />
</p>

<p align="center"><img src="screenshots/01.webp" height="340" alt="Vest AI app screenshot" /></p>

<p>
  <a href="https://vestaiapp.vercel.app/"><img src="https://img.shields.io/badge/Website-Visit-F37B19?style=for-the-badge&logo=firefox-browser&logoColor=FFFFFF" alt="Website" /></a>
</p>

</div>

---


## Overview

Vest AI turns the clothes you already own into outfits you will actually wear. You photograph and catalogue pieces once, and the app suggests combinations by weather and occasion, plans a week without repeating an outfit, keeps a calendar of what you wore, and lets you build looks by hand in the Outfit Studio.

| | |
|:--|:--|
| **Platforms** | iPhone · iPad · Android |
| **Stack** | React Native · AI model integration (vision + LLM) · Cloudflare · Liquid Glass UI · ML Kit · Open-Meteo · Google Sign-In / Drive · RevenueCat |
| **Audience** | Global, English-first |
| **Availability** | Website live; iOS listing not yet public; Android coming soon to Google Play |

## Why it exists

The premise is that a closet app is only useful if it removes the daily decision instead of adding a catalogue to browse. So the app works from clothes you already own, and every suggestion is something you can put on today.

## What I built

I built the app independently in React Native: wardrobe capture and cataloguing, the AI and vision workflows that categorise pieces and match style, the recommendation flow that maps weather and occasion onto owned pieces, weekly planning with per-piece rest periods, the wear calendar, the Outfit Studio canvas, and the marketing site. I also built the Android port from the same codebase, with its platform-specific pieces: on-device ML Kit cutout, Open-Meteo weather, Google sign-in and Google Drive sync.

## Features

- **Wardrobe catalogue.** Log each piece once with a photo and the attributes the planner needs.
- **Outfit suggestions.** Recommendations by weather and occasion, drawn only from clothes you own.
- **Weekly planning.** Plan several outfits across a week without repeating the same pieces.
- **Rest periods.** Set how many days a piece should rest before it is scheduled again.
- **Wear calendar.** A record of what you wore and when, so planning starts from real history.
- **Outfit Studio.** Build and save looks by hand when you want to decide yourself.

## Android

Vest AI runs on Android too, from the same React Native codebase. The platform-specific pieces are kept separate per platform: the background cutout runs on-device with Apple Vision on iPhone and ML Kit on Android; weather comes from Apple Weather on iPhone and Open-Meteo on Android; sign-in is Apple ID on iPhone, with Google sign-in available on both platforms; sync is iCloud on iPhone and Google Drive on Android, and signing in with Google keeps one wardrobe across iPhone and Android. Purchases on Android go through RevenueCat and Google Play billing. Google sign-in and Google Drive sync are also available on iPhone now, alongside Apple sign-in and iCloud, which stay exactly as they are. Android is coming soon to Google Play — it is not on the store yet.

## Screenshots

<p align="center">
  <img src="screenshots/02.webp" height="400" alt="Vest AI screen 2" />&nbsp;&nbsp;
<img src="screenshots/03.webp" height="400" alt="Vest AI screen 3" />&nbsp;&nbsp;
<img src="screenshots/04.webp" height="400" alt="Vest AI screen 4" />
</p>

<p align="center">
  <img src="screenshots/05.webp" height="400" alt="Vest AI screen 5" />
</p>

## Status

The iOS build is ready and the product website is live. The App Store listing is not public yet, so the website is the place to see it today. The Android port is built from the same codebase and is coming soon to Google Play — it is not on the store yet.

## Source code

The source code for this product is private. This repository is a case study: it documents the product as it exists publicly and the part I built. It does not contain or grant access to the private source.

---

<p align="center">
  <sub>Built by <b>Ahmed Etman</b> · <a href="https://3tman.vercel.app">Portfolio</a> · <a href="https://github.com/ahmed3tman">GitHub</a></sub>
</p>
