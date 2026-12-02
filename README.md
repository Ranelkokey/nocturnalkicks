# NOCTURNAL on Supabase

Real database, real login, real verification emails, and a REST API, all from one free Supabase project. The design is the same store you've been building.

## What Supabase now handles
- **Products and stock per size:** saved online, the same for every visitor.
- **Orders:** saved online. Customers order through a secure function that checks stock, lowers it and works out the total on the server.
- **Login:** Supabase Auth. Create account sends a verification link to the customer's Gmail. "Continue with Google" is real.
- **Admin:** the owner role is stored in the database. Only admins can change products, stock, orders and photos (Row Level Security).
- **Product photos:** uploaded in the admin page, stored in Supabase Storage (public URLs).

## Setup status
Steps 1 to 3 are already done for your project **NOCTURNAL**: the database, starting shoes and `js/config.js` are set up. Continue from step 4.

## Setup steps (for reference)
1. Create a project at https://supabase.com (New project). Wait until it finishes starting.
2. **SQL Editor > New query:** paste all of `supabase/schema.sql`, click **Run**. Then do the same with `supabase/seed.sql`.
3. **Project Settings > API:** copy the **Project URL** and the **anon public** key into `js/config.js`. Never use the `service_role` key in this site.
4. **Authentication > Providers > Email:** keep it enabled and keep **Confirm email** ON (this sends the verification email).
5. **Authentication > URL Configuration:** set **Site URL** to your Netlify address, and under **Redirect URLs** add that address too (and `http://127.0.0.1:5500` if you test with Live Server).
6. **Google sign-in (optional):** Authentication > Providers > Google. In Google Cloud Console create an OAuth client (type Web), add `https://YOUR-PROJECT-REF.supabase.co/auth/v1/callback` as an authorized redirect URI, then paste the client ID and secret into Supabase.
7. **Deploy:** drag this folder (or its ZIP) onto https://app.netlify.com/drop.
8. **Make yourself the owner:** open your site, **Create account** with your email, click the verification link, then in the SQL Editor run:
   `update public.profiles set role = 'admin' where email = 'YOUR_EMAIL@gmail.com';`
   Log out and back in. The **Admin** link appears in the menu. The faded dot in the bottom-right corner takes you to the login page.

## Good to know
- **The anon key in `js/config.js` is meant to be public.** Your data is protected by the security rules in `schema.sql`, not by hiding the key.
- Supabase's built-in email sender is limited to a few emails per hour. For real customers, add your own email service under **Authentication > SMTP Settings** (for example Resend or Brevo).
- Email verification links are best opened in the same browser the customer signed up in.
- Product photos you uploaded to the old demo won't carry over. Re-upload them in the admin page. The four embedded photos (Jordan 1 Low, Fragment, 3 and 4) are still built in.
- The cart is still kept in each visitor's browser until they check out, which is normal.
- `API.md` lists the REST endpoints Supabase created from your tables.

## Brand slider
The moving banner at the top of the shop shows one slide per brand. In the admin page, open **Brand slider** to change each slide's title, small text and photo, or hide a slide.

## Light and dark mode
Open **Settings** in the menu to choose Light mode, Dark mode or Match my device. The choice is remembered in that browser.

## Files
- `js/config.js`: your Supabase URL and anon key.
- `js/supabase.js`: the client, login state and error messages.
- `js/api.js`: every call to your database and the order function.
- `supabase/schema.sql`, `supabase/seed.sql`: the database.
