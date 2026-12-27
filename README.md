# LCARS-NG

LCARS-NG is a theme inspired by Michael Okuda's LCARS interface from
*Star Trek: The Next Generation*: rounded elbows, colored bars and buttons on
a dark background. It takes up the idea of the interface, but its colors and
shapes are its own. It is a rebuild of the Drupal 6 theme
[LCNG](https://github.com/LCARS-NG/LCNG) (2011) by the same author, on
current techniques: Twig, CSS Grid and custom properties, with no build step.
The CSS is served as it is in the repository. One small script sets the
corners of boxes by their width; without JavaScript everything stays usable.

The theme works as front-end theme and as administration theme. Its frame
adapts to the width and height of the screen, from phones to wide desktop
screens, for mouse and touch: it fills the window on short pages, and longer
pages scroll. It follows the settings of the system for more contrast,
contrast themes and reduced motion. It brings its own typefaces, the narrow
Antonio for bars, titles, buttons, menus and tabs and Inter for the running
text, so it looks the same in every supported browser and on every system.

<p>
  <a href="images/screenshots/front-page.png"><img
    src="images/screenshots/front-page.png" width="49%"
    alt="LCARS-NG front page for signed-in users with the contrast setting
    Standard, with the collapsed Navigation of Drupal on the left and its top
    bar as an LCARS column of segments (status, more actions, Edit): upper panel
    with logo, site name and slogan, status line with date and user, menu
    buttons on the left, content and panels below"></a>
  <a href="images/screenshots/dashboard.png"><img
    src="images/screenshots/dashboard.png" width="49%"
    alt="The dashboard in LCARS-NG with the contrast setting Standard: cards for
    recent content and top tasks, below them announcements and the Drupal events
    as an agenda"></a>
</p>

<p align="center">
  <a href="images/screenshots/login-portrait.png"><img
    src="images/screenshots/login-portrait.png" width="45%"
    alt="The login page in a portrait window: between a bar at the top and one
    at the bottom, a box with the logo on its disc, site name and slogan, below
    it a box with the login form"></a>
  &emsp;
  <a href="images/screenshots/front-page-portrait.png"><img
    src="images/screenshots/front-page-portrait.png" width="45%"
    alt="The front page in a portrait window for a signed-in user: the top bar
    of Drupal closed by an elbow, below it the upper panel
    with logo, site name, slogan and status line between two elbows, the menu as
    a grid of buttons, the title bar of the page and the text"></a>
</p>

- For a full description of the theme, visit the
  [project page](https://www.drupal.org/project/lcars_ng).
- To submit bug reports and feature suggestions, or track changes, use the
  [issue queue](https://www.drupal.org/project/issues/lcars_ng).


## Requirements

This theme requires no modules outside of Drupal core (11.4 or later).

It supports the same browsers as Drupal core (the `browserslist` in
`core/package.json`): the last two major versions of Chrome, Edge, Firefox,
Safari, Opera and Safari on iOS, the latest Chrome for Android and Samsung
Internet, and Firefox ESR. Firefox ESR and Samsung Internet do not support
`text-box` yet: there the capitals cut into the bars sit a little lower, and
in Samsung Internet, which also lacks `font-size-adjust`, they are smaller.

Older browsers without container queries or `color-mix()` (Safari before
16.2, Chrome and Edge before 111, Firefox before 113) show the frame in its
wide form only, also in narrow windows, and boxes and fields without lines.
They show a notice above the page that recommends a current browser (theme
setting *Notice for old browsers*). There the Navigation module of core,
whose CSS uses CSS nesting, stands as a plain list above the page. On an
iPhone or iPad every browser uses the engine of Safari, so there only an
update of iOS helps.


## Recommended modules

- The theme also styles the pages of Dashboard and Project Browser when they
  are installed, and shows the events of
  [Drupical](https://www.drupal.org/project/drupical) as an agenda. Layout
  Builder and CKEditor 5 of core take its dark colors as well.


## Installation

Install as you would normally install a contributed Drupal theme. For further
information, see
[Installing themes](https://www.drupal.org/docs/extending-drupal/installing-themes).

```bash
composer require drupal/lcars_ng
drush theme:install lcars_ng
drush config:set system.theme default lcars_ng
```

To use it for the administration pages as well, select it as administration
theme under *Appearance*.


## Configuration

*Appearance > Settings > LCARS-NG* offers nine settings besides the logo and
favicon:

- **Login panel on the front page** (`front_page_login`, off by default):
  anonymous visitors see the login form in the LCARS login panel instead of
  the front page content, as in the Drupal 6 theme LCNG.
- **Pages in the two-part screen** (`panel_pages`, none by default): further
  pages in the two-part screen, one path per line as in the visibility of
  blocks (`/about`, `/node/1`, `/blog/*`, `<front>`). The front page for
  signed-in users and the user profiles always have it.
- **Navigation colors** (`navigation_scheme`, dark by default): the bars of
  the Navigation module on the left and at the top in the colors of the
  theme (*Dark*), in the colors of core (*Light*), or after the light or dark
  setting of the system of each user (*As the system*).
- **Contrast** (`contrast`, *As the system* by default): the frame, the texts
  in its color and the lines of boxes and fields in a quiet steel blue
  (*Standard*), lighter (*Medium*), or in light blue with lighter buttons and
  a gold accent (*High*). *As the system* shows Standard, and High to
  visitors whose system asks for more contrast (for example *Increase
  contrast* on macOS). In the contrast themes of Windows the frame, the
  buttons and the tabs keep their forms in the colors of the system. Where
  the system asks for reduced motion, the loading indicator of Project
  Browser pulses slowly instead of running, and the bar of the password
  strength changes without transition.
- **Generated user pictures** (`generated_user_pictures`, on by default):
  users without a picture of their own get a pattern made from their
  account in place of the default picture of the field (where the field has
  one, as in Drupal CMS), as the identicons of GitHub: a grid of 5 by 5
  cells, mirrored at its middle, in white on the dark blue disc of the
  logo. The
  pattern follows from the UUID of the account and stays the same; uploaded
  pictures are shown as they are.
- **Collapsed sections** (`collapse_module_packages`, on by default): the
  packages of modules on *Extend*, the sections of the theme settings (*Page
  element display*, *Logo image*, *Favicon* and those of each theme), of the
  basic site settings (*Site details*, *Front page*, *Error pages*) and of the
  Mail System module, the groups of the defaults of the Metatag module
  (*Basic tags*, *Advanced*, *Open Graph* …), the entries of the status
  report, the groups of modules on *Permissions* and the types of entities
  on *View modes* and *Form modes* start collapsed instead of open, where
  LCARS-NG is the administration theme. The filters above the lists on
  *Extend* and *Permissions* open the packages and groups with
  matches while they are in use. On *Permissions* each group opens and
  closes in any case: its row counts, for each role, the permissions of the
  group the role has, and *Expand all* opens them at once. The key keeps its
  name from 1.0.9, when the setting covered *Extend* only.
- **Notice for old browsers** (`browser_notice`, on by default): browsers
  without container queries or `color-mix()`, on which the frame depends,
  show a bar in the orange of the warnings above the page. It says that the
  layout may look broken and recommends a current Firefox, Chrome, Edge or
  Safari, or an update of iOS. Current browsers never show it; it needs no
  JavaScript and does not read the user agent.
- **Pencils on blocks and menus** (`contextual_links`, on by default): users
  with the permission *Use contextual links* see the pencil of the Contextual
  Links module on blocks, menus and views on hover. Off, pages in LCARS-NG
  show no pencils; the module stays installed, and pages in the
  administration theme keep them.
- **Content type in the title bar** (`content_type_in_title_bar`, none by
  default): on the page of content of the checked types, the title bar names
  the type (*Blog post*), and the title stands as the main heading above the
  content, below the date and author, large and as written. Suits dated posts,
  whose titles are long and whose type sets them apart from the pages of a
  site.

The theme chooses its layout per page:

- **Frame** on all pages: elbows at the top and the bottom, menu buttons on
  the left, the content in between, and a right sidebar with its blocks.
  Where the page is 1080px wide or less (phones, tablets, a full HD screen in
  portrait, measured beside the Navigation of Drupal) only the content
  remains, with an edge of the frame on the left and the menus as a grid of
  buttons above the title; the right sidebar shows on wider pages only.
- **Login panel** on the account pages (log in, register, reset password);
  in windows wider than high the card with the logo stands beside the form.
- **Two-part screen** on the front page for signed-in users, on user
  profiles and on the pages of the setting *Pages in the two-part screen*: an
  upper panel with logo, site name and slogan on a white card, a
  status line with date, time and the signed-in user, the content below.
- **Red alert** on the pages for 401 and 403, **yellow alert** (orange) on
  the page not found (404).

Regions:

- `header`: header bar (site name), in the two-part screen the upper panel
- `panel_sidebar`, `panel`, `panel_status`: two-part screen only; buttons
  beside the upper panel, blocks in it, the curve below it
- `breadcrumb`: in the upper curve
- `sidebar`: menu buttons
- `highlighted`, `help`, `content`, `sidebar_second`
- `footer`: in the lower curve, blocks side by side; in the login panel above
  the bottom bar, at the end of the line (only with a block in it)

With the [Klaro!](https://www.drupal.org/project/klaro) consent manager (part
of Drupal CMS), the consent notice is an LCARS panel floating above the bottom
elbow and its footer, and the consent dialog is a panel of the same kind. Their
titles are cut into the ceiling of the panel (the notice title with Klaro's
setting *Show notice title*); short titles such as "Privacy" and "Privacy
settings" fit best.

Colors, typefaces and frame sizes are custom properties in
`css/lcars/tokens.css` (`--lcars-*`; the typefaces `--lcars-font`,
`--lcars-font-label` and `--lcars-font-code`, their files in
`css/lcars/fonts.css`). A sub-theme can override them in its own stylesheet.
The custom properties `--lcars-message-glow-*` and `--lcars-message-tint-*`
(the fill of the messages up to 1.0.17) are deprecated and will be removed
in 2.0.0; the messages take `--lcars-message-fill-*` since 1.0.18.

The theme provides four single-directory components to embed in templates:
button, heading, text and panel (`components/`). Button, heading and text
are deprecated and will be removed in 2.0.0: no template of the theme uses
them, so they are no longer tested on a site.


## Troubleshooting & FAQ

**Why does the theme override dialog styles of Gin and Claro?**
The module Gin Toolbar attaches the dialog styles of Gin and Claro to every
dialog in every theme. They rely on Gin's CSS variables and leave dialogs
transparent in other themes, so LCARS-NG removes them (`libraries-override`)
and styles dialogs in `css/components/dialog.css`.

**Why does the top bar of the Navigation module show only on some pages?**
The top bar holds the title, the status and the actions of the page of an
entity (Edit, Delete, Revisions), so core shows it only there. The module
Gin Toolbar replaces its template with Gin's, also where Gin is not the
administration theme; that template prints an empty bar on every other page,
which moves the page down by 64 pixels. LCARS-NG restores core's template.

**How do I get more contrast?**
The frame, the slogan, the date of the status line and the texts of the
login card share one steel blue, `--lcars-sidebar` (#3469aa, 3.11:1 on the
page background), so that the interface stays in the background. The setting
**Contrast** under *Appearance > Settings > LCARS-NG* sets it lighter for all
visitors: #579df9 (6.31:1) with *Medium*, #a7d4ff (11.21:1) with *High*. With
*As the system*, the default, each visitor gets High by turning on more
contrast in the settings of their system. A sub-theme can still set the
tokens in `css/lcars/tokens.css` to colors of its own. A module can set the
level per user: a `data-lcars-contrast` attribute (`standard`, `medium` or
`high`) that its `hook_preprocess_html()` sets on `html_attributes` takes
precedence over the setting; it has to add the cache context it depends on.

**How do I get syntax highlighting in code blocks?**
LCARS-NG colors the classes `hl-comment` and `hl-value` of the PHP library
[tempest/highlight](https://github.com/tempestphp/highlight): comments
recede, strings take the light blue of the labels, and every other part
keeps the white of the code. The theme does not highlight code itself; a
site adds a text filter that runs the library on the server over the code
blocks of CKEditor 5 (`<pre><code class="language-…">`).

**Can the login panel replace the "Access denied" page?**
Set the default 403 page to `/user/login` under *Configuration > System >
Basic site settings*. Anonymous visitors then get the login panel.


## Credits

- Design after the Drupal 6 theme LCNG (2011) by the same author, source:
  [github.com/LCARS-NG/LCNG](https://github.com/LCARS-NG/LCNG).
- `lcars-ng-logo.svg` is the logo of LCNG, redrawn as SVG: an icosahedron in
  a Schlegel diagram with 12 vertices and 30 edges. `lcars-ng-logo-flat.svg`
  is derived from it as a flat mark: the faces joined to seven areas (three
  outer wings, a cube in the hexagon, the table in the middle), each in a
  solid blue of the palette, without gradients or transparency, on a
  transparent background; the theme logo up to 18 November 2026. The theme
  logo `lcars-ng-logo-v.svg` leaves out the wing opposite the apex: six
  areas, a V around the cube, the edges as gaps. `lcars-ng-logo-facets.svg`, the
  theme logo up to 1.0.6, shows the 19 inner faces as a cut gem with shaded,
  slightly translucent facets; `lcars-ng-logo-glow.svg`, the theme logo up to
  1.0.2, shows the edges only, with a soft glow.
- `lcars-ng-logo-v-white-gaps.svg` is the mark of the theme: the
  one-colored form of the flat logo in white, the edges as slightly wider
  gaps, without the wing opposite the apex, so that the six remaining areas
  form a V around the cube, for dark and colored surfaces.
  `lcars-ng-logo-v-blue-gaps.svg` is the same form in dark blue: the upper
  panel and the login page show it in place of the theme logo on a white
  card with the site name and slogan.
- `favicon.ico` (16, 32 and 48 px) shows the mark in dark blue on a white
  card with rounded corners, with wider gaps, so the wings and the cube stay
  visible at small sizes. Beside it, for shortcuts on the desktop and the
  home screen, `images/lcars-ng-icon-192.png` and `-512.png` (the card, with
  transparent corners) and `images/lcars-ng-touch-icon-180.png` (filling the
  square, for iOS). The theme links them only while the site shows the
  favicon of the theme.
- `logo.png` (512 x 512) is the logo of the project on drupal.org and in
  Project Browser: the mark in dark blue on the white card, as in the
  favicon. The theme itself does not use it.
- The icons in `images/icons/` come from Drupal core (the Starterkit theme;
  `ex.svg`, `chevron-right.svg` and `chevron-down.svg` from `core/misc/icons`)
  and from the module View Password (`view-password-eye-*.svg`);
  `checkbox-check.svg` is the theme's own. The base styles in
  `css/components/` and most templates are based on the Starterkit
  (GPL-2.0-or-later).
- Labels, bars, titles, buttons and the menu are set in the font Antonio by
  Vernon Adams, version 1.002, licensed under the SIL Open Font License 1.1
  (OFL-1.1, full text in `fonts/antonio/OFL.txt`). Source:
  [github.com/googlefonts/antonioFont](https://github.com/googlefonts/antonioFont),
  taken as the variable font `ofl/antonio/Antonio[wght].ttf` from
  [github.com/google/fonts](https://github.com/google/fonts) (commit
  `1e47308`) and converted to WOFF2
  (`fonts/antonio/Antonio-VariableFont_wght-vi.woff2`). Changes: Vietnamese
  added with fontTools for all weights. New are the combining hook above
  (U+0309), horn (U+031B) and dot below (U+0323), drawn after the question
  mark, the stroke and the dot of Antonio, and the 92 Vietnamese letters that
  were missing (Ơ ơ Ư ư and U+1EA0–U+1EF9 except Ỳ ỳ), composed from the
  letters and accents of Antonio at its anchors. With a circumflex, the
  acute, grave and hook stand to its right as usual in Vietnamese, the tilde
  above it. Kerning of the new letters follows their base letter. The 440
  glyphs of the original are unchanged.
- Running text is set in the font Inter by Rasmus Andersson, version 4.001,
  licensed under the SIL Open Font License 1.1 (OFL-1.1, full text in
  `fonts/inter/OFL.txt`). Source:
  [github.com/rsms/inter](https://github.com/rsms/inter), taken as the
  variable fonts `ofl/inter/Inter[opsz,wght].ttf` and
  `ofl/inter/Inter-Italic[opsz,wght].ttf` from
  [github.com/google/fonts](https://github.com/google/fonts) (commit
  `e1d6480`). Changes: subset with fontTools into two parts each, Latin and
  the extensions (Latin Extended, Vietnamese), with the Unicode ranges of
  Google Fonts and the common OpenType features (the stylistic alternates are
  left out), and converted to WOFF2 (`fonts/inter/InterVariable-*.woff2`).
- LCARS-NG is a fan work. It is not affiliated with or endorsed by the owners
  of Star Trek.


## License

LCARS-NG is licensed under the GNU General Public License, version 2 or
later (GPL-2.0-or-later), like Drupal core. The full text is in
`LICENSE.txt`; drupal.org also adds it to every release package. The fonts
Antonio and Inter in `fonts/` keep their own license, the SIL Open Font
License 1.1 (see Credits).


## Maintainers

- Giang Ng
