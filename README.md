# CCTS Todo List
Multi-user todo app. Sign up, log in, create lists, add tasks, tick tasks complete. Each user only sees their own data.
Live: https://chrisnwoks.github.io/ccts-todo-list/

## Stack and hosting
HTML, CSS, JavaScript in one index.html. Supabase for Auth and Postgres database with Row Level Security. Hosted on GitHub Pages.

## Run locally
Download index.html and open it in a browser, or run: python -m http.server
Internet is required because data is stored in Supabase. No build step or API keys to set up, the public anon key is in the file and protected by RLS.

## Known issues
No password reset or edit/delete list yet. Email confirmation is disabled for testing.
