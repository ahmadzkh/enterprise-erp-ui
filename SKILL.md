---
name: enterprise-erp-ui
description: UI/UX and frontend engineering standard for enterprise business applications, ERP systems, operational dashboards, financial tools, data tables, transaction forms, admin panels, and back-office workflows. Use when designing, scaffolding, auditing, or refactoring operational business software to prevent AI-slop, microscopic typography, and decorative clutter.
license: MIT
---

# Enterprise ERP & Business Application UI/UX Standard

This skill defines the engineering and design standard for operational business software, enterprise ERPs, financial applications, administrative back-offices, and data-dense dashboards. It prohibits consumer-marketing slop from polluting high-frequency operational tools.

---

## 1. Scope, Boundaries, and Precedence

1. **Applicability:**
   - Applies to: Financial management, accounting, inventory, purchasing, sales, HR, manufacturing, CRM, operational dashboards, data-heavy CRUD, transaction workflows, and internal admin panels.
   - Strictly NOT for: Public consumer marketing websites, promotional landing pages, or product teasers.
2. **Hierarchy of Authority:**
   - Level 1: Explicit user instruction.
   - Level 2: Existing repository conventions (`DESIGN.md`, established Tailwind color tokens, typography, and installed component libraries). Never introduce conflicting styling or uninstalled libraries.
   - Level 3: This standard (fills gaps and enforces baseline quality).
3. **Zero-Regression Preservation:**
   - Before editing or creating UI code, inspect neighboring components in the repository. Replicate existing padding, color variables, borders, and font classes accurately instead of inventing competing visual patterns.

---

## 2. Core Philosophy: The Professional Operator

- **Primary User:** Daily operators navigating repetitive, high-stakes workflows for hours at a time. Optimize exclusively for speed, legibility, accuracy, and error prevention, never for superficial first impressions or flashy screenshots.
- **Dense but Not Crowded:** Reduce visual noise through clear hierarchy and intentional whitespace, NEVER by shrinking typography to microscopic sizes.
- **Unquestioned Data Accuracy:** Every number, date, and currency must be traceable, contextualized, and formatted strictly according to project locale.
- **Forgiving Architecture:** Prevent accidental destructive actions, provide dirty-state warnings, offer undo flows, and confirm irreversible actions with object-specific modals.
- **Rule of Utility:** Every element on screen must serve an operational purpose. If removing an element causes no functional loss, remove it.

---

## 3. The 8 Cardinal Anti-Slop Bans (Zero-Tolerance)

1. **Ban on Marketing Jargon & Filler Copy:** Eliminate welcome greetings (*"Welcome to..."*), promotional fluff (*"Manage your business effortlessly..."*), and generic cliches (*seamless*, *revolutionary*, *cutting-edge*). Page titles should be strictly 1-3 words: `[Verb] + [Object]` or `[Entity Name]`. Omit subtitles unless conveying a critical validation warning or state summary.
2. **Ban on Microscopic Typography (`text-xs` Abuse):** Standard UI, table cells, and form labels must be at least 14px (`text-sm` / `0.875rem`). Secondary metadata must be at least 13px. Text below 13px is strictly prohibited. Reserve `text-xs` solely for single-word status badges or secondary timestamps.
3. **Ban on Decorative Clutter & Nested Cards:** Do not wrap every statistic, paragraph, form section, or table into isolated cards. Never nest cards inside cards. Avoid decorative icons beside headings, ambient glow shadows, purple-blue marketing gradients, and glassmorphism.
4. **Ban on Raw Emojis:** Strictly forbid decorative emojis (such as rocket, bulb, fire, sparkles, or chart icons) inside operational software interfaces.
5. **Ban on Fake Metrics & Pseudo-Realtime:** Prohibit arbitrary growth badges (`"+12%"`) or pulsing green status dots without verified live telemetry or WebSocket streams.
6. **Ban on Multiline Desktop Headers:** Page title H1, breadcrumb, search bar, and primary action button must align cleanly within a single horizontal bar (`h-14` or `h-16`) without wrapping onto two lines on desktop viewports.
7. **Ban on Lazy Action Labels:** Buttons must state `[Verb] + [Object]` (e.g., *"Save Invoice"*, *"Approve Payment"*). Banned labels: *"OK"*, *"Submit"*, *"Click Here"*.
8. **Ban on Fabricated Data:** Never invent approval records, audit trails, user names, or metrics in production code. Test fixtures must be explicitly isolated as test data.

---

## 4. Application Shell and Navigation

- **Sidebar Navigation:** Fixed left sidebar (width 240-280px; collapsed 56-64px). Group items by business module with at most 2 hierarchy levels. Highlight the active route clearly.
- **Topbar:** Height 48-56px. Houses global search (`Cmd/Ctrl+K`), entity/branch selector (for multi-tenant systems), notifications, and user profile menu.
- **Action Area:** Top-right of the page container. At most ONE primary action button; place secondary actions in an overflow dropdown or outlined buttons.
- **Viewport Structure:** Use `h-dvh flex flex-col overflow-hidden` (avoid `h-screen`). Standardize content padding to `p-4 sm:p-6`.

---

## 5. Typography, Color, and Target Standards

- **Type Scale:**
  - Headings: H1 (24-32px), H2 (20-24px), H3 (16-18px).
  - Body, table data, form labels: 14-16px.
  - Secondary metadata: 13-14px.
  - Line-height: 1.4-1.5 for dense data; 1.5-1.65 for multi-line copy.
  - Numbers: Mandatory `font-mono tabular-nums` or `font-variant-numeric: tabular-nums`.
- **Contrast (WCAG 2.2 AA):**
  - Normal text: Minimum contrast ratio 4.5:1 against background.
  - Large text and active UI component borders: Minimum 3:1.
  - Status states must NEVER rely on color alone; always pair color with clear text or a distinctive icon.
- **Touch & Click Targets:**
  - Desktop: Minimum 32px height for buttons (icon-only 32x32px with hit-slop expansion).
  - Touch/Mobile: Minimum 44x44px interactive bounding box.
- **Density Modes:**
  - Default: Table row height 40-48px.
  - Compact: Table row height 32-36px (action targets maintained >=24px).
  - Relaxed: Table row height 52-56px.

---

## 6. Enterprise Data Tables (First-Class Citizen)

- **Alignment:** Text columns left-aligned. Quantitative numbers, currencies, and quantities strictly **RIGHT-ALIGNED** with uniform decimal precision. Avoid center alignment.
- **Headers & Footers:** Sticky header on vertical scroll; primary record identifier column sticky on horizontal scroll. Render totals and subtotals in a sticky footer when applicable.
- **Standard Controls:** Deterministic sorting (single or multi-column), column visibility/reordering toggles, active filter chips with individual removal, and a global `"Reset Filters"` action.
- **Pagination:** Server-side pagination (25/50/100 rows per page); virtualize client datasets exceeding 500 rows.
- **Row Actions:** Consolidate row-level actions into ONE rightmost column using a menu trigger (`...`); never scatter multiple inline icon buttons across rows. Clicking the row navigates to record detail.
- **Multi-Select & Bulk Operations:** Checkbox selection triggers a sticky bulk action bar above the table header.
- **4 Mandatory Table States:**
  1. *Loading*: Layout-matching pulsing skeleton rows (never a centered spinner alone).
  2. *Empty*: Explains why data is absent with a single primary creation CTA.
  3. *Error*: Clear failure message with a `"Retry"` action.
  4. *No Results*: States that the query yielded no records with a `"Reset Filters"` action.

---

## 7. Forms, Inputs, and Transaction Lifecycle

- **Labels & Layout:** Persistent visible labels above inputs (never placeholder-only inputs). Group fields into logical sections with clear headings in 1-2 columns (max 3 on wide screens). Mark required fields and label optional fields with `(optional)`.
- **Validation:**
  - Inline validation triggered on blur.
  - Error summary banner displayed on submit failure.
  - Error messages must explain *what is invalid* and *how to fix it* without blaming the user.
  - Never clear user inputs upon validation failure.
- **Dirty State & Shortcuts:**
  - Warn users about unsaved changes before route navigation.
  - Autosave drafts for complex multi-step forms.
  - Keyboard shortcuts: `Cmd/Ctrl+S` to save, `Esc` to close modals or drawers.
  - Preserve natural `Tab` order following the visual input sequence.
- **Transaction Document Lifecycle:**
  - Clearly render lifecycle badges: `Draft`, `Submitted`, `Approved`, `Posted`, `Cancelled`.
  - Expose ONLY actions permitted in the current state.
  - **Irreversibility Principle:** Posted financial or accounting records (`Posted`) must NEVER be hard-deleted. They may only be reversed or voided via an explicit counter-transaction with an audit reason.
- **Line Items (Master-Detail):** Support adding, removing, and duplicating line items with automatic subtotal and tax recalculation.
- **Number & Date Inputs:** Numbers right-aligned, formatted on blur, without browser spin buttons. Master data lookups use searchable comboboxes. Dates support both datepickers and direct keyboard entry.

---

## 8. Operational Dashboards (Inverted Pyramid)

- **Structure:**
  1. Top: Global contextual filters (reporting period, entity/branch, currency) and 3-5 high-priority KPI cards.
  2. Middle: 2-3 focused trend/comparison charts.
  3. Bottom: Detailed operational exception and drill-down table.
- **KPI Cards:** Plain business metric name (never raw database column names), formatted value, explicit comparison (vs. prior period or target), and reporting timeframe.
- **Charts:** Maximum 6-8 visualizations per screen. Chart titles must state the business question answered. Use line charts for trends, bar charts for comparisons (Y-axis starting at zero), and limit pie/donut charts to <=5 slices. Prohibit 3D charts.
- **Widget Independence:** Each dashboard widget manages its own loading and error boundary so one failing metric never crashes the page.

---

## 9. Security, Permissions, and Audit Trail

- **Role-Based Visibility:** Hide unauthorized menu items and actions, or disable them with an explicit explanatory tooltip (e.g., *"Requires Finance Manager permission"*).
- **Backend Authority:** Frontend visibility is purely ergonomic presentation; backend API authorization remains 100% authoritative.
- **Audit Trails:** Critical record detail views must show an audit log: *who*, *what action*, *when (timestamp)*, and *before/after values*.

---

## 10. Locale, Currency, and Accounting Formats

- **Locale Discipline:** Format numbers and currencies strictly via `Intl.NumberFormat` matching the project's target locale (e.g., `en-US` for USD or `id-ID` for IDR).
- **Alignment & Separators:** Keep decimal precision uniform across every column and total row.
- **Negative Values:** Represent negative amounts with an explicit minus sign or standard accounting parentheses, such as `($500.00)`. Never indicate negative balances solely via red text.
- **Dates:** Use unambiguous, locale-consistent business formats (e.g., `YYYY-MM-DD`, `DD/MM/YYYY`, or `DD MMM YYYY`).

---

## 11. Mandatory Quality Gate Checklist

Before declaring any enterprise UI task complete, verify all 12 items:

- [ ] Typography: Body >=14px, metadata >=13px; zero text <13px; contrast passes WCAG 2.2 AA.
- [ ] Financial Data: Quantitative numbers right-aligned with `tabular-nums` and uniform locale formatting.
- [ ] Tables: Sticky header, sticky ID column on wide tables, sort/filter/search/pagination, bulk actions, and all 4 operational states.
- [ ] Row Actions: Consolidated in one rightmost menu column (`...`).
- [ ] Forms: Persistent labels, inline validation on blur, dirty-state warning, sticky action bar, and disabled controls explain why.
- [ ] Transactions: Lifecycle states displayed; `Posted` records cannot be deleted (only reversed or voided).
- [ ] Dashboard: Inverted pyramid hierarchy (3-5 KPIs top, <=8 charts, timestamp, isolated widget error boundaries).
- [ ] Authorization: Role-based presentation enforced; audit trail visible on critical detail views.
- [ ] Keyboard: Core workflows operable via keyboard (`Cmd/Ctrl+S`, `Esc`, `Tab`) with visible focus rings.
- [ ] Anti-Slop: Zero purple marketing gradients, zero glassmorphism, zero raw emojis, zero nested cards, zero filler jargon.
- [ ] Realistic Data: Tested with edge cases (long strings, billions, zero/negative values, empty states); zero fabricated production data.
- [ ] Design Continuity: Preserves existing repository design tokens and layout conventions without conflicting UI libraries.

---

## 12. Final Report Standard (Maximum 6 Lines)

Completion summaries for enterprise UI tasks should stay concise:
- Line 1: Component or feature implemented/modified.
- Line 2: Architectural assumptions made.
- Line 3: Items intentionally deferred or out of scope.
- Line 4: Result of the 12-point Quality Gate checklist (note any unmet items).
- Line 5: Runtime verification proof (browser test, lint, or build result).
- Line 6: Next recommended technical step.
