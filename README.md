# Jirani Dating 💘

**Location-based online dating for Kenya**

Find and connect with people nearby in your county, town, or neighborhood (jirani means neighbor).

## Core Idea
Users create profiles → share location → see nearby matches → swipe/like → match & chat.

### Features
- User profiles with photos, bio, age, interests, tribe, religion, lifestyle
- GPS/location-based matching (nearby users)
- Filters: County (Nairobi, Mombasa, Kisumu, Kiambu...), distance, age, interests
- Swipe, like, match, chat
- Safety reports
- Localized: Sheng vibes, M-Pesa for premium (future)

## Current Status
Frontend prototype with mock Kenyan profiles and interactive swipe UI. Deployed on Netlify.

## Tech Stack (recommended for full version)
- **Frontend**: React / Next.js or this static version
- **Backend**: Supabase (Auth, Postgres, Realtime, Storage) - excellent free tier
- **Location**: Browser Geolocation API + distance calculation (Haversine)
- **Hosting**: Netlify
- **Payments**: M-Pesa Daraja API for premium

## Live Demo
Will be at: https://jirani-dating.netlify.app (after linking)

## Next Steps to Make it Real
1. Link this repo to Netlify for continuous deploys
2. Create free Supabase project
3. Add authentication & real profiles
4. Implement real-time chat and matching
5. Add photo uploads and safety features

Built for Kenyans who want to meet people close to home. Karibu! 🇰🇪
