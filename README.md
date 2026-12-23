# soh-i.github.io

Source of https://soh-i.github.io/. Plain HTML and one stylesheet. There is no build step: GitHub Pages publishes whatever is on `master`, usually within a minute.

| File | What it holds |
|---|---|
| `index.html` | Home: photo, name, research sentence, title, address, email, profile links |
| `about.html` | About: degrees, interests, fellowships, awards, favorites |
| `works.html` | Publications and patents |
| `contact.html` | Only forwards old links to Home |
| `public/css/style.css` | All styles. Colors are at the top, under `:root` |
| `public/img/thumbs/` | Small figures shown on Publications |
| `sitemap.xml`, `robots.txt` | For search engines |
| `public/img/originals/` | Full-size originals of those figures. No page uses them directly |

## Updating the site with an agent

Open this folder in Claude Code or another coding agent, paste one of these, and fill in the brackets.

**Add a paper**

> Read README.md. Add this paper to Publications: [DOI]. Put it under [category, or "suggest one"]. Figure: [file name in `public/img/originals/`, or "none"]. Show me a local preview and wait for my OK before you publish.

**A preprint or accepted paper is now published**

> Read README.md. This paper is now published: [new DOI]. Update its entry on Publications, including the title and author list if they changed. Show me a preview first.

**Add a patent, award, fellowship or job change**

> Read README.md. Add this to [About / Patents / Home]: [details and dates]. Show me a preview first.

**Yearly check**

> Read README.md. Compare Publications with my Google Scholar profile (the link is on Home) and tell me what is missing. Then check every link on the site. Do not change anything yet.

## Rules for the agent

### Adding a paper

1. Get the title, authors, journal, year, volume and pages from the DOI record: `https://api.crossref.org/works/<DOI>`. Do not write them from memory.
2. Check the journal page for a note on equal contribution. If you cannot open it, say so and ask. Do not guess.
3. Check that the paper is not already on the page, for example as a preprint. If it is, replace that entry.
4. Put it in the right category, newest first. The categories are: Retrospective clone isolation, CRISPR-Cas engineering, Lineage tracing and DNA event recording, RNA biology, Genomics, Patents. Ask before you add a new one.
5. Change the "Last updated" date at the bottom of `works.html`, in both the `datetime` value and the visible text. Change the `works.html` date in `sitemap.xml` to match.

Entry without a figure:

```html
          <li>
            <p class="title"><a href="https://doi.org/DOI" target="_blank" rel="noopener">Title in sentence case, no final period</a></p>
            <p class="authors">First Author<sup>†</sup>, <b>Soh Ishiguro</b><sup>†</sup>, and Last Author. <sup>†</sup>Equally&nbsp;contributed.</p>
            <p class="venue"><i>Journal Name</i> (2026), 12:345–356.</p>
          </li>
```

Entry with a figure:

```html
          <li class="has-figure">
            <div>
              <!-- the same three lines: title, authors, venue -->
            </div>
            <div class="thumb"><img src="public/img/thumbs/NAME.webp" width="320" height="HEIGHT" loading="lazy" alt="Figure: Title of the paper"></div>
          </li>
```

Format:

- List every author, with a comma and "and" before the last one. Only "Soh Ishiguro" is bold.
- Equal contribution is always †. Leave out the marks and the note if there was none.
- Species names are in `<i>`. Write `&` as `&amp;`.
- Page ranges use an en dash (–). For article numbers, write `volume:number`.
- The title links to the DOI. Images are not links.

Related links, such as a Research Highlight, software or plasmids, go in a list right after the `venue` line. Keep the last word and the arrow together:

```html
              <ul class="extra">
                <li><a href="URL" target="_blank" rel="noopener">Software on <span class="more">GitHub<svg viewBox="0.8 0 9.2 10" width="8.3" height="9" aria-hidden="true"><use href="#arrow"/></svg></span></a></li>
              </ul>
```

### Adding a figure

Put the original in `public/img/originals/` and make a small WebP copy with ImageMagick. The second command prints the width and height for the `<img>` tag.

```sh
magick public/img/originals/NAME.png -resize 320x -quality 80 public/img/thumbs/NAME.webp
magick identify -format '%w %h\n' public/img/thumbs/NAME.webp
```

If the first figure on Publications changes, also:

- update its `prefetch` line in the `<head>` of `index.html` and `about.html`
- use `decoding="sync"` instead of `loading="lazy"` on that image

### Editing About and Home

- Dates look like `(Oct 2023)` or `(Apr 2021–Mar 2023)`. Newest first.
- On Home, the @ in the email is an image, to keep it away from spam bots. Do not replace it with a typed @ or a `mailto:` link.
- If the job title or affiliation changes, also update the `<head>`: the descriptions in `index.html` and `about.html` (each appears twice) and the profile data in `index.html`.
- If a profile link on Home changes, update `sameAs` in that profile data too.
- Links to other sites open in a new tab: `target="_blank" rel="noopener"`. Menu links do not.

### Preview, check, publish

1. Preview with `python3 -m http.server 8765` and open http://127.0.0.1:8765/.
2. Look at the changed page at desktop width and at 320px. Check that images load, new links open and nothing scrolls sideways.
3. Show the owner and wait for an OK. Pushing to `master` changes the live site.
4. Commit only the files that belong to the change, then push to `master`.
5. Confirm that the change is on https://soh-i.github.io/. Browsers can show the old version for up to 10 minutes.

### Please do not

- Add frameworks, build tools, analytics or third-party scripts.
- Change the design, fonts or colors as part of a content update.
- Put images in the main folder. Only `favicon.ico` belongs there.
- Publish phone numbers, or a CV that shows an old address or job.
