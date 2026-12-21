# Editing the site in your browser

For small changes (a typo, a sentence on your About page, a project's
summary) you can edit the site yourself in a web browser, with no code. For
anything bigger (new documents, photos, your CV, layout changes) just send it
to Claude in the Website project and ask.

## The one idea to keep in mind

There are two copies of the site:

- **Live**: what everyone sees at cdoherty.me.
- **Drafts**: your private working copy. Everything you edit in the browser
  goes here first.

Nothing you do in the editor can change the live site by itself. When you're
happy with your drafts, you ask Claude to publish them (or follow
"Publishing your drafts" below).

## First time only: connect the editor

1. Go to <https://app.pagescms.org>.
2. Click **Sign in with GitHub** and approve. Use the same GitHub account
   that owns the `portfolio-site` repository.
3. If it asks which repositories it may use, choose **Only select
   repositories** and pick `portfolio-site`.
4. Open **portfolio-site**, then use the branch menu at the top to choose
   **drafts**. Always check it says **drafts** before you edit.

## Fixing a typo or editing text

1. Open the editor and make sure the branch says **drafts**.
2. In the left menu choose **About page**, **Writing** or **Projects**.
3. Click the entry you want, change the text, and click **Save**.

Formatting buttons (bold, italic, headings, links, lists) are along the top
of the text box.

## Adding a new piece of writing or a project

1. Choose **Writing** or **Projects**, then **Add an entry**.
2. Fill in the title, summary and other boxes, then the text.
3. Leave **Keep hidden (draft)** ticked until it's ready to be public.
4. Click **Save**.

Choose the title carefully the first time. The web address of a new entry
is made from its title and never changes afterwards, so other people's
links keep working. If you later change the title, the address stays the
same, which is fine.

## Seeing your changes before they go live

Every time you save, Vercel builds a private preview of the drafts copy
within a minute or two. Ask Claude for the preview link, or find it at
<https://vercel.com> → **portfolio-site-3y8x** → **Deployments** → the newest
one marked **drafts**. You'll need to be signed in to Vercel to open it;
nobody else can see it.

## Publishing your drafts

Tell Claude "publish my drafts". Claude will show you exactly what changed
and then make it live.

## Undoing a change

Every save is recorded, so nothing is ever lost. Tell Claude what you'd like
to undo ("put the About page back to how it was yesterday") and it will
restore it.

## Photos and documents

Please don't upload photos or PDFs through the editor; it is switched off
on purpose. Send them to Claude instead. Phone and drone photos carry hidden
GPS location and camera details, and documents can carry author names and
comments. Claude strips those before anything is published.
