# Hi, I'm William Gray

Recent Penn State graduate (B.S. Enterprise Technology Integration)
Interested in Software Development / IT / Data

**Featured case studies:** [tep.org Website Rebuild](#1-teporg-website-rebuild) · [Peazy CRM](#2-peazy-crm-for-recurring-service-businesses) · [Other Projects](#other-projects)

## Skills
- **Languages & data:** JavaScript, TypeScript, Java, Python, HTML/CSS, SQL (PostgreSQL, MySQL)
- **Frameworks & tools:** Astro, Next.js, React, Prisma, Docker, Supabase, Git/GitHub, Netlify
- **AI-assisted development:** Claude Code, ChatGPT
- **Professional:** Leadership, Problem Solving, Client Acquisition, Communication, Project Management

---

## 1. tep.org Website Rebuild

**Live site:** [tep.org](https://tep.org) · **Role:** Sole developer · **Status:** Live since September 2026

### Problem and users
Before I took on this project, there had not been any major updates to [tep.org](https://tep.org) since 2019, and it made for a poor user experience. My rebuild was driven by the changes requested by a website committee formed by the board of directors, and implemented using my knowledge of human-centered design. Staff also had trouble making updates to the old website, and edits would often break the page's formatting.

Throughout the project I completed **20 of 20 pre-launch requirements**, and so far **1 of 2 post-launch requirements**, while still actively updating and maintaining the website.

### My contribution
I was the sole web developer for this rebuild; members of the website committee assisted with page content. I rebuilt the website's entire navigation layout, home page, staff and council pages, and several other migrated pages. I used Claude Code to build new pages such as the article hub, which houses articles written by brothers about the national fraternity and local chapters. I connected the donation pages to the fraternity's Stripe account, connected each form to Netlify's native form handling so it is forwarded to the right staff member based on the type of form submitted, and connected the website to a CMS so staff can update frequently changing pages such as newsletters, staff updates, and articles.

### Design and technology
| Layer | Tool | Why I chose it |
|---|---|---|
| Framework | Astro 7, CSS, JavaScript | Fast-loading static pages; articles are Markdown files rendered through one layout page, so each gets its own page |
| Hosting & forms | Netlify | Familiar, low-cost, and has built-in form handling |
| Version control | GitHub | Source of truth; pushes trigger Netlify deploys |
| CMS | Pages CMS | Connects directly to the GitHub repository, so staff can edit content without touching code |
| Payments | Stripe | Online donations |
| Images | Flickr API | The fraternity already had a Flickr account, and the developer tools make API setup easy |
| Video | Vimeo | Embedded videos |
| Map | Leaflet | Open source, with no API billing |
| AI assistance | Claude Code, ChatGPT | The best model for the job switched between the two; most of the project was completed with Claude's Opus model in Claude Code, which I was most familiar with |

**Workflow.** At the start of the project I was given a packet of 22 updates, additions, and architectural changes the fraternity wanted. I turned those into a roadmap with four parts: layout changes & page creation, content addition/migration & page updates, styling changes, and post-launch changes. I met weekly with the website committee to review what I had finished since the last meeting, what I planned to finish before the next one, and whether they wanted anything reprioritized.

I designed each page with paper-and-pencil mockups first, then used AI to code the page I designed. For more complex pages, I followed a set process: define the task, draft a prompt for the AI model, set parameters that prevent the model from changing files it doesn't need or pushing updates without permission, audit the prompt before running it, run the model, then review the result and push only if clean.

**Key workflows.** The site is built around three workflows:
- **Form submission:** a user selects and submits a form, Netlify sorts it by form type, and it is delivered to the right staff member's email.
- **Donations:** a user goes to tep.org/donate, enters payment information, and submits; Stripe processes the payment and sends the donor an automated thank-you email.
- **CMS updates:** a staff member logs into Pages CMS, edits an article, newsletter, or staff page in a content branch, checks the change on a Netlify test site, and then the content branch is merged into the main branch on GitHub to publish it.

### Evidence

<p align="center">
  <img src="images/tep-mockup-hand-drawn.jpg" width="420" alt="Hand-drawn mockup of the new tep.org homepage">
  <br><em>Figure 1: Initial hand-drawn mockup</em>
</p>

<p align="center">
  <img src="images/tep-homepage-final.jpg" width="720" alt="Final tep.org homepage">
  <br><em>Figure 2: Final home page of tep.org</em>
</p>


**Roadmap: sprint tasks and completion**

**Sprint A: Structural/Layout Changes & Page Creation (10/10)**
- Add dual nav bar: top (navigates externally) and bottom (navigates internally)

- Create test mockups for new layout

- Create an article hub

- Add Shop to top nav bar

- Change Refer A Brother to a one-page submission

- Regroup nav headers into user-focused sections (Parent vs. Alumni vs. Student resources)

- Add an article section for announcements on the home page

- Add "Why Join a Fraternity"

- Add "Why Join TEΦ" pages

- Add Actives pages

**Sprint B: Content Addition and Page Updates (6/6)**
- Convert Mission Statement to include a mission and a vision

- Prominent Alumni page

- Update Health & Safety

- Add images to the home page

- Add an interactive map for chapter locations

- Migrate content from old website

**Sprint C: Styling Finishes (5/5)**
- Update tagline

- Add light and dark mode

- Break down the About section into more sections

- Convert contact information to on-page text rather than just an email hyperlink

- Change branding/crest depending on which page is loaded

**Sprint D: Post-Launch (1/2)**
- Create a CMS for easy updating (complete)

- Create a login page so certain pages are accessible only to verified brothers (*incomplete feature*)



*The production code belongs to the organization, so it isn't published here.*

### Results and reflection
The new design was received very positively by nearly all undergraduate members, who found it intuitive with almost no learning curve. However, there was more of a learning curve for alumni who had gotten used to the old layout and were reluctant to relearn it. I learned that the larger an audience gets, the harder it becomes to please every user.

Weekly committee meetings were a similar tradeoff. That pace worked early on, when I spent more time drawing page designs and building the framework. But once I could finish everything assigned in a meeting within two days, the launch date kept getting pushed back even though I had downtime. If I could change one thing, I would hold more strictly to the roadmap and original scope, and push new requests to a 1.1 update instead of squeezing them in and moving the deadline.

The website went live at the end of September 2026. One cost I didn't originally expect: for tep.org to run smoothly and update as often as it needs to, the fraternity had to upgrade to a paid hosting tier.

---

## 2. Peazy: CRM for Recurring Service Businesses

**Repository:** [github.com/william-t-gray/peazy](https://github.com/william-t-gray/peazy) · **Role:** Solo developer · **Status:** Proof of concept, discontinued

### Problem and users
I asked a friend who owns a landscaping business which processes he wished he could automate. He told me that every two weeks he lost a day of work creating invoices by hand and sending them to clients manually. My solution was a lightweight CRM with invoicing at its core.

**Target:** reduce invoicing time from **6 hours to 90 minutes per two-week cycle**. This target was never measured with real data, because PDF generation and Stripe payments were never connected.

### My contribution
This was a solo project, and unlike tep.org, I had no outside guidance on what the application should include. I designed the workflows, architecture, and initial database schema by hand, and sketched every frontend screen (dashboard, customer list and profiles, calendar, scheduler, invoice builder) on paper. I then used Claude Code to build the frontend, refine my schema, and connect the database to each screen. I reviewed and debugged the generated code across the frontend and database, and used Claude Code for a final cleanup and audit pass.

### Design and technology

| Layer | Tool | Why I chose it |
|---|---|---|
| Framework | Next.js 16 | Frontend and API in one codebase, which suits a solo developer |
| Database | PostgreSQL 16 in Docker | The data is relational, and I have experience with SQL |
| ORM | Prisma 7 | Type safety and versioned migrations; each business would get its own database, and migrations apply schema changes to every copy consistently |

**Two client lifecycle loops.** The app is built around a long loop and a fast loop.
- **Long loop (new clients):** Lead → Quote → Customer → Service → Invoice → Paid. A lead has only shown interest; at the quote stage the provider visits and prices the service; the client becomes a customer when they officially request it; the service is performed; then the invoice is prepared and paid.
- **Fast loop (existing customers):** (Recurring) Service → Invoice → Paid. The provider already knows this client is a paying customer, so the loop skips the introductory steps and starts at the service, which may or may not be a scheduled recurring service.

**Process.** First, I hand-drew the workflows, architecture, and an initial schema. This is also where I pivoted from a mobile app to a desktop-first CRM, since the owner already invoices from a desk and a CRM is mainly a data-entry tool. Second, with Claude Code, I built every frontend screen with hardcoded data to validate the layout before any backend existed. Third, I reviewed my schema for gaps, built the PostgreSQL database, and connected each screen to it using Claude Code.

### Evidence

<p align="center">
  <img src="images/peazy-dashboard-hand-drawn.jpg" width="420" alt="Hand-drawn Peazy dashboard design">
  <br><em>Figure 3: Hand-drawn dashboard design</em>
</p>

<p align="center">
  <img src="images/peazy-dashboard-final.png" width="720" alt="Final Peazy dashboard showing seeded test data">
  <br><em>Figure 4: Final dashboard (seeded test data)</em>
</p>

<p align="center">
  <img src="images/peazy-schema-hand-drawn.jpg" width="360" alt="Hand-drawn initial database schema">
  <img src="images/peazy-schema-final.png" width="360" alt="Final Peazy database schema">
  <br><em>Figure 5: Initial schema drawing (left) and final database schema (right)</em>
</p>

<p align="center">
  <img src="images/peazy-invoice-workflows.jpg" width="420" alt="Hand-drawn customer invoice workflows">
  <br><em>Figure 6: Initial customer invoice workflows</em>
</p>

<p align="center">
  <img src="images/peazy-app-flowchart.jpg" width="360" alt="Rough flowchart of how the application should work">
  <br><em>Figure 7: Rough flowchart of how the application should work</em>
</p>

> **Incomplete features and known gaps.** Peazy is a working prototype that runs locally against seeded test data and was never deployed. It has several incomplete items, the biggest product gap being quoting: the backend route for creating and accepting quotes exists, but no screen calls it yet, so the full lifecycle (lead → quote → customer → recurring visits → invoice → paid) has never been tested end to end. There is no PDF generation or email when the "Send invoice" button is pressed; it only updates the invoice's status, and payments are marked by hand rather than through Stripe. The API routes don't have error handling yet, so a failed request can leave a dashboard section stuck. The login password is currently stored in plaintext; it would be hashed before any type of deployment. A mobile field app, inventory tracking, and a script to set up a separate copy for each new business were set aside as later-version features.

### Results and reflection
This project started with me asking a friend what he wished he had to save time, and it became a passion project. It evolved from a simple invoice generator into a way to track customers through the full customer lifecycle. It ended up as a proof of concept rather than a usable CRM: the friend I designed it for went with another software product, and I put the project away.

I learned that I need to test with a potential client's real data early, rather than waiting until the app feels complete, because otherwise they will find what's already available to them. I may return to this project, since I still think there's a market for a low-cost CRM for small service businesses. Because it never made it off my laptop as a demo, my main costs were time lost to scope creep and to debugging database issues.

---

## Other Projects

### Short Squeeze Screener Application
- Built a program that used the Finviz API to pull data on hundreds of small-cap stocks and related articles, to identify which stocks had higher-than-average potential for a dramatic temporary price squeeze. It also included a machine learning model that estimates the effect an article would have on a stock based on its headline.
- **Languages/data:** Python, Java, CSVs
- This project introduced me to working with APIs. It was also the first project where I used AI to generate large sections of code, and it taught me that while AI is a great coding tool, the developer still has to identify issues, troubleshoot code manually, and prompt the model clearly and specifically, or the output won't be usable.

### Happi Hour (Class Project)
- A mobile app, designed by a team of four students, that displayed drink specials and events for bars in a local area. My role was designing and structuring the database, built on Supabase.
- **Frontend:** HTML, CSS, JavaScript, TypeScript, React
- **Backend:** Supabase/PostgreSQL, CSV

## Contact
- LinkedIn: [linkedin.com/in/williamgray14](https://www.linkedin.com/in/williamgray14/)
- Email: williamtgray14@gmail.com
