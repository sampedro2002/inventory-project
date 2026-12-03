# UI/UX: mobile-first wireframes and Design System tokens

Jira: [IP-12](https://brunosapedro123.atlassian.net/browse/IP-12) · Confluence: *2. UX/UI > 2.1 Wireframes and design tokens*
Based on: IP-8 requirements (RF-01 to RF-10 and the permission matrix), ADR-0009 (Tailwind v4 + shadcn/ui),
ADR-0005 (theme in `ui-store`), ADR-0006 (forms), ADR-0007 and `docs/architecture/rendering-map.md` (routes).
Next step: IP-29 builds the layout, tokens and base components from this document.

The wireframes are low fidelity on purpose: they fix the layout, the content and the states of
each screen, not the final look. They can be moved to Figma later if needed.

## 1. Screens and routes

The screens cover exactly the routes in the plan (IP-8, IP-10). Nothing else is designed.

| # | Screen | Route | Rendering | Who sees it | Requirements |
| --- | --- | --- | --- | --- | --- |
| S1 | Login | `/login` | Server form | Everyone (signed out) | RF-01, RF-04, RF-10 |
| S2 | Dashboard | `/dashboard` | SSR | ADMIN, OPERATOR | RF-06, RF-07 |
| S3 | Products (list) | `/products` | CSR | ADMIN, OPERATOR | RF-03, RF-05, RF-07 |
| S4 | Product form (dialog) | inside `/products` | CSR | ADMIN | RF-03, RF-04 |
| S5 | Movements (history + form) | `/movements` | CSR | ADMIN, OPERATOR | RF-04, RF-07 |
| S6 | Categories | `/categories` | CSR | ADMIN (OPERATOR read only) | RF-03 |
| S7 | Suppliers | `/suppliers` | CSR | ADMIN (OPERATOR read only) | RF-03, RF-04 (Formik) |
| S8 | Users | `/users` | CSR | ADMIN only | RF-02 |
| S9 | Public catalog | `/catalog` | ISR | Public | ADR-0007 |
| S10 | Static catalog | `/catalog-static` | Jamstack | Public | ADR-0007 |
| S11 | About | `/about` | SSG | Public | ADR-0007 |

Not part of these wireframes: `/lab/chakra` and `/lab/mui` (comparison demos, IP-34).

Breakpoints (Tailwind): **mobile** first (360 px), `md` 768 px (tablet), `lg` 1024 px and up
(desktop). RF-08 checks 360, 768 and 1280 px.

## 2. Layout (app shell)

Private screens (S2 to S8) share one layout (`src/app/(dashboard)/layout.tsx`, IP-29).

Mobile (360 px): top bar with a menu button; the menu opens as a full-height drawer.

```text
+--------------------------------+
| [=]  InventoryWeb        [o/*] |   [=] menu button   [o/*] theme toggle
+--------------------------------+
|                                |
|  Page title                    |
|  ----------------------------  |
|  page content (one column)     |
|                                |
+--------------------------------+

Drawer (opened with [=], closed with Esc or [x]):
+----------------------+
| InventoryWeb     [x] |
| Dashboard            |
| Products             |
| Movements            |
| Categories           |
| Suppliers            |
| Users      (ADMIN)   |
| -------------------- |
| Ana Perez - OPERATOR |
| [ Sign out ]         |
+----------------------+
```

Desktop (1024 px and up): fixed sidebar on the left, content on the right.

```text
+---------------+------------------------------------------------+
| InventoryWeb  |  Page title                    [o/*] Ana P. v  |
|               +------------------------------------------------+
| > Dashboard   |                                                |
|   Products    |   page content (grid / table)                  |
|   Movements   |                                                |
|   Categories  |                                                |
|   Suppliers   |                                                |
|   Users       |                                                |
|               |                                                |
| [ Sign out ]  |                                                |
+---------------+------------------------------------------------+
```

Rules:
- "Users" is hidden for OPERATOR (IP-37). Hiding is only for usability; the server still answers 403 (RF-02).
- The current page is marked with `aria-current="page"` and a left bar, not only with color.
- A toast area sits at the bottom (mobile) or bottom right (desktop) for success, error and `stock.low` alerts.

## 3. Wireframes per screen

Each screen shows its states: **loading** (skeleton), **empty**, **error** (message + Retry) and
**success** (RF-10).

### S1. Login `/login`

```text
Mobile                               Desktop (centered card, max 400 px)
+--------------------------------+   +--------------------------------------+
|          InventoryWeb          |   |                                      |
|                                |   |        +----------------------+      |
|  Email                         |   |        |    InventoryWeb      |      |
|  [____________________________]|   |        |  Email               |      |
|  Password                      |   |        |  [________________]  |      |
|  [____________________________]|   |        |  Password            |      |
|                                |   |        |  [________________]  |      |
|  ! Email or password is wrong  |   |        |  [    Sign in     ]  |      |
|                                |   |        +----------------------+      |
|  [         Sign in          ]  |   |                                      |
+--------------------------------+   +--------------------------------------+
```

- Generic error for wrong credentials (RF-01); it does not say which field is wrong.
- Button shows "Signing in..." and is disabled while sending.

### S2. Dashboard `/dashboard` (SSR)

```text
Mobile                               Desktop
+--------------------------------+   +------------------------------------------------+
| Dashboard        SSR 10:42:15  |   | Dashboard                        SSR 10:42:15  |
| +----------------------------+ |   | +----------+ +----------+ +---------+ +-------+ |
| | Active products        124 | |   | | Active   | | Value    | | Low     | | Moves | |
| +----------------------------+ |   | | products | | $ 18,240 | | stock   | | today | |
| | Inventory value   $ 18,240 | |   | |   124    | |          | |   7     | |  15   | |
| +----------------------------+ |   | +----------+ +----------+ +---------+ +-------+ |
| | Low stock                7 | |   | Movements, last 7 days (IN / OUT bars)        |
| +----------------------------+ |   | |  ||  ||  ||  |   ||  ||  ||                  |
| | Movements today         15 | |   | +---------------------------------------------+ |
| +----------------------------+ |   | Low stock products                [See all >] |
| Movements, last 7 days         |   | SKU      Name          Stock   Min            |
| [ bar chart, full width ]      |   | A-001    Cable HDMI        2     5            |
| Low stock products   [See all] |   | ...                                            |
| A-001 Cable HDMI      2 / 5    |   +------------------------------------------------+
+--------------------------------+
```

- The four indicators come from IP-16 (RF-06). On mobile the cards stack; on desktop they are a 4-column grid.
- "SSR 10:42:15" is the `RenderBadge` (ADR-0007).
- On `stock.low` a toast appears and the cards refresh (RF-07).
