# hugo-cv-theme

A tiny single-page CV / résumé theme for [Hugo](https://gohugo.io/).

- **One file for content.** Everything on the page comes from `data/cv.yaml`. No HTML or shortcodes.
- **Three layouts**, chosen with one line: `centered`, `card` and `hero`.
- **No JavaScript, no Node, no build tools.** Plain CSS, with colours and sizes as variables.
- **Automatic image handling.** The photo is cropped to a square, resized and served as WebP.
- **Dark by default**, with a light variant when the visitor's system prefers it, clean print styles, and responsive design.

> **Just want a CV website?** Don't start here. Use the starter template:
> **[quantumryuu/hugo-cv-starter](https://github.com/quantumryuu/hugo-cv-starter)**.
> It has a step-by-step guide for non-technical users and picks up updates to this theme automatically.

---

## Contents

- [How sites use this theme](#how-sites-use-this-theme)
- [Requirements](#requirements)
- [`data/cv.yaml` reference](#datacvyaml-reference)
- [Layouts](#layouts)
- [Site configuration](#site-configuration)
- [Customising the look](#customising-the-look)
- [Icons](#icons)
- [Versioning and updates](#versioning-and-updates)
- [Maintaining the theme (release process)](#maintaining-the-theme-release-process)
- [License](#license)

---

## How sites use this theme

Sites **don't keep a copy** of the theme. Their GitHub Actions workflow downloads it at build time:

```sh
git clone --depth 1 --branch v1 https://github.com/quantumryuu/hugo-cv-theme.git themes/cv
```

As a result:

- Every site built from the starter gets theme fixes and improvements **on its next build**, with no action from its owner.
- The starter also rebuilds **weekly on a schedule**, so sites pick up updates even if nobody edits them.
- Sites follow the **`v1` branch**, not `main`. Only changes that are deliberately released to `v1` reach them (see [Versioning](#versioning-and-updates)).

The site's `hugo.toml` must contain `theme = "cv"`. The folder name `themes/cv` is what matters, not the repository name.

## Requirements

- Hugo **0.158.0 or newer**. The standard edition is enough; extended is not required.
- The theme uses the Hugo 0.146+ template layout (`layouts/_partials`, `home.html`) and `hugo.Data`.

---

## `data/cv.yaml` reference

```yaml
layout: centered                 # centered | card | hero   (optional, default: centered)

profile:
  name: Alex Example             # required
  headline: Cloud Engineer       # optional, line under the name
  photo: img/avatar.jpg          # optional, path inside assets/ (jpg, png, webp…)
  cover: img/cover.jpg           # optional, banner image, hero layout only
  location: Athens, Greece       # optional
  cv: /files/CV.pdf              # optional, path inside static/; empty = no button
  cvLabel: Download CV           # optional, button text
  links:                         # optional, icon links under the name
    - icon: email                # any icon name, see "Icons"
      label: Email               # tooltip + screen-reader label
      url: mailto:me@example.com # http(s) links open in a new tab

about:                           # optional
  title: About me
  text: |                        # Markdown
    A short introduction…

sections:                        # rendered in this order; any number
  - title: Experience
    icon: briefcase              # default icon for the items in this section
    items:
      - title: Job title         # required
        org: Company             # optional, shown under the title
        dates: 2024 - Current    # optional, shown as a badge
        icon: microsoft          # optional, overrides the section icon
        muted: true              # optional, greyed out (e.g. expired certificate)
        bullets:                 # optional, each bullet is Markdown
          - Did a thing.
        text: A paragraph.       # optional, Markdown
```

All the section titles ("Experience", "Certifications", "Skills", …) are free text. Add, remove or reorder sections freely.

### Errors the theme reports on purpose

The build fails with a readable message (instead of silently rendering a broken page) when:

| Message                                     | Cause                                          |
| ------------------------------------------- | ---------------------------------------------- |
| `cv.yaml: unknown layout "x" — use one of…` | `layout` doesn't match a file in `layouts/_partials/layouts/` |
| `cv.yaml: photo "x" not found in assets/`   | `profile.photo` points to a missing file       |
| `cv.yaml: cover "x" not found in assets/`   | `profile.cover` points to a missing file       |

A missing icon only logs a **warning** (`icon "x" not found in assets/icons/`), and the icon is left out.

---

## Layouts

| Layout     | Description                                                                                         |
| ---------- | --------------------------------------------------------------------------------------------------- |
| `centered` | Round 280px photo, name, location, links and CV button centred at the top; About and sections below. |
| `card`     | Profile, links and About in a card on the left, sticky on screens ≥ 960px; sections on the right. Stacks on mobile. |
| `hero`     | Full-width banner (gradient, or `profile.cover`) with the photo and details side by side; About and sections below. |

The `<body>` gets the class `layout-<name>`, so CSS can target a specific layout.

### Adding a layout

Each layout is one file in `layouts/_partials/layouts/` that arranges shared pieces:

| Partial                    | Renders                                          | Context                         |
| -------------------------- | ------------------------------------------------ | ------------------------------- |
| `profile/photo.html`       | The round photo (Hugo-processed)                 | `dict "p" .profile "size" 200`  |
| `profile/details.html`     | Name, headline, location, links, CV button       | `.profile`                      |
| `about.html`               | About section                                    | `.about`                        |
| `sections.html`            | All timeline sections                            | `.sections`                     |
| `timeline.html`            | A single section                                 | one entry of `.sections`        |
| `icon.html`                | An inline SVG icon                               | icon name (string)              |

To add one:

1. Copy an existing layout to `layouts/_partials/layouts/<name>.html` and rearrange it.
2. Add CSS under `.layout-<name>` in `assets/css/main.css`.
3. Add `<name>` to the list in the error message in `layouts/home.html` and to the tables in this README and the starter README.

A site can also add a layout **without changing the theme**: create `layouts/_partials/layouts/<name>.html` in the site itself. Hugo prefers site files over theme files. The same works for overriding any partial.

---

## Site configuration

In the site's `config/_default/hugo.toml`:

```toml
baseURL = "https://cv.example.com/"   # overridden automatically on GitHub Pages
title = "Alex Example — CV"           # browser tab + social previews
locale = "en"                         # <html lang>
theme = "cv"
enableRobotsTXT = true
disableKinds = ["taxonomy", "term", "RSS", "section", "page"]

[params]
  description = "One-sentence summary for search engines and link previews."
  themeColor = "#14191f"              # mobile browser UI colour
```

Favicon links (`favicon.ico`, `favicon-16x16.png`, `favicon-32x32.png`, `apple-touch-icon.png`, `site.webmanifest`) are added **only for files that exist** in the site's `static/` folder.

---

## Customising the look

All colours, sizes and the font are CSS variables at the top of `assets/css/main.css`:

| Variable                      | Purpose                                 |
| ----------------------------- | --------------------------------------- |
| `--bg`, `--surface`           | Page and card background                |
| `--text`, `--muted`, `--heading` | Text colours                         |
| `--accent`, `--accent-strong` | Links, timeline line, icon dots, button |
| `--badge-bg`, `--badge-text`  | Date badges                             |
| `--radius`, `--max-width`, `--avatar-size`, `--font` | Shape and sizing |

The light palette is in the `@media (prefers-color-scheme: light)` block right below.

To restyle **one site only**, copy `assets/css/main.css` into that site's own `assets/css/main.css`. Hugo uses the site's file instead. Note that the site then stops receiving CSS updates from the theme.

---

## Icons

Icons are SVG files in `assets/icons/`, referenced by file name without `.svg`. Included:

`briefcase`, `download`, `email`, `github`, `graduation-cap`, `linkedin`, `location-dot`, `microsoft`

To add an icon, download an SVG from [Font Awesome Free](https://fontawesome.com/search?ic=free) and put it in `assets/icons/`, either in the theme (for everyone) or in a site's own `assets/icons/` (for that site only). The icons take on the text colour automatically.

---

## Versioning and updates

| Ref                | Who uses it                     | Meaning                                                   |
| ------------------ | ------------------------------- | --------------------------------------------------------- |
| `main`             | Theme development               | Latest work, may be unfinished. **Sites should not use it.** |
| `v1` (branch)      | All sites built from the starter | Stable major version 1. Updated with every v1.x release.  |
| `v1.0.0`, `v1.1.0`… (tags) | Sites that want to freeze  | An exact release that never changes.                      |

A site chooses with one line in its `.github/workflows/deploy.yml`:

```yaml
THEME_VERSION: v1       # follow every v1.x release (default)
THEME_VERSION: v1.0.0   # stay on this exact release
```

**Compatibility promise within `v1`:**
- Existing `cv.yaml` files keep working.
- New fields are optional.
- Nothing is renamed or removed.
- Existing layouts keep their names.

Anything that breaks this goes to a new major version (`v2`).

---

## Maintaining the theme (release process)

Day-to-day work happens on `main`. Test against a real site before releasing.

### Testing a change locally

```sh
# in any site (e.g. a clone of hugo-cv-starter)
rm -rf themes/cv
ln -s /path/to/hugo-cv-theme themes/cv    # use your working copy of the theme
hugo server                               # check all three layouts
```

Quick check of every layout:

```sh
for l in centered card hero; do
  sed -i "s/^layout: .*/layout: $l/" data/cv.yaml && hugo --quiet && echo "$l OK"
done
```

### Releasing a fix or feature (no breaking changes)

1. Update `CHANGELOG.md` on `main` and commit.
2. Move the `v1` branch forward to `main`:
   ```sh
   git checkout v1
   git merge --ff-only main
   git push origin v1
   git checkout main
   ```
3. Tag the exact release:
   ```sh
   git tag v1.1.0
   git push origin v1.1.0
   ```

Every site following `v1` picks up the change on its next build. That's at the latest at the weekly scheduled rebuild, or right away if its owner clicks **Actions → Publish site → Run workflow**.

### Releasing a breaking change

1. Create the new major branch from `main`:
   ```sh
   git checkout -b v2 main
   git push origin v2
   ```
   Then tag it `v2.0.0`.
2. Leave `v1` as it is. Existing sites keep working untouched.
3. Document in `CHANGELOG.md` exactly what users must change in `cv.yaml`.
4. Update the starter's workflow to `THEME_VERSION: v2` and its example `cv.yaml`. New sites get v2; existing sites move when their owners are ready.

### Things to know

- **Weekly rebuilds stop on inactive repos.** GitHub disables scheduled workflows in public repos after **60 days with no commits**. An owner who doesn't edit their site for two months stops receiving automatic updates. Their next edit still builds with the latest `v1`, but the weekly schedule stays off until they click **Enable workflow** in the Actions tab (the starter README explains this).
- **This repository must stay public.** Site workflows clone it without credentials.
- **A broken `v1` breaks every site's next build.** Their currently published site stays online, but they can't publish. Always test before moving `v1`.

---

## License

- Theme code: [MIT](LICENSE).
- Icons in `assets/icons/`: [Font Awesome Free](https://fontawesome.com/license/free), licensed under CC BY 4.0. The attribution notice is in [LICENSE](LICENSE).
