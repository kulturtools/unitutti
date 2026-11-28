# Features

## First prototype and release

The first prototype covers one complete task: post an orchestral engagement, find it from another eligible organisation and deny access after membership revocation. It uses fictional listings and memberships. The first documented release adds email confirmation, manual verification, several memberships per account, configurable fields, search, expiry, protected attachments, a basic reporting and moderation process, responsive core views and explicit public JSON/CSV export. Existing social features are integrated only where the access rules remain intact.

## Using the app

The planned mobile layout has five bottom tabs: Feed, Groups, Create, Chats and Saved. Search, profile and notifications sit at the top. Users switch between their university feeds or a combined feed and filter by category, offer/request, instrument or subject, place, date and other relevant fields. Ordinary discussions can coexist with listings. A listing requires a category and the applicable structured fields.

Registration should work with a university email or a private email. Confirmed institutional domains can automatically unlock the corresponding eligible feeds and groups under local rules. Applicants can submit an application confirmation; students without university mail and alumni can submit appropriate evidence for manual review. Access differs by membership type. A person can join several universities with one account. External organisers could receive limited posting rights after review.

When photographing a noticeboard advertisement, the user selects its category and enters the relevant fields, for example instrument, price and condition. Photos are optional; remove third-party contact details unless authorised to publish them. A listing can be edited, closed as filled, or expire. Reactions, comments, bookmarks, private messages and internal forwarding are planned using existing compatible features. Outside the app, share a platform-independent link through the device's share function or copy it; protected content stays behind the access check. No provider-specific integration is required.

## Listing categories

| Category | Examples |
|---|---|
| Engagements | Muggen, orchestral substitutes, concerts, studio sessions; instrument, rehearsal, date, place and fee |
| Housing | WG rooms, flats, sublets and housing requests; rent, size and availability |
| Instruments and materials | Sales, requests, exchanges and loans of instruments, scores, costumes or props |
| Jobs | Vacancies, auditions, castings, teaching positions and internships; discipline and deadline |
| Projects | Ensembles, chamber music, theatre, film, exhibitions and interdisciplinary collaboration |
| Study and lessons | Lessons, accompaniment, tutoring and practice partners |
| Training | Masterclasses, workshops, competitions and scholarships |
| Rooms and resources | Rehearsal rooms, studios, stages, workshops, recording space and equipment |
| Events | Concerts, performances and exhibitions; existing calendar where suitable |
| Mentoring and exchange | Alumni advice, career questions and peer support |

The [category examples](../examples/categories.json) are illustrative configurations, not separate software modules. University room booking and application systems can be linked rather than replaced.

## Groups and moderation

University groups and cross-university subject groups are planned for instruments, composition, conducting, musicology, dance, acting, puppetry and other artistic disciplines. Profiles can optionally include instruments, subject, languages and portfolio links, with adjustable visibility. Existing groups, calendar and polling modules should be checked for compatibility.

Local moderators handle reports, spam, categories and group rules. A configurable minimum number of active group members can unlock applications for moderation; active participants may apply or be invited. Appointment requires human approval and revocable local permissions. Moderators do not gain access to private chats or verification evidence merely by holding that role. Blocking, muting, reporting and a simple appeal path are part of the planned experience.

## Later work

Full bottom navigation, saved searches and opt-in alerts, richer profiles, event integration and automated moderation invitations follow the first secure workflow as time allows. A mobile-installable web app and native iOS/Android apps are later options. Push notifications must not disclose private contents; protected records should not be cached for offline use by default. OCR for notices, automatic matching, external single sign-on, full federation, dedicated room booking and payments are outside the first release. The first release does not need its own messenger or activity ranking system.
