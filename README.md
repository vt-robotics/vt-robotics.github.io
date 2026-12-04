# vt-robotics.github.io
Website for robotics at Virginia Tech: https://vtrobotics.io

The site is built with [Jekyll](https://jekyllrb.com/). GitHub Pages builds it on every push to `main`.

## Editing

| To change | Edit |
| --- | --- |
| Faculty on the People page | `_data/people.yml` (portraits go in `assets/images/people/`) |
| Home page text and photo | `index.html` (photo in `assets/images/`) |
| The three panels on the home page | `_data/home_panels.yml` |
| Sponsor logos on the home page | `_data/sponsors.yml` (logos go in `assets/images/sponsors/`) |
| Symposium page | `vrs.html` |
| Header, navigation, footer | `_layouts/default.html` |
| Fonts, colors, spacing | `assets/css/main.css` |

### Adding a sponsor logo

Save the logo in `assets/images/sponsors/` as a PNG with a transparent background, cropped to the edge of the artwork and no larger than 640 pixels wide or 320 pixels tall. Take the file from the sponsor's own website or brand page, and leave its colors and proportions as they are. Then add the sponsor to `_data/sponsors.yml`; the home page sorts the logos by name.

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
