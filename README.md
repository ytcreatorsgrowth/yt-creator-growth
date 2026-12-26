# YT Creator Growth — First Working Beta

## What works in this beta
- Creator profile creation/editing
- Creator directory with search and niche filter
- Video feedback requests and feedback entries
- Collaboration idea board
- Starter YouTube learning resources
- Responsive mobile-first layout and PWA manifest/service worker

## Important limitation
This is a **single-browser demo beta**. Data is saved in the visitor's browser using localStorage. It does not yet provide shared accounts, cloud sync, secure authentication, server-side moderation, email verification or multi-user messaging. Different visitors/devices will not see each other's registrations or posts. Do not use this version to collect real personal data or present it as a live multi-user platform.

## Run locally
Open `index.html` in a browser. Some PWA features require HTTPS or localhost.

## Publish a public demo for testing
1. Create a GitHub repository.
2. Upload all files from this folder to the repository root.
3. Open Settings → Pages.
4. Choose deploy from branch, select `main` and `/ (root)`, then save.
5. Open the published HTTPS URL and test on mobile.

## Next step for a true public beta
Connect a shared backend such as Firebase or Supabase:
- Authentication with email verification
- Database collections/tables for profiles, videos, feedback, collaboration posts and reports
- Row-level/security rules so users can edit only their own data
- Admin/moderator roles
- Abuse reporting, blocking, rate limits, deletion/export and privacy notice
- Server-side validation and URL checks

Do not place private service-role keys or admin credentials in front-end code.

## Community and YouTube policy
The platform is for learning, genuine feedback and original collaborations. Never coordinate or incentivize subscriptions, views, watch time, likes or comments. Watching and subscribing must remain voluntary. Review YouTube's current Fake engagement and YPP policies before launch.
