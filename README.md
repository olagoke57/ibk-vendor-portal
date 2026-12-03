# IBK Construction — Vendor Portal

A standalone web app for IBK's outside vendors. It has two kinds of accounts:

- **Subcontractors and suppliers** create a login, complete onboarding (company info, contacts, insurance, safety, W-9), bid on IBK projects, and sign awarded subcontracts. Each subcontract has a **schedule of values**, and either side can propose **change orders**. Subs bill each period with a **pay application** against the schedule-of-values lines, with retainage, lien waivers and payment terms.
- **Estimating and takeoff vendors** create a login and complete their own onboarding: an IRS tax form (U.S. estimators upload a W-9; estimators outside the U.S. must upload a signed W-8BEN or W-8BEN-E and its signing date, with links to the current IRS forms), the approved software they use (On Center, Buzzbid and others IBK lists), hourly rate, and a confidentiality agreement. IBK sends approved estimators **estimating requests** with the construction documents. The estimator accepts or declines, delivers takeoff files through the portal, and **bills hours** online.

IBK admins review applications, post projects, award bids, issue contracts and change orders, send estimating requests, and approve invoices and mark them paid. Everyone gets email notifications at each step.

- **App:** Next.js 15 (hosted on Vercel)
- **Logins, database and file storage:** Supabase (Postgres with row-level security, private file bucket)
- **Email notifications:** Resend (optional)

Plan on about an hour to set it up the first time. The free tiers of Vercel, Supabase and Resend are enough to start.

---

## 1. Create the Supabase project (database, logins, files)

1. Sign up at **supabase.com** and create a new project, e.g. `ibk-portal`. Pick the US East region and save the database password somewhere safe.
2. Open **SQL Editor → New query**, paste in the whole of [`supabase/schema.sql`](supabase/schema.sql) and click **Run**. This creates the tables, the security rules, the private `documents` file bucket and the starter portal text.
   - **Already set up the earlier version?** Run the same file again. It upgrades the database in place: existing contracts get a one-line schedule of values for their full amount, and nothing is deleted.
   - The admin list at the top of that file already includes `oolagbegi@ibkconstruction.com` and `estimating@ibkconstruction.com`. Edit it before running if you want other admins.
3. Under **Authentication → Sign In / Providers → Email**, make sure **Confirm email** is **on**. Admin rights only apply after an admin email is confirmed.
4. Under **Authentication → URL Configuration**:
   - **Site URL:** `https://portal.ibkconstruction.com`
   - **Redirect URLs:** add `https://portal.ibkconstruction.com/**` (plus your `*.vercel.app` address while you test).
5. Under **Project Settings → API**, copy the **Project URL**, the **anon public** key and the **service_role** key for step 3.

## 2. Set up email (recommended)

Supabase's built-in email only sends a few messages per hour, which isn't enough for sign-up confirmations and password resets in real use.

1. Sign up at **resend.com**, add the domain `ibkconstruction.com` and add the DNS records it shows you (your IT person or web host can do this).
2. Create an API key.
3. In Supabase, go to **Authentication → Emails → SMTP Settings**, turn on custom SMTP and enter Resend's SMTP details (host `smtp.resend.com`, port `465`, user `resend`, password = your API key, sender `portal@ibkconstruction.com`).
4. Use the same API key for `RESEND_API_KEY` below. The portal uses it to email admins about new applications, bids, signed contracts and invoices, and to email subs about approvals, awards, new projects in their trade, and invoice status.

## 3. Deploy the app on Vercel

1. Put this folder in a GitHub repository (private is fine).
2. Sign up at **vercel.com** with GitHub, click **Add New → Project** and import the repository. The framework is detected as Next.js automatically.
3. Under **Environment Variables**, add the values from [`.env.example`](.env.example):

   | Name | Value |
   |---|---|
   | `NEXT_PUBLIC_SUPABASE_URL` | Supabase Project URL |
   | `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase anon public key |
   | `SUPABASE_SERVICE_ROLE_KEY` | Supabase service_role key (keep secret) |
   | `NEXT_PUBLIC_SITE_URL` | `https://portal.ibkconstruction.com` |
   | `RESEND_API_KEY` | Resend API key (leave blank to turn email off) |
   | `EMAIL_FROM` | `IBK Construction <portal@ibkconstruction.com>` |

4. Click **Deploy**. Test it at the `*.vercel.app` address it gives you.

## 4. Put it on IBK's website

The portal runs on its own address, `portal.ibkconstruction.com`, and your main website links to it.

1. In Vercel, open the project → **Settings → Domains** → add `portal.ibkconstruction.com`.
2. Vercel shows one DNS record, usually a `CNAME` pointing `portal` to `cname.vercel-dns.com`. Add it wherever `ibkconstruction.com`'s DNS is managed (GoDaddy, Wix, Squarespace, Cloudflare, etc.). It takes effect within minutes to a few hours, and Vercel adds the HTTPS certificate automatically.
3. Add a link or button on your website. Point a menu item such as **Subcontractors** or **Vendor Portal** at `https://portal.ibkconstruction.com`, or paste the ready-made button from [`website-button.html`](website-button.html) into an HTML/embed block.
4. For estimators, link to `https://portal.ibkconstruction.com/signup?type=estimator`. That opens the estimator sign-up, and they land on the estimator onboarding after confirming their email. The ready-made button includes this link. Anyone can also choose the account type when they add their company.

The portal deliberately can't be embedded in an iframe on another page. Iframes break logins in most browsers and open the door to click-jacking, so link to it instead.

## 5. First login

1. Go to `https://portal.ibkconstruction.com/signup` and create an account with `oolagbegi@ibkconstruction.com`, then click the confirmation email. You'll land in the **Admin** view.
2. Go to **Portal settings** and review the intro text, requirements, contact info and the **approved estimating software** list (it starts with On Center On-Screen Takeoff, On Center Quick Bid and Buzzbid). Add other IBK staff as admins there too.
3. Post a project, then sign up with a personal email in a private browser window to walk through the subcontractor side end to end. Repeat with another email using the estimator sign-up link.

## How the main workflows run

**Subcontract → schedule of values → change orders → pay applications**
1. On **Bids → Award**, enter the schedule of values (one line per scope), retainage and payment terms. The contract value is the SOV total. You can still edit the SOV until the sub signs.
2. Once signed, the SOV is locked. Changes go through **change orders**:
   - A sub can request one, and IBK approves or rejects it.
   - IBK can issue one, and the sub accepts (typing their name) or rejects it.
   - IBK can also record a change order that was already agreed.
   - An approved change order becomes a new SOV line, and credits work the same way.
3. The sub bills each period on a **pay application**: dollars completed this period on each SOV line. The portal shows previous billing, % complete and balance to finish. No line can be billed past its scheduled value. Retainage and net due are calculated automatically, and a Georgia lien waiver is required.
4. Approving an invoice starts the payment-terms clock (for example, Net 30 means due 30 days after approval). **Invoices** shows what's due and what's past due. Mark each one paid when accounting releases payment.

**Estimating requests**
1. On **Estimating requests → Send a request**, choose an approved estimator. Then pick the project or type its name, describe the scope, and share the drawings as a link, uploads, or both. Set the hourly rate (it defaults to the estimator's rate), an hours budget and payment terms.
2. The estimator accepts or declines (with a reason). Once accepted, they upload deliverables (PDF, Excel, Word or ZIP, up to 50 MB each) and bill hours. The amount is hours × the request's rate, and they can't change the rate.
3. You mark the request complete or send it back for revisions. Hours billed past the budget are flagged.
4. **Estimators** shows which tax form each estimator has on file. A W-8 stays valid through December 31 of the third year after it was signed. The list shows each W-8's expiration date and highlights it in the 60 days before it expires and once it has.

**Payments.** The portal tracks approval and payment status and emails vendors at each step. Money itself moves outside the portal through accounting's normal process, and you mark the invoice paid. The portal never collects bank account numbers.

---

## How the security works

The rules live in the database itself, so they hold even if someone bypasses the website:

- Each vendor sees only their own company, bids, contracts, change orders, estimating requests, invoices and files.
- Vendors can't approve themselves, switch account type, change a contract's terms or schedule of values, approve their own change order, change an estimating request's rate, set an invoice's status, edit an invoice after submitting it (unless IBK returns it) or change a bid once it's decided.
- Retainage, net due, pay-application totals and estimator invoice amounts are always calculated by the database. No schedule-of-values line can be billed past its value.
- Estimators can't bid on projects, and estimating requests can only go to approved estimators.
- Files are stored privately and opened through short-lived links, checked against the same rules.
- Admin rights require an email on the admin list **and** a confirmed address.
- The portal never asks for bank account numbers.

## Testing the database rules (for a developer)

`supabase/tests/` holds a stand-in for Supabase's auth and storage schemas plus a script that exercises every rule above with sample accounts. To run it against a scratch Postgres 15+ database: load `supabase-stub.sql`, then `schema.sql`, then `rules-test.sql`. Each check prints what it expects next to what happened.

## Running it locally (for a developer)

```bash
cp .env.example .env.local   # fill in the Supabase values
npm install
npm run dev                  # http://localhost:3000
```
