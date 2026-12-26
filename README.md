# zakforster.com

Hugo site with no theme dependency: the layouts, CSS and fonts all live in this repo.

    hugo server -D

Needs Hugo 0.146 or newer, extended edition (deployed with 0.162.1). Pushes to `main` deploy to GitHub Pages.

## Write a post

    hugo new posts/my-2027-goals/index.md

Put `featured.jpg` (or `.png`) beside `index.md` for the main picture. The newest post leads the home page. Give each post one category, `Life`, `Outdoors` or `Tech`, which becomes the label above the headline, and `description` is the line below it. Photos in a post are resized automatically.

## Write a book note

    hugo new --kind book posts/deep-work

Save the cover beside it as `cover.jpg` and fill in the `[book]` section at the top. That section is what puts the post on the Reading list. The newest book gets the large slot, with its `line` as the pull quote. Without a cover image you get a plain typeset one.

## Where things are

- `hugo.toml`: menus, bio, and the links to my other sites
- `assets/css/main.css`: all styles, with colours at the top
- `layouts/home.html`: the front page
