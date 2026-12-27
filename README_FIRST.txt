NUTRICOLLAB — REBUILT STARTER PACKAGE

This package contains a clean replacement website and Firestore security rules for the existing Firebase project.

FILES
- index.html: complete web app (Firebase Email/Password authentication, verified-email requirement, member approval, role assignment, case studies, groups and shared ADIME workspace).
- firestore.rules: security rules. The administrator is recognised only when Firebase Authentication confirms the verified owner email josephmomanyi2005@gmail.com. Users cannot grant themselves admin or approve themselves.

IMPORTANT BEFORE DEPLOYMENT
1. This app is configured for the existing Firebase project nutricollab-8ca1e and the existing Firestore path artifacts/nutricollab-portal-v1/public/data.
2. In Firebase Console > Authentication > Sign-in method, ensure Email/Password is enabled.
3. In Firebase Console > Authentication > Settings > Authorized domains, ensure nutricollabo.pages.dev is listed.
4. In Firebase Console > Firestore Database > Rules, replace the current rules with the contents of firestore.rules and click Publish.
5. In GitHub repository josephmomanyi2005-rgb/nutricollabo, replace the root index.html with this package's index.html. Do not upload it into a subfolder. Commit the change.
6. Wait for Cloudflare Pages to finish deploying, then open https://nutricollabo.pages.dev and hard-refresh (Ctrl+Shift+R).
7. Sign in as josephmomanyi2005@gmail.com. Firebase requires that this email be verified. If not verified, use Firebase Authentication or the verification email sent during registration.

OWNER BOOTSTRAP
- The owner role is derived from the verified Firebase Authentication email token, not from a Firestore profile field.
- The owner does not need to manually set role=admin in Firestore.
- Other users register as students and remain pending until approved in Developer Admin.
- Admin may assign student, classrep, or lecturer roles and approve/suspend users.

CURRENT APP FUNCTIONS
- Authentication and password reset
- Email verification gate
- Pending approval screen
- Admin user list, approval/suspension and role assignment
- Publish clinical case studies (admin/lecturer)
- Create groups (admin/class representative/lecturer)
- Shared ADIME editor (group members and privileged roles)

NOTES
- Firebase web API keys are public configuration identifiers; access control is enforced by Firestore rules. Never put service-account private keys or Admin SDK credentials in this website.
- This is a functional first rebuilt release, not a claim that every future feature (file attachments, lecturer grading, notifications, audit log, AI features) is already implemented.
- Use synthetic/de-identified case data only. Do not store identifiable patient information.
