# Agbenaa Construction Marketplace

A cross-platform construction marketplace owned by Agbenaa Group. Built with Expo / React Native and prepared for Supabase.

## Current foundation
- Black-and-gold marketplace home screen
- Construction category browsing layout
- Featured sample listing cards
- Create-listing screen foundation
- Messages and voice/video calling entry screen
- Expo Router navigation
- Supabase client configuration placeholder

## Run locally
1. Install Node.js 20 or newer.
2. Run `npm install`.
3. Copy `.env.example` to `.env` and add your Supabase project URL and public anon/publishable key.
4. Run `npx expo start`.
5. Open with Expo Go or an Android/iOS simulator.

## Next implementation steps
1. Create database tables, row-level security policies and storage buckets in Supabase.
2. Add authentication and user profiles.
3. Replace sample listings with live database queries and listing creation.
4. Add real-time chat using Supabase Realtime.
5. Integrate a calling provider for voice/video calls; calls are not active in this starter yet.
6. Add moderation, reporting, verification and an admin dashboard.

Never commit service-role keys or private API secrets. Use only a public client key in the mobile app, protected by database policies.
