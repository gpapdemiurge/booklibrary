# Features, Data Model, and Implementation Roadmap

## 1. Product definition

Build a curated online book catalogue and reading-discovery application.

The application maintains its own catalogue of approximately
**3,000--4,000 works maximum**. Users browse and search books in the
local catalogue. After opening a book, they can check supported
providers to discover legitimate free full-text reading, downloads,
previews, or borrowing options.

This is not: - A mirror of all Open Library records. - A file-sharing
website. - A system that promises every book has a free PDF/EPUB. - A
system that automatically downloads copyrighted books.

## 2. Roles and access

### Administrator

-   Access the admin dashboard.
-   Manage users and roles.
-   Create/edit/archive books, works, editions, authors, categories,
    tags, and series.
-   Discover popular candidates by category.
-   Preview, select, and bulk-import candidates.
-   Manage provider integrations and availability refreshes.
-   View import logs and system health.

### Registered user

-   Browse/search the catalogue.
-   Open book and author details.
-   Search for digital reading options.
-   Favourite books.
-   Create personal reading lists/collections.
-   Set reading status.
-   Track reading progress and sessions.
-   Add private notes and ratings.
-   Submit public reviews if enabled.

### Guest (configurable)

-   Browse catalogue and book details.
-   Check digital availability, subject to provider quotas.
-   Must register/login for personal features.

Use policies/roles to enforce access. Do not rely only on hiding admin
links in the UI.

## 3. Dashboard

Admin dashboard cards: - Total works/books. - Total editions. - Total
authors. - Total categories. - Registered users. - Currently reading
count. - Completed count. - Want-to-read count. - Favourites count
(where meaningful).

Widgets: - Recently imported books. - Recently updated catalogue
records. - Most-read/popular catalogue works (clearly identify the
metric). - Most popular authors based on local user activity. - User
reading activity chart. - Import history and failed import jobs. -
Digital availability check status.

Do not confuse global catalogue statistics with a particular user's
personal reading statistics. For a user dashboard, show that user's own
reading status, progress, favourites, and recent activity.

## 4. Catalogue and book detail

### Catalogue browse

-   Grid view with cover images.
-   List/table view.
-   Search title, author, ISBN, publisher, and description.
-   Filters: category, author, publication year, language, status where
    relevant, rating, page count, series, and digital availability.
-   Sorting: recently added, title, publication date, rating, and
    popularity (state whether external or local).
-   Pagination.
-   Responsive design.

### Book/work metadata

A work-level record can contain: - Title. - Subtitle (if applicable). -
Description/synopsis. - Main cover reference. - Original language (if
known). - First publication year (if known). - Series and volume number
(if applicable). - Source and source identifier. - Source URL. -
Metadata attribution/license note where required.

### Edition metadata

An edition can contain: - ISBN-10. - ISBN-13. - Publisher. - Publication
date. - Edition statement/number. - Language. - Page count. - Format
(hardcover, paperback, ebook, etc.). - Cover reference. - Source and
external edition identifier.

A work may have many editions and translations. Do not create a separate
unrelated work for every edition if the source identifies them as the
same work. Keep edition matching reviewable because external catalogue
records can be inconsistent.

### Personal ownership fields

If the user owns a physical copy, store the following in a user-specific
copy/ownership record, not on the shared global work: - Acquisition
date. - Purchase price/currency. - Seller/store. - Physical location
(room/bookshelf). - Condition and personal comments (optional).

## 5. Book management

Admin can: - Create a work manually. - Edit metadata. - Add/link
multiple authors. - Add editions and ISBNs. - Assign multiple categories
and tags. - Add series information. - Upload/replace cover images. -
Merge duplicate works with an audit trail. - Archive or remove records
safely.

Manual entry must work even if no external API finds the book.

## 6. Popular Books Importer

### Goal

Build a curated catalogue of approximately 3,000--4,000 works. Admins
should be able to discover and bulk-import approximately 200--300
candidates per category without manually entering each book.

### Admin workflow

1.  Open **Popular Books Importer**.
2.  Choose a category/subject (e.g. Science Fiction, Fantasy, History,
    Philosophy, Programming).
3.  Choose language.
4.  Choose ranking metric:
    -   Reading-log activity (`readinglog_count`) when available.
    -   Number of ratings (`ratings_count`).
    -   Average rating (`average_rating`) with a minimum rating-count
        threshold.
    -   Optional academic adoption (`osp_count`) as a separately
        labelled signal, not general reader popularity.
5.  Choose desired candidate count (default 200; maximum 300 per
    discovery run).
6.  Add optional thresholds such as minimum ratings or minimum
    reading-log count.
7.  Discover candidates.
8.  Show a review table with cover, title, authors, first publication
    year, language, ISBN/edition details, subject/category match,
    popularity metrics, source ID, and warnings.
9.  Exclude already-imported works and likely duplicates.
10. Admin selects all or selected candidates and starts import.
11. Process in small batches with progress, pause/resume, retry, and
    detailed results.
12. Update the total catalogue count and warn when the configured
    4,000-work target is reached.

### Popularity definitions

Open Library's current search documentation describes: -
`readinglog_count`: total user additions to Want to Read, Currently
Reading, and Already Read logs. - `ratings_count`: number of star
ratings. - `average_rating`: average star rating. - `osp_count`: Open
Syllabus Project appearances in college syllabi, an academic-adoption
signal.

Do not call `osp_count` reader popularity. Prefer `readinglog_count` for
reader activity; optionally use `ratings_count` and `average_rating` as
additional quality/volume signals. The admin interface must show the
metric used and the returned value. Some records lack metrics, so handle
missing values explicitly.

### API and bulk-data constraints

Open Library's public APIs are intended for useful low-volume
lookup/discovery and are not intended as a bulk data backend. Its
current guidance recommends monthly data dumps or contacting Open
Library for bulk access. Therefore: - Do not crawl the full catalogue. -
Do not send hundreds/thousands of individual requests. - Do not scrape
HTML. - Use documented search endpoints and efficient result fields for
modest admin-driven discovery. - For a multi-thousand initial catalogue,
investigate the monthly dump and applicable terms/attribution; process
the dump on a local machine or suitable environment, not blindly on
shared hosting. - If the application will make regular frequent API
calls, identify the application with an appropriate User-Agent and
contact detail as requested by Open Library. - Cache responses and
respect current rate limits. - Confirm the current API behavior and
terms before implementation; do not hardcode assumptions based only on
this document.

The catalogue cap is a product rule. Store a configurable maximum
(default 4,000) and enforce it in backend import services, not only in
the UI.

### Duplicate detection

Use multiple signals: - Normalized ISBN-10/ISBN-13 (edition-level). -
Open Library work key. - Open Library edition key. - Google Books volume
ID. - Normalized title + author + publication year as a possible-match
heuristic.

Do not automatically merge records based only on similar titles. Present
uncertain matches to an administrator.

## 7. Digital Availability Finder

### Goal

When a user opens a catalogue book, allow them to search for legitimate
digital reading options.

The finder should search by: - ISBN/edition identifier first. -
Work/provider identifier when available. - Title + author as fallback.

### Providers to investigate

1.  **Google Books API**
    -   Search book volumes.
    -   Read `accessInfo` and relevant fields.
    -   Distinguish `ALL_PAGES`, `PARTIAL`, `NO_PAGES`, and `UNKNOWN`.
    -   Inspect PDF/EPUB availability and actual provider-supplied
        links.
    -   `free-ebooks` is a Google Books filter, but still inspect access
        details and terms.
    -   Respect country-dependent access and attribution/branding
        requirements.
2.  **Open Library / Internet Archive**
    -   Look for reading/borrowing availability and BookReader links
        where the record exposes them.
    -   Respect borrowing/login/DRM and lending restrictions.
    -   Do not assume that a book record means the full text is
        available.
3.  **Project Gutenberg**
    -   Search public-domain catalogue records and supported formats.
    -   Verify current catalogue/feed/API options and reuse terms before
        implementation.
4.  **Standard Ebooks**
    -   Search its public-domain catalogue and available EPUB editions.
    -   Verify current machine-readable catalogue options and reuse
        terms before implementation.

### Availability types

Store a normalized access type: - `free_full_read` - `free_download` -
`borrow` - `preview` - `purchase` - `subscription_or_account_required` -
`unavailable` - `unknown`

Store format separately: - `web` - `pdf` - `epub` - `html` - `kindle` -
`other`

Store: - Provider. - Provider record ID. - Matched work/edition. - Match
confidence (exact ISBN, provider ID, title-author, manual). - Access
type. - Format. - Provider URL. - Country/region if known. -
Availability status. - Last checked timestamp. - Last error/check
result. - Attribution or license notes where applicable.

### User experience

On the book detail page, show a **Find Digital Versions** section with
clear labels: - Read full book free. - Download free copy. - Borrow
online. - Read preview. - Purchase/access through provider. - No
verified digital version found. - Could not check right now.

Never show a preview as a full book. Never label borrowing as a free
permanent download. Do not create a fake download button. Open the
provider's authorized reading page or use an authorized embedded reader
only when its API and terms permit it.

### Availability refresh

-   Cache provider responses.
-   Save when availability was last checked.
-   Allow users/admins to refresh on demand with rate limits.
-   Add a scheduled refresh for stale records if hosting Cron supports
    it.
-   Make checks resumable and avoid checking every record in one web
    request.
-   Do not delete historical records immediately; mark unavailable/stale
    and retain audit information.

## 8. Authors, categories, tags, series

### Authors

-   Full name.
-   Biography.
-   Image/portrait reference.
-   Birth/death dates where available.
-   Nationality (only if reliable and relevant).
-   Website.
-   External provider IDs.
-   Linked works.
-   Counts based on local catalogue.

Support multiple authors per work and author aliases where useful.

### Categories and genres

Use a hierarchical category tree, e.g.: - Fiction → Fantasy, Science
Fiction, Mystery. - History → Ancient, Medieval, Modern. - Science →
Physics, Biology, Astronomy. - Philosophy → Ancient, Modern. -
Technology → Programming, AI, Engineering. - Literature → Poetry,
Classics, Drama.

Map external subject labels to local categories. Do not blindly create a
new local category for every external subject string.

### Tags

Allow flexible tags such as Ancient Greece, Roman Empire, Warfare,
Politics, Space Exploration, and Artificial Intelligence. A work can
have multiple tags.

### Series

Optional series table and work-series pivot with volume/order
information.

## 9. User library and reading tracker

Keep user activity separate from global catalogue records.

Statuses: - Want to Read. - Reading. - Completed. - On Hold. -
Abandoned.

User book record: - Status. - Favourite flag. - Personal rating
(1--5). - Private notes. - Started date. - Completed date. - Current
page (optional). - Progress percentage derived from current page /
edition page count where available. - Optional selected edition.

Reading sessions: - Date/time. - Duration. - Start/end page
(optional). - Pages read (derived when possible). - Session notes.

Reading goals: - Year. - Target completed books. - Current completed
count. - Progress display.

Collections: - User-defined name and description. - Public/private
setting if sharing is enabled. - Many-to-many relation to works.

Reviews: - Rating and review text. - Moderation/reporting controls if
public reviews are enabled. - Keep private reading notes separate from
public reviews.

## 10. Suggested database entities

This is a conceptual starting point, not a command to create every table
immediately. Refine relationships and constraints during implementation.

### Catalogue

-   `works` --- core intellectual work record.
-   `editions` --- ISBN, publisher, language, publication date, pages,
    format.
-   `authors` --- author profiles.
-   `author_work` --- many-to-many work/author relationship.
-   `categories` --- hierarchical local categories.
-   `category_work` --- many-to-many work/category relationship.
-   `tags` --- local tags.
-   `tag_work` --- many-to-many work/tag relationship.
-   `series` --- book series.
-   `series_work` --- work order/volume in series.
-   `external_identifiers` --- provider, external ID, entity type,
    source URL.
-   `covers` or cover fields on work/edition --- source, local path/URL,
    attribution.

### Digital access

-   `digital_providers` --- provider configuration and enabled status.
-   `digital_availabilities` --- provider result, format, access type,
    link, match confidence, country, status, checked time, error
    details.
-   Optional `provider_checks` --- audit/check history if needed.

### Users

-   `users`.
-   Roles/permissions (use a package only if needed; otherwise simple
    roles/policies).
-   `user_work_library` --- status, favourite, rating, private notes,
    dates, selected edition.
-   `reading_sessions`.
-   `reading_goals`.
-   `collections`.
-   `collection_work`.
-   `reviews` (optional).
-   `physical_copies` (optional user-owned copy details).

### Administration/import

-   `import_runs` --- category, source, metric, filters, requested
    count, status, created by, timestamps.
-   `import_candidates` --- source identifiers, normalized preview data,
    metrics, duplicate status, selection status.
-   `import_items` or job records --- per-record state, attempts,
    errors, imported work ID.
-   `activity_logs` for sensitive admin operations where appropriate.

Avoid storing large PDF/EPUB files in MySQL. If user uploads are
supported later, store files in private filesystem/object storage and
keep only metadata/path in the database.

## 11. Dashboard

### Admin dashboard

-   Total works, editions, authors, categories, users.
-   Recently added/updated works.
-   Import run summary.
-   Catalogue capacity (e.g. 3,250 / 4,000).
-   Provider availability check summary.
-   Most popular works by explicitly named metric.

### User dashboard

-   Books currently reading.
-   Completed books.
-   Want-to-read count.
-   Favourites.
-   Recently read.
-   Reading activity chart.
-   Progress toward annual reading goal.
-   Recent sessions.

## 12. Search and filtering

Search: - Title. - Subtitle. - Author. - ISBN. - Publisher. -
Description.

Filters: - Category/subcategory. - Author. - Publication year range. -
Language. - Edition format. - User reading status. - User rating. - Page
count range. - Favourite. - Digital availability type.

Sort: - Recently added. - Title A--Z / Z--A. - Publication date. -
Highest local user rating (with count context). - Recently read
(user-specific). - External popularity only where a metric and source
are available.

Use database pagination, indexes, and eager loading. Do not rely on slow
API calls for normal catalogue browsing.

## 13. Import and synchronization operations

All external operations should go through provider service classes,
e.g.: - `OpenLibraryProvider` - `GoogleBooksProvider` -
`ProjectGutenbergProvider` (only after verifying a suitable catalogue
interface) - `StandardEbooksProvider` (only after verifying a suitable
catalogue interface)

Suggested application services: - `BookDiscoveryService` -
`MetadataNormalizationService` - `DuplicateDetectionService` -
`BulkImportService` - `DigitalAvailabilityService` -
`AvailabilityRefreshService`

Use Laravel HTTP client with timeouts, retries only where safe, rate
limiting, caching, and clear error handling. Store raw provider payload
only when useful and permitted; avoid unlimited raw JSON storage.

## 14. Development roadmap

Build and test in this order.

### Phase 0 --- Hosting and project foundation

-   Inspect hosting limits and choose compatible Laravel/PHP versions.
-   Create Laravel project and configure environment.
-   Set up Git.
-   Configure MySQL.
-   Confirm local development and production deployment workflow.
-   Build a basic health check and deployment documentation.

Acceptance: a minimal Laravel app deploys successfully to the verified
Plesk environment.

### Phase 1 --- Authentication, layout, and roles

-   Login/logout/password reset.
-   Admin and user authorization.
-   Responsive public layout.
-   Responsive admin layout.
-   Navigation, reusable form controls, alerts, modals.

Acceptance: admin-only routes are protected server-side;
guest/user/admin navigation works.

### Phase 2 --- Catalogue foundation

-   Works, editions, authors, categories, tags, series.
-   Manual create/edit/archive.
-   Cover upload/management.
-   Book grid/list and details.
-   Search, filters, pagination.
-   Duplicate warning and merge workflow.

Acceptance: administrator can maintain a catalogue manually and users
can browse it without external APIs.

### Phase 3 --- External metadata lookup

-   Open Library search by ISBN/title/author.
-   Google Books metadata fallback.
-   Preview candidate and map fields.
-   Create/link work, edition, author, category.
-   Normalize ISBNs and identifiers.
-   Cache responses and handle failures.

Acceptance: an admin can look up one record and import it without
duplicate creation.

### Phase 4 --- Popular Books Importer

-   Category/subject selection.
-   Language and popularity metric.
-   Candidate target 200/300.
-   Candidate preview, ranking, duplicate checks.
-   Controlled batch import, pause/resume/retry.
-   Catalogue cap and import history.
-   Confirm Open Library bulk-data/usage route before any large initial
    load.

Acceptance: admin can import a reviewed category batch safely and rerun
without duplicates.

### Phase 5 --- Digital Availability Finder

-   Google Books access checks.
-   Open Library/Internet Archive reading/borrowing discovery.
-   Public-domain provider integrations after verifying their catalog
    interfaces.
-   Normalized access types and formats.
-   Book detail availability UI.
-   Last-checked and refresh behavior.

Acceptance: the UI clearly distinguishes full free access, download,
borrow, preview, purchase, and unavailable; no false free-download
claims.

### Phase 6 --- Personal user library

-   Favourites.
-   Reading lists/collections.
-   Statuses.
-   Ratings and private notes.
-   Reading progress and sessions.
-   Annual goals.
-   User dashboard.

Acceptance: each user's activity is private and independent.

### Phase 7 --- Reports, polish, and production readiness

-   Admin/user dashboard charts.
-   Import and provider monitoring.
-   Security review.
-   Performance indexes and query review.
-   Accessibility and mobile checks.
-   Backup/restore procedure.
-   Plesk cron and deployment guide.
-   Tests and production checklist.

Acceptance: application passes automated tests and can be deployed and
maintained on the confirmed hosting plan.

## 15. Non-functional requirements

-   Responsive, accessible UI.
-   Secure authentication and authorization.
-   User data isolation.
-   Safe file handling.
-   Database backups and restore documentation.
-   External API failure must not break local catalogue browsing.
-   Clear provider attribution and source links.
-   Rate-limit-aware integrations.
-   Search performance suitable for 3,000--4,000 works.
-   Maintainable code with tests and documentation.
