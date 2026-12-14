# vt-robotics.github.io
Website for robotics at Virginia Tech: https://vtrobotics.io

The site is built with [Jekyll](https://jekyllrb.com/). Cloudflare builds and publishes it on every push to `main`, which takes four to five minutes. https://vtrobotics.io is the only address (see "How the site is published" below).

## Editing

| To change | Edit |
| --- | --- |
| Faculty on the People page, and the page for each person | one file per person in `_people/` (portraits go in `assets/images/people/`; see below) |
| Home page text | `index.html` |
| Home page video | `assets/video/home.mp4`, joined from the clips in `_home-video/` (see below) |
| The four panels on the home page | `_data/home_panels.yml` |
| Sponsor logos on the home page | `_data/sponsors.yml` (logos go in `assets/images/sponsors/`) |
| Courses | `_data/courses.yml` (the page sorts them by level itself; the department names it shows when sorted by department are in `_data/departments.yml`) |
| Symposium page | `vrs.html` |
| Photos on the Symposium page | `_data/vrs_photos.yml` (photos go in `assets/images/vrs/`, one folder per year; see below) |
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

Portraits go in `assets/images/people/`. The site shows every portrait 3:4 (portrait shape), and trims a photo of any other shape around its middle to fit. So use a head-and-shoulders photo, best cropped to 3:4 yourself so that you choose what is cut, about 800 pixels tall (no need for more), and save it as JPEG.

The People page can be sorted by research area, so spell an `area` exactly the same way for everyone who shares it (copy it from someone who does).

To list the courses a person teaches on their page, add `instructors` to those courses in `_data/courses.yml` (a list of names, one per line, spelled as in the person's `name`).

### Adding a sponsor logo

Save the logo in `assets/images/sponsors/` as a PNG with a transparent background, cropped to the edge of the artwork and no larger than 640 pixels wide or 320 pixels tall. Take the file from the sponsor's own website or brand page, and leave its colors and proportions as they are. Then add the sponsor to `_data/sponsors.yml`; the home page sorts the logos by name.

### Changing the home page video

The video at the top of the home page is `assets/video/home.mp4`: a silent montage of short clips that plays on repeat. Each clip is also kept as its own file in `_home-video/`, so a clip can be added, removed or moved without starting over. The number at the start of each file name is the clip's place in the montage. The folder is for editing only and is not published (Jekyll skips folders whose names start with `_`).

Every clip is in the montage's format: 1600 x 730 pixels, 30 frames per second, H.264, no sound. This command saves new footage in that format (here, four seconds starting ten seconds in, cropped around the middle):

```bash
ffmpeg -ss 10 -t 4 -i footage.mp4 -an -vf "scale=1600:730:force_original_aspect_ratio=increase,crop=1600:730,fps=30" -c:v libx264 -preset slow -crf 26 -pix_fmt yuv420p -movflags +faststart _home-video/09-short-name.mp4
```

Nothing rebuilds the montage by itself. After adding, removing or renumbering clips, join them by hand, in the order of their file names. This command joins them as they are, without compressing them again:

```bash
ffmpeg -f concat -safe 0 -i <(for f in "$PWD"/_home-video/*.mp4; do echo "file '$f'"; done) -c copy -movflags +faststart assets/video/home.mp4
```

Then watch the new video once from start to end. Keep it to about 30 seconds and 5 MB, because every visitor to the home page downloads it. If the first clip changed, also replace the still picture shown while the video loads, which is the video's first frame:

```bash
ffmpeg -i assets/video/home.mp4 -frames:v 1 -q:v 3 assets/images/home-poster.jpg
```

Raw footage and drafts do not belong in the repository. Keep them in a folder named `_video/`, which git ignores.

### Adding symposium photos

The Symposium page shows photos from past symposia one at a time, grouped by year. The photos are listed in `_data/vrs_photos.yml`, and the files are in `assets/images/vrs/`, in one folder per year (`assets/images/vrs/2026/`).

Photos are shown 3:2 (landscape), so crop each one to 3:2, at most 1200 pixels wide and 800 tall, and save it as WebP. This command, run from this folder, does all of that for one photo, cropping around its middle, and saves the result in its year's folder (for a new year, make the folder first). Change `original.jpg` to the camera's file, and the year and number to the new photo's:

```bash
ffmpeg -i original.jpg -map_metadata -1 -vf "crop='min(iw,ih*3/2)':'min(ih,iw*2/3)',scale='min(1200,iw)':'min(800,ih)'" -quality 78 assets/images/vrs/2026/vrs-2026-33.webp
```

Then add the photo to its year in `_data/vrs_photos.yml`: the `file` name, and one sentence in `alt` describing the photo. Photos are shown in the order listed. For a new symposium, add a new year at the top of the file with its own list of photos; the page opens on the first year in the file. Keep only the web-sized photos in this repository, not the originals from the camera.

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
- `sitemap.xml` is the list of all pages, for search engines. It rebuilds itself on every push. `robots.txt` tells search engines where to find it.
- The icon shown in browser tabs and beside our name in search results is Virginia Tech's official VT favicon (white VT on maroon), copied from the set vt.edu uses at `https://assets.cms.vt.edu/favicon/`. It is `assets/images/vt-icon-48.png` and `vt-icon-192.png`, `vt-apple-touch-icon.png` (180 pixels, for phones), and `favicon.ico` in the top folder (16, 32 and 48 pixels) for search engines that only look there. If the icon ever changes, replace all of them, under new file names (see `_headers` below).
- `404.html` is the page shown for an address that does not exist. It reuses the four home-page panels (`_includes/panels.html`).
- `_headers` tells the web host (Cloudflare) how long browsers may keep fonts, pictures and videos. A replaced picture or video can therefore take up to a week to reach returning visitors; give the file a new name if it must change at once.
- Google Search Console and Bing Webmaster Tools show how the site does in search. If either asks for an "HTML tag" to prove ownership, paste the code from inside `content="..."` into `google_site_verification` or `bing_site_verification` in `_config.yml`.

## How the site is published

- **Cloudflare** builds the site and publishes the `_site` folder as the project `vt-robotics-webpage`; both names are set in `wrangler.jsonc`. The build command is not in this repository: it is in the Cloudflare dashboard, under Workers & Pages, `vt-robotics-webpage`, Settings, Build. The build uses the Ruby version in `.ruby-version` and the exact gem versions in `Gemfile.lock`.
- **GitHub Pages** publishes nothing. In this repository's Settings, Pages, the source is set to "GitHub Actions", and the repository has no Actions workflow. Leave it that way: with "Deploy from a branch", every push would also publish a second copy of the site at vt-robotics.github.io, which search engines could list instead of vtrobotics.io.

## Previewing on your computer

One-time setup (Ubuntu). Install Ruby and Bundler, then install the site's gems into `vendor/`. Cloudflare uses the newer Ruby named in `.ruby-version`, but the Ruby 3.2 that Ubuntu installs builds the same site. (A Ruby version manager such as rbenv would instead ask for the version in `.ruby-version`.)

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
