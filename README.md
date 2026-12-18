# Yaya's Elite Cleaners

**A full operations platform for a commercial cleaning company in South Florida: a web app for clients and admins, plus native iOS and Android apps for the cleaning team.**

**My role:** Engineering Project Manager, developer and security lead, through [Community Dreams Foundation](https://cdreams.org) (July 2026 to now)

![Yaya's Elite Cleaners home page](images/web-home.jpg)

> [!NOTE]
> The source code is private and owned by Community Dreams Foundation. This repo shows the product and my work on it. All app screenshots use made-up demo data.

## What I did

**Development**
- Built **Yaya Team**, one native app for staff and admins, for both **iOS (SwiftUI)** and **Android (Kotlin, Jetpack Compose)**, on the same backend as the website
- Redesigned the web admin portal: dashboard overview, a compact sidebar, and consistent tables, filters and empty states
- Improved the job and staff pages, and accessibility and readability across the site
- Wrote the project documentation and made walkthrough videos for customers, staff and admins

**Security**
- Role-based access for clients, staff and admins, enforced in the database with Postgres row-level security
- Hid the admin area from everyone else: non-admins get the normal 404 page
- Kept secrets out of the apps: they use only the public Supabase key, stored in files git ignores, and never the service key
- Protected the on-site flow: staff start a visit only with the client's PIN, the apps never log it, and building access codes are stored encrypted
- Staff who haven't finished their training see only Training and Account

**Project management**
- Lead the CDF team on the project and report progress to the business owner and CDF leadership
- Run the weekly team calls, plan the work and track it through to launch

## The product

### Website for clients

<table>
  <tr>
    <td width="50%"><img src="images/web-services.jpg" alt="Services page listing the types of commercial cleaning"></td>
    <td width="50%"><img src="images/web-request.jpg" alt="First step of the six-step cleaning request form"></td>
  </tr>
  <tr>
    <td align="center">Services</td>
    <td align="center">Cleaning request</td>
  </tr>
</table>

- A six-step cleaning request, with no account or payment needed to start
- A chat assistant that gives an instant price estimate
- Private quote links to approve, ask for changes or book a walkthrough
- A client account with upcoming visits, before and after photos, invoices paid through Stripe (card or ACH), service agreements and renewals

### Admin dashboard

Key numbers and alerts, leads, scheduling, messages and broadcasts, issues, staff, training, job postings, pricing rules and an audit log.

### Yaya Team app

Staff accept new jobs and take each visit step by step: on my way, arrived, client PIN, checklist, before and after photos, complete. Admins get a read-only view of the whole day: visits by status, open issues, change requests, new reservations and staff training.

**iOS**

<table>
  <tr>
    <td><img src="images/ios-today.png" width="160" alt="iOS Today screen"></td>
    <td><img src="images/ios-visit.png" width="160" alt="iOS visit screen"></td>
    <td><img src="images/ios-jobs.png" width="160" alt="iOS My Jobs screen"></td>
    <td><img src="images/ios-admin.png" width="160" alt="iOS Admin screen"></td>
    <td><img src="images/ios-visits.png" width="160" alt="iOS list of today's visits"></td>
  </tr>
  <tr>
    <td align="center">Today</td>
    <td align="center">Visit</td>
    <td align="center">My Jobs</td>
    <td align="center">Admin</td>
    <td align="center">Today's visits</td>
  </tr>
</table>

**Android**

<table>
  <tr>
    <td><img src="images/android-today.png" width="160" alt="Android Today screen"></td>
    <td><img src="images/android-visit.png" width="160" alt="Android visit screen"></td>
    <td><img src="images/android-jobs.png" width="160" alt="Android My Jobs screen"></td>
    <td><img src="images/android-schedule.png" width="160" alt="Android weekly schedule"></td>
    <td><img src="images/android-admin.png" width="160" alt="Android Admin screen"></td>
  </tr>
  <tr>
    <td align="center">Today</td>
    <td align="center">Visit</td>
    <td align="center">My Jobs</td>
    <td align="center">Schedule</td>
    <td align="center">Admin</td>
  </tr>
</table>

## Tech stack

| Part | Built with |
| --- | --- |
| Web | React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui |
| iOS | Swift, SwiftUI, supabase-swift (iOS 17+) |
| Android | Kotlin, Jetpack Compose, supabase-kt (Android 8.0+) |
| Backend | Supabase: Auth, Postgres with row-level security, Storage, Edge Functions |
| Payments | Stripe (card and ACH) |

## Status

The website is in pre-launch, and the apps work in demo mode. Next: testing with real accounts, then the App Store and Google Play.

## Contact

Stephen Guzzarlapudi · [GitHub](https://github.com/steve-alex999)
