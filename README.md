# Triangle Events: website and admin portal

A case study of the Arabic and English website I designed and built for Triangle Events, a Saudi events company.

![Triangle Events website in English on desktop and Arabic on a phone](images/triangle-01-cover.jpg)

- **Live site:** [triangle.sa](https://triangle.sa)
- **My role:** UI/UX design and full-stack development
- **Year:** 2026

The code belongs to a client project, so it stays private. This page explains what was built and how.

## What the client needed

Triangle Events needed a website that works equally well in Arabic and English, and a way for its staff to keep it up to date without technical help.

## What I built

**The public site.** The site runs in English and in Arabic, with a full right-to-left layout. Visitors can read about the company's services and events and send an enquiry.

![The About section and the Dream, Create, Celebrate process](images/triangle-04-sections.jpg)

**The admin portal.** Staff sign in to edit the site and read enquiries. Only the owner can disable or remove administrator accounts.

![Admin enquiries screen with sample data](images/triangle-05-admin-design.jpg)

*From the design file, with sample data.*

**The design system.** I designed the desktop, mobile and admin screens in Figma from one shared set of colours, type and components.

## Decisions worth explaining

### Drafts first, then one release

Edits are saved as private drafts. Nothing reaches the public site until someone publishes, and publishing releases the changes together, so visitors never see a half-finished update.

### Two people editing at once

If someone else has changed the same content since you opened it, your save is stopped with a conflict message. Without that check, the second save would silently erase the first.

### Enquiries are saved before any email is sent

Each enquiry is stored in the database first, and the email notification comes after. If the email fails, the enquiry is still there. If a visitor's connection drops and the form is sent again, it matches the original enquiry and does not create a duplicate.

### Arabic is part of the layout, not a translation added later

Both languages share the same pages and components. Each has its own typeface: Montserrat for English and Cairo for Arabic. The navigation, headings and buttons change sides, and the arrows change direction.

![The services section in English and in Arabic, mirrored](images/triangle-02-arabic-english.jpg)

![Three phone screens in English and Arabic](images/triangle-03-phone.jpg)

## Tools

| Area | Used |
| --- | --- |
| Design | Figma |
| Front end | Next.js, TypeScript, Tailwind CSS, next-intl |
| Data and sign-in | Supabase (PostgreSQL and Auth) |
| Testing | Vitest, Testing Library, Playwright, axe |

## Contact

[Essam Alarbashli on LinkedIn](https://www.linkedin.com/in/essam-alarbashli-902b47243) · [More of my work](https://github.com/EssamAlarbashli)
