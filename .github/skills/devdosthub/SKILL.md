---
name: devdosthub-project
description: "Use when working on the DevDostHub full-stack monorepo: Flutter mobile app, Express/Mongoose backend, React admin dashboard, AWS Lambda deployment, RSVP flows, auth, and AI assistant features."
---

# DevDostHub Project Skill

## Scope
Use this skill for any task in the DevDostHub repository. The codebase contains:
- `server.js`, `routes/`, `models/`, `middleware/`, `config/` for the Node.js backend
- `client/` for the React admin dashboard
- `mobile/` for the Flutter app
- `serverless.yml` for AWS Lambda deployment

## Core Rules
- Keep branding as DevDostHub across the stack.
- Preserve public API routes unless a change is explicitly requested: `/api/users`, `/api/events`, `/api/rsvps`, `/api/ai`.
- Do not remove session persistence in the Flutter app; login must survive app restarts.
- Keep RSVP state consistent across home, event detail, and my events screens.
- AI responses should stay plain text and avoid markdown clutter in the mobile UI.
- Prefer minimal, targeted changes that fix the root cause.

## Backend Conventions
- Backend is Node.js + Express + Mongoose.
- Use async Mongoose hooks; do not add callback-style `next` handling to modern async hooks.
- JWT auth lives in `middleware/auth.js`.
- MongoDB connection is handled by `config/db.js`.
- AI assistant is served from `routes/aiRoutes.js` and deployed through Serverless Framework.

## Flutter Conventions
- Main entry point is `mobile/lib/main.dart`.
- Session persistence uses `shared_preferences` through `ApiService`.
- API calls go through `mobile/lib/services/api_service.dart`.
- The app icon is generated from `mobile/assets/icon/app_icon.png` via `flutter_launcher_icons`.
- Validate mobile changes with `flutter analyze` before rebuilding an APK.

## React Admin Conventions
- Admin app lives in `client/` and uses Vite.
- Preserve JWT login behavior in local storage.
- Build and lint from the `client/` directory.
- Keep the dashboard, event management, user management, and RSVP overview flows aligned with backend APIs.

## Common Commands
- Backend dev: `npm run dev` from the repo root.
- Backend deploy: `npx serverless deploy` from the repo root.
- React dev: `cd client && npm run dev`.
- React build: `cd client && npm run build`.
- React lint: `cd client && npm run lint`.
- Flutter analyze: `cd mobile && flutter analyze`.
- Flutter APK build: `cd mobile && flutter build apk --release`.
- Flutter icon generation: `cd mobile && dart run flutter_launcher_icons`.

## Change Checklist
- Update related UI state when changing login, RSVP, or profile behavior.
- Verify API errors are surfaced with a useful user message.
- Keep Android manifest and package identifiers in sync.
- Rebuild and verify after any mobile or backend change that affects runtime behavior.
- Prefer existing stack dependencies before introducing new ones.
