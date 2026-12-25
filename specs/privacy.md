# Privacy

**Status:** Draft · **Prefix:** PRV

## Purpose

People can always take all their data with them, bring it back, or delete it, and see what is stored.

## Data model

| Entity | Field | Type | Required | Limits |
|---|---|---|---|---|
| ExportJob | id, user, state, requested_at, ready_at, expires_at, size_bytes | id, id, enum, time, time, time, int | yes | state `running`, `ready`, `failed`, `expired`; one running per user; 3 per user per day; link valid 7 days |
| Manifest | format, version, exported_at, time_zone, files | text, text, time, text, list | yes | files `{path, entity, count}`, one per entity the requiring spec lists |
| DeleteRequest | id, user, requested_at, done_at | id, id, time, time | yes | done within 24 h; backups purged within 30 days |
| InventoryEntry | category, purpose, retention, third_parties | text, text, text, list | yes | one per category of data the requiring spec stores |
| Integration | name, enabled | text, bool | yes | enabled default false |

## Requirements

| ID | Requirement | Verified by |
|---|---|---|
| PRV-1 | "Export all my data" runs as a job and produces one ZIP: `manifest.json` `{format (the requiring spec's name), version, exported_at, time_zone, files: [{path, entity, count}]}` plus one JSON Lines file per entity the requiring spec lists. | given a user with 12 tasks and 3 projects, when the export finishes, then `manifest.json` lists `tasks.jsonl` with count 12 and `projects.jsonl` with count 3 and the files have that many lines |
| PRV-2 | The export holds every record the user owns, archived and trashed included, and never secrets (password hashes, 2FA secrets, API keys, third-party tokens) or sync bookkeeping (tombstones, change logs). Other people appear in it only as far as the user could already see them in the app (a name on a comment), never their email, settings or private records. | given a user with a password and an API key, when the export is searched, then no file has a `password_hash`, key or token value, and trashed records are present |
| PRV-3 | An export of ≤ 1 GB is ready within 10 minutes; the user is told when; the download link works for 7 days, only for that user, and, when the app has accounts, needs `@specfork/auth:AUTH-23` re-authentication (server mode; see PRV-11). | given `ann`'s finished export, when `ben` opens its link signed in, then the answer is 404; when `ann` opens it on day 8, then 404 |
| PRV-4 | At most one export at a time and 3 per day per user. | given 3 exports today, when a 4th is requested, then the answer is `export_limit`; given one export running, when another is requested, then `export_running` |
| PRV-5 | Import accepts an export of the same `format` and a compatible `version` into the user's data: records get new ids, references are remapped, nothing existing is overwritten; a failed import changes nothing. | given an export with 12 tasks, when it is imported twice, then there are 36 tasks, the first 12 unchanged; given a file whose 5th record is broken, when imported, then nothing was added |
| PRV-6 | "Delete all my data" (account kept, if any) needs re-authentication where there are accounts, and typing a confirmation word; it removes every record the user owns in every requiring spec, within 24 hours, and confirms by email when the user has one, otherwise on screen. Records that belong to a group (a team, a shared space) are not the user's own: they follow the requiring spec's rule, and the confirmation screen names what will stay. | given a user with 12 tasks, when delete-all is confirmed with the typed word and 24 hours pass, then a new export has 0 records and the account still signs in |
| PRV-7 | Where the app has accounts, deleting the account is delete-all plus `@specfork/auth:AUTH-16`. | given an account with data, when the account is deleted, then signing in fails with `invalid_credentials` and none of its records exist |
| PRV-8 | Deleted data is purged from backups within 30 days; the inventory page says so. | given the inventory page, when it is read, then it says deleted data leaves backups within 30 days; given a backup taken before a deletion, when 31 days have passed, then no backup still holds the deleted records |
| PRV-9 | Inventory page: each category of data stored (from the requiring spec), why, how long it is kept, and which third parties receive any of it. | given a requiring spec that stores tasks and reminders, when the inventory page is read, then it lists both with a purpose, a retention period and any third party |
| PRV-10 | No personal data goes to a third party unless the user turns that integration on; each one is listed in the inventory and can be turned off, which stops sending at once. | given a calendar integration turned on then off, when a task changes afterwards, then no request goes to the calendar service |
| PRV-11 | Local mode, for data kept on the device with no account: export writes the same ZIP (PRV-1) to a location the user picks, at once, with no link, re-authentication or PRV-4 limits; import reads a file the user picks; delete-all runs on the device after the typed confirmation. | given a device with no network, when export is used, then the ZIP of PRV-1 is saved at the chosen location at once |

## Examples

- 12 tasks, 3 projects → manifest counts 12 and 3
- export searched for `password_hash` → not found
- another user opens the link → 404; owner on day 8 → 404
- 4th export in a day → `export_limit`
- import the same export twice → two new copies, originals untouched
- delete-all, 24 h later → export has 0 records
- integration turned off → no further requests to it

## Out of scope

- Legal texts (privacy policy, terms), consent banners, data processing agreements.
- Admin-side legal holds.

## Decisions

- JSON Lines per entity with a manifest: easy to read, stream and re-import, independent of any stack.
- Import never overwrites: merging is safer done by the user after import.
- 0.2: an export shows other people only as the user already sees them (PRV-2). An export that copied co-workers' emails or private fields would turn a privacy feature into a leak.
- 0.2: delete-all covers what the user owns; group-owned records follow the requiring spec (PRV-6), and the screen says what stays, so "delete all" never silently means less than it says.
