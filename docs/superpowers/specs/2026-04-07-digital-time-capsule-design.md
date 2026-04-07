# Digital Time Capsule - Design Specification

## 1. Product Overview
Digital Time Capsule is a web application that allows users to write messages to their future selves (including text, photos, videos, and documents) and unlock them after a specified period. The product provides a secure, emotional, and reflective experience with a deep focus on preserving memories.

## 2. Technical Architecture & Stack
In order to maintain a scalable, zero-cost (free-tier) infrastructure, the following stack will be used:
* **Frontend/Backend:** Next.js (App Router + API routes). Good for SEO, simple API route creation, and server-side rendering.
* **Hosting:** Vercel (free tier for seamless Next.js deployment and serverless functions).
* **Styling:** TailwindCSS with shadcn/ui.
* **Database & File Storage:** Supabase (PostgreSQL & Supabase Storage). Generous free tiers.
* **Authentication:** Supabase Auth (Email / Password strategy).
* **Background Jobs:** Vercel Cron Jobs (invokes a secure API route daily to unlock capsules).
* **Email Notifications:** Resend API (3,000 emails/month free).

## 3. UI/UX & Layout Direction
The application will utilize a **Modern App (Mobile-First)** design paradigm:
* The layout focuses on feeling intimate, current, and accessible on all devices.
* **Navigation:** A prominent bottom navigation bar (or a central Floating Action Button) for the primary action: **"Create Capsule"**.
* **Dashboard Structure:**
  * **Upcoming Tab:** Displays locked capsules showing only the title, a visual countdown, and a "Delete" button. The payload features (message, attachments) are completely hidden.
  * **Unlocked Tab:** Displays capsules that have crossed their unlock date threshold and are ready to be read.

## 4. Data Model
* **User Table:**
  * `id` (UUID, Primary Key)
  * `email` (String)
  * `created_at` (Timestamp)
  *(Note: Password hashes and salts are managed securely and internally by Supabase Auth).*
* **Capsule Table:**
  * `id` (UUID, Primary Key)
  * `user_id` (UUID, Foreign Key)
  * `title` (String)
  * `message` (Text)
  * `unlock_date` (Timestamp)
  * `is_unlocked` (Boolean, default: false)
  * `created_at` (Timestamp)
* **Attachment Table:**
  * `id` (UUID, Primary Key)
  * `capsule_id` (UUID, Foreign Key)
  * `file_url` (String)
  * `type` (String/Enum: image, video, document)

## 5. User Flows
### Creating a Capsule
1. User logs in.
2. User taps the Floating Action Button ("+").
3. User fills in a title, writes a detailed message, attaches optional media.
4. User selects a future unlock date.
5. The form generates records in Supabase (saving the metadata to DB, and any files to Supabase Storage).

### Managing the Wait
1. User sees their dashboard with a prominent "Upcoming" section.
2. They see the countdowns. If a user directly visits the unique URL of a capsule before its time, the server explicitly denies rendering the message content and returns a "Capsule is travelling..." state.
3. If they change their mind, they can delete the capsule while it is pending.

### The Unlock Event
1. Every day at 00:00 UTC, the Vercel Cron Job triggers a Next.js API route.
2. The route queries Supabase for all capsules where `unlock_date` is today or earlier AND `is_unlocked` is false.
3. The server updates `is_unlocked = true` for these records.
4. The server iteratively invokes the Resend API to send an email: *"Subject: Your Time Capsule Just Opened"* with a magic link to the specific capsule.
5. User clicks the link, authenticates if their session expired, and views their past message alongside their media.
