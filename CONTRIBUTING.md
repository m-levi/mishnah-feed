# Contributing to Mishnah Feed

Thanks for helping out. Bug reports, fixes and new features are all welcome.

## Before you start

- For a small fix, open a pull request directly.
- For a bigger change or a new feature, open an issue first so we can agree on the approach.

## Setup

Follow [Getting started](README.md#getting-started) in the README. You'll need your own Supabase project and Gemini API key. Never commit `.env.local` or any keys.

## Making a change

1. Fork the repo and create a branch from `main`.
2. Make your change. Keep each pull request focused on one thing.
3. Run the checks before you push:

   ```bash
   npm run lint
   npm run typecheck
   npm run build
   ```

4. Open a pull request that explains what changed and why. Add a screenshot for UI changes.

CI runs the same checks on every pull request.

## Good first issues

- Add migrations for the tables listed under [Known gap in the database schema](README.md#known-gap-in-the-database-schema).
- Improve accessibility of the feed and modals.

## Content guidelines

This app is for learning Torah. Changes to prompts or generated content should stay respectful and faithful to the sources.
