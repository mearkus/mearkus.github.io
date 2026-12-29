# mearkus.github.io

Personal landing page, served at [mearkus.com](https://mearkus.com).

## Adding a project

1. Add a 960×540 hero image (JPG, or SVG for non-visual tools) to `assets/projects/`.
2. Copy one of the `<li class="project">` cards in `index.html` and update the
   link, image, name, blurb and tags. Add a Source link (`<a class="source">`) only if
   the repo is public; most of the game repos are private, so their cards have none.

## Analytics

Anonymous visit and click stats go to the PostHog project the games share, tagged
`app: homepage`. Events: `$pageview` and `project_click` (project, section, kind, link, url).
No cookies, no session recording, and the footer button turns it off. PostHog itself is
vendored at `assets/vendor/posthog.js` (posthog-js 1.450.0, slim no-external build).
