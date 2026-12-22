# AI Development Rules

These instructions apply to any AI coding agent working in this
repository. Read this file and `README.md` plus
`FEATURES_AND_ARCHITECTURE.md` before implementing features.

## 1. Work style

1.  Inspect the existing repository before making changes.
2.  Identify the installed Laravel, PHP, Livewire, Tailwind, Flowbite,
    and package versions from the actual project files. Do not assume
    versions.
3.  Check the actual Top.Host/Plesk constraints before selecting
    packages or deployment methods.
4.  Make a short implementation plan for each phase and list the files
    expected to change.
5.  Implement one coherent feature at a time.
6.  Run available tests, formatting, static checks, and frontend builds
    after changes.
7.  Report what changed, commands run, test results, assumptions, and
    any manual setup required.
8.  Do not overwrite or delete existing user work without explaining the
    impact and obtaining approval when destructive.
9.  Do not claim a feature is complete if it is only a placeholder or
    mock UI.
10. If requirements conflict or a provider's API/terms are unclear, stop
    and explain the issue rather than inventing behavior.

## 2. Mandatory architecture

-   Laravel is the backend and application framework.
-   Livewire is the primary interactive UI approach.
-   Tailwind CSS is the styling system.
-   Flowbite provides optional UI components.
-   MySQL/MariaDB is the primary database.
-   Eloquent models and Laravel migrations define persistence.
-   Use Laravel policies/gates and validation for authorization and
    input validation.
-   Use service classes for external provider integrations and complex
    business logic.
-   Use provider interfaces/adapters so one external API can be replaced
    without rewriting catalogue logic.
-   Keep the local catalogue usable when external APIs are unavailable.

Do not introduce React, Vue, Inertia, a separate Node.js server, Spring
Boot, Java, Redis, Elasticsearch, Docker, Kubernetes, or paid services
without explicit approval. Do not install multiple overlapping UI
libraries without a reason.

Livewire may bundle/use Alpine internally. Do not add duplicate Alpine
imports or manually initialize Alpine/Flowbite twice. Check the exact
Livewire and Flowbite versions and their integration instructions.

## 3. Shared Plesk hosting constraints

Assume a restricted shared hosting environment until verified otherwise.

-   No root access.
-   No Docker/Kubernetes.
-   No always-running Node.js server.
-   No assumed Supervisor/systemd access.
-   No assumed Redis.
-   No assumed long-running queue worker.
-   No assumed shell access until confirmed.

Design deployment so Vite assets are compiled during local/CI build and
the static build output is uploaded. Do not require Node.js in
production to serve the website.

If background work is needed, prefer small database-backed jobs and a
Plesk Cron-triggered Laravel scheduler/queue runner, subject to
execution-time limits. Make imports resumable and idempotent. Avoid one
huge request that runs for minutes.

Before deployment instructions are finalized, verify PHP
version/extensions, Composer, SSH, cron, MySQL version, storage limits,
upload limits, and document-root support. Laravel's public document root
must be the `public` directory. Never expose `.env`, source files,
storage private files, logs, or backups.

## 4. External API rules

### Open Library

-   Use documented API endpoints, not HTML scraping.
-   Send an identifying `User-Agent` with application name and contact
    details as Open Library requests.
-   Respect current rate limits and cache responses.
-   Do not distribute requests across IP addresses to evade limits.
-   Do not use the public API as a bulk harvesting backend.
-   Open Library recommends monthly data dumps or contacting them for
    bulk access. Investigate this before a large initial catalogue
    import.
-   Use search result fields efficiently; avoid requesting `*` unless
    necessary.
-   Store Open Library work/edition/author identifiers and source URLs.
-   Check current API documentation and licensing/attribution guidance
    before implementation.

### Popularity ranking

Use a transparent, source-backed metric: - `readinglog_count`: total
additions to reading logs (Want to Read + Currently Reading + Already
Read). - `ratings_count`: number of star ratings. - `average_rating`:
average rating, where available. - `osp_count`: Open Syllabus Project
appearances; this is an academic syllabus signal, **not** general reader
popularity.

Do not call `osp_count` "most popular with readers". Prefer
`readinglog_count` for reader activity and optionally combine it with
`ratings_count` and `average_rating` using a documented ranking formula.
Missing values must not be treated as zero popularity without indicating
that the metric is unavailable.

Search results are imperfect and subject matching can be noisy. Allow
admin review and category mapping before import.

### Google Books

-   Use the documented Books API.
-   Handle API key configuration securely if one is required.
-   Respect quotas and cache responses.
-   `filter=free-ebooks` identifies Google Books free ebooks; it does
    not mean every returned record has an unrestricted downloadable
    PDF/EPUB.
-   Inspect `accessInfo`, `viewability`, `epub.isAvailable`,
    `pdf.isAvailable`, and supplied links.
-   Availability is country-dependent and may be partial, full,
    purchased, or otherwise restricted.
-   Never manufacture a download URL or infer full access from a
    preview.
-   Respect Google Books terms, branding, and attribution requirements.

### Other digital providers

For Project Gutenberg, Standard Ebooks, Open Library/Internet Archive,
and any future provider: - Verify whether an API/feed exists and its
terms before coding. - Prefer documented machine-readable endpoints or
catalogues. - Record provider name, provider record ID, format, access
type, country restrictions if known, source URL, last checked time, and
status. - Treat external links as untrusted input; allow only safe
`https` destinations from configured providers. - Do not download or
proxy copyrighted content without clear authorization.

## 5. Data modeling rules

Keep these concepts separate:

1.  **Work/book** --- the intellectual work, e.g. a novel.
2.  **Edition** --- a specific publication/translation/format with its
    own ISBN, publisher, language, page count, and publication date.
3.  **Digital availability** --- a provider-specific way to preview,
    read, borrow, or obtain an edition/work.
4.  **User library activity** --- each user's status, rating, notes,
    favourite, reading progress, and reading sessions.
5.  **Physical ownership** --- optional user-specific copy details such
    as acquisition date, price, seller, shelf, and room.

Do not put every user-specific field directly on the global `books` row.
A user's rating or reading status must not overwrite another user's
data.

Use many-to-many relations where appropriate: - works ↔ authors - works
↔ categories - works ↔ tags - works ↔ collections (user-owned
collections) - works ↔ editions - editions/works ↔ digital availability,
depending on provider identifiers and matching confidence

Use unique constraints for normalized ISBNs and provider identifiers
where appropriate. ISBN is optional for some works and may be shared
incorrectly across bad source records, so do not make ISBN the only
identity key.

## 6. Bulk import rules

The catalogue target is approximately 3,000--4,000 works maximum.

The admin workflow must: 1. Choose a category/subject and language. 2.
Choose popularity metric and optional minimum thresholds. 3. Choose 200
or 300 as the desired candidate count. 4. Fetch candidate records in a
controlled, rate-limited way. 5. Normalize and deduplicate candidates.
6. Show a preview with title, author, cover, year, language,
ISBN/edition count, source, popularity metrics, and warnings. 7. Let the
administrator review/select candidates. 8. Import in small resumable
batches. 9. Record successes, skipped duplicates, validation failures,
and provider errors. 10. Support retry without duplicating records.

Do not import 200--300 candidates just because the provider returned
200--300 results. Exclude clearly irrelevant records, records without
sufficient identity information if configured, and duplicates. Let the
administrator choose whether records without ISBN are allowed.

For an initial multi-thousand catalogue, investigate Open Library's
monthly data dump or a permitted data source and process it
locally/through an appropriate import pipeline. Do not run a full dump
download or parsing job on restricted shared hosting without confirming
feasibility. If the project uses only API search, keep it to controlled
human/admin discovery and respect the provider's rules.

## 7. Digital availability behavior

The catalogue must work even when no digital copy exists.

On a book detail page, show distinct states: - Full free reading
available. - Free download available (only when the provider explicitly
supplies authorized access). - Borrow online. - Preview only. -
Purchase/subscription access. - No verified digital option found. -
Availability check failed / needs recheck.

Do not collapse these into a generic "Free" badge. A preview is not a
full book; borrowing is not permanent ownership; a purchase link is not
free access.

The "Find digital versions" action should: - Search supported providers
using ISBN, edition identifiers, title, and author as appropriate. -
Prefer exact ISBN/edition matches. - Mark title/author-only matches as
lower confidence until reviewed. - Show provider, format, access type,
country, link, and last checked date. - Save results with timestamps and
recheck them later. - Never automatically download the full book to the
application's server unless the provider's license/terms explicitly
permit it.

## 8. Security and privacy

-   Use authorization policies for admin-only catalogue/import/provider
    operations.
-   Validate and sanitize all user input.
-   Escape book descriptions and imported metadata when rendering.
-   Validate uploaded cover images by MIME/content, size, and
    dimensions; re-encode images if appropriate.
-   Keep user-uploaded PDFs/EPUBs private by default and serve them only
    after authorization.
-   Do not allow arbitrary remote URL fetching from user input (avoid
    SSRF).
-   Store API keys and credentials in `.env`; do not commit secrets.
-   Apply CSRF protection, rate limits, secure sessions, and password
    hashing.
-   Do not expose private user notes, reading history, or personal
    shelves to other users.

## 9. Database and performance

-   Add indexes for common catalogue search/filter fields.
-   Use database pagination; never load the whole catalogue into memory
    for a page.
-   Eager-load relationships to avoid N+1 queries.
-   Cache external provider responses and stable catalogue facets where
    appropriate.
-   Keep imports and availability checks resumable.
-   Use transactions for each manageable import batch.
-   Log provider errors without storing secrets or excessive personal
    data.
-   Provide admin visibility into last sync, rate-limit pauses, and
    failed jobs.

## 10. Testing requirements

Add tests for: - Authentication and admin authorization. - Catalogue
browse/search/filter/pagination. - Work/edition relationships. - ISBN
normalization and validation. - Duplicate detection across provider IDs
and ISBNs. - Import preview and batch import idempotency. - API error,
timeout, empty-result, and rate-limit handling. - Popularity sorting and
missing metrics. - Digital availability classification. - User data
isolation (favourites, ratings, notes, reading progress). - Private file
access. - Responsive critical pages where practical.

Mock external HTTP APIs in automated tests. Tests must not depend on
live Open Library or Google Books availability.

## 11. UI expectations

Build a polished, responsive catalogue with: - Book-cover grid and
table/list view. - Clear book detail page. - Search and filter
controls. - Accessible modals, dropdowns, forms, and confirmation
dialogs. - Empty, loading, error, and success states. - Pagination. -
Admin import progress and results summary.

Use Flowbite components where useful, but custom Tailwind markup is
allowed. Do not force every UI element into a library component.

## 12. Definition of done

A feature is done only when: - Its backend behavior is implemented. -
Its UI is connected to real data. - Validation and authorization are
implemented. - Relevant migrations are included. - Automated tests are
added/updated. - Loading, empty, and error states exist. - No secrets or
unauthorized content are exposed. - It remains compatible with the
verified hosting constraints. - Documentation is updated.
