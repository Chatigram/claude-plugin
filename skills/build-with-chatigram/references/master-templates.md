# Master Templates: the shared header, menu and footer

An Application is a list of routes (a path such as /, /catalog or /cart, each showing one Page) plus Master Templates that wrap every route with the same header, menu and footer. Read the draft with applications_inspect_draft_v4 and save it with applications_save_draft_v4 using the latest revision and a new requestId (reuse the same requestId only to retry an uncertain save).

## Header and menu

- **header**: the business name. It shows as the brand at the start of the header and links to the home page.
- **menu**: the route ids, in order, that appear as menu items. Put the Cart route (path /cart) last: it shows as a cart button with the item count. Pages only some visitors can open (My orders, Manage orders) stay in the menu: the published Application hides each item from visitors its route's audience or roles exclude (set when publishing, as routeRoles). The draft preview and preview links show every item, so check role-only items on the published Application. Don't add separate header links for role pages.
- The built-in header highlights the current page, stays at the top while scrolling and wraps into a scrollable row on phones. It takes its colours from the theme (colors header, headerText, accent).
- Don't rebuild a header out of Link buttons in a region: it loses the current page, the cart count and the phone layout.

## Regions

- **before**: widgets above the page, inside the header bar (for example the Authentication widget for sign-in and the visitor's account).
- **after**: the footer. Build it from a full-width Section (fullBleed true) with the business name and one sentence, the main links, contact links (mailto:, tel:) and a copyright line.
- **composition** left and right: optional sidebars for portals and dashboards, with tablet and mobile arrangements (SIDE, ABOVE, BELOW, HIDDEN). menuRegion moves the menu into a sidebar.
- A layout saved for the first time without composition gets the header with the brand, the menu and the cart by itself. One stored without it keeps its plain header until you save composition {"left":[],"right":[],"menuRegion":"before"}.
- Region widgets are ordinary Page widgets with unique ids; applications_master_catalog lists what regions accept and offers starters (blank, sidebar, top bar). applications_master_starter prepares an editable copy without saving.

## Routes

- applications_route_pages_v4 finds Pages you can attach. Each route keeps its id, Page and path when you edit.
- layoutMode INHERIT uses the default template (defaultLayoutId), SELECT with layoutId picks another, BARE shows the Page alone. mobileLayoutId optionally gives phones their own template.

## Looking at the result

- applications_render_preview_v4 returns a real screenshot of a route, with the template, photos and data, for DESKTOP, TABLET or MOBILE.
- applications_preview_link gives a link to the whole unpublished draft that opens without signing in.
- applications_preview_draft_v4 returns the resolved structure as data (which template applies, the widgets of each region) when you need to check structure rather than looks.

The theme isn't part of a save: set it with applications_set_theme (see the [design playbook](design-playbook.md)). Visitors see draft changes only after the next publish the user asks for.

## Release and short links

applications_release_status, applications_release_history and applications_release_readiness show the saved draft, the live release and the readiness digest. After the user asks, use applications_publish, applications_unpublish (keeps the draft) or applications_rollback (restores an earlier release), then read the status again for the live link. applications_create_short_link makes a short link to a published Application; applications_inspect_short_link reads it and disable_short_link turns it off.
