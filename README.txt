CPM FAHAD STORE — SETUP GUIDE
================================

WHAT'S INCLUDED
- index.html: customer-facing storefront
- admin.html: admin login and dashboard
- style.css: black & gold responsive design
- store.js: product display, cart and checkout
- admin.js: admin authentication, product CRUD and order management
- config.js: Supabase and WhatsApp configuration
- supabase_setup.sql: database tables and Row Level Security policies

IMPORTANT
GitHub Pages is static hosting. The Supabase project provides the database and authentication.
Never put a Supabase service_role key in config.js. Use only the Project URL and anon/public key.

STEP 1 — CREATE SUPABASE PROJECT
1. Create a project at https://supabase.com/
2. Open SQL Editor and run all contents of supabase_setup.sql.
3. Open Project Settings > API. Copy Project URL and anon/public key.
4. Paste both into config.js.
5. Replace WHATSAPP_NUMBER with your business WhatsApp number (country code, digits only).

STEP 2 — CREATE ADMIN LOGIN
1. In Supabase, open Authentication > Users and create your admin user with email/password.
2. Copy that user's UUID.
3. In SQL Editor, run the INSERT statement at the bottom of supabase_setup.sql, replacing the placeholder UUID with your actual UUID.
4. Do not share your admin password. Do not promote customer accounts.

STEP 3 — PUBLISH ON GITHUB PAGES
1. Create a new GitHub repository named cpm-fahad-store.
2. Upload all files from this folder to the repository root.
3. Open repository Settings > Pages.
4. Under Build and deployment, choose Deploy from a branch.
5. Select main branch and /(root), then Save.
6. Wait for GitHub Pages to publish. Your site will be available at your GitHub Pages URL.

STEP 4 — USE IT
- Customer store: your GitHub Pages URL
- Admin panel: your GitHub Pages URL/admin.html
- Sign in using the admin email/password created in Supabase.
- Add products in Products > Add Product.
- View and update customer orders in Orders.
- Product image field accepts a public image URL. Use images you own or have permission to use.

CURRENT LIMITATIONS / SECURITY NOTES
- The starter checkout stores the order and opens WhatsApp. It is not an online payment gateway.
- Public order submission is enabled so visitors can place orders. Review each order before fulfilling it.
- Product prices and order contents submitted by a browser are not independently verified by this starter. For real payments, stock control or production-grade order validation, add a server-side Edge Function before accepting payments.
- No real products are preloaded; the storefront shows sample placeholders until you add your own.
- Keep your Supabase project URL and anon key in config.js; never publish a service_role key.
