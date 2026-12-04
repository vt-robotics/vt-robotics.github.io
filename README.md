# vt-robotics.github.io
Website for robotics at Virginia Tech: https://vtrobotics.io

The site is built with [Jekyll](https://jekyllrb.com/). Cloudflare builds and publishes it on every push to `main`, which takes about ten minutes. GitHub Pages is switched off for this repository, so https://vtrobotics.io is the only address.

## Editing

| To change | Edit |
| --- | --- |
| Faculty on the People page, and the page for each person | one file per person in `_people/` (portraits go in `assets/images/people/`; see below) |
| Home page text and photo | `index.html` (photo in `assets/images/`) |
| The four panels on the home page | `_data/home_panels.yml` |
| Sponsor logos on the home page | `_data/sponsors.yml` (logos go in `assets/images/sponsors/`) |
| Courses | `_data/courses.yml` |
| Symposium page | `vrs.html` |
| Blog posts | one file per post in `_posts/`; its photos and other files go in `assets/blog/` (see below) |
| Header, navigation, footer | `_layouts/default.html` |
| The site's name and description in search results | `_config.yml` (see "Search engines" below) |
| Fonts, colors, spacing | `assets/css/main.css` |

### Adding a person

Each faculty member is one file in `_people/`, and gets a page of their own at `/people/file-name/`. To add someone, copy any file in that folder and change it. Name the file after the person, **last name first**, in lower case with hyphens and plain letters a to z only (write `muller`, not `müller`): `losey-dylan.md` for Dylan Losey, `akbari-hamed-kaveh.md` for Kaveh Akbari Hamed. The People page lists everyone in the order of the file names, so this is what keeps it alphabetical by last name. The fields (all explained again at the top of `_people/akbari-hamed-kaveh.md`):

- `name`: full name, as it should appear on the site
- `title`: rank, for example `Associate Professor`
- `department`: home department, for example `Mechanical Engineering`
- `area`: one primary research area, for example `Human-Robot Interaction`
- `website`: the lab's website (optional)
- `website_label`: the lab's name, for example `ARCOL Lab` (optional)
- `picture`: the portrait, for example `/assets/images/people/dylan-losey.jpg` (optional; a gray silhouette is shown without one)
- `also_known_as`: other spellings of the name, for example with a middle initial as used in the `authors` of a blog post, as a list (optional). Search engines are then told that the author and this person are the same.
- `links`: other pages about the person, such as Google Scholar or a personal website, as a list of `label` and `url` (optional; shown on the person's page)
- `same_as`: addresses of other pages about the person (Google Scholar, ORCID, department profile), as a list (optional). They are not shown; they tell search engines those pages are about the same person.
- `description`: one or two sentences for search results (optional; without it, one is written from the fields above)

Below the closing `---` line, write a short bio: two to four plain sentences on what the person works on. It is optional, but strongly encouraged: it is what makes the person's page worth showing in search results. Leave it empty rather than guess.

Portraits go in `assets/images/people/`. They are shown 3:4 (portrait shape), so crop a head-and-shoulders photo to 3:4, at most 800 pixels tall, and save it as JPEG.

The People page can be sorted by research area, so spell an `area` exactly the same way for everyone who shares it (copy it from someone who does).

To list the courses a person teaches on their page, add `instructors` to those courses in `_data/courses.yml` (a list of names, one per line, spelled as in the person's `name`).

### Adding a sponsor logo

Save the logo in `assets/images/sponsors/` as a PNG with a transparent background, cropped to the edge of the artwork and no larger than 640 pixels wide or 320 pixels tall. Take the file from the sponsor's own website or brand page, and leave its colors and proportions as they are. Then add the sponsor to `_data/sponsors.yml`; the home page sorts the logos by name.

### Adding a blog post

Add a file to `_posts/` named `YYYY-MM-DD-short-name.md`. It appears at `/blog/short-name/`, and the Blog page lists posts newest first. Start the file with these fields (see `_posts/2026-12-04-agentic-policies.md`):

- `title`: the post's title
- `date`: `YYYY-MM-DD`; shown as "December 4, 2026"
- `authors`: a list of names, shown joined by commas
- `summary`: one to three sentences shown in the list
- `kind`: optional label such as `Article`, `Tutorial`, `Video` or `Paper`; `Video` also draws a play button over the picture
- `image`: optional picture, shown 16:9 in the list (a path such as `/assets/blog/short-name/cover.jpg`)
- `image_alt`: one sentence describing the picture
- `link`: for a post that lives on another website, its address; the list then links straight there, with a small arrow
- `link_label`: the website's name as shown, for example `agenticpolicies.org`; defaults to the domain of `link`

Write the post below the fields, in Markdown. A post with `link` can leave this empty: its page then shows the summary and a link to the website.

Each post has its own folder for photos and other files (videos, slides, PDFs): `assets/blog/short-name/`, named like the post. The picture for the list goes there as `cover.jpg`. To show a photo inside a post, write `![One sentence describing the photo](/assets/blog/short-name/photo.jpg)`. Keep photos under about 1600 pixels wide and save them as JPEG so pages load quickly.

## Search engines

The site is set up so that a search for "Virginia Tech robotics" or "VT robotics" finds it. Almost all of this is automatic. The parts to keep in mind when editing:

- **Our name.** To search engines the site is "Virginia Tech Robotics", with "VT Robotics" as its short form. Both are set in `_config.yml`. Write them the same way wherever we appear (LinkedIn, lab websites, slides).
- **Every page has a title and a description for search results.** They are at the top of the page's file and are not shown on the page itself:
  - `seo_title`: the line shown in search results, for example `Robotics Courses at Virginia Tech | VT Robotics`. Say what the page is in the words someone would search for, and include "Virginia Tech".
  - `description`: one or two sentences (about 150 characters) shown under that line. Each page should have its own.
- **People and blog posts** need nothing extra: a person's title and description are written from their fields, and a post uses its `title` and `summary`. A post that only links to another website, with no text of its own, is left out of search results so that the other website is found instead. A short bio on a person's page helps it appear when someone searches for their name.
- **Describe every picture** in its `alt` or `image_alt` text.
- **Pictures for sharing.** When a page is shared, the preview shows the page's own `image` (a post's picture, a person's portrait) or `assets/images/social-card.jpg` otherwise.

What is automatic, and where it lives:

- `_includes/head-seo.html` writes the title, description, address, and sharing picture into every page, along with structured data: the facts search engines read about us (who we are, that we are part of Virginia Tech, where each page sits in the site, and the details of each blog post). The structured data for a person is in `_layouts/person.html`, and for the courses in `courses.html`.
- `sitemap.xml` is the list of all pages, for search engines. It rebuilds itself on every push.
- `404.html` is the page shown for an address that does not exist. It reuses the four home-page panels (`_includes/panels.html`).
- `_headers` tells the web host (Cloudflare) how long browsers may keep fonts, pictures and videos. A replaced picture or video can therefore take up to a week to reach returning visitors; give the file a new name if it must change at once.
- Google Search Console and Bing Webmaster Tools show how the site does in search. If either asks for an "HTML tag" to prove ownership, paste the code from inside `content="..."` into `google_site_verification` or `bing_site_verification` in `_config.yml`.

## Previewing on your computer

One-time setup (Ubuntu). Install Ruby and Bundler, then install the site's gems into `vendor/`:

```bash
sudo apt install ruby-full build-essential
gem install --user-install bundler
export PATH="$HOME/.local/share/gem/ruby/3.2.0/bin:$PATH"
bundle config set --local path vendor/bundle
bundle install
```

After that, from this folder:

```bash
~/.local/share/gem/ruby/3.2.0/bin/bundle exec jekyll serve
```

and open http://localhost:4000. Pages rebuild when you save a file. Restart the command after editing `_config.yml`.

## Credits

The font is [TeX Gyre Pagella](https://www.gust.org.pl/projects/e-foundry/tex-gyre/pagella), released under the GUST Font License.
