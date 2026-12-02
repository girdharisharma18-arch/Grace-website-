GRACE IMITATION JEWELLERY — Firebase-connected website

IMPORTANT: This ZIP fixes the two architectural problems in the old file:
1) Admin login is Firebase Email/Password authentication. No public sign-up or client-side default PIN. Only the one authorized Firebase UID can enter the admin panel. Password change requires an authenticated admin session.
2) Products/settings are stored in Firestore and product images in Firebase Storage. Visitors on other phones/devices read the same public product catalogue.

BEFORE UPLOADING — one-time Firebase setup is required
A. Firebase project settings
1. Open Firebase Console: https://console.firebase.google.com/
2. Select the existing Grace website project.
3. Project settings (gear) > General > Your apps > Web app. Copy the Firebase config.
4. Open index.html and find `const firebaseConfig`. Replace all PASTE_... values with the exact values from Firebase. Keep the quotes.
   `storageBucket` must exactly match the value shown in Firebase project settings; do not guess it.

B. Create / enable services
1. Authentication > Sign-in method > enable Email/Password.
2. Authentication > Users > Add user. Create the admin email/password yourself.
3. Open that user and copy its UID. It MUST match ADMIN_UID in index.html and the UID in both rules files.
   Current ADMIN_UID in this package is the UID previously supplied: 6z2GLAzWv9RXwDjxhrrIaM36lHy1.
   If Firebase shows a different UID, replace it in index.html, firestore.rules and storage.rules.
4. Do NOT enable public user registration / do not add a sign-up page. Only create the owner/admin user in Firebase console.
5. Firestore Database > Create database (production mode is fine). Then Rules tab: paste firestore.rules and Publish.
6. Storage > Get started / create bucket. Then Rules tab: paste storage.rules and Publish.

C. Upload
1. Upload index.html to the ROOT of the GitHub Pages repository, replacing the old index.html.
2. README and rules files are setup guides; they do not need to be website pages.
3. Wait for GitHub Pages deployment, then open the public website in a private/incognito window.
4. Public visitor should see products added by admin from any device. Admin should log in with Firebase user email/password.

FIRESTORE RULES (also supplied as firestore.rules)
- Public can read products and site settings.
- Public can submit orders, but cannot read or edit orders.
- Only the exact admin UID can add/edit/delete products, read/update orders, and change settings.

STORAGE RULES (also supplied as storage.rules)
- Anyone can view uploaded product/brand images.
- Only the exact admin UID can upload/change/delete files.

SECURITY NOTES
- Do not put admin email/password in HTML, README, GitHub, or public messages.
- The Firebase web config is not a password; security is enforced by Firebase Authentication + Firestore/Storage rules.
- Do not use old demo PIN 1234. This new build has no demo PIN.
- A password change is performed only after admin login. If Firebase reports “requires-recent-login”, sign out and sign in again, then retry.
- If anyone else already knows the old website's local PIN, this new version does not use it.
- Orders submitted publicly are readable only by the admin. Public users cannot list or read other customers' orders.
- Product image uploads use Firebase Storage. The Firebase project must have Storage enabled and rules published.

TROUBLESHOOTING
- “Firebase: Error (auth/invalid-api-key)” = wrong/missing web config.
- “Missing or insufficient permissions” = rules not published or ADMIN_UID mismatch.
- Images fail to upload = Storage bucket not created, storageBucket config wrong, or Storage rules not published.
- Admin login fails = email/password user must exist in Firebase Authentication; verify exact UID matches ADMIN_UID.
