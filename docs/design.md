# Design

## Listings

A listing is an offer or request with a category, location, expiry, status and audience. Categories define allowed fields such as instrument, event date and fee. A listing is stored once and may appear in several eligible feeds. The server validates field types and applies audience rules before returning filtered or paginated results.

The sample records use `visibility: public` or `visibility: organizations`. For the latter, `audience` lists permitted organisation IDs and `allowed_membership_types` lists eligible types. Both conditions must match the same active membership. Empty or unknown restrictions deny access. Public records have empty restriction lists; export requires a separate explicit opt-in. The examples describe reading by ordinary users, not owner editing or administrative workflows.

## Memberships

One account can have separate memberships in several organisations. Each record has a status, type, verification method and expiry. An institutional email confirms control of an address, not necessarily enrolment. Operators maintain approved domain mappings and decide which access a confirmed address grants. Applicant, student and alumni status are separate attributes; an application receipt does not establish student status. A private email and manually reviewed evidence provide an alternative route. Eligible feeds and groups are unlocked according to the confirmed membership and local rules. Membership changes must also be reflected in any synchronised core group permissions.

## Access

A protected listing requires an active, unexpired membership in an allowed organisation and an eligible membership type; existing HumHub restrictions still apply. Search, detail pages and file downloads use the same server-side rule. Saved links, bookmarks and internal shares are checked again when opened. Protected links carry no access grant and unauthorised previews must not expose titles, attachments or other private metadata. Revocation and expiry affect future requests, generated previews, notifications and server-controlled caches. Previously downloaded files, screenshots and information already stored by recipients cannot be recalled. Avoid sending protected content in external notifications in the first place.

Reviewers handle verification evidence. Local moderators handle listings and reports. Evidence stays in private storage, with restricted access, file type and size checks, and a defined deletion deadline after review; backups have bounded retention. The membership record retains the decision, method and expiry, not the document. The operator defines privacy notices, appeal and deletion procedures before real-data use. Moderator roles are scoped and revocable; activity never grants rights automatically.

Public export is limited to open, unexpired listings explicitly marked for export and to an approved set of fields. Private files and membership records are outside the export. Previously exported copies cannot be recalled.

## HumHub integration

The first module is expected to use PHP and Yii2 ActiveRecord with MariaDB/MySQL, its own listing routes and versioned data migrations. Core accounts and spaces can be reused. Core search, streams, reactions and notifications are candidates for integration after their access behaviour has been tested. The initial interface uses responsive web views, JavaScript and CSS. Test protected requests with two organisations, different membership types, expiry and revocation. Include direct URLs, files, previews and search results.

The initial compatibility check covers installation, migrations, search, details, protected files and access revocation on the selected HumHub CE version. If core integration cannot enforce the listing rules, the module keeps its own listing interface. If the standalone module also fails those checks, the technical base is reconsidered. No core patches or proprietary mandatory modules are planned. Check existing modules for overlap, licence and maintenance before implementing new functions.

HumHub is preferred for its existing social-network features. BuddyPress with a listing extension is a possible fallback. Nextcloud, Mastodon, Matrix, Bonfire, Flohmarkt and AT Protocol address related collaboration, social or exchange needs; existing features and formats should be reused where appropriate. The first release is not a new messaging service or federation protocol. Unlike a notice posted only in a closed commercial messenger group, an independently operated listing module can apply its own categories and access rules. These are design choices to verify, not results of a completed compatibility audit.

The [sample access scenarios](../examples/access-scenarios.json) are a test specification. They are not executable tests.
