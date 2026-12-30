# Crevia

A clean, lightweight blogging and creative journal platform built for creators and developers — designed with a calm mint palette, dark mode, and mobile-first usability.

**Official Blog:** https://prod-dev51.github.io/crevia/

Created by **Gae-jak**.

---

## Features

- **Post Management (Admin)**
  - Create, edit, and delete posts directly from the browser
  - Up to **5 images** per post plus **1 video** attachment (separate limits)
  - Direct **MP4 / WEBM** video upload (up to **20MB**) with real-time progress bar, preview, cancel, replace, and remove controls
  - Automatic cleanup of orphaned media files from storage on replace or delete
- **Media Playback**
  - Inline video player with play/pause, volume, seek bar, and fullscreen support
  - No autoplay and lazy loading (`preload="none"`) to keep data usage low
- **Flexible Browsing**
  - Switch between **List**, **Feed**, and **Album** views
  - Categories, search, likes, saved posts (bookmarks), and comments
  - Light and dark mode themes responsive across mobile and desktop
- **Admin-Only Visitor Analytics**
  - Daily and cumulative visitor counts, daily/monthly trends, per-post views, country breakdown, referrers, and top posts
  - Deduplicated refresh handling and an option to exclude the admin's own device

---

## Tech Stack

- **Frontend:** Vanilla HTML, CSS, and JavaScript (single-page static app)
- **Hosting:** GitHub Pages
- **Backend & Storage:** Supabase (Authentication, PostgreSQL Database with Row Level Security, Storage, Edge Functions)

---

## Notes on Security

- Write, edit, delete, and analytics endpoints are restricted to the authenticated administrator via Supabase Auth and Row Level Security (RLS).
- Server-side file type and size limits are enforced on storage buckets.
- No API keys, tokens, passwords, or private credentials are stored in this README.

---

## Links

- **Live Blog:** https://prod-dev51.github.io/crevia/
- **Repository:** https://github.com/prod-dev51/crevia
