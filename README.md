# vt-robotics.github.io
Website for robotics at Virginia Tech: https://vtrobotics.io

The site is built with [Jekyll](https://jekyllrb.com/). GitHub Pages builds it on every push to `main`.

## Editing

| To change | Edit |
| --- | --- |
| Faculty on the People page | `_data/people.yml` (portraits go in `assets/images/people/`) |
| Home page text and photo | `index.html` (photo in `assets/images/`) |
| The four panels on the home page | `_data/home_panels.yml` |
| Sponsor logos on the home page | `_data/sponsors.yml` (logos go in `assets/images/sponsors/`) |
| Symposium page | `vrs.html` |
| Blog posts | one file per post in `_posts/`; its photos and other files go in `assets/blog/` (see below) |
| Header, navigation, footer | `_layouts/default.html` |
| Fonts, colors, spacing | `assets/css/main.css` |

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
