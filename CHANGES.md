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

It reports, among others, accordions and tabular person rows wrapped in a gap
grid (`self-spacing-in-grid`).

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
| Hero | Standard hero, not overlay; drop `data-feature` | House practice / Defect | home, asme |
| Hero | Home pages: parent-unit name as a bold caps line under the headline, not a gold eyebrow | House practice | home, asme |
| Hero + stats | Stats on a dark band that runs on from the dark hero | House practice | home |
| Stats | Block stats: no accent line, label in a `<div>`, no dark theme, fill row height; drop `data-four-across` | Defect / House practice | home |
| Section intro + cards | One section, not two | House practice | home, asme, research, departments |
| Section intro + cards | No red separator on an intro over content | House practice | research, departments |
| Pathway | No width lock around it | Defect | home, asme |
| News | Four articles in four columns, not three | House practice | home |
| Headed sections | One 22px all-caps heading style for labelled grids and About | House practice | home, departments |
| Rich text | 22px caps heading outside the rich-text block (rule above only where the source has one); drop `site-rt-h`/`site-md` CSS | House practice | home |
| Rich text | A heading and one pointer sentence as a dark banner promo with a button | House practice | departments |
| Rich text | List items hold their text directly, not in a `<div>` | House practice | every page |
| Cards | "Quick answers" as light overlay cards, not a second grid of standard cards | House practice | home |
| Cards | A section intro and the thumbnail carousel, not the dark card carousel, right under a dark hero | House practice | departments |
| Cards | Research institutes as light overlay cards | House practice | departments |
| Cards | A standard card's action is a secondary CTA, not outline | House practice | research |
| Cards | A second card grid on the page as light overlay cards, for variety | House practice | research |
| People | Leadership as block person cards in the bordered person grid under a section intro wide, not a gap grid under a bare heading | House practice | senate |
| People | Tabular person rows with no grid wrapper: they space and divide themselves | Defect | senate |
| People | A people list with a heading as sticky columns | House practice | senate |
| Last section | No bottom margin on a dark section that sits on the footer | Defect | every page |
| Section pages | One layout: landing locks and spacing, not an interior hero on landing parts | House practice | section pages |
| Section pages | A landing page is the page a main-nav section link points to | House practice | research, departments, senate |
| Section pages | Section landing pages: dark stacked hero with no image, not the minimal hero | House practice | getting-started, research, departments, senate |
| Reference pages | Minimal hero, then one centred 992px column; heading and text above each accordion stack | House practice | staff-hiring |
| Breadcrumb | After the hero, links side by side, not in `<li>`; every section page has one | Defect | section pages |
| Breadcrumb | No unlinked middle crumb: it gets no separator | Defect | staff-hiring, research, departments |
| Accordion | Heading, intro and accordions as sticky columns, not a section intro over a list | House practice | getting-started, research |
| Accordion | Body wrapped in `umd-text-rich-advanced` | Defect | every page with accordions |
| Accordion | A stack with no heading of its own joins the rich-text column above it (reference pages) | House practice | staff-hiring |
| Accordion | Outside sticky columns, a landing-page accordion stack takes the 992px lock, centred | House practice | research, senate |
| Accordion | Sub-headings as `<h3 class="umd-sans-large">`, not `site-rt-h` + `umd-sans-extralarge` | House practice | staff-hiring, senate |
| Pathway | Standard Maryland pathway with no image → banner promo | Defect | getting-started |
| Pathway | Standard dark pathway with no image → dark section intro on a dark full-width band | Defect | research |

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

### Home pages: the unit name as a bold caps line, not an eyebrow
**Label:** House practice · **Rule:** §13, COMMON-MISTAKES 1.1

On the home pages, live puts the parent unit's name in the hero's eyebrow:
"A. James Clark School of Engineering" on ClarkNet, "Department of Mechanical
Engineering" on ASME. The hero renders an eyebrow as a gold
ribbon above the headline, so a label that only restates where the reader is
becomes the loudest thing in the hero. The reference keeps the name but moves it
under the headline, as the first line of the hero text, in bold capitals, as
strategicplan.umd.edu does.

Live:
```html
<umd-element-hero …>
  <p slot="eyebrow">A. James Clark School of Engineering</p>
  <h1 slot="headline">Everything Clark School faculty and staff need, in one place</h1>
  <div slot="text"><p>Forms, policies, systems, rooms …</p></div>
</umd-element-hero>
```

Reference:
```html
<umd-element-hero …>
  <h1 slot="headline">Everything Clark School faculty and staff need, in one place</h1>
  <div slot="text">
    <p><strong style="text-transform: uppercase;">A. James Clark School of Engineering</strong></p>
    <p>Forms, policies, systems, rooms …</p>
  </div>
</umd-element-hero>
```

This is for home pages only. On a section page the eyebrow names the section
("People & HR") and stays an eyebrow.

The name keeps its normal case in the markup and is capitalised by CSS, so
screen readers don't spell it out. The style is inline because the hero copies
its `text` slot into its shadow root, where a page class can't reach it. For the
Site Builder, this means the eyebrow field renders here instead of in
`slot="eyebrow"`.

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

### Block stats: how UMD Web Services builds them
**Label:** Defect (attribute, theme) · House practice (accent line) ·
**Rule:** LAYOUT-PATTERNS "Stat Card Grid", §9

- **No accent line.** `data-decoration-line` is for plain stats. The block card
  has its own red top border.
- **Label and source in a `<div>`:** `<div slot="text"><p>…</p></div>`, the
  same for `sub-text`.
- **No `data-theme="dark"` on a block stat**, even on a dark band. It turns the
  number gold and the label white but leaves the card light gray, so the label
  disappears. The light card on the black band is the intended look.
- **Equal heights:** `umd-layout-grid-child-fill-height` on each stat.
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
<umd-element-stat data-display="block" class="umd-layout-grid-child-fill-height">
  <span slot="stat">5,017</span>
  <div slot="text"><p>Undergraduate students</p></div>
  <div slot="sub-text"><p>Fall 2026</p></div>
</umd-element-stat>
```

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

### No red separator on an intro over content
**Label:** House practice · **Rule:** `/evaluate-design` "Separator off by default"

ClarkNet is an informational site, and the decorative red line
(`include-separator`) is a flourish it doesn't need on an intro that sits over
cards or a carousel. Research computing and shared facilities and Engineering
departments go without it. Where live already has one, it stays on an intro
that stands alone, such as the closing dark section intro on Research
Administration, and on the home pages. It isn't added anywhere.

Live: `<umd-element-section-intro include-separator="">`

Reference: `<umd-element-section-intro>`

---

## Pathway

### No width lock around it
**Label:** Defect · **Rule:** §12, §24

The pathway sets its own 1600px lock. Inside a 1280px section it is narrowed and
padded a second time, so it sits narrower than everything around it.

Live: `<section class="umd-layout-space-horizontal-normal umd-layout-space-vertical-landing"><umd-element-pathway …>`

Reference: `<section class="umd-layout-space-vertical-landing"><umd-element-pathway …>`

### A Maryland pathway with no image: use a banner promo
**Label:** Defect · **Rule:** §5, §21, `ds-known-issues.json` `pathway-standard-theme`

Getting Started ends on a standard pathway with `data-theme="maryland"` and no
image. A standard pathway with a dark or Maryland theme paints its coloured text
column only to the height of the text and pads it only on the image side, so
with no image the red reads as a box with text against its edges. No wrapper
hides it for Maryland. A banner promo carries the same headline, text and
action.

Live:
```html
<section class="umd-layout-space-horizontal-normal umd-layout-space-vertical-landing">
  <umd-element-pathway data-theme="maryland">
    <span slot="eyebrow">Questions?</span>
    <h2 slot="headline">Your business officer is the best place to start</h2>
    <p slot="text">…</p>
    <div slot="actions">
      <umd-element-call-to-action data-display="outline" data-theme="dark">…</umd-element-call-to-action>
    </div>
  </umd-element-pathway>
</section>
```

Reference:
```html
<section class="umd-layout-space-horizontal-larger umd-layout-space-vertical-landing">
  <umd-element-banner-promo>
    <h2 slot="headline">Your business officer is the best place to start</h2>
    <p slot="text">…</p>
    <div slot="actions">
      <umd-element-call-to-action data-display="primary">…</umd-element-call-to-action>
    </div>
  </umd-element-banner-promo>
</section>
```

The banner promo has no eyebrow slot, so "Questions?" is dropped (see Content
suggestions). The default gold banner needs a primary CTA, not the outline-dark
one the red pathway used.

### A dark pathway with no image: a dark section intro on a dark band
**Label:** Defect · **Rule:** §5, `ds-known-issues.json` `pathway-standard-theme`

Research Administration ends on a standard pathway with `data-theme="dark"` and
no image, with the same unfilled, unpadded column as the Maryland one. With no
image, the pathway is a headline, text and an action, which is what a section
intro holds. On the dark theme, on a black full-width band, it closes the page
the way the pathway was meant to. The band has its own top and bottom padding,
and as the last section it sits on the black footer with no margin between.

Live:
```html
<section class="umd-layout-space-horizontal-normal umd-layout-space-vertical-landing">
  <umd-element-pathway data-theme="dark">
    <span slot="eyebrow">Associate Dean for Research</span>
    <h2 slot="headline">Get help building a stronger proposal</h2>
    <p slot="text">…</p>
    <div slot="actions">…</div>
  </umd-element-pathway>
</section>
```

Reference:
```html
<section class="umd-layout-background-full-dark">
  <div class="umd-layout-space-horizontal-larger">
    <umd-element-section-intro data-theme="dark" include-separator="">
      <h2 slot="headline">Get help building a stronger proposal</h2>
      <p slot="text">…</p>
      <div slot="actions">
        <umd-element-call-to-action data-display="primary" data-theme="dark">…</umd-element-call-to-action>
      </div>
    </umd-element-section-intro>
  </div>
</section>
```

The section intro has no eyebrow slot, so "Associate Dean for Research" is
dropped (see Content suggestions).

---

## Headed sections

### One heading style for labelled grids and the About block
**Label:** House practice · **Rule:** LAYOUT-PATTERNS "Horizontal Rules"

Live sets these headings as bare `<h2 class="umd-sans-largest …">`, next to
section intros elsewhere on the page, so headings on one page come in several
styles. "Quick answers", "News and announcements" and "About ClarkNet" now share
one quiet label: a 22px all-caps heading. Only About ClarkNet has a rule above
it (see Rich text).

Live:
```html
<h2 class="umd-sans-largest umd-layout-space-vertical-headline-large">Quick answers</h2>
```

Reference:
```html
<h2 class="umd-sans-larger-bold text-black mb-md" style="text-transform: uppercase;">Quick answers</h2>
```

A heading with a sentence of intro text keeps `umd-element-section-intro`, as
"What do you need to do?" does.

---

## News

### Four articles, four columns
**Label:** House practice · **Rule:** COMMON-MISTAKES 1.5

Four articles in a three-column grid leave one alone on the second row. The
template should pick the column count from the number of items: four columns
for four, three for three or six.

---

## Rich text

### A 22px caps heading, above the rich-text block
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

The rule (`<hr class="umd-text-divider" />`) goes only where the live page has
a divider.

### List items hold their text directly
**Label:** House practice · **Rule:** §18

The live renderer wraps every list item's content in a `<div>`. Rich text styles
`li` content directly; the extra `<div>` adds nothing and makes each item a
block box, so inline content after a link can wrap unexpectedly.

Live: `<li><div><a href="…">Log in to Workday</a></div></li>`

Reference: `<li><a href="…">Log in to Workday</a></li>`

### A heading and a pointer: a dark banner promo
**Label:** House practice · **Rule:** §18

Departments & Institutes closes on a rich-text block: a `site-rt-h` heading
("Need a unit head or business officer?") and one sentence that links to
Contacts. That is a call to action, and a banner promo gives it a button.

Live:
```html
<section class="umd-layout-space-horizontal-normal umd-layout-space-vertical-landing">
  <div class="umd-text-rich-advanced">
    <div class="site-rt-h"><h2 class="umd-sans-largest">Need a unit head or business officer?</h2></div>
    <p>Looking for a unit head or business officer? See <a href="/contacts">Contacts</a>.</p>
  </div>
</section>
```

Reference:
```html
<section class="umd-layout-space-horizontal-larger umd-layout-space-vertical-landing">
  <umd-element-banner-promo data-theme="dark">
    <h2 slot="headline">Need a unit head or business officer?</h2>
    <p slot="text">Looking for a unit head or business officer? See Contacts.</p>
    <div slot="actions">
      <umd-element-call-to-action data-display="primary" data-theme="dark"><a href="/contacts">Contacts</a></umd-element-call-to-action>
    </div>
  </umd-element-banner-promo>
</section>
```

The banner sits inside the 1600px lock, not full-bleed, so it keeps its bottom
margin above the footer.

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

### Under a dark hero: the thumbnail carousel, with a section intro
**Label:** House practice · **Rule:** §27

Departments & Institutes puts its eight departments in
`umd-element-carousel-cards`, whose dark textured surface starts just below the
dark hero, with only the breadcrumb between. The two read as one heavy black
block at the top of the page. The thumbnail carousel is light. Its headline and
text move to a section intro above it, and the cards become transparent
standard cards, the slide the thumbnail carousel takes. The departments have no
images, so there is no `data-thumbnail` and no thumbnail strip; the arrows page
through them, four at a time at desktop width. The intro has no red separator:
the section follows the breadcrumb closely, and the line is for sections that
anchor a bigger block. `umd-layout-space-vertical-landing-child` on the intro
gives the 48px gap to the carousel (RULES.md §12).

Live:
```html
<section class="umd-layout-space-horizontal-normal umd-layout-space-vertical-landing">
  <umd-element-carousel-cards>
    <h2 slot="headline">Engineering departments</h2>
    <div slot="text"><p>…</p></div>
    <div slot="cards">
      <umd-element-card data-theme="dark">…</umd-element-card>
      …
    </div>
  </umd-element-carousel-cards>
</section>
```

Reference:
```html
<section class="umd-layout-space-vertical-landing">
  <div class="umd-layout-space-horizontal-larger">
    <umd-element-section-intro class="umd-layout-space-vertical-landing-child">
      <h2 slot="headline">Engineering departments</h2>
      <p slot="text">…</p>
    </umd-element-section-intro>
  </div>
  <div class="umd-layout-space-horizontal-larger">
    <umd-element-carousel-thumbnail>
      <div slot="blocks">
        <umd-element-card data-visual-transparent="true" data-visual-image-aligned="true">…</umd-element-card>
        …
      </div>
    </umd-element-carousel-thumbnail>
  </div>
</section>
```


### Research institutes as light overlay cards
**Label:** House practice · **Rule:** `/evaluate-design` card variety

The three institutes below the carousel were bordered standard cards. As light
colour overlay cards (no image, no `data-theme`) they read as a second, distinct
set.

```html
<umd-element-card-overlay>
  <p slot="eyebrow">ISR</p>
  <p slot="headline"><a href="/isr">Institute for Systems Research</a></p>
  <div slot="text"><p>Director: Alireza Khaligh.</p></div>
</umd-element-card-overlay>
```

### A standard card's action is a secondary CTA
**Label:** House practice · **Rule:** §38

Live gives standard cards an outline CTA ("View open requests", "Getting
started", "Rates", "Request services"). UMD Web Services uses the secondary CTA
in cards: an arrow link that sits under the text without competing with the
headline link.

Live: `<umd-element-call-to-action data-display="outline"><a …>View open requests</a></umd-element-call-to-action>`

Reference: `<umd-element-call-to-action data-display="secondary"><a …>View open requests</a></umd-element-call-to-action>`

### A second card grid as light overlay cards
**Label:** House practice · **Rule:** `/evaluate-design` card variety

Research Administration has two grids of three bordered cards. The second,
research computing and shared facilities, takes the light colour overlay card,
as the home page's "Quick answers" does, so the two sets don't read as one
repeated block.

```html
<umd-element-card-overlay>
  <p slot="eyebrow">High performance computing</p>
  <p slot="headline"><a href="…">Zaratan HPC cluster</a></p>
  <div slot="text"><p>…</p></div>
  <div slot="actions">
    <umd-element-call-to-action data-display="secondary"><a href="…">Getting started</a></umd-element-call-to-action>
  </div>
</umd-element-card-overlay>
```

---

## People

### Leadership: block cards in the bordered person grid
**Label:** House practice · **Rule:** §43, LAYOUT-PATTERNS "Border Grid"

The Senate's three leaders are block `umd-element-person` cards in a gap grid,
under a bare 40px heading. A person grid is the bordered cell grid, and every
card carries `umd-shell-person-grid-helper`, which sets its cell padding. The
heading is a section intro wide, the full-width header for a grid. Its 48px gap
to the grid comes from `umd-layout-space-vertical-landing-child` on a wrapper,
not on the component (RULES.md §12).

Live:
```html
<section class="umd-layout-space-horizontal-normal umd-layout-space-vertical-landing">
  <h2 class="umd-sans-largest umd-layout-space-vertical-headline-large">Senate leadership</h2>
  <div class="umd-layout-grid-gap-three">
    <umd-element-person><p slot="name">Alejandra Mercado</p><p slot="job-title">Senate Chair</p></umd-element-person>
    …
  </div>
</section>
```

Reference:
```html
<section class="umd-layout-space-horizontal-larger umd-layout-space-vertical-landing">
  <div class="umd-layout-space-vertical-landing-child">
    <umd-element-section-intro-wide><h2 slot="headline">Senate leadership</h2></umd-element-section-intro-wide>
  </div>
  <div class="umd-layout-grid-border-three">
    <umd-element-person class="umd-shell-person-grid-helper"><p slot="name">Alejandra Mercado</p><p slot="job-title">Senate Chair</p></umd-element-person>
    …
  </div>
</section>
```

With no `image` slot, the block card draws a grey stock silhouette in place of
a portrait (see Content suggestions).

### Tabular rows: no grid wrapper
**Label:** Defect · **Rule:** §43

The design system spaces tabular person rows itself: each row after the first
gets a 24px top margin, a 1px divider and 24px top padding. Live wraps the rows
in `umd-layout-grid-gap-stacked`, whose 24–40px gap stacks on that margin, so
each row has up to 64px of space under its text and 24px above it. The rows go
in as direct siblings, like accordions.

Live:
```html
<div class="umd-layout-grid-gap-stacked">
  <umd-element-person data-display="tabular">…</umd-element-person>
  …
</div>
```

Reference:
```html
<umd-element-person data-display="tabular">…</umd-element-person>
<umd-element-person data-display="tabular">…</umd-element-person>
…
```

### A people list with a heading: sticky columns
**Label:** House practice · **Rule:** §20

Each Senate committee is a section intro in one section and a stack of tabular
rows in the next, at full width. On a landing page a heading and intro over a
long list is a sticky-columns layout, the same as an accordion stack: the
heading and its text stay in view on the left while the rows scroll on the
right. The Senators list has a heading and no text, and takes the same layout
so that all four lists line up.

Reference:
```html
<section class="umd-layout-space-vertical-landing">
  <umd-element-sticky-columns class="umd-layout-space-horizontal-larger" data-layout-position="100px">
    <div slot="sticky-column">
      <h2 class="umd-sans-largest-uppercase mb-md">Engineering Senate Executive Committee (ESEC)</h2>
      <div class="umd-text-rich-advanced"><p>…</p></div>
    </div>
    <div slot="static-column">
      <umd-element-person data-display="tabular">…</umd-element-person>
      …
    </div>
  </umd-element-sticky-columns>
</section>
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

## Section pages

Live section pages mix two layouts: an interior hero (`hero-minimal`) on top of
landing-page parts and widths. UMD Web Services commits to one per page.

### Which pages are landing pages
**Label:** House practice · **Rule:** §21

A landing page is the page a main-nav section link points to: Research goes to
Research Administration, Departments to Departments & Institutes, Senate to the
Engineering Senate. Those get the landing layout: landing hero, landing locks
and landing spacing. Everything below them is a reference page (see Reference
pages), whatever its content.

Exceptions are allowed where a page's role calls for it. Getting Started sits
under People & HR, but it is the site's front door for new staff, so it is built
as a landing page. Staff & Hiring, which the People & HR link points to, is a
page of policies and templates, so it is built as a reference page. Those two
are the exceptions; the rule is what a template should default to.

### Dark stacked hero, no image (section landing pages)
**Label:** House practice · **Rule:** §22, §23

`umd-element-hero-minimal` is the interior-page hero. With no photography, the
landing equivalent is the stacked hero on the dark theme. Same slots, same
copy. It locks itself, so the wrapper carries no width class.

Live:
```html
<div class="umd-layout-space-vertical-landing">
  <umd-element-hero-minimal data-theme="dark">…</umd-element-hero-minimal>
</div>
```

Reference:
```html
<div>
  <umd-element-hero data-display="stacked" data-theme="dark">…</umd-element-hero>
</div>
```

The hero wrapper has no spacing class because the breadcrumb follows it and
provides its own.

### Sections: 1600px lock, landing spacing
**Label:** House practice · **Rule:** §10, §12

Live sections use `umd-layout-space-horizontal-normal` (1280px). Content
sections use the 1600px lock, so every section shares one left edge with the
header, hero and breadcrumb (see "Width lock follows the component").

Live: `<section class="umd-layout-space-horizontal-normal umd-layout-space-vertical-landing">`

Reference: `<section class="umd-layout-space-horizontal-larger umd-layout-space-vertical-landing">`

---

## Reference pages

### Minimal hero, one interior column
**Label:** House practice · **Rule:** §21

Staff & Hiring is a page of policies and templates, not a landing page. It keeps
the minimal hero, with the section name as its eyebrow, and everything under the
breadcrumb is one reading column, centred on the page in the 992px rich-text
lock, with interior spacing between sections. A column pinned to the left of a
wide lock leaves the right half of the page empty. Sticky columns are a landing-page component, so a heading and intro
over accordions are stacked instead: heading, a sentence of rich text, then the
accordions.

Live:
```html
<div class="umd-layout-space-vertical-landing">
  <umd-element-hero-minimal data-theme="dark">
    <p slot="eyebrow">People &amp; HR</p>
    <h1 slot="headline">Staff &amp; Hiring</h1>
    …
  </umd-element-hero-minimal>
</div>
<section class="umd-layout-space-horizontal-normal umd-layout-space-vertical-landing">
  <umd-element-section-intro include-separator="">
    <h2 slot="headline">Personnel policies at a glance</h2>
    <p slot="text">The university policies people ask about most often.</p>
  </umd-element-section-intro>
</section>
<section class="umd-layout-space-horizontal-normal umd-layout-space-vertical-landing">
  <div><umd-element-accordion-item …>…</umd-element-accordion-item> …</div>
</section>
```

Reference:
```html
<div>
  <umd-element-hero-minimal data-theme="dark">…</umd-element-hero-minimal>
</div>
<!-- breadcrumb -->
<div class="umd-layout-space-horizontal-small">
  <div>
    <section class="umd-layout-space-vertical-interior">
      <h2 class="umd-sans-larger-bold text-black mb-md">Personnel policies at a glance</h2>
      <div class="umd-text-rich-advanced umd-layout-space-vertical-interior-child">
        <p>The university policies people ask about most often.</p>
      </div>
      <umd-element-accordion-item>…</umd-element-accordion-item>
      …
    </section>
  </div>
</div>
```

The section intro is landing-only and centred; on an interior page the heading
is a plain 22px bold `h2`, in sentence case.

---

## Breadcrumb

### After the hero, links side by side
**Label:** Defect · **Rule:** §21, `ds-known-issues.json` `breadcrumb-list-items`

Live puts the breadcrumb above the hero, and puts each link in an `<li>`. The
breadcrumb draws its separators and colours on the assumption that the links
are siblings, so the `<li>` form renders as one run-on string with the colours
reversed. Until the design system supports list items, put the links side by
side and mark the current page with a `<p>`. The breadcrumb follows the hero, in
its own wrapper with the page's width lock.

Live:
```html
<div class="umd-layout-space-horizontal-normal">
  <umd-element-breadcrumb>
    <ol slot="paths">
      <li><a href="/">Home</a></li>
      <li><a href="/staff-hiring">People &amp; HR</a></li>
      <li><span aria-current="page">Getting Started</span></li>
    </ol>
  </umd-element-breadcrumb>
</div>
<!-- hero follows -->
```

Reference:
```html
<!-- hero first -->
<div class="umd-layout-space-horizontal-larger umd-layout-space-vertical-interior">
  <umd-element-breadcrumb>
    <div slot="paths">
      <a href="/" aria-label="Return Home"><span aria-hidden="true">Home</span></a>
      <a href="/staff-hiring"><span>People &amp; HR</span></a>
      <p aria-label="Current Page"><span>Getting Started</span></p>
    </div>
  </umd-element-breadcrumb>
</div>
```

### No unlinked middle crumb
**Label:** Defect · **Rule:** §21

Staff & Hiring's live breadcrumb shows "People & HR" as plain text, because
the section has no page of its own. The breadcrumb draws a separator only after
a link, so the plain crumb runs into the next one ("People & HRStaff &
Hiring"). The reference leaves it out: Home / Staff & Hiring. A People &
HR landing page would let it come back as a link (see Content suggestions).

Research Administration and Departments & Institutes have the same plain middle
crumb ("Research", "Departments"). Those pages are the section, so the crumb
goes: Home / Research Administration.

### Every section page has one
**Label:** House practice · **Rule:** §21

The Engineering Senate has no breadcrumb, though every other section page does.
The reference adds Home / Engineering Senate, after the hero like the others.

---

## Accordion

### Heading, intro and accordions as sticky columns (landing pages)
**Label:** House practice · **Rule:** §20, §32

Live sets "Your checklist" as a centred section intro, in its own section, above
a full-width stack of eight accordions. A heading with intro text over a long
accordion stack is a sticky-columns layout: the heading and intro stay in view
on the left while the steps scroll on the right. The accordions are direct
children of the static column, so they keep their own 8px gap, with no grid
wrapper.

Live:
```html
<section class="umd-layout-space-horizontal-normal umd-layout-space-vertical-landing">
  <umd-element-section-intro include-separator="">
    <h2 slot="headline">Your checklist</h2>
    <p slot="text">Work through these in order. …</p>
  </umd-element-section-intro>
</section>
<section class="umd-layout-space-horizontal-normal umd-layout-space-vertical-landing">
  <div>
    <umd-element-accordion-item …>…</umd-element-accordion-item>
    …
  </div>
</section>
```

Reference:
```html
<section class="umd-layout-space-vertical-landing">
  <umd-element-sticky-columns class="umd-layout-space-horizontal-larger" data-layout-position="100px">
    <div slot="sticky-column">
      <h2 class="umd-sans-largest-uppercase mb-md">Your checklist</h2>
      <div class="umd-text-rich-advanced">
        <p>Work through these in order. …</p>
      </div>
    </div>
    <div slot="static-column">
      <umd-element-accordion-item>…</umd-element-accordion-item>
      …
    </div>
  </umd-element-sticky-columns>
</section>
```

`data-layout-position` is the sticky header's height, so the heading clears it.

### A stack with no heading joins the column above (reference pages)
**Label:** House practice · **Rule:** §18, §32

Staff & Hiring follows its "Workday" text with six accordions that have no
heading or intro of their own. With nothing to stick, sticky columns don't
apply (§20). The accordions go in the same section and the same column as the
rich text above them, so the text and the list read as one block.

Reference (inside the interior column, see Reference pages):
```html
<section class="umd-layout-space-vertical-interior">
  <h2 class="umd-sans-larger-bold text-black mb-md">Workday</h2>
  <div class="umd-text-rich-advanced umd-layout-space-vertical-interior-child">…</div>
  <umd-element-accordion-item data-visual-open="true">…</umd-element-accordion-item>
  …
</section>
```

### Outside sticky columns: the 992px lock
**Label:** House practice · **Rule:** §32

Research Administration follows its cards with seven accordions, and the Senate
follows its leadership with three, with no heading of their own, so sticky
columns don't apply. Live sets them at full width. On a landing page an
accordion stack is always centred in the 992px lock unless it sits in the
static column of sticky columns: accordion bodies are lists and links, and they
read badly at 1280px or 1600px.

Live: `<section class="umd-layout-space-horizontal-normal umd-layout-space-vertical-landing"><div><umd-element-accordion-item …>`

Reference:
```html
<section class="umd-layout-space-horizontal-small umd-layout-space-vertical-landing">
  <div>
    <umd-element-accordion-item data-visual-open="true">…</umd-element-accordion-item>
    …
  </div>
</section>
```

### Sub-headings inside an accordion
**Label:** House practice · **Rule:** §18

Live sets sub-headings inside an accordion body as
`<div class="site-rt-h"><h3 class="umd-sans-extralarge">`: a 32px heading inside
an 18px body. A plain `<h3>` inside rich text renders at body size and weight,
so it disappears. `umd-sans-large` gives an 18px bold label that separates the
groups without outshouting the accordion's own headline.

Live: `<div class="site-rt-h"><h3 class="umd-sans-extralarge">Assistantship resources</h3></div>`

Reference: `<h3 class="umd-sans-large">Assistantship resources</h3>`

### Wrap the body in rich text
**Label:** Defect · **Rule:** §18, COMMON-MISTAKES 2.2

The accordion leaves its `text` slot unstyled on purpose. Without a rich-text
wrapper, its lists and links render as browser defaults: blue underlined links
and unspaced lists.

Live: `<umd-element-accordion-item data-theme="light"><p slot="headline">…</p><div slot="text"><ul>…</ul></div></umd-element-accordion-item>`

Reference: `<umd-element-accordion-item><p slot="headline">…</p><div slot="text" class="umd-text-rich-advanced"><ul>…</ul></div></umd-element-accordion-item>`

`data-theme="light"` is the default and can go. `<site-term>` glossary terms
inside the body are UMD Sites' own element and are kept as they are; the
reference repo doesn't load its script, so they render as plain text here.

---

## Content suggestions

Not template changes. These are for site owners, and are listed here so the
Site Builder's Ask Claude can make the same suggestion.

- **Getting Started: "Questions?" eyebrow.** The closing banner promo has no
  eyebrow slot, so the reference drops it. The headline already asks the reader
  to start with their business officer. Confirm the drop, or keep it by
  rewording the headline.
- **Getting Started: the business office appears twice.** The first card ("Your
  unit's business office") and the closing banner send readers to the same
  place. Either can stand alone. Kept both, pending a decision.
- **Staff & Hiring: a People & HR landing page.** The section has no page of
  its own, so its breadcrumb crumb can't link anywhere and is dropped. A short
  section landing page would give the header link and the breadcrumb a target.
- **Staff & Hiring: a heading for the six accordions.** "General personnel
  resources" through "Outside professional activity" follow the Workday text
  with no heading of their own. A heading such as one naming who the resources
  are for would separate them from Workday. Not added: it would be new copy.
- **ASME: one call to join, not four.** The hero ("Join us"), the second card
  ("Join ASME"), the banner ("Join the Announcements GroupMe") and the closing
  chevron promo ("Join ASME on TerpLink") all ask the reader to join something,
  and the last two are back-to-back promos. Keeping the hero button and one
  closing promo would make each call stronger. Kept as is, since it is content.
- **Research Administration: the hero button and the first card go to the same
  form.** "Request proposal help" and "Request proposal development help" both
  open the ADR Service Desk request. One of them could point elsewhere, or the
  card could go.
- **Research Administration: a heading for the seven accordions.** "Proposal
  preparation" through "ADR team tools" have no heading of their own. With one
  and a sentence of intro, they would take sticky columns like Research
  compliance below them. Not added: it would be new copy.
- **Departments & Institutes: the eyebrow repeats the headline.** "Departments"
  over "Departments & Institutes" says the same thing twice. Section pages keep
  the section name as the eyebrow, so it stays; a different eyebrow, or none,
  is the site owner's call.
- **Departments & Institutes: the closing heading and text say the same
  thing.** The banner promo's headline asks "Need a unit head or business
  officer?" and its text asks it again. The text could say where to look
  instead, for example "Contacts lists every unit's head and business officer."
- **Departments & Institutes: department images.** With a photo per
  department, the thumbnail carousel would show its thumbnail strip and the
  cards their images.
- **Engineering Senate: an unfinished agenda link.** The spring 2026 meeting
  reads "Agenda [TO DO: add link]" on the live site. Kept verbatim; it needs the
  link or the word removed.
- **Engineering Senate: leadership portraits.** The three leadership cards have
  no photos, so each shows the component's grey stock silhouette. Portraits of
  the chair, chair elect and past chair would replace them.
- **Research Administration: the "Associate Dean for Research" eyebrow.** The
  closing section intro has no eyebrow slot, so the reference drops it. The text
  already names the ENGR ADR team. Confirm the drop, or work the name into the
  headline.
