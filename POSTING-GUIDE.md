# Posting a Field Note

New entries are written in **Pages CMS**, a free editor that saves straight into this GitHub repository. GitHub rebuilds the site by itself, and the entry is live about a minute after you save.

## One-time setup

1. Go to **https://app.pagescms.org** and click **Sign in with GitHub** (use the keslergo-official account).
2. When asked, **install the Pages CMS GitHub App** and give it access to the **keslergowebsite** repository only.
3. Back in Pages CMS, open **keslergo-official / keslergowebsite**. You'll see **Field Notes** in the left menu.

## Writing a new entry

1. Click **Field Notes → Add an entry** (the + button).
2. Fill in the fields:
   - **Title**: the headline.
   - **Publish date**: today, or the date you want shown. The newest date appears first on Field Notes and on the homepage.
   - **Category**: the small label above the title, e.g. *2027 Zodiac Forecast*, *Feng Shui*, *Date Selection*.
   - **Summary**: one or two sentences. Shown on the Field Notes page and in Google.
   - **Main photo**: upload a JPG under about 1 MB. Landscape or square both work.
   - **Photo description**: what the photo shows, in a few words.
   - **Entry**: the article. Use the toolbar for headings, bold, italics, bullet lists, quotes and links. Use **Heading 2** for section titles.
   - **Booking box**: the box with the *Send an Inquiry* button at the end. Edit the text, or clear it to hide the box.
   - **Minutes to read**: leave empty and it's worked out for you.
3. Click **Save**. Wait a minute, then refresh keslergo.com/field-notes.html.

The entry automatically appears:
- on the **Field Notes** page (newest first),
- in **Notes from practice** on the homepage (latest three),
- under **More Field Notes** at the end of other entries,
- in the sitemap for Google.

## Editing or removing an entry

Open it under **Field Notes**, change it, click **Save**. To remove one, use **Delete** in the entry's menu.

## Tips

- The web address comes from the title on the day you create the entry (e.g. `keslergo.com/feng-shui-for-a-new-office.html`). Renaming the title later does **not** change the address, which keeps shared links working.
- Paste text as plain text (Ctrl+Shift+V / Cmd+Shift+V) to avoid carrying over fonts from Word or Google Docs.
- Chinese characters can be typed or pasted directly.
- If something looks wrong after saving, open the repository on GitHub → **Actions** to see whether the last build failed. Saving the entry again usually fixes a one-off failure.

## What not to touch

Leave the other files in the repository alone (the main pages, `_layouts`, `_includes`, `_config.yml`, `.pages.yml`, `CNAME`). The design lives there.
