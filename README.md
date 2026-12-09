Get Construction

A responsive website for a garden and landscaping company working around Bromley and London, built for COM109 Client-Side Development (CW2 group project).

The site has two sides:

A public website where customers can browse the company's services and finished work, and request a quote from any page.
A staff area (CRM) where the company logs in to manage the quote requests that come in.

Everything runs in the browser with no server. The browser's localStorage and sessionStorage act as the database.

Running the site
Download or clone the repository.
Open index.html in any modern browser (Chrome, Edge, Firefox or Safari).

No installation, build step or internet connection is needed.

Staff area: open login.html. Sample staff accounts are set up in js/database.js.

Pages
Page	File	What's on it
Home	index.html	Hero section with a background video that moves as you scroll
Services	services.html	All nine services as cards, each linking to its own page
Service pages	service-*.html	Garden design, landscaping, paving, driveways, fencing, garden lighting, decking, planting and patios
Projects	projects.html	Six finished jobs on cards that tilt towards the mouse
Gallery	gallery.html	12 photos with category filters
About	about.html	Company credentials and the four steps of how a job runs
Reviews	reviews.html	Six customer reviews with star ratings
FAQ	faq.html	Six common questions, one answer open at a time
Staff login	login.html	Sign-in for admins and team members
CRM	crm.html	Leads, projects and team management
Features
For customers
Quote form on every page. A "Request a quote" button opens a three-step form:
The job and a rough budget
The address and postcode
Name and phone or email
Validation at each step. Postcodes must be a valid UK format and phone numbers a UK number, with a clear message next to the field that needs fixing.
Reference number. Each request gets a reference such as GC-4821, shown with a summary of the request.
Quick quotes. On a service page, the quote form opens with that service already ticked.
Gallery filters. Photos filter by type of job, with a live photo count for screen readers. The last filter is remembered for the session.
FAQ. One answer open at a time, with the last opened question remembered.
For staff (CRM)
Roles. Admins and team members see different sections.
Leads. New quote requests appear at the top, with the job, area, budget and contact details. Staff can filter by status and search.
Working a lead. Change its status (new, contacted, site visit, quoted, won, lost or spam), assign it to a team member, add notes, record site visits, and log income and expenses to show the profit on each job.
Admin only. The Projects section shows won jobs with their totals. The Team section adds staff accounts, changes roles and resets passwords.
Data storage
Storage	Used for	Lasts
localStorage	Leads, notes, site visits, costs, staff accounts	Until cleared, even after the browser is closed
sessionStorage	The logged-in user, gallery filter, last FAQ question	Until the browser is closed
Techniques used

HTML

Semantic HTML5 page structure
Accessible forms with labels and inline error messages
<video> background on the home page

CSS

Responsive layout for phone, tablet and desktop

JavaScript

DOM manipulation and event handling
localStorage and sessionStorage for saving and loading data
jQuery (vendor/jquery.min.js)

Beyond the COM109 notes (written with AI assistance)

The following techniques go beyond what was covered in the module notes and were written with the help of AI:

CSS: Grid, @keyframes, custom properties (--accent), clamp(), backdrop-filter, aspect-ratio
JavaScript: getBoundingClientRect() and video.currentTime (main.js), setTimeout (gallery.js)
Accessibility
Skip link to the main content
Labelled form fields with error messages in words
Alt text on images
Live photo count in the gallery for screen readers
Star ratings that screen readers can read
Full keyboard support
Project structure
Get-Construction_CW2/
├── index.html
├── services.html
├── service-*.html          (nine service pages)
├── projects.html
├── gallery.html
├── about.html
├── reviews.html
├── faq.html
├── login.html
├── crm.html
├── css/
│   ├── styles.css          shared styles for every page
│   ├── services.css        services and projects pages
│   ├── pages.css           gallery, about, reviews and FAQ pages
│   └── crm.css             staff login and CRM
├── js/
│   ├── main.js             video, scroll animations, card tilt, mobile menu
│   ├── storage.js          saving, loading and validation
│   ├── quote.js            three-step quote form
│   ├── gallery.js          gallery filters and photo count
│   ├── faq.js              FAQ accordion
│   ├── login.js            staff login
│   ├── crm.js              CRM leads, projects and team
│   └── database.js         staff accounts, statuses and sample leads
└── vendor/
    └── jquery.min.js
Team
Member	GitHub	Share	Responsible for
Suryansh	Suryansh0896	About 40%	Project lead; home page, quote form, shared styles and scripts, staff login, CRM and database
Xeering	xereengt	About 30%	Services overview, nine service pages, projects page
Aayusha	aayushaghimire384	About 30%	Gallery, about, reviews and FAQ pages

Each member committed their own files from their own GitHub account.

Limitations

This is coursework, so the CRM stores data in the browser. In a real business it would need a server and a proper database, so that logins are secure and every staff member sees the same data on any device.
