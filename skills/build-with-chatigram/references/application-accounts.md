# Application accounts, access and settings

Applications can be real business software: an online shop, a clinic booking system or an HR portal with its own users, roles and per-user data. Visitor sign-in, sign-up, password recovery, social sign-in and sessions are provided by AuthBind, the identity service that secures Chatigram Application accounts. Application users are separate from the members of the Chatigram organization: an Application user signs in to that Application only and never gains access to the organization's workspace.

Use the applications:read, applications:write and applications:publish scopes already granted to the connection. Resolve the organization and the Application first. Each change applies only to the selected Application.

## Start from a template

applications_templates lists the ready templates with their category, tags, pages, roles and tables: websites, bookings, shops, member areas and business-management workspaces (invoices and expenses, inventory, sales pipeline, projects, office requests, client portal). When one fits what the user asks for, applications_create_draft_from_template_v2 with its key creates an unpublished draft Application from it, with its own pages, tables, roles and data rules. Reuse the same requestId after an uncertain result so a second copy is not created. Then carry on yourself with [build an Application](build-an-application.md): the look, real copy, photos and products, sign-in, payments, emails and previews. Give staff their roles when the user names them, and publish with the suggested audiences only after the user authorizes publishing. The online shop also has a cart and checkout; see [payments](payments.md).

## Turn on sign-in

applications_identity_read shows whether the Application's AuthBind sign-in is set up and its status. applications_identity_configure saves the sign-in settings: the independent or shared user model, the sign-in page logo (logoUrl) and the social sign-in buttons (socialProviders). It is revisioned and safe to retry. applications_identity_enable and applications_identity_disable turn sign-in on or off; disabling removes the visitors' signed-in access. applications_identity_social_providers lists the social sign-in buttons AuthBind offers, in its order (today Google, Microsoft, LinkedIn, Facebook and GitHub), whether each is on and whether AuthBind can offer it yet; available false means coming soon, and such a button can't be turned on. Its provider names are the valid values for socialProviders. Describe linking accurately: a new email creates a new user, and an existing account with the same email is linked (at once for Google and LinkedIn, after an email confirmation for Microsoft, Facebook and GitHub, never when that account's email was never confirmed).

applications_identity_reconcile, applications_identity_retry, applications_identity_rollback and applications_identity_fail handle recovery after a failed or drifted activation. applications_identity_pools and applications_identity_pool_create manage shared user pools. applications_identity_secret_rotate replaces the server-side client secret; the secret is never returned. Use these only when the user's task needs them.

## Users, roles and sessions

applications_identity_members lists Application users, each with connected accounts. applications_identity_connected_accounts shows which social accounts and whether a password one user has. applications_identity_invite invites a user by email with a stable requestId; inviting sends an email, so confirm the recipient first. applications_identity_member_status, applications_identity_member_recovery, applications_identity_sessions, applications_identity_session_revoke and applications_identity_sessions_revoke manage a user's status, recovery and signed-in devices. Signing someone out or blocking them affects a real person: act only on the user's explicit request for that person.

applications_roles lists roles. applications_role_save adds or renames one (a name such as Shop manager becomes role:shop-manager); applications_role_delete removes one. applications_member_roles_change gives or takes roles from one user and keeps their other permissions; taking a role away signs that user out so they sign in again with less access. applications_identity_grant_upsert replaces every Application permission of a user, so read the user first and keep what should stay; prefer applications_member_roles_change when only roles change. applications_identity_memberships, applications_identity_membership_upsert and applications_identity_grant_revoke cover the remaining membership operations.

Credentials stay with AuthBind. Never ask for, set or reveal a user's password, one-time code or token in chat; password and recovery steps happen on the AuthBind-hosted pages.

## Who sees what

applications_access_overview shows roles, every route with its live audience and roles, every block with its widget id and access, Records blocks and the data rules. Read it before changing access and to answer "who can see this".

Route audiences are reviewed at publish time. applications_block_access_set shows one block, or one column of a Records block, only to some visitors, or to everyone again. Hidden blocks and columns never reach the visitor's browser. It saves the Page or Master Template draft; visitors see the change after the next authorized publish.

applications_data_tables lists the organization's tables and columns. applications_data_rules lists which tables the Application's pages may show. applications_data_rule_save shares one table: readScope OWN (each signed-in visitor sees only their own rows), MEMBERS (signed-in visitors see every row) or PUBLIC (anyone sees every row); memberCreate, memberUpdate and memberDelete let visitors add rows and change or delete their own; editableColumns limits what visitors set; managerRoles see and change every row; columnRules show a column only to some visitors. Show the rows with a Records widget whose props → tableId is that table. applications_data_rule_delete stops sharing a table. Choose PUBLIC only when the user intends every visitor on the internet to read those rows.

applications_record_owners lists rows of a shared table with their owner. Rows added on Application pages belong to the visitor who added them; rows added in Studio, by API or by a workflow have no owner until applications_record_owner_set gives one (for example a task for an employee or a booking taken by phone) or clears it.

## Workflows in Applications

Page events in a published Application can run the bound workflows. Their trigger data carries the Application's properties, and database triggers on shared tables give the row owner as trigger → owner → email and trigger → owner → name, so a workflow can email the visitor who added or owns a row. A DATABASE_DATE_REACHED trigger runs once per row at a date column's moment plus an offset, for example a reminder a day before an appointment; confirm the timezone. The APPLICATION_PROPERTIES node reads an Application's properties in any workflow. Discover the exact contracts with list_node_types before configuring them.

## Settings, images and custom domains

applications_settings reads description, icon, adding to a phone's home screen, search and sharing, analytics IDs and properties; applications_settings_update changes them with expectedRevision. Settings apply to the live Application at once, without Publish, so confirm changes that are visible to visitors. Analytics takes IDs only. Properties are public key/value text: pages can show the word property, a dot and the key inside double braces and workflows receive them; never store secrets there. iconUrl, seo → shareImageUrl and the sign-in logoUrl take the url of an image in the Application's Files. Images and documents on pages come from Files too; see [files and images](files-and-images.md).

For a single Page that is not part of an Application, pages_domain_status and pages_change_domain do the same.

applications_domain_status returns a custom domain's DNS records and progress; applications_change_domain attaches, verifies, activates or detaches a domain after explicit approval. When automatic is true, attaching is the only step: tell the user the TXT and CNAME (or A) records to add at their DNS provider. Chatigram then verifies, gets the HTTPS certificate and renews by itself, usually within minutes and sometimes a few hours. Call status again to follow progress.

applications_page_usage lists where a Page is used across Application drafts and live routes; check it before changing or removing a shared Page.
