BALAI FIORELLA — MULTI-DEVICE BOOKING PLATFORM
CONFIGURED DEFAULTS
- Administrator email: balaifiorella@gmail.com
- Nightly rate: PHP 3,500 (fixed fee defaults to PHP 0)
- Guest-facing booking website + mobile-friendly administrator dashboard

INCLUDED
- Public direct-booking website for the 2-bedroom Azure Urban Resort Residences unit.
- Supabase shared database, live confirmed-date calendar and admin authentication.
- Server-side booking creation, booking reference, pricing snapshot, and database constraint preventing overlapping confirmed stays.
- Admin reservation management, payment status, reservation status, CSV export.
- Private guest ID storage (JPEG/PNG/PDF up to 5 MB) with admin-only access.

SETUP — COMPLETE THESE STEPS IN ORDER
1. Create a Supabase project at https://supabase.com/ and save its database/project credentials securely.
2. In Supabase, open SQL Editor, paste the entire contents of setup.sql, and run it. This creates the tables, booking functions, security policies, and private guest-ID bucket.
3. In Supabase Authentication > Users, create a user with this exact email: balaifiorella@gmail.com. Set a strong password and store it securely. Do not send the password to guests.
4. After creating that Auth user, run this SQL in the SQL Editor to authorize the account as the site administrator:

   insert into public.admin_users(user_id)
   select id from auth.users where email='balaifiorella@gmail.com'
   on conflict do nothing;

5. The supplied index.html has already been connected to the Supabase project URL and anon/public key you provided. These are browser-facing public settings. NEVER put the service_role or secret key in the website.
6. Confirm the nightly rate is PHP 3,500. The SQL seed and website default already use 3500. After deployment, sign in to the admin dashboard and check Rates & payment. Add your real payment instructions before accepting bookings.
7. Publish the files using GitHub Pages: create a GitHub repository, upload index.html (and keep a copy of setup.sql and this README for reference), then open Settings > Pages > Deploy from a branch > main > /(root) > Save. Wait for the published URL.
8. Open the public URL on a phone and computer. Submit a test booking, confirm it appears in the dashboard, test admin status/payment updates, and verify that confirmed dates show as unavailable. Delete the test booking afterward.

IMPORTANT BEFORE LAUNCH
- This package now contains your Supabase Project URL and anon/public key, plus the administrator email and PHP 3,500 default rate. The database SQL has NOT been run, the administrator Auth user has NOT been created/authorized, and the website has NOT been published. No changes have been made inside your Supabase or GitHub accounts.
- Pending requests do not block dates. The admin must review the details/payment and manually confirm reservations. The booking request screen shows a reference; this is not automatic approval.
- WhatsApp opens a prepared inquiry to 09156523041. This starter does not send automatic email/SMS and does not process payments.
- Replace sample photos with actual property photos. Confirm guest capacity, fees, check-in/check-out times, amenities, house rules, and cancellation policy.
- Guest IDs are stored in a private bucket. Only authorized admins can create signed viewing links. Collect only documents required for property clearance, obtain guest consent, and define a retention/deletion policy.
- Keep the Supabase service_role key private. Security depends on the supplied RLS policies and correct Supabase configuration.
