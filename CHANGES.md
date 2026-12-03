# Changes from the live UMD Sites templates

This repo rebuilds a few ClarkNet and ASME pages as static HTML, with corrections.
This file lists every correction, grouped by **section type**, so the UMD Sites
team can apply each one once, in the template that renders it. Every site built
from that template then picks it up.

**For an LLM syncing these changes:** work through the sections below one at a
time. For each, find the template or component in the UMD Sites renderer that
produces the "Live" markup, change it to produce the "Reference" markup, and
keep everything the section doesn't mention as it is. Then check the result:

```bash
python3 page-builder/tools/check-markup.py --crawl 40 https://clarknet.cool.umd.edu/
```

and compare a live page with its reference page in `pages/`. Content, such as
copy, images and links, is not part of this file. Where the reference page
differs in content, it is because the live content changed, or the link points
at a page this repo doesn't rebuild.

Each change carries a label (`page-builder/CLAUDE.md`, "Guidance levels"):

- **Defect:** renders wrong, renders nothing, or fails silently. Fix it.
- **Accessibility:** fails WCAG 2.1 AA. Fix it.
- **House practice:** how UMD Web Services builds pages. Strongly recommended
  for consistency with other UMD sites, but a choice.

Design system: `web-components-library@2.2.0`, `web-styles-library@2.2.0`.
Rule numbers refer to `page-builder/RULES.md`.

## Summary

| Section type | Change | Label | Pages |
|---|---|---|---|
| Header | Use the header's own `sticky`, not the sticky wrapper | Defect | every page |
| Header | Dropdown links as bare `<a>` in a `<div>` | Defect | every page |
| Footer | `data-display="mega"`, not `type="mega"` | Defect | every page |
| Footer | Contact links: `aria-label`, not a hidden span; external links only | Defect | every page |
| Footer | Address lines in `<span>`s | Defect | every page |
| All sections | Width lock follows the component (1600px for most) | House practice | every page |
| All sections | `umd-layout-grid-gap-*`, not `umd-grid-gap-*` | Defect (deprecated) | most pages |
| Hero | Standard hero, not overlay; drop `data-feature` | House practice / Defect | home |
| Hero + stats | Stats on a dark band that runs on from the dark hero | House practice | home |
| Stats | Plain large stats with the accent line, dark theme, label in a `<div>`; drop `data-four-across` | Defect / House practice | home |
| Section intro + cards | One section, not two | House practice | home |
| Pathway | No width lock around it | Defect | home |
| News | Four articles in four columns, not three | House practice | home |
| Headed sections | Section intro wide for a heading over a grid | House practice | home |
| Rich text | Rule above a 22px caps heading, outside the rich-text block; drop `site-rt-h`/`site-md` CSS | House practice | home |
| Cards | "Quick answers" as light overlay cards, not a second grid of standard cards | House practice | home |
| Last section | No bottom margin on a dark section that sits on the footer | Defect | every page |

---

## Header

### Use the header's own `sticky`
**Label:** Defect · **Rule:** §4, COMMON-MISTAKES 2.3

The header is wrapped in `umd-element-navigation-sticky`. The header has its own
sticky behaviour, built for it. Wrapping it adds a second sticky container
around one that already manages its own state on scroll.

Live:
```html
<umd-element-navigation-sticky>
  <div slot="content" class="umd-layout-space-horizontal-larger">
    <umd-element-navigation-header>…</umd-element-navigation-header>
  </div>
</umd-element-navigation-sticky>
```

Reference:
```html
<umd-element-navigation-header sticky class="umd-layout-space-horizontal-full">…</umd-element-navigation-header>
```

### Dropdown links as bare anchors
**Label:** Defect · **Rule:** registry `umd-element-nav-item`

Live wraps dropdown links in `<nav slot="dropdown-links"><ul><li><a>`. The
component reads a `<div>` of bare `<a>` elements.

Live:
```html
<nav slot="dropdown-links"><ul><li><a href="/getting-started">Getting Started</a></li>…</ul></nav>
```

Reference:
```html
<div slot="dropdown-links">
  <a href="/getting-started">Getting Started</a>
  …
</div>
```

### Drawer links carry a `<span>` and matching refs
**Label:** Defect · **Rule:** registry `umd-element-navigation-header`

In the mobile drawer, each link's text needs its own `<span>` for the
selected-state underline, and each `data-child-ref` needs a matching
`data-parent-ref` group in `slot="children-slides"`. Name the refs after the
section (`people-hr`), not its position (`nav-0`), so reordering the menu
doesn't break them.

```html
<div slot="primary-slide-links">
  <a href="/staff-hiring" data-child-ref="people-hr"><span>People &amp; HR</span></a>
  …
</div>
<div slot="children-slides">
  <div data-parent-ref="people-hr">
    <a href="/getting-started"><span>Getting Started</span></a>
    …
  </div>
</div>
```

---

## Footer

### `data-display`, not `type`
**Label:** Defect (deprecated) · **Rule:** registry `umd-element-footer`

`type="mega"` is the deprecated attribute name. It still works, but only while
the design system keeps the old name.

Live: `<umd-element-footer type="mega">` · Reference: `<umd-element-footer data-display="mega">`

The ASME template has the same change: `type="simple"` becomes
`data-display="simple"`, or no attribute at all, since simple is the default.

### Contact links
**Label:** Defect · **Rule:** §42, design system bug `footer-contact-links`

The footer rebuilds every contact link from its text and opens it in a new tab.
Three things follow:

1. The visually hidden " (opens in a new tab)" span shows on screen. Put the
   full label in `aria-label` instead.
2. Internal links (`/contacts`, `/safety-support`) open in a new tab. Keep
   contact links to ones that should, and move internal links to a link
   column. The reference puts Contacts and Safety &amp; Support at the top of
   the "School" column.
3. Four or more links don't wrap. Keep it to three or fewer.

Live:
```html
<div slot="contact-links">
  <a href="/contacts">Contacts</a>
  <a href="/safety-support">Safety &amp; Support</a>
  <a href="https://eit.umd.edu/" target="_blank" rel="noopener">EIT Service Desk<svg…/><span style="position:absolute;…"> (opens in a new tab)</span></a>
  <a href="https://ask.eng.umd.edu/" …>Engineering knowledge base…</a>
</div>
```

Reference:
```html
<div slot="contact-links">
  <a href="https://eit.umd.edu/" target="_blank" rel="noopener" aria-label="EIT Service Desk (opens in a new tab)">EIT Service Desk</a>
  <a href="https://ask.eng.umd.edu/" target="_blank" rel="noopener" aria-label="Engineering knowledge base (opens in a new tab)">Engineering knowledge base</a>
</div>
```

The external-link icon is dropped too: the footer discards inner markup when it
rebuilds the link. When the design system fixes this, the span and icon can
come back.

### Address lines in spans
**Label:** Defect · **Rule:** registry `umd-element-footer`

On the dark footer, only `p`, `a` and `span` are coloured. Bare text and `<br>`
render black on black.

Live: `<address slot="address">A. James Clark School of Engineering<br>University of Maryland, College Park, MD 20742</address>`

Reference: `<address slot="address"><span>A. James Clark School of Engineering</span><span>University of Maryland, College Park, MD 20742</span></address>`

---

## All sections

### Width lock follows the component
**Label:** House practice · **Rule:** §12, §18, COMMON-MISTAKES 2.4

Every live section uses the 1280px lock (`umd-layout-space-horizontal-normal`).
The design system's own full-width components, including the hero, pathway,
footer and card carousel, all lock at 1600px. So on screens wider than about
1300px, body content starts further in than the hero headline and footer above
and below it. The edges don't line up.

The lock depends on what the section holds:

| Section holds | Lock |
|---|---|
| Section intro, card or article grid, stats, banner promo | `umd-layout-space-horizontal-larger` (1600px) |
| Rich text | `umd-layout-space-horizontal-small` (992px), for reading width |
| Quote | `umd-layout-space-horizontal-normal` (1280px) |
| Hero, pathway, brand chevron promo, card carousel | none: they set their own |

In the reference home page at 1600px wide, the hero headline, stats, cards,
banner, news, pathway and footer columns all start 64px from the left edge.

### Current grid class names
**Label:** Defect (deprecated) · **Rule:** COMMON-MISTAKES 2.5

`umd-grid-gap-three` is deprecated; use `umd-layout-grid-gap-three`. The old name
works only while the styles package keeps the alias.

---

## Hero

### Standard hero, not overlay
**Label:** House practice · **Rule:** §22, design system bug `hero-overlay-text-offset`

The standard hero is the default; the overlay is a deliberate choice for its
panel effect. It also has a layout bug in 2.2.0: it centres its 1600px lock in a
box 60px narrower than the page, so on screens wider than about 1660px its text
sits 30px left of every section below. The design system's own QA page for the
overlay hero shows the same offset. The standard hero centres on the full
width, so its text lines up with the stats, cards and pathway at every width.

`standard` is not a value the hero reads. The standard layout is what it renders
when `data-display` is absent, so omit the attribute.

Live: `<umd-element-hero data-display="overlay" data-theme="dark" data-feature="animation">`

Reference: `<umd-element-hero data-theme="dark">`

### Drop `data-feature`
**Label:** Defect · **Rule:** COMMON-MISTAKES 2.1

`data-feature="animation"` is not a design system attribute, so it does
nothing. The hero's own attribute is `data-animation`. Check the animation on
the page before adding it; the reference leaves it off.

---

## Stats

### On a dark band, joined to the hero
**Label:** House practice · **Rule:** §19, §23

The stats follow a dark hero. On a black band they read as part of the
hero instead of a separate gray strip below it. Two pieces make the join:

1. The hero's wrapper has **no** vertical spacing class. Its bottom margin is
   what would cut a white strip between hero and band.
2. The stats section carries `umd-layout-background-full-dark`, and its width
   lock goes on an **inner** `<div>`, so the black runs edge to edge.

```html
<div>
  <umd-element-hero data-theme="dark">…</umd-element-hero>
</div>
<section class="umd-layout-background-full-dark umd-layout-space-vertical-landing">
  <div class="umd-layout-space-horizontal-larger">
    <div class="umd-layout-grid-gap-four">…stats…</div>
  </div>
</section>
```

### Plain stats, not cards
**Label:** Defect (attribute) · House practice (variant) ·
**Rule:** LAYOUT-PATTERNS "Stat Card Grid", §9, §14

On the dark band, the stats are plain stats, not the block card: the number,
label and source straight on the black, at the large size (112px numbers at
1440px wide), each with the accent line on its left.

- **`data-theme="dark"` on each stat.** Theme does not cascade from the band
  (§14). It makes the number gold and the label white.
- **Label and source in a `<div>`:** `<div slot="text"><p>…</p></div>`, the
  same for `sub-text`.
- **`data-visual-size="large"` and `data-decoration-line="true"`** for the
  large size and the line.
- **`data-four-across` removed.** It is not a design system attribute; the
  four-column grid already puts four across.

Live:
```html
<umd-element-stat data-display="block" data-decoration-line="" data-four-across="">
  <span slot="stat">5,017</span>
  <p slot="text">Undergraduate students</p>
  <p slot="sub-text">Fall 2026</p>
</umd-element-stat>
```

Reference:
```html
<umd-element-stat data-visual-size="large" data-theme="dark" data-decoration-line="true">
  <span slot="stat">5,017</span>
  <div slot="text"><p>Undergraduate students</p></div>
  <div slot="sub-text"><p>Fall 2026</p></div>
</umd-element-stat>
```

If a template does use block stats (the card variant), it must **not** put
`data-theme="dark"` on them: the card stays light gray while the label turns
white, so the label disappears. Block stats on a dark band stay unthemed.

### Measured alignment
With the standard hero, the hero text, stats, section intros, cards, overlay
cards and news all start at the same left edge: 24px at 390 and 768px wide,
48px at 1024, 64px at 1280 and 1600, and 215px at 1920.

---

## Section intro followed by cards

### One section, not two
**Label:** House practice · **Rule:** §12 (example), COMMON-MISTAKES 1.9

Live renders the intro and the grid it introduces as two sections, so a full
landing-page gap separates a heading from its own cards. Put both in one
section, with the headline gap between them.

Reference:
```html
<section class="umd-layout-space-horizontal-larger umd-layout-space-vertical-landing">
  <umd-element-section-intro include-separator="">…</umd-element-section-intro>
  <div class="umd-layout-grid-gap-three umd-layout-space-vertical-headline-large">
    <umd-element-card …>…</umd-element-card>
  </div>
</section>
```

When a section-intro section is followed by an accordion or other content
section, the same applies: the intro belongs to the section it introduces.

---

## Pathway

### No width lock around it
**Label:** Defect · **Rule:** §12, §24

The pathway sets its own 1600px lock. Inside a 1280px section it is narrowed and
padded a second time, so it sits narrower than everything around it.

Live: `<section class="umd-layout-space-horizontal-normal umd-layout-space-vertical-landing"><umd-element-pathway …>`

Reference: `<section class="umd-layout-space-vertical-landing"><umd-element-pathway …>`

A pathway with `data-theme="dark"` or `"maryland"` also hits the design system
bug `pathway-standard-theme`. See the Getting Started page notes, once that page
is rebuilt.

---

## Headed sections

### Section intro wide for a heading over a grid
**Label:** House practice · **Rule:** LAYOUT-PATTERNS (section intro wide)

Live sets these headings as bare `<h2 class="umd-sans-largest …">`, next to
section intros elsewhere on the page, so headings on one page come in several
styles. A heading with no intro text over a grid of cards or articles is a
section intro wide.

Live:
```html
<h2 class="umd-sans-largest umd-layout-space-vertical-headline-large">Quick answers</h2>
```

Reference:
```html
<umd-element-section-intro-wide class="umd-layout-space-vertical-landing-child">
  <h2 slot="headline">Quick answers</h2>
</umd-element-section-intro-wide>
```

Used for "Quick answers" and "News and announcements". A heading with a
sentence of intro text keeps `umd-element-section-intro`, as "What do you need
to do?" does.

---

## News

### Four articles, four columns
**Label:** House practice · **Rule:** COMMON-MISTAKES 1.5

Four articles in a three-column grid leave one alone on the second row. The
template should pick the column count from the number of items: four columns
for four, three for three or six.

---

## Rich text

### Rule and a 22px caps heading, above the rich-text block
**Label:** House practice · **Rule:** §18, §40, LAYOUT-PATTERNS "Horizontal Rules"

A closing "about" block takes a quieter label than a section heading: a rule,
then a 22px all-caps heading. The heading sits above the rich-text block, not
inside it: `.umd-text-rich-advanced` sets every direct child to 18px, which is
why the live page needed its own `site-rt-h`/`site-md` CSS. With the heading
outside, that CSS and its class names go.

Reference:
```html
<section class="umd-layout-space-horizontal-small umd-layout-space-vertical-landing">
  <hr class="umd-text-divider" />
  <h2 class="umd-sans-larger-bold text-black mb-md" style="text-transform: uppercase;">About ClarkNet</h2>
  <div class="umd-text-rich-advanced">…</div>
</section>
```

List items hold their text directly, not in a `<div>`.

---

## Cards

### "Quick answers" as light overlay cards
**Label:** House practice · **Rule:** `/evaluate-design` card variety

The home page ran two grids of bordered standard cards in a row. The second
set has no images, which is what the overlay card's colour variant is for: no
`type="image"`, no image, and no `data-theme`, which keeps it light.

```html
<umd-element-card-overlay>
  <p slot="eyebrow">Find a form</p>
  <p slot="headline"><a href="/forms">Forms Library</a></p>
  <div slot="text"><p>Every Clark School and campus form, grouped by task.</p></div>
</umd-element-card-overlay>
```

---

## Last section before the footer

### No bottom margin on a dark section that sits on the footer
**Label:** Defect · **Rule:** §19, COMMON-MISTAKES 2.6

The footer is black. A black section above it (the brand chevron promo, a dark
band) that keeps `umd-layout-space-vertical-landing` leaves a white strip
between the two. Drop the class from the last section when it is dark. The
section before it provides the gap above.

Live: `<div class="umd-layout-space-vertical-landing"><umd-element-brand-chevron-promo …>`

Reference: `<div><umd-element-brand-chevron-promo …>`

---

## Content suggestions

Not template changes. These are for site owners, and are listed here so the
Site Builder's Ask Claude can make the same suggestion.

- **Home hero eyebrow.** "A. James Clark School of Engineering" names the
  parent unit, which the page already says. An eyebrow works best as a short
  label for the page's own message, or not at all (COMMON-MISTAKES 1.1). Kept
  in the reference, pending a decision.
