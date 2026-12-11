# Design playbook

How to make a Page or Application look modern and professional. For the order of work, follow [build an Application](build-an-application.md); this file holds the design details.

## 1. The theme: one look for the whole Application

applications_set_theme sets the look every page shares, in a new draft revision. Send the whole theme each time; it replaces the previous one. Saves of the draft keep the theme.

- **palette**: a ready set of colours. forest (natural), clay (warm, crafts), marine and ocean (calm, health, travel), slate and graphite (corporate, tech), indigo (modern services), rose (beauty, fashion), amber (food, hospitality), plum (creative, events).
- **colors**: brand colours as #rrggbb, applied on top of the palette. accent (buttons, links, highlights), accentText (text on accent), background (page), surface (cards), text, muted (secondary text), border, tint (light wash of the accent), deep (dark accent), header and headerText, footer and footerText. Two to four strong choices are enough; keep text readable on every background.
- **typography**: modern (clean sans), geometric, editorial (serif headlines), classic (serif), rounded (friendly), persian (for Persian and Arabic text; use it whenever the visitors read Persian or Arabic).
- **corners**: crisp, soft or round.
- **direction** rtl and **language** (fa, ar, ...) for right-to-left Applications. Menus, buttons, sign-in screens and system messages then read right to left in that language.
- **css**: an optional stylesheet for this Application only (see section 7).

Example for a premium phone shop in Persian: palette graphite, colors accent #c9f36a, accentText #10241d, background #f4f6f3, header #10241d, headerText #ffffff, footer #10241d, footerText #e8efe9, typography persian, corners soft, direction rtl, language fa.

Single Pages that are not in an Application set the same choices in their own definition theme (palette, typography, corners, direction).

## 2. Build each page from sections

Start from the closest complete starter in pages_templates; the list shows the titles, and the same tool with a title returns the full definition (Business services, Restaurant and café, Beauty & wellness, Product launch, Fitness studio, Event) or copy sections from pages_blocks with fresh widget ids, then rewrite the copy and images for this business.

- Professional sections: Hero · text and photo, Hero · full photo, Hero · slides, Features · three columns, How it works · steps, Statistics band, Testimonials, Reviews · carousel, Pricing · three plans, Team, Product cards, Call to action band.
- Order for a home page: Hero, a short trust strip, products or services, story with a photo, reviews only when the owner gives real ones, call to action, then the footer from the template.
- Inner pages (catalogue, cart, orders, forms): a short heading Section and the working widget.
- Section props: eyebrow, heading, description, anchor (for #links), tone "accent" for a filled colour band, presentation "hero" for a photo hero, width "full" and fullBleed for edge-to-edge bands.

## 3. Text

- Text variants: eyebrow (short label), display (the page headline, once per page), heading (section or card title), lead (introduction), body, caption.
- Headlines under ten words, leads under 30. Real, specific copy; no lorem ipsum, no "Sample".
- Reviews and testimonials hold only real customers' words that the owner gives you. Never write them, not even as examples; leave the section out until the owner has them.

## 4. Buttons, links and icons

- Link with appearance "button" (primary) or "secondary": href is an https address, an Application path such as /cart, #anchor of a Section, mailto: or tel:. At most two buttons together.
- Button variant primary, secondary or outline for buttons that run a workflow.
- Rows: Stack direction "row" with justify start, center, between or equal.
- Icons: chat, phone, mail, calendar, cart, info, book, star, heart, check, shield, truck, clock, map-pin, user, users, gift, tag, sparkles, leaf, coffee, briefcase, graduation-cap, stethoscope, home, camera, music, zap, globe, lock, credit-card, package, award, thumbs-up, smile, sun, utensils, scissors, dumbbell, car, plane, building, wrench, palette, code, chart, bell, search, settings, rocket. badge true gives a tinted circle.

## 5. Images

Photos make the design; follow [files and images](files-and-images.md). Every image has alt text. Hero photos: style height about 380 on desktop and 220 on phones, with radius. Product photos: one shape and background for the whole set. A Card with media "top" whose first child is an Image shows the picture edge to edge.

## 6. Motion

Sections fade in gently as visitors scroll and cards lift on hover. Slides show one child at a time (autoplay with interval 3–15 seconds for a hero, arrows, dots, peek for carousels). Set theme.motion "none" on a still page such as a dashboard. Screenshots always show the finished page without motion.

## 7. The stylesheet

When palette, colours, type and widget props can't express something, add CSS in the theme's css. It applies only inside this Application. Target widgets by their data attributes:

- `[data-kind="Card"]`, `[data-kind="Section"]`, `[data-kind="Image"]`, `[data-kind="Link"]` and other widget types;
- `[data-variant="display"]`, `[data-variant="eyebrow"]` and other Text variants;
- `[data-widget="<widget id>"]` for one widget;
- `#page-section-<anchor>` for a Section with that anchor.

Useful for: shadows and borders on cards, gradient bands, hover effects, letter-spacing, a sticky call to action, a highlight ribbon. Use the theme's variables so colours stay consistent: var(--accent), var(--ink), var(--muted), var(--page), var(--paper), var(--wash), var(--edge), var(--radius). Not allowed: url(), imports, font-face rules and backslashes. Keep it short; the theme and widget props come first. Leave built-in parts alone: no generated class names (`[class*="_..."]`), no rules on the header's cart link and no restyling of Records cards. Those rules override cardStyle, imageRatio and the header and break when Chatigram updates them; applications_check_design reports them as STYLESHEET_INTERNALS.

Example:

```css
[data-kind="Card"] { box-shadow: 0 10px 30px rgb(0 0 0 / 0.08); transition: transform .2s; }
[data-kind="Card"]:hover { transform: translateY(-4px); }
#page-section-phones { background: linear-gradient(180deg, var(--page), var(--wash)); }
```

## 8. Shops and catalogues

Show products with a Records widget (display "cards", cartButton true) on a table whose columns follow these names, and the cards lay themselves out like a shop:

- an IMAGE column (Photo) becomes the picture at the top of the card;
- the first TEXT column (Name) becomes the title, other TEXT columns the description;
- a NUMBER column named Price, Cost, Fee or Amount shows as the price in the shop's currency (from the Application's payments, or Records currency such as "USD", "EUR" or "CAD");
- a BOOLEAN column named In stock or Available shows "Out of stock" and disables Add to cart when false. Set it true for every product on sale; leave it empty or true unless the product really is sold out.

Set details true so a click on a card opens a window with the large photo, every field, the price and Add to cart, and filterColumn (a TEXT column such as Brand or Category) for filter buttons above the cards. If the table has no such column, add one (for example Brand) and fill it for every row; never build filter tabs from several Records blocks or hide cards with the stylesheet. Never add separate detail links or buttons below the list. Match the cards to the brand with cardStyle (standard; elegant, a dark frame with an accent price for luxury goods; minimal, no frame) and imageRatio (landscape; square for watches, jewellery and products on plain backgrounds; portrait for fashion). Leave the Records title empty when the section above names the collection. Keep the Cart page at /cart so the header shows it as a cart button with the item count; prices follow the shop's currency, including a word set for orders.

## 9. Phones

Grids become one column on phones by themselves. Set style → mobile for heights or widths that should change, and keep at most two buttons in a row.

## 10. Quality bar

Check every screenshot against this list before you report:

- **One look:** the theme is set; header, pages, footer and sign-in share colours and type; no default blue links; per-widget colours only for one or two special accents.
- **Header:** business name, at most five menu items, cart button for a shop. No hand-built header.
- **Hero:** one display headline, one short lead, at most two buttons that lead somewhere real, a real photo.
- **Rhythm:** sections alternate plain and tinted backgrounds with generous space; nothing feels cramped.
- **Cards:** same photo shape, short name, one line of description, price with currency; rows are full (4, 6 or 8 items), no single card alone.
- **Footer:** on every page: name and one sentence, main links, contact links, a copyright line.
- **Text:** real copy in the visitors' language, consistent tone, no developer words.
- **Direction:** right-to-left text has direction rtl and the persian typography (or a font that suits it).
- **Phone:** nothing overflows or is cut off, buttons are easy to tap, images keep their proportions.
- **Working parts:** every button leads somewhere, the cart adds items, signed-in pages are protected.

applications_check_design checks much of this list automatically; your eyes on the screenshots check the rest.
