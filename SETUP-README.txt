BACA APP - REPAIRED WEBSITE FILES

WHAT WAS FIXED
- Added a visible Forgot password link to login.html.
- Added Supabase password sign-in and password reset flow.
- Rebuilt update-password.html (the previous correctly named file was empty).
- Added one shared configuration file: supabase-config.js.
- Removed malformed duplicate files: Index. html, Menu, supports.html and update-password.html.
- Added working menu links to existing app pages and removed menu links to pages that do not exist.
- Updated support email address to bacamizaprojects@gmail.com.
- Clarified that notifications remain demo/local only and are not sent.

IMPORTANT CONFIGURATION BEFORE USE
1. Open supabase-config.js.
2. Replace PASTE_YOUR_SUPABASE_PROJECT_URL with your Supabase Project URL.
3. Replace PASTE_YOUR_SUPABASE_PUBLISHABLE_KEY with your Supabase Publishable key (or legacy anon public key).
4. In Supabase Dashboard > Authentication > URL Configuration, add your live GitHub Pages site as a Site URL / allowed redirect URL. Add:
   https://kigg1986.github.io/Baca-app-/update-password.html
5. Ensure email/password sign-in is enabled in Supabase Authentication.
6. Test using a real registered test account.

SECURITY / LIMITATIONS
- Never put a Supabase service_role or secret key in these public files.
- This is not a production payment system. Existing payment and payout pages are demo interfaces; no real money is collected or transferred.
- Notifications are still browser-local demo records. Sending email/SMS needs a secure backend/provider integration.
- The login page currently routes a successful login to menu.html; role-based permissions and protected pages still need server-side implementation.
