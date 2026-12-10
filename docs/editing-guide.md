# Editing pcctc.org

A guide for keeping the PCCTC website up to date. You don't need any technical background;
if you can fill in a web form, you can edit the site. The site's content is yours to run:
posts, studies, team changes, text fixes, all of it, without checking in with anyone.

## How it works, in one paragraph

Everything you see on pcctc.org (news posts, the study lists, the team page, the text on
most pages) lives in plain text files. Pages CMS is a website, https://app.pagescms.org, that
shows those files to you as ordinary forms. When you press **Save**, your change is recorded,
the site rebuilds itself, and a few minutes later the change is live. Every save is kept
forever, so anything can be undone. And nothing you do in the editor can take the site
offline: if a change can't be built for some reason, the site keeps showing the previous
version and Travis is notified automatically.

## Signing in

There is no password. Each time you sign in, a six-digit code is emailed to you.

1. The first time, open the invitation email from Pages CMS and click the link in it. After
   that, just go to **https://app.pagescms.org**.
2. Type your email address and click **Continue with email**. Ignore the
   "Sign in with GitHub" and "Sign in with Google" buttons; those are for other kinds of
   accounts.
3. Check your inbox for an email with the subject *Your sign-in code is 123456* and type the
   six digits. Codes expire after five minutes; if yours has, ask for a new one on the same
   screen.
4. You'll land on a list of projects. Open **pcctc-website**. Bookmark
   https://app.pagescms.org so you can come straight back.

![The Pages CMS sign-in form: Sign in with GitHub and Sign in with Google buttons, then an Email box and a Continue with email button](images/01-sign-in.png)

Tip: your email inbox is the key to the site, so keep it secure, and never forward a code
to anyone.

## Finding your way around

The project opens on **Overview**, which has a quick link to every section, a list of recent
saves by you and others (**Activity**), your unsaved **Drafts** (see "Drafts" below), and the
pages you visited last. The sidebar on the left lists everything you can edit. Each item
corresponds to a part of the site:

| In the sidebar | What it changes on the site |
|---|---|
| **Homepage** | the number of research sites quoted on the homepage, /about and /partner, and in search results |
| **News** | the posts on pcctc.org/news, and the three newest on the homepage |
| **Studies → Featured studies** | the highlighted study cards on the homepage and at the top of /studies |
| **Studies → Studies managed by the PCCTC** | the "Managed by the PCCTC" list on /studies |
| **Studies → Studies at consortium sites** | the "Open at consortium sites" list on /studies |
| **Studies → Registries** | the registry cards and the "Active substudies" list on /registries |
| **Services** | the service descriptions on /services, and the service cards on the homepage |
| **Engagement models** | the "How we engage" cards at the top of /services |
| **About page → Management team** | names, titles, headshots and short bios on /about |
| **About page → Scientific Oversight Committee** | the committee list on /about |
| **About page → Key numbers** | the four big statistics on the homepage and /about |
| **Expertise page** | the four sections of text on /expertise |
| **Guiding principles page** | the numbered principles on /guidingprinciples |
| **Working groups** | the working groups and their publication lists on /workinggroups |
| **Media** | the image library (headshots, graphics) |

![The sidebar: Overview, then Homepage, News, Studies, Services, Engagement models, About page, Expertise page, Guiding principles page, Working groups, and Media](images/02-sidebar.png)

A few parts of the site are not in this list: the homepage text (apart from the number of
research sites), the mission and history on /about, the /talent page, most of the Partner page, the privacy page, and the banner text at
the top of each page.
Those live in the site's templates rather than its content and change rarely. If one of them
needs editing, or the site needs a new section, that's a change to the structure; bring it to
Travis (see "When to bring in Travis").

### The homepage

Most of the homepage is filled in from other sections: the four big numbers come from
**About page → Key numbers**, the service cards from **Services**, the study cards from
**Studies → Featured studies**, and the three latest posts from **News**. **Homepage** in the
sidebar holds one setting, the number of research sites, which the homepage, /about, /partner
and search results all quote. The Services and Expertise pages mention the same number in
their own text, so update those by hand when it changes. The rest of the homepage's wording is
part of the templates mentioned above.

![The Homepage form: a single Number of research sites field set to 300, with help text below it](images/08-homepage.png)

## Editing something that already exists

Take a typo in a news post as the example.

1. Click **News** in the sidebar. You'll see the posts, newest first. Use the search box
   ("Search entries...") if you're looking for a specific one.
2. Click the post. It opens as a form.
3. Make your change.
4. Click **Save** at the top right. That's it; the site will update on its own (see "What
   happens after you save" below).

![The News list: titles with dates, a search box, and a New entry button](images/03-news-list.png)

![A news post open for editing: Title, Date, Author, Summary, External link and Body fields, with Save, a clock icon and a ⋮ menu at the top right](images/04-news-entry.png)

Notes:

- **Save stays greyed out until you've changed something.** If it won't light up, nothing is
  different yet.
- Under some fields you'll see short help text explaining what they're for. If a field has
  a problem (a link without `https://`, an NCT number in the wrong format), a red message
  appears under it and Save won't go through until it's fixed.
- The clock icon next to Save opens the **History** of that item: every past save, with who
  made it and when.
- The **⋮** menu next to Save is where **Delete** lives, if a post needs to come down
  entirely. It asks you to confirm.

### The fields on a news post

| Field | What to put there |
|---|---|
| **Title** | The headline. For a new post this also becomes the web address (see below). |
| **Date** | The publication date. Posts are listed newest first. |
| **Author** | Pre-filled; change it only if someone else wrote the post. |
| **Summary** | One or two sentences shown on the news card and in search results. Make it different from the title; if it's identical, the card hides it. |
| **External link** | Only for posts that point somewhere else (a journal article, a press release, a video). Paste the full address starting with `https://`. The post page then shows a "Read the full article" button. |
| **Body** | The text of the post. Optional for external-link posts. Select some text to make it bold or italic or to add a link; type **/** on an empty line for a menu of headings, lists, quotes and images. Use Heading 2 or 3 for subheadings (the title is already the page's main heading). |

## Adding a news post

1. Click **News**, then **New entry** at the top right.
2. Type the title. When you create the post, its web address is made from the title: a title
   of *Just Published: Recruitment Strategies in the PROMISE Registry* gives
   `pcctc.org/news/just-published-recruitment-strategies-in-the-promise-registry`. The address
   can't be changed after that, because renaming would break links and search rankings, so
   settle the title before you click **Create entry**. You can still edit the title later;
   the address keeps the original wording.
3. The date is set to today and the author is pre-filled; change either if needed. Fill in
   the rest, write the body (or paste the external link), and click **Create entry**.

![The New entry form, with today's date and the author already filled in, and Cancel and Create entry buttons at the top right](images/05-new-post.png)

Two kinds of posts exist on the site, and both are fine:

- **A link-out post**: title, date, summary and an External link, with no body. The post page
  shows the summary and a "Read the full article" button.
- **A full post**: title, date, summary and a body written in the editor, with or without an
  external link.

## Editing lists: studies, registries, services, team, numbers, publications

These sections open as one long form with one card per item. The cards are numbered
(Item #1, Item #2, ...) rather than titled, so to find a particular study or person use
your browser's Find (Cmd+F on a Mac, Ctrl+F on Windows) and type part of the name.

- Edit any card and **Save** once at the end; you don't need to save after each item.
- **Add item** (at the bottom) adds a blank card.
- Drag a card by the dotted handle on its left to reorder. The order here is the order on
  the site.
- The trash icon on the right removes a card (it asks you to confirm). Removing a card from the list is
  how you take a study or a person off the site; there's no separate "delete" step.
- Study links: for a managed study, fill in the **NCT number** and leave **Link (override)**
  blank; the site links to ClinicalTrials.gov by itself. Consortium studies have no link
  field at all; the NCT number is enough.
- The **Anchor** field on services, expertise sections and working groups is part of a web
  address that other pages link to. Leave it alone on existing items.

![A study list form: numbered item cards, each with a drag handle on the left and a trash icon on the right, and a Collapse all link](images/06-list-form.png)

### Which list a study goes in

/studies has two lists, and a study belongs in only one of them.

- **Studies managed by the PCCTC** follows the Project Matrix in Airtable: LLC or FSP
  projects whose PCCTC Project Status is "Active" and that have a ClinicalTrials.gov record.
  Copy each study's **Accrual status** from the Matrix and add new studies at the top. The
  page groups studies by status on its own (open to accrual first, then in development,
  closed to accrual, pending closure), so nothing needs reordering when a status changes.
- **Studies at consortium sites** lists interventional trials open at consortium sites that
  the PCCTC doesn't manage. Each needs only a title, phase and NCT number, and the most
  recently registered go at the top. If the PCCTC manages a study, it goes in the list above
  instead.
- Registries and observational studies stay off both lists. Registries have their own page:
  **Studies → Registries** holds one card per registry, and each card has an **Active
  substudies** list. Add a substudy there with its full title (short name first) and its
  accrual status from the Matrix, and remove it when the project closes. Substudies from
  every registry appear together in one list on /registries.
- Write phases with Arabic numerals ("Phase 2", "Phase 1b/2") so the badges match.

### Team bios and engagement models

- Each card under **About page → Management team** has an optional **Short bio** of two to
  four sentences. Filling it in turns that person's card on /about into one that opens to
  show the bio. Add bios for the whole team at the same time, so every card works the same
  way.
- **Engagement models** holds the "How we engage" cards at the top of /services. Each card
  has a title, bullet points, and a one-sentence closing note under the bullets.

### Working group descriptions

Each group's **Description** uses the same editor as a news post body. To add a link, select
the words, click the link icon at the right end of the toolbar that appears, paste the full
address (starting with `https://`) and click the check mark. Bold, italic and lists work too,
and Enter starts a new paragraph. Leave out headings, images and tables: the group's name is
already the heading, and the page isn't set up for the other two.

## Images

- **Media** in the sidebar is the image library. Headshots live in the `team` folder. Drag
  an image onto the page or use the **Upload** button at the top right. Give files sensible names before uploading (`smith-headshot.jpg`, not
  `IMG_4821.jpg`); the name becomes part of the image's web address.
- To add a headshot, open **Management team**, find the person's card, and use the
  **Headshot** picker to choose an uploaded image. Headshots are shown square; something
  around 600 × 600 pixels is plenty.
- To put an image in a news post, type **/** on an empty line in the body and choose
  **Image**.
- **Only upload images PCCTC owns**: headshots, our own graphics, photos we took. No stock
  photography and nothing copied from another website.

About the old site's pictures, in case you wonder why they didn't come across: the previous
site was built for us by an outside consultant, and its decorative photos were stock images.
A stock-photo license belongs to whoever bought it, and we have no record of PCCTC holding
those licenses; they most likely sat with the consultant or came with the Squarespace
template. Reusing the pictures would have been a copyright risk, so we left them behind and
kept only what is clearly ours: the logo and the team headshots. If you're unsure whether an
image is ours to use, ask Travis. If we want decorative photography again, we'd license it
in PCCTC's name or take our own.

![The Media library: a search box, a team folder, the logo files, and an Upload button](images/07-media.png)

## What happens after you save

1. Your change is recorded immediately. You can see it in the item's History.
2. The site rebuilds, which usually takes two to five minutes, occasionally up to ten.
3. Open the page on pcctc.org to check. If you still see the old version, your browser may
   be showing you a copy it kept: hold **Shift** and click the reload button, or open the
   page in a private/incognito window. Browsers keep a copy for up to ten minutes.

There is no preview: saving publishes. So read your change over before you save, and look at
the live page afterwards. If you save something you didn't mean to, just edit it again and
save; the fix publishes the same way.

### Drafts

While you edit, the editor keeps your unsaved changes as a draft in this browser on this
computer. A **Draft** label appears at the top of the form, and the draft is listed under
**Drafts** on the Overview page, so you can close the tab and pick up where you left off.
Nobody else sees a draft, it isn't on the site, and it doesn't follow you to another
computer. Saving clears it. To throw a draft away instead, open the menu beside it under
**Drafts** and choose **Discard draft**.

## If something doesn't look right

| What you see | What's going on | What to do |
|---|---|---|
| Save is greyed out | Nothing has changed yet (on an existing item, Save only lights up once something differs) | Make your change; if you already did, check it actually registered |
| The save won't go through and a field shows a red message | Something in that field isn't valid | Fix it (usually a link missing `https://`, or an empty required field) |
| An error after pressing Save | The save didn't go through; your changes are still in the form as a draft | Try again. If someone else saved the same item while you were editing, the editor shows both versions so you can choose. If it keeps failing, take a screenshot and send it to Travis |
| Your change isn't on the site after 10 minutes | Usually your browser's cached copy; occasionally a failed rebuild | Shift+reload or a private window. Check the item's History shows your save (it will). If it's still missing after 20 minutes, the rebuild probably failed; Travis is notified automatically when that happens and the site keeps showing the previous version meanwhile, so a quick note to him is all that's needed |
| You deleted or changed something by mistake | Nothing is lost; every save is kept | Edit and save again if it's quick. If it's a big one (a whole list gone), ask Travis to restore the earlier version; that takes him a minute |
| No sign-in code arrives | Mail delay or spam filter | Wait a minute, check spam, then ask for a new code. Codes expire after five minutes |
| The invitation link doesn't work | It was already used or has expired | Go to app.pagescms.org and sign in with your email as usual; if that fails, ask Travis for a fresh invitation |
| A section you were told about isn't in the sidebar | The editor was already open when the section was added | Reload the page |
| The editor looks broken or won't load | A hiccup on the editor's side | Reload the page; if that doesn't help, sign out and back in, or try another browser. If app.pagescms.org itself is down, your edits can wait; nothing is lost |

## Ground rules

- Saving publishes. There's no preview, so proofread first.
- A new post's web address comes from its title and is fixed when you create the post.
- Don't edit **Anchor** fields on existing items.
- Only PCCTC-owned images.
- Keep the **Summary** different from the title.
- If two people edit the same item at the same time, whoever saves second is shown both
  versions before anything is overwritten.

## When to bring in Travis

Everything in this guide is yours to do without asking. Travis Gerke looks after the site's
structure, so he's the person for:

- a new section, page or field (say, a new list on a page, or a new kind of post);
- changes to text that isn't in the editor (homepage, About mission and history, /talent,
  the Partner page, privacy, page banners);
- anything that looks broken after you've tried the troubleshooting table;
- access problems, such as a fresh invitation;
- an image question you're not sure about (ownership, or where it should go).

When you write, say what you were trying to do and include a screenshot if there's an error
message.

## Your first session

1. Sign in and bookmark https://app.pagescms.org.
2. Open **News**, open the newest post, and look around. Close it without saving.
3. Open **Studies → Studies managed by the PCCTC** to see what a list form looks like.
4. Make one small, real edit (a typo anywhere will do) and watch it go live.
5. Post your first news item the same way. Read it over once before saving, then check the
   live page a few minutes later.

## A few words you'll see

- **Entry**: one item in a list, such as one news post.
- **Filename**: the last part of a post's web address, ending in `.md`.
- **Save**: record the change and publish it. On a new post the button says **Create entry**.
- **Draft**: changes you haven't saved yet, kept only in your browser on this computer.
- **Overview**: the page the project opens on, with quick links, recent activity and your
  drafts.
- **History**: the list of past saves for an item.
- **Project Matrix**: the Airtable table (Operations > Project Matrix) that decides which
  studies appear under Studies managed by the PCCTC and which accrual status each shows.
- **pcctc-website** and **main**: the name of the site's file collection and its one
  working copy. You'll always be in these; there's nothing to choose.
