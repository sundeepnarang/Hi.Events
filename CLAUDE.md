@AGENTS.md

Rules in `.claude/rules/` load automatically when you read or edit matching files; check the table in AGENTS.md before starting work in a new area.

## SoS Customizations (Preserve on Merge)

The `SoSChangesV2` branch maintains specific custom behaviors that must be preserved during upstream merges or refactors:

1. **Ticket Quantity Defaults:**
   - On the product selection / checkout page (`SelectProducts`), ticket quantities must default to `product.min_per_order ?? 1` (defaulting to 1 for active non-addon tickets), unless `min_per_order` is explicitly set to 0.
   - Users must always be able to decrement quantities down to 0 via the minus button (`NumberSelector` min={0}).
   - Addon-only products, unavailable tickets, and seated tickets must remain at 0 by default.

2. **Promo Code Row:**
   - In `SelectProducts`, the promo code row is hidden by default (`style={{display: 'none'}}`).

3. **Terms & Conditions and Data Collection Disclaimer:**
   - Mandatory T&C acceptance checkbox and consent spoiler must be retained on the checkout / order summary page.
   - Event and organizer settings for `show_data_collection_disclaimer` and localized disclaimer text.

4. **Custom Admin Routes & CLI Commands:**
   - Routes mounted under `/sos-admin` guarded by `CheckTokenAndIp` middleware (`API_ACCESS_TOKEN` and allowed IP verification with user impersonation support) must remain accessible.
   - CLI commands (`account:create`, `user:list`, `user:set-password`) must be preserved.

5. **Role Hierarchy & Upstream Viewer Role:**
   - The legacy custom `READONLY` role has been intentionally discarded.
   - Always prefer upstream's official `VIEWER` role and the granular permission matrix (`Permission::cases()`, `VIEW_FINANCIALS`, `ISSUE_REFUNDS`, `EDIT`, etc.). Do not reintroduce `Role::READONLY`.

6. **Disabled Attendee Ticket Emails on Registration:**
   - Order registration sends only the order confirmation/invoice email (`OrderSummary`).
   - Individual attendee ticket emails (`AttendeeTicketMail`) are intentionally disabled on registration / checkout completion in `SendOrderDetailsService`.

7. **Invite Only Events (`is_invite_only`):**
   - Configurable per-event setting in homepage and checkout settings (`is_invite_only`).
   - Backed by database migration, `EventSetting` model cast, DTOs, handlers, and resources.
   - When enabled, the final order completion page (`OrderSummaryAndProducts`) hides the tickets list, ticket view/print buttons, and "Print All Tickets" button.
   - Header actions (such as the share button) in `Checkout` are hidden on order completion / offline payment.
   - Replaces the confirmation notice with: `Please note: Event entry by invitation card. A team member will contact you shortly with your invitation card.`

8. **Tracking & Analytics (Meta Pixel, Google Ads, GA4, TikTok):**
   - Per-event tracking pixel settings in event settings (`TrackingPixelSettings` component and `tracking_pixels` database column).
   - In `facebookPixel.ts`, fires `fbq('track', 'CompleteRegistration')` on order completion.
   - In `analytics.ts` and `config.ts`, exports and tracks Google Ads conversion IDs and labels (`VITE_GOOGLE_ADS_CONVERSION_ID`, `VITE_GOOGLE_ADS_CONVERSION_LABELS`).

9. **Docker & All-in-One Configuration:**
   - In `Dockerfile.all-in-one` line 27: Always run `apk update && apk upgrade --no-cache` before `apk add ...` to patch Alpine system libraries against OS-level CVEs.
   - In `docker-compose.yml`: Retain the custom `sos-events-db` connection URL with `${POSTGRES_PASSWORD}`, `FILESYSTEM_DRIVER=local`, and pass all tracking/disclaimer environment variables into the container and `supervisord.conf`.
   - Database utilities in `scripts/backup-postgres.sh` and `scripts/restore-postgres.sh`.

10. **Translation Merges:**
    - When merging upstream `.po` catalogs, never drop SoS-specific message strings (e.g., invitation card notices, custom consent text).
    - Always recompile catalogs with Lingui (`yarn messages:compile`) after resolving merge conflicts.

11. **In-Iframe Widget Checkout (widgetMode='normal'):**
    - In `ProductWidget/index.tsx`, `SelectProducts` must use `widgetMode={isPreview ? 'preview' : (config.checkout === 'new-tab' ? 'embedded' : 'normal')}`.
    - In `SelectProducts/index.tsx`, when `props.widgetMode === 'embedded'` but `props.checkoutMode !== 'new-tab'` and `!getEmbedParentUrl()`, it must navigate within the iframe rather than attempting `window.open` and showing the premature "You are now registered!" overlay.
    - This ensures ticket widgets embedded in iframe popups (such as on `sos.org`) navigate to checkout within the same iframe, preventing mobile browser popup blockers and eliminating misleading registration confirmation messages.

12. **Attendee Broadcast Email Header & HTML Indentation Strip:**
    - In `backend/resources/views/emails/event/message.blade.php`, the disclaimer header (`This message is from :organizer, not from :platform.`) is commented out using Blade comment syntax `{{-- ... --}}` while preserving `$organizerName`, ensuring the disclaimer is omitted from attendee emails without drifting unnecessarily from upstream.
    - Strips leading line whitespace from `$messageData->message` via `preg_replace('/^[ \t]+/m', '', $messageData->message)` so CommonMark Markdown parsing in `<x-mail::message>` never misinterprets indented HTML markup as `<pre><code>` code blocks.

13. **Liquid Token Personalization in Attendee Messages:**
    - In `backend/app/Services/Domain/Mail/SendEventEmailMessagesService.php`, evaluates Liquid template variables (`attendee.first_name`, `attendee.last_name`, `attendee.name`, `attendee.email`, `event.title`) per recipient dynamically via `LiquidTemplateRenderer` before dispatching `SendEventEmailJob`.
