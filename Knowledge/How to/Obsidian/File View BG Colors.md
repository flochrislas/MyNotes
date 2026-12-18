

```css
/* Minimalist Colored Folders (section color)

Adapted from Lithou and pbhopeful by prrtzt

Uses data-path attribute selectors on .nav-folder-title combined with
:has() to style the parent .nav-folder container.

This survives Obsidian's virtual scrolling (which recycles DOM elements
on scroll and breaks :nth-child selectors).

https://forum.obsidian.md/t/minimalist-colored-folders/54032
*/

:root{
    /* folder colors */
    --colorGolden:   240, 174,  89;
    --colorPink:     243, 155, 155;
    --colorYellow:   241, 202,  93;
    --colorGreen:    157, 205, 120;
    --colorBlue:     138, 182, 226;
    --colorLavender: 170, 165, 219;
    --colorPurple:   160, 120, 210;
    --colorOrange:   255, 150,  70;

    /* extra colors */
    --colorTeal:     100, 200, 185;
    --colorCoral:    255, 120, 100;
    --colorCyan:     100, 210, 220;
    --colorMint:     150, 230, 200;
    --colorRed:      220,  80,  80;
    --colorLilac:    210, 180, 240; /* warmer/pinker lavender alternative */
    --colorSage:     160, 205, 170; /* muted earthy green alternative */
    --colorSkyBlue:  120, 195, 240; /* brighter, cleaner blue alternative */

    /* Opacity setting */
    --bgFoldOpacity: 0.20;

    /* Margins and padding */
    --foldBgPad: 2px;
    --foldBgMar: 4px;
}

/* Shared styling for all colored top-level folders */
.nav-folder:has(> .nav-folder-title[data-path="Consumerism"]),
.nav-folder:has(> .nav-folder-title[data-path="Finance"]),
.nav-folder:has(> .nav-folder-title[data-path="Knowledge"]),
.nav-folder:has(> .nav-folder-title[data-path="Media"]),
.nav-folder:has(> .nav-folder-title[data-path="Memes"]),
.nav-folder:has(> .nav-folder-title[data-path="Perso"]),
.nav-folder:has(> .nav-folder-title[data-path="Projects"]),
.nav-folder:has(> .nav-folder-title[data-path="Thoughts"]) {
    border-radius: 5px;
    padding-top: var(--foldBgPad);
    padding-bottom: var(--foldBgPad);
    margin-top: var(--foldBgMar);
    margin-bottom: var(--foldBgMar);
}

/* Individual folder colors */
.nav-folder:has(> .nav-folder-title[data-path="Consumerism"]) {
    background-color: rgba(var(--colorGolden),   var(--bgFoldOpacity));
}
.nav-folder:has(> .nav-folder-title[data-path="Finance"]) {
    background-color: rgba(var(--colorRed),     var(--bgFoldOpacity));
}
.nav-folder:has(> .nav-folder-title[data-path="Knowledge"]) {
    background-color: rgba(var(--colorCoral),   var(--bgFoldOpacity));
}
.nav-folder:has(> .nav-folder-title[data-path="Media"]) {
    background-color: rgba(var(--colorGreen),    var(--bgFoldOpacity));
}
.nav-folder:has(> .nav-folder-title[data-path="Memes"]) {
    background-color: rgba(var(--colorBlue),     var(--bgFoldOpacity));
}
.nav-folder:has(> .nav-folder-title[data-path="Perso"]) {
    background-color: rgba(var(--colorPurple),   var(--bgFoldOpacity));
}
.nav-folder:has(> .nav-folder-title[data-path="Projects"]) {
    background-color: rgba(var(--colorLilac), var(--bgFoldOpacity));
}
.nav-folder:has(> .nav-folder-title[data-path="Thoughts"]) {
    background-color: rgba(var(--colorTeal),     var(--bgFoldOpacity));
}

/* Other settings */

.nav-file-title-content.is-being-renamed,
.nav-folder-title-content.is-being-renamed {
  cursor: text;
  border-color: transparent;
  background-color: white;
  color: black;
}

```

# Problem that the old CSS had

Root cause: The old CSS used :nth-child() selectors (e.g., :nth-child(9n+2+9)). Obsidian uses virtual scrolling — when you scroll, it removes off-screen DOM elements and recycles them. This shifts the child indices, so :nth-child no longer matches the right folders → colors disappear.

Fix: The new CSS uses `.nav-folder:has(> .nav-folder-title[data-path="FolderName"])`. This targets each folder by its actual path name stored in a data-path attribute, which stays stable regardless of scroll position.

`_system` is intentionally skipped (no rule for it). Reload the snippet in Obsidian (Settings → Appearance → CSS snippets → toggle off/on) and the colors should now persist when scrolling.
