# Waka Healing — Static Site (No Build Needed)

This folder contains a single-file static website (`index.html`) that uses Tailwind via CDN and a tiny JavaScript for JA/EN toggle. You can deploy **without** Node.js or build tools.

## Deploy to Vercel (2 ways)

### Option A: Drag & Drop (easiest)
1. Unzip this folder.
2. Go to https://vercel.com/dashboard
3. Click **Add New… → Project**, then drag the whole folder onto the page (or click **Import** and select this folder).
4. Vercel detects a static site and deploys automatically.
5. Your URL (e.g., `https://yourname.vercel.app`) will be ready in seconds.

### Option B: GitHub
1. Create a new GitHub repository and upload these files.
2. In Vercel: **Add New → Project → Import Git Repository** and select your repo.
3. Click **Deploy**.

## Customize
- Open `index.html` and replace the placeholder `href="#"` with your real links:
  - LINE invite URL
  - X (Twitter) profile URL
  - Booking link (Calendly / Google Form)
- Replace images by adding files to `/images` and swapping the placeholder area.
- Prices and text can be edited inside the `COPY.ja` / `COPY.en` objects.

## Notes
- No contact backend is wired by default. Hook the form to your provider (e.g., Formspree, Google Forms, or custom endpoint) later.
- If you want a React/Next.js version later, we can migrate easily.
