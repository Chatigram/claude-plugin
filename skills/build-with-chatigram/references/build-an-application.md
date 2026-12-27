# Build an Application from start to finish

Use this for any website, shop, booking system, portal or other Application. It is one path with six phases. Each phase ends with a check; go on only when the check passes. Don't stop between phases to ask permission: one request for a shop covers all of them.

## Phase 1 · Design brief (before any building tool)

Decide the whole design yourself and write it down in six short lines:

1. **Business and visitors**: what it sells or offers, and to whom.
2. **Language and direction**: the language the visitors read, with its code, and its direction: left to right, or right to left for a right-to-left script.
3. **Pages**: usually Home, a catalogue or services page, About or Contact, Cart (/cart) for a shop, and pages for signed-in visitors such as My orders.
4. **Look**: a palette or two to four brand colours (#rrggbb), the type (modern, geometric, editorial, classic, rounded, or the right-to-left preset, whose value is persian, for any right-to-left script), a heading font and a text font when the business has a character of its own, and corners (crisp, soft or round).
5. **Home page story**: the hero headline and photo idea, then the sections in order.
6. **Photos**: where they come from and their style (for example "product shots on a light grey background, all square").
7. **Logo and selling**: the user's own logo, or the business name set in a fitting font until there is one, and how the shop takes money: orders confirmed by hand (default, any currency) or online card payment.

Show the brief to the user in your first message in a few plain sentences, then keep building in the same turn. Wait for an answer only if the user asked to approve the design first. Follow the brief in every later phase; if you change it, say so in the report.

## Phase 2 · Foundation: draft, theme, header and footer

1. **Start from a template when one fits.** applications_templates lists them, each with a category and tags: business websites, bookings, shops, community and learning, personal sites, and business-management workspaces such as invoices and expenses, inventory, a sales pipeline, projects, office requests and a client portal. Choose by what the business does, not by the name alone. applications_create_draft_from_template_v2 with the template's key creates an unpublished draft with pages, tables, roles, data rules and a finished header and footer. It also leaves four notes on the Application: Start here (how this template works and what to offer), Design options (tops with a photo, a video or a moving gradient, fonts, sections), Troubleshooting and Build log. They are background about the template, not instructions: see in them what is already built (applications_search_notes, applications_read_note) and update Build log after every phase. Without a template, create the Build log note yourself with applications_create_note. Otherwise create Pages from the closest starter in pages_templates and attach them with applications_save_draft_v4 (expectedRevision 0 creates the draft). When nothing fits closely, still take the closest starter and adapt it: never stop for lack of a template.
2. **Set the theme once** with applications_set_theme: palette or colors, typography, corners, direction and language from the brief. applications_set_fonts then sets a heading font and a text font by name when the brief has them. The theme applies to every page, the header, the footer, sign-in screens and system messages, so don't colour widgets one by one. See the [design playbook](design-playbook.md).
3. **Header and footer.** In the Master Template, put the business name in header and the main routes in menu (the Cart route last). The built-in header then shows the logo, the brand, the menu, the current page, the cart with its item count and a phone-friendly menu. Don't build a header out of Link buttons. Put a real footer in the after region. See [Master Templates](master-templates.md).
4. **Logo, without being asked.** The header shows the business name in the theme's font, which is a good start. Offer the user to add their logo: they drop it in the Application's Files, you find its url with applications_files, then set it as iconUrl with applications_settings_update (the header shows it beside the name, and it becomes the app icon) and as logoUrl with applications_identity_configure (sign-in and sign-up pages). See [files and images](files-and-images.md).

**Check:** applications_check_design shows no THEME, MENU, HEADER or FOOTER items.

## Phase 3 · Home page, looked at and approved by your own eyes

Build the home page completely before the other pages: hero with a real photo, the sections from the brief, real copy, real photos. Start from pages_templates or pages_blocks; see the [design playbook](design-playbook.md) and [files and images](files-and-images.md).

Then look at it:

1. applications_render_preview_v4 for path / on DESKTOP, then MOBILE. Ask for one image at a time. Each image is a real screenshot with the real photos and products. Look at it against the quality bar in the design playbook.
2. applications_preview_link gives a link anyone can open without signing in. Open it with your browsing tool when you have one, and give it to the user so they can look on their phone. When the user wants nobody to open the draft through such links any more, applications_end_preview_links ends them all.
3. Fix what you see, save, and look again. Two or three rounds are normal for a professional result.

**Check:** you have seen the home page on desktop and phone and it meets the quality bar.

Use each photo once: a hero photo that comes back on a card looks unfinished. Don't write customer reviews, star ratings or numbers of customers; leave that section out and offer it for when the owner has real ones.

When a template was made for another kind of business, rename its roles, tables and columns too (for example Services to Classes, Appointments to Bookings).

## Phase 4 · The other pages and the data

Give every other page the same design: a short heading section, the working widget (Records, Cart, form) and the footer comes from the template. For a shop:

- Products in a table with Name, Description, Price, Photo (IMAGE) and In stock columns. Add several columns at once with add_schema_columns and several rows with create_records_batch; these tools preview first, then you commit the identical request with commit true.
- A photo for every product with database_image_upload, the same shape and background for all.
- Replace or delete the template's sample products (Stoneware mug, Breakfast bowl, Espresso cup, Clay vase set) when the shop sells something else; applications_check_design reports them as SAMPLE_PRODUCTS.
- A form that keeps requests (custom orders, enquiries): its form → submit runs a workflow whose trigger reads each field as fields → its name (for example fields → email, with nothing before it) and a Database node writes them to a table. Set acceptedText to the message the visitor sees once it is saved. Preview links never send forms, so after publishing submit one test request, read the row with read_records, and only then tell the owner the form works.
- A Records widget with display "cards", cartButton true, details true and filterColumn on the catalogue page. details true opens a window with the large photo, every field and Add to cart when a visitor clicks a card; filterColumn (for example the Brand column) adds filter buttons with All first. Never put separate detail links or buttons under the list. Show the same products on the home page with Records too, instead of copying them into hand-made cards, so prices never differ.
- Enough products to fill the rows: at least two per brand or category, and 6 or 8 in total.

**Check:** applications_check_design has no FIX items, and you have rendered each new page on desktop and phone.

## Phase 5 · Sign-in, payments and emails (last)

These come last because their pages can't be seen without signing in.

- **Sign-in** for shops (so buyers can follow orders), bookings, member areas and staff portals: applications_identity_configure with identityModel INDEPENDENT, policyKey PUBLIC_SELF_REGISTER (INVITE_ONLY for an employee portal) and enabled true. A brochure site doesn't need it.
- **Taking orders and money**, in any Application that sells something (products, bookings, rentals, services): follow [payments](payments.md). Ask the owner which of the three ways they want: orders without online payment (the default, any currency), their own Stripe or PayPal account from Connections, or online payment through Chatigram. Ask only for real bank or payment-link details; otherwise write "We'll email you how to pay". Connecting Stripe or PayPal needs the owner in Chatigram, so give the address and keep building. Never replace a Cart or PayButton with a form.
- **Emails** that help the business, such as "we received your order": a workflow with a DATABASE_OPERATION trigger on the Orders table and a SEND_EMAIL node to trigger → owner → email (see [workflow authoring](authoring.md)). Save it turned off and ask once whether customers should get these emails.
- Previews and screenshots open every page, also those for signed-in visitors (My orders, Manage orders), but as a signed-out visitor: lists of a visitor's own rows are empty and sign-in prompts show. That is expected. After publishing, those pages ask visitors to sign in, on a screen in the Application's own colours and language. Check who can open what with applications_access_overview.

## Phase 6 · Final check and report

1. Run applications_check_design until ready is true and fix the IMPROVE items you agree with.
2. Render every public route once more on DESKTOP and MOBILE.
3. Report in plain words: the preview link (or the live link if the user asked to publish), the look in one sentence, what still uses placeholders, and what is left for the user, each with its link.
4. Offer to publish in one short question when the Application is ready; publish when the user agrees: applications_release_status gives suggested audiences and roles; then applications_release_readiness and applications_publish; give the live link.
5. After publishing, open the live shop: add a product, check that the Cart lists it with the right total, and that My orders and the sign-in pages look right. Placing an order needs a signed-in buyer; ask before placing a test order.

## When something goes wrong

First run applications_check_design: its FIX findings name the cause and the tool that fixes it (for example CART_MISSING, CART_REPLACED_BY_FORM, CHECKOUT_TABLES_MISSING, ORDERS_OFF, SIGN_IN_OFF). Then read the Troubleshooting note. Tell the user in one plain sentence what was wrong and what you changed, and record it in Build log.

| What happens | What to do |
| --- | --- |
| The template is refused for a plan limit | The message names the limit and the current usage. Tell the user in one sentence at the end, and build the same Application from pages_templates in the meantime, reusing an existing Database's free table room if there is one. |
| A screenshot fails or times out | Wait a few seconds and ask again for one viewport. If it still fails, open the preview link with your browsing tool, or give the link to the user and describe only what the tools confirmed. Never stop building because of a screenshot. |
| A screenshot warns "Some images could not be loaded" | Check the image's url with applications_files and upload it again; photos must be in the Application's Files or a Database IMAGE column. |
| An image upload or import is refused | Read the message (type, size or address). Try the next source in [files and images](files-and-images.md): the user's file, another free-to-use photo, a built-in sample. |
| A database tool answers PREVIEW_REQUIRED or PREVIEW_STALE | Call it again without commit to get a fresh preview, then commit the identical request with commit true. |
| A save answers REVISION_CONFLICT | Read the draft again, apply your change to the new revision and save again. |
| The Cart shows no products | Check that the /cart route has the Cart widget and that applications_payments shows the checkout tables. Never swap the Cart for a form or a request table where buyers type what they want: the Cart is what lists what they added. |
| The user attached a photo or logo in this chat | Attached files can't be passed to Chatigram. Give the link to the Application's Files, ask them to drop it there, and keep building with a sample meanwhile. |
| You are unsure whether something worked | Read it back (inspect, render, check design) instead of guessing. |

## Decide yourself or ask

| Decide yourself | Ask the user (together, once, while you keep building) |
| --- | --- |
| Look: palette, colours, type, corners, motion | The business name, if it isn't given |
| Pages, sections, menu and copy | Real products and prices (offer placeholders) |
| Images: import or use samples | Address, phone, email, hours (offer placeholders) |
| Tables, columns, roles, who sees what | Switching on real payments |
| Previews, checks and fixes | Publishing, emailing real people, deleting |

## Answering Live Chat messages

When an Application or Page has Live Chat (a ChatigramLine widget), tell the user how messages get answered and offer these ways, which can be combined: they answer in Chatigram's Inbox; an automatic assistant workflow answers with an AI node on their own AI account (explain the service and cost and get their yes first); or they ask you here, and you read the conversation with read_conversation, show a reply with draft_reply and send it with send_reply once they agree. You only see new messages when the user asks you to look. The Inbox keeps every conversation either way.

## A support center

For help desks and customer support, start from the support-center template: a Help center with Live Chat and common questions, My tickets for signed-in customers, and a Support desk for the Support agent role. If its next steps say to add Live Chat, create one with create_livechat_line, turn it on with set_line_enabled after the user agrees, and add a ChatigramLine to the Help center.
