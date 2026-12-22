# Book Discovery & Reading Library

## Project overview

This project is a curated book-discovery platform. Administrators
maintain a catalogue of approximately **3,000--4,000 books maximum**.
Users browse and search that catalogue, open a book's details, and check
which legitimate free or otherwise authorized digital reading options
are available.

The application does **not** attempt to mirror all of Open Library, host
unauthorized copies, or assume every catalogue record has a downloadable
ebook.

### Core user journey

1.  An administrator imports a curated set of popular books by category.
2.  Book metadata is saved in this application's own MySQL database.
3.  Users browse, search, filter, and open catalogue records.
4.  On a book's details page, a user can check external providers for
    free previews, public-domain full text, authorized borrowing, or
    other legitimate access.
5.  Users can maintain personal favourites, reading lists, ratings,
    notes, and reading progress.

## Required technology stack

Use this stack unless a documented hosting incompatibility requires a
discussion before changing it:

-   **PHP** --- backend language.
-   **Laravel** --- application framework, routing, validation,
    authentication, jobs, scheduling, migrations, and business logic.
-   **Livewire** --- server-driven interactive UI. Do not introduce a
    separate SPA unless explicitly approved.
-   **Tailwind CSS** --- styling.
-   **Flowbite** --- reusable UI components and JavaScript interactions.
-   **MySQL/MariaDB** --- primary application database.
-   **Eloquent** --- ORM.
-   **Laravel Fortify** --- authentication backend if appropriate for
    the selected Laravel version; build the actual UI with the chosen
    Laravel/Livewire approach.
-   **Chart.js** --- dashboard charts where needed.
-   **Vite** --- compile frontend assets during development/build.
-   **Git** --- version control.

Livewire commonly includes Alpine.js for its internal interactions. Do
not add a separate Alpine setup or write Alpine code unless a feature
genuinely needs it. Flowbite components can use Flowbite's JavaScript;
check compatibility and avoid initializing the same interaction twice.

## Hosting and deployment target

The production target is a **Top.Host shared Linux hosting account
managed through Plesk**. Do not assume root access, Docker, Kubernetes,
Supervisor, Redis, a persistent Node.js process, or a permanently
running queue worker.

Before selecting Laravel/PHP versions or writing deployment
instructions, inspect the actual hosting account's: - PHP version and
enabled extensions. - Composer availability (or whether dependencies
must be built locally). - SSH access and shell restrictions. -
MySQL/MariaDB version and database limits. - Cron task support. - PHP
upload and execution limits. - Available disk space and document-root
configuration.

The application must be deployable without a persistent Node.js server.
Node/Vite may be used locally to compile static assets; upload the
compiled assets. Prefer database-backed queues only if needed and run
scheduled work through Plesk Cron. Avoid features that require a
continuously running worker unless the hosting plan is confirmed to
support one.

Laravel's web document root must point to the Laravel `public`
directory. Never expose `.env`, source code, storage files, backups, or
private ebook uploads through the public web root.

## Main application areas

### Public/user-facing

-   Home/catalogue page.
-   Book grid and list views.
-   Search, filtering, sorting, and pagination.
-   Book details and edition information.
-   Digital availability checker.
-   User registration/login (if enabled by the administrator).
-   Personal favourites, reading lists, ratings, notes, and reading
    progress.
-   Responsive layout and accessible controls.

### Administrator

-   Dashboard and statistics.
-   Book, author, category, tag, edition, and series management.
-   Curated popular-books discovery/import workflow.
-   Import preview, selection, duplicate detection, and import history.
-   Digital-source/provider configuration and availability refresh.
-   User and role management.
-   Application settings.

## Curated catalogue policy

The target catalogue is **3,000--4,000 works/books maximum**, not
millions of Open Library records.

The administrator should be able to: - Choose a category/subject. -
Choose language and other optional filters. - Choose a popularity
ranking metric where the source provides it. - Request a target such as
200 or 300 candidate works. - Preview results and their popularity
data. - Exclude existing records and duplicates. - Import selected
candidates in controlled batches.

Do not silently import every search result. Do not crawl Open Library or
repeatedly request thousands of individual records. Open Library states
that its public APIs are not intended as a bulk data backend and
recommends monthly data dumps or contacting them for bulk access. Follow
its current usage guidance and licensing/attribution requirements. For a
sustained initial catalogue build, investigate the appropriate
data-dump/permission route and process data outside shared hosting if
necessary.

**Popularity metric warning:** Open Library's `readinglog_count`
represents patron reading-log activity; `ratings_count` represents
number of ratings. `osp_count` is Open Syllabus Project syllabus
appearances, not general reader popularity. Do not label `osp_count` as
general popularity. Explain the selected metric in the admin UI.

## Digital availability policy

Catalogue metadata and digital book files are separate concepts.

-   Metadata is stored in this application's database.
-   Provider availability records store where a user may preview, read,
    borrow, or obtain a book under that provider's terms.
-   The application does not copy or download copyrighted books unless
    the provider explicitly authorizes that action and the terms permit
    it.
-   A preview is not a full book.
-   A borrowable book is not a freely downloadable permanent file.
-   Availability can depend on country, account, publisher restrictions,
    and provider changes.

Initial providers to investigate: - Open Library / Internet Archive
availability and borrowing links, respecting lending rules. - Google
Books preview and `accessInfo` data. - Project Gutenberg for
public-domain works. - Standard Ebooks for public-domain EPUB editions.

Do not assume all providers expose a stable public API for every
feature. Implement provider adapters and document verified endpoints,
terms, rate limits, and attribution before enabling them.

## Data ownership and external services

The application's MySQL database is the source of truth for the local
catalogue and user activity. External providers are
discovery/metadata/availability sources, not the application's permanent
database.

Store provider identifiers and source URLs so records can be traced and
refreshed. Cache external responses and record the time of the last
successful check. If a provider is unavailable, users must still be able
to browse the locally stored catalogue.

## Development principles

-   Build incrementally in the phases described in
    `FEATURES_AND_ARCHITECTURE.md`.
-   Read `AI_DEVELOPMENT_RULES.md` before changing code.
-   Do not generate the entire application in one unreviewed step.
-   Use migrations, seeders, factories, policies, form
    requests/validation, and automated tests.
-   Keep secrets in environment variables; never commit `.env`.
-   Validate and authorize every upload and user action.
-   Protect private uploaded files from public access.
-   Add database indexes and enforce uniqueness where appropriate.
-   Preserve a clean responsive interface and accessible form controls.
-   Explain any required hosting limitation before introducing a
    dependency that may not run on shared hosting.

## Useful official documentation

-   Laravel: https://laravel.com/docs
-   Livewire: https://livewire.laravel.com/docs
-   Tailwind CSS: https://tailwindcss.com/docs
-   Flowbite: https://flowbite.com/docs
-   Open Library APIs and usage: https://openlibrary.org/developers/api
-   Open Library search fields:
    https://openlibrary.org/search/howto/more
-   Open Library bulk data: https://openlibrary.org/data
-   Google Books API: https://developers.google.com/books/docs/v1/using
-   Google Books volumes list:
    https://developers.google.com/books/docs/v1/reference/volumes/list
-   Project Gutenberg: https://www.gutenberg.org/
-   Standard Ebooks: https://standardebooks.org/
