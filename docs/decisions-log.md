# Decisions log

Key decisions about the site, newest first, each with a one-line reason.
Detailed technical reasoning lives in `CLAUDE.md` and
`architecture-decisions.md`; this is the short list.

| Date       | Decision                                                                    | Why                                                                                 |
| ---------- | --------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| 2026-12-21 | First content to add: About page and homepage photo                         | Cathal's choice; they are what every visitor sees first.                            |
| 2026-12-21 | Homepage tagline and subtitle kept as they are for now                      | Cathal will revise them later.                                                      |
| 2026-12-21 | Photos and documents are not uploaded through the editor                    | They need hidden location/author data stripped first, which Claude does.            |
| 2026-12-21 | Browser edits save to a `drafts` branch; `main` is the live site            | Nothing goes public without Cathal's explicit approval.                             |
| 2026-12-21 | Pages CMS (app.pagescms.org) as the no-code editor                          | Free, GitHub login, edits the same files; if it disappears, the site is unaffected. |
| 2026-12-21 | Old duplicate Vercel project `portfolio-site` to be deleted                 | Two copies of the same site confuse search engines.                                 |
| 2026-12-21 | `www.cdoherty.me` permanently redirects to `cdoherty.me`                    | One address for search engines; www visitors still arrive.                          |
| 2026-12-21 | Canonical address set to `https://cdoherty.me`                              | Search engines were told the site lived at the old vercel.app address.              |
| 2026-12-21 | Desktop working copy is a real Git clone at `Website Folder/portfolio-site` | The old downloaded copy was not connected to GitHub, so edits there went nowhere.   |
| 2026-11    | Domain `cdoherty.me`, bought through Vercel, DNS on Vercel                  | One account for hosting and domain; renews automatically.                           |
| 2026-09    | Astro static site on GitHub, hosted on Vercel                               | Simple, fast, free, and every push rebuilds the site automatically.                 |
