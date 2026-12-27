# NutriCollab Portal

This folder contains the NutriCollab single-page website as `index.html`.

## Deploying on Cloudflare Pages
1. Upload `index.html` and `README.md` to the root of your GitHub repository.
2. In Cloudflare, create a Pages project connected to that GitHub repository.
3. Choose **None** as the framework preset, leave the build command blank, and use `.` as the build output directory.

## Important setup before using the portal
The supplied source contains placeholder Firebase settings and an empty Gemini API key. Authentication, database features, and Gemini-powered features will not work until properly configured. Do not publish private API keys or rely on client-side role checks for security. Configure Firebase Authentication, Firestore, and secure Firestore rules; move any privileged AI API calls to a server-side function before production use.
