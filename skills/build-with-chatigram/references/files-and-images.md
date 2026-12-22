# Files and images

Every Application has its own Files library for images, PDFs and other documents its pages use: up to 200 MB per Application and 20 MB per file. Accepted: JPG, PNG, GIF, WebP and AVIF images; PDF, Word (.docx), Excel (.xlsx), PowerPoint (.pptx), text, Markdown, CSV and JSON files; MP3, WAV, OGG and M4A audio; MP4 and WebM video. Every file is checked by its content. Programs, scripts, web pages, SVG, macro documents and PDFs with scripts or attached files are refused, so a stored file can be shown or opened but never run. Each file gets a public address: anyone with it can open the file, as with images on a website, so never store private documents there.

## Which place for which file

Chatigram keeps images and files in three places. Pick by what the file is for:

| The file is… | Put it in | How |
| --- | --- | --- |
| A picture or document for the pages: hero photo, story photo, logo, menu PDF | The Application's Files (public) | the user drops it in Files, or applications_file_import, then an Image or file widget (its type is in pages_schema) |
| A video or sound for the pages: a moving hero background, a product clip, a podcast | The Application's Files (public) | stored as pictures are, then a MediaPlayer widget |
| A picture that belongs to one row: a product, a service, a team member, a listing | A Database IMAGE column | database_image_upload, then put the imageId in the row |
| A private document that belongs to one row: a CV, contract, receipt, ID photo | A Database FILE column | database_file_upload, then put the fileId in the row |
| A file a visitor sends from a page | A FileUpload in a form, or a Records form with a FILE column | see "Let visitors send a file with a form" below |

A shop uses the first two: hero and story photos in Files, product photos in the Products table's Photo column.

## Upload images and files

Every Application needs good photos, so never finish without them. Use these ways, in this order:

1. **The user's own photos.** Files attached in this chat can't be passed to Chatigram. Ask the user to open the Files tab of the Application in Chatigram's Studio and drop the photos there. Then find them with applications_files, look at their names and sizes, and use each url on the pages, or pass applicationFile to database_image_upload for product photos.
2. **A public address.** The user's website, or a photo whose licence allows free commercial use: applications_file_import with the https url, or database_image_upload with sourceUrl. Use only addresses you really have; never invent one.
3. **Built-in samples**, when neither is possible yet: use them and say they are placeholders.

Don't wait for photos: build with samples or free-to-use photos, give the Files link once, and swap the photos when they arrive.

Photos on manufacturers' or other shops' websites usually belong to them: don't import them unless their licence allows it or the user says they have the right to use them. For branded products, the user's own photos are the safe choice.

Screenshots from applications_render_preview_v4 and pages_render_preview show the real photos from Files and Database IMAGE columns, so you can check them there.

After an import, give the file a clean name and alt text with applications_file_update (for example "Stoneware mug" instead of photo-1597….jpg).

The same file uploaded twice returns the stored copy. applications_files lists the library with each file's url, type, size, pixel size and alt text, and how much of the 200 MB is used. applications_file_update renames a file or changes its alt text; its url keeps working. applications_file_delete frees the space; pages that still use the file lose it, so check the pages first and confirm the deletion with the user.

## Use them on pages and Master Templates

- Image widget: props {"imageSource": "file", "source": "<the file's url>", "alt": "<description>"}. Section backgrounds take the same image fields, and any widget's or the page's style.backgroundImage takes a file's url too.
- file widget (its type is in pages_schema), to offer a PDF or document: props {"source": "<url>", "label": "Get the menu", "fileName", "contentType", "size", "appearance": "card" | "button" | "link"}. Copy fileName, contentType and size from the file.
- MediaPlayer widget, to play a video or a sound file: props {"source": "<the file's url>", "kind": "video" | "audio", "contentType", "fileName", "poster": "<an image file's url shown before a video plays>", "heading", "description", "appearance": "card" | "full-width" | "background", "controls", "autoplay", "muted", "loop", "height": "small" | "medium" | "large"}. Copy kind, contentType and fileName from the file. "background" makes a video the moving background of a page's top: it fills the width, plays muted in a loop without controls and shows heading and description over it; give it a poster too: visitors see it while the video loads, and preview screenshots show the poster (or a plain "Video" frame), never the moving video. A video that starts by itself always plays muted. YouTubePlayer stays the widget for YouTube links.
- All three work on route Pages and in Master Template regions. Save the draft and preview it; visitors see the change after the next authorized publish.

## Make images look good

Set an Image widget's look with its props and its style, then check it with a preview:

- props.aspect "square", "wide" or "natural"; props → fit "cover" (crop to fill) or "contain" (show the whole image); props.imagePosition "center", "top", "bottom", "left" or "right" for which part stays in view when cropped.
- style.width (20 to 100, percent of the space), style.height (pixels, up to 1200), style.radius (rounded corners, 0 to 64 pixels), style.shadow "soft" or "strong".
- Phones and tablets: style → mobile and style.tablet take their own width and height, for example {"width": 60, "height": 260, "radius": 24, "shadow": "soft", "mobile": {"width": 100, "height": 200}}.
- Leave the height out to keep the image's own proportions. With a height, fit decides between cropping and showing it whole.

Example widget: {"type": "Image", "version": 1, "props": {"imageSource": "file", "source": "<url>", "alt": "Blue mug on a wooden table", "fit": "cover", "imagePosition": "center"}, "style": {"width": 60, "height": 260, "radius": 24, "shadow": "soft"}}. Write alt text that says what the image shows.

## Product photos for a shop

1. Put each photo in Files: the user drops attached images there, or applications_file_import for public addresses. Use applications_files for ids and urls.
2. Store each photo for the products table: database_image_upload with the Database id and applicationFile {applicationId, fileId}.
3. Put the returned imageId in each product's Photo (IMAGE) column with update_record, or several at once with create_records_batch for new products.
4. Show the products with a Records widget that includes the Photo column, or design your own product cards: a Repeater bound to the Products table with the Photo (IMAGE) column mapped to the role "source", and inside it a Card with an Image widget whose imageSource is "record" plus Text widgets for the name and price. Each card shows its own row's photo. Check the page with a preview.

## Images in a Database

A Database IMAGE column holds an image id. Add the column with add_schema_columns (columnType IMAGE). Call database_image_upload with the databaseId and exactly one source: sourceUrl (a public https image) or applicationFile ({applicationId, fileId} of an image already in Files). It returns imageId; put that id as the column's value with create_record, create_records_batch or update_record. JPG, PNG, GIF or WebP up to 5 MB. Records widgets show IMAGE columns as pictures, for example product photos in a shop.

database_image_upload and record changes need the database:write permission. If Claude asks the user to approve more Chatigram access, retry the same call afterwards.


## Private files in a Database (FILE columns)

Files in the Files library are public. For private documents, such as CVs, contracts, ID photos or receipts, use a Database FILE column. A FILE cell's file can only be opened by people who may read that row and column: organization admins in Chatigram, and in an Application whoever the table's data rule lets read the row and see the column (for example only the row's owner, or a reviewer role). Nobody else can open it, even with its address.

- Add the column with add_schema_columns and columnType FILE.
- Put a file in a row: database_file_upload with the databaseId and exactly one source (sourceUrl or applicationFile). Files is public, so for a private document let the user add it to the row in Chatigram instead. It returns fileId; set it as the FILE column's value with create_record, create_records_batch or update_record.
- Records widgets show FILE cells as file links. When the data rule lets a visitor add or change rows and set that column, the Records form offers a file picker for it.
- Accepted: images, PDF, Word, Excel, PowerPoint, text, Markdown, CSV, JSON, audio and video up to 10 MB; programs, scripts and files with macros are refused. Each organization has 1 GB for these files.

## Let visitors send a file with a form

Put a FileUpload widget inside a Form whose form.submit runs a workflow (props {"label": "Your CV", "field": "cv", "required": true}). The visitor's file is checked and kept privately; the workflow receives its fileId as that field's value, for example fields → cv. To keep it, add a Database node in that workflow that writes the value into a FILE column; the table's rules then decide who may open it. A file no row keeps is removed after a week.

For an Application whose visitors sign in, a Records widget with allowCreate and a FILE column is the simplest way: the visitor fills the form, attaches the file and the row is saved at once, with no workflow.

## The logo

Every Application should have a logo. Until the user has one, the header shows the business name in the theme's font. Offer the logo once, in your report.

1. The user drops the logo in the Application's Files (the Files tab of the Application in Chatigram's Studio; JPG, PNG or WebP, square works best), or gives a public address for applications_file_import. Read its url with applications_files.
2. applications_settings_update with iconUrl set to that url: the built-in header shows it beside the business name, and it becomes the icon of the app on a phone's home screen.
3. applications_identity_configure with logoUrl set to the same url: the sign-in and sign-up pages show it.
