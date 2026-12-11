---
# One faculty member. Each person is one file in _people/ and gets a page of
# their own at /people/<file name>/, for example /people/akbari-hamed-kaveh/.
#
# To add someone, copy any file in this folder and change the fields. Name the
# file after the person, LAST NAME FIRST, in lower case with hyphens:
#   Kaveh Akbari Hamed  ->  akbari-hamed-kaveh.md
#   Dylan Losey         ->  losey-dylan.md
# The People page lists everyone in the order of their file names, so this is
# what keeps the list alphabetical by last name.
#
#   name:           full name, as it should appear on the site
#   title:          rank, for example "Associate Professor"
#   department:     home department, for example "Mechanical Engineering"
#   area:           primary research area; one only, since the People page can
#                   sort by it. Spell it exactly the same way for everyone who
#                   shares an area (copy it from someone who does).
#   website:        lab website (optional)
#   website_label:  the lab's name, shown as the link, for example "ARCOL Lab";
#                   defaults to "Lab website" (optional)
#   picture:        portrait in assets/images/people/ (optional; a gray
#                   silhouette is shown without one). Shown at 3:4, with a
#                   photo of another shape trimmed around its middle, so a
#                   head-and-shoulders photo cropped to 3:4, about 800 pixels
#                   tall, saved as JPEG, works best.
#
# Optional extras:
#   also_known_as:  other spellings of the name, for example with a middle
#                   initial, as used in the "authors" of a blog post. Search
#                   engines are then told the author and this person are the same.
#                     also_known_as:
#                       - First M. Last
#   links:          other pages about the person (Google Scholar, a personal
#                   website, a department profile), each with a label and url.
#                     links:
#                       - label: Google Scholar
#                         url: https://scholar.google.com/citations?user=...
#   same_as:        addresses of other pages about the person (Google Scholar,
#                   ORCID, department profile). They are not shown on the site;
#                   they tell search engines that those pages and this one are
#                   about the same person.
#                     same_as:
#                       - https://scholar.google.com/citations?user=...
#   description:    one or two sentences for search results; without it, one is
#                   written from the fields above.
#
# Below the closing "---" line, write a short bio in plain sentences: two to
# four sentences on what the person works on. It is shown on their page, and it
# is what makes the page worth showing in search results. Leave it empty until
# you have one.
name: Kaveh Akbari Hamed
also_known_as:
  - Kaveh A. Hamed
title: Associate Professor
department: Mechanical Engineering
area: Legged Robots
website: https://arcol-lab.github.io/
website_label: ARCOL Lab
picture: /assets/images/people/kaveh_hamed.jpg
links:
  - label: Department profile
    url: https://me.vt.edu/people/faculty/akbarihamed-kaveh.html
  - label: Google Scholar
    url: https://scholar.google.com/citations?user=aOboTjAAAAAJ
same_as:
  - https://orcid.org/0000-0001-9597-1691
  - https://www.linkedin.com/in/kaveh-akbari-hamed-17524169/
  - https://autonomyandrobotics.centers.vt.edu/people/hamed.html
---
