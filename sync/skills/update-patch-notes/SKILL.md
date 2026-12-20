---
name: update-patch-notes
description: Add a release to the plugin's patch notes page, site/patch-notes.html, and create the page if it's missing. Use after a release, or when the user asks for patch notes, a changelog page or "what's new" on the website.
---

# Update the patch notes

The patch notes page, `site/patch-notes.html`, tells the people who use the plugin what changed in each release. If this repository has no `site/`, say so and stop.

## 1. Find the releases to add

```sh
gh release list -L 100
gh release view <tag> --json tagName,publishedAt,body
git fetch --tags origin
git log --oneline <previous-tag>..<tag>
```

Add every release that's newer than the page's newest entry. When creating the page, add every release.

## 2. Write each entry

Newest first, with the version, the date and a short list:

```html
<section id="v1.2.0">
  <div class="wrap">
    <h2>1.2.0</h2>
    <p class="sub"><time datetime="2026-01-31">31 January 2026</time></p>
    <ul>
      <li>What a player can now do, or what's fixed.</li>
    </ul>
  </div>
</section>
```

- Write what someone using the plugin would notice: new features, changed sound or behaviour, fixes, new formats and systems.
- Say plainly when a change affects saved sessions or presets.
- Leave out pull request numbers, authors, ADR numbers, CI and dependency updates.
- Check each line against the code or the pull request, not just its title. Don't list unreleased work.
- A release with nothing a user would notice gets one line saying so.

## 3. When creating the page

- Reuse the head, header, footer and `style.css` of `site/index.html`, with the title "<Plugin name>: patch notes".
- Point the header's in-page links at `index.html#...`.
- Add a "Patch notes" link to the header of `index.html`, and check it still shows on a narrow screen, where the stylesheet may hide header links.

## 4. Check and open a pull request

Open the page in a browser at desktop and mobile widths. Edit only files in `site/`, stage them by exact path, commit with the GitHub noreply address, and open a pull request with no `release:*` label.
