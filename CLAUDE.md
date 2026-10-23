@AGENTS.md

Rules in `.claude/rules/` load automatically when you read or edit matching files; check the table in AGENTS.md before starting work in a new area.

## SoS Customizations (Preserve on Merge)

The `SoSChangesV2` branch maintains specific custom behaviors that must be preserved during upstream merges or refactors:

1. **Ticket Quantity Defaults:**
   - On the product selection / checkout page (`SelectProducts`), ticket quantities must default to `product.min_per_order ?? 1` (defaulting to 1 for active non-addon tickets), unless `min_per_order` is explicitly set to 0.
   - Users must always be able to decrement quantities down to 0 via the minus button.
   - Addon-only products, unavailable tickets, and seated tickets must remain at 0 by default.

2. **Terms & Conditions:**
   - Mandatory T&C acceptance checkbox must be retained on the checkout / order summary page.

3. **Custom Admin Routes:**
   - Routes mounted under `/sos-admin` must remain accessible to administrators.

4. **Discarded Features:**
   - Read-Only User Role and Check-In List Password Protection have been intentionally discarded and should not be reintroduced.

5. **Disabled Attendee Ticket Emails on Registration:**
   - Order registration sends only the order confirmation email (`OrderSummary`). Attendee ticket emails (`AttendeeTicketMail`) are disabled on registration / checkout completion.

6. **Invite Only Events (`is_invite_only`):**
   - Configurable per-event setting in homepage and checkout settings (`is_invite_only`).
   - When enabled, the final order completion page (`OrderSummaryAndProducts`) hides the tickets list, ticket view/print buttons, and "Print All Tickets" button.
   - Header actions (such as the share button) in `Checkout` are hidden on order completion / offline payment.
   - Replaces the confirmation notice with: `Please note: Event entry by invitation card. A team member will contact you shortly with your invitation card.`
