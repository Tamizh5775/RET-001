# RET-001 — Retail Management System
## Software Requirements Specification (SRS) — v1.1

**Status:** Updated planning baseline; pending review and approval by both founders  
**Project code:** RET-001  
**Product type:** Web-based retail management application  
**Version date:** 11 December 2026

---

## 1. Purpose

RET-001 is a web application for small retailers, wholesalers and distributors to manage products, inventory, sales billing, customers and basic business reports. The MVP should provide a dependable day-to-day workflow while keeping the data model extensible for later GST-aware billing, credit sales and additional payment methods.

This document records the confirmed product decisions and their consequences for requirements, business rules, database design and MVP boundaries. It is a planning baseline, not a claim that the product is already implemented or legally/tax compliant.

## 2. Product decisions — confirmed

| ID | Area | Confirmed decision |
|---|---|---|
| PD-01 | Product types | Support both normal/countable products and measurement-based products. |
| PD-02 | Billing and tax | Implement basic billing first; design for future GST-aware billing. |
| PD-03 | Credit sales | Design for credit sales, but defer credit workflows and collection features until after MVP. |
| PD-04 | Payment methods | Cash only in the MVP. |
| PD-05 | Inventory | Maintain a complete inventory movement ledger and present a simple stock dashboard. |

These decisions supersede earlier tentative recommendations on these five questions.

## 3. Scope

### 3.1 MVP in scope

1. Secure login and logout.
2. Shop/business profile and tenant-scoped access.
3. Product category management.
4. Product creation, editing and deactivation.
5. Both countable and measurement-based product units.
6. Supplier records and basic stock-in recording.
7. Inventory movement ledger, stock adjustments with reasons, and stock-on-hand view.
8. Basic sales billing with line items, discounts if enabled, subtotal and final total.
9. Cash payment recording for completed/settled sales.
10. Sales history and invoice detail.
11. Basic customer records (optional customer association for a sale).
12. Basic dashboard and daily/monthly sales and stock reports.
13. Audit-friendly records for inventory and sales changes.

### 3.2 Designed for later, not enabled in MVP

- GST configuration, tax calculation, tax breakdowns, tax reports and legally compliant invoice formats.
- Credit sales, customer credit limits, receivables, partial settlement, payment allocation and collection tracking.
- UPI, card, bank transfer, payment gateway and other non-cash methods.
- Advanced accounting, payroll, multi-branch/franchise operations, e-commerce integrations, advanced forecasting and native mobile applications.

The schema may include extension points where doing so is low-cost and does not complicate MVP workflows. Deferred features must not be presented as available or treated as implemented.

### 3.3 Explicit non-goals for MVP

- Automated GST filing or submission to government systems.
- Guarantee of tax/legal compliance without a separate validation exercise.
- Online payment processing.
- Credit approval or debt collection.
- Complex unit conversions between unrelated measurement dimensions (for example, kg to litres).
- Full accounting/general ledger functionality.

## 4. Users and roles

### 4.1 Administrator / shop owner

- Manages shop profile, users, categories, products, suppliers and inventory.
- Views sales, stock and basic reports.
- Performs authorized stock adjustments and reviews movement history.

### 4.2 Cashier / staff

- Searches products and creates bills.
- Records cash settlement.
- Views permitted sales and product information.
- Cannot change protected settings or make unauthorized stock adjustments.

Role permissions must be enforced by the backend, not only hidden in the frontend.

## 5. Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | The system shall authenticate users and provide secure logout. | Must |
| FR-02 | The system shall isolate each shop's records from other shops. | Must |
| FR-03 | The system shall allow authorized users to create, edit and deactivate categories. | Must |
| FR-04 | The system shall allow authorized users to create, edit and deactivate products. | Must |
| FR-05 | Each product shall have a product type/unit configuration that supports countable and measurement-based quantities. | Must |
| FR-06 | The system shall validate sale and stock quantities against the product's configured unit and precision. | Must |
| FR-07 | The system shall record stock-in, stock-out, opening-balance and adjustment movements with quantity, timestamp, actor and reason/reference. | Must |
| FR-08 | The system shall display current stock and low-stock indicators using the inventory records. | Must |
| FR-09 | The system shall support basic sales billing with product lines, quantity, unit price, line amount, subtotal, discount (if enabled) and final amount. | Must |
| FR-10 | The system shall preserve product name, unit and unit price snapshots on sale lines. | Must |
| FR-11 | The system shall record cash payment for a settled MVP sale. | Must |
| FR-12 | The system shall provide sales history and invoice detail. | Must |
| FR-13 | The system shall support basic customer records and optional customer association with a sale. | Should |
| FR-14 | The system shall provide basic sales and stock reports. | Must |
| FR-15 | The system shall record inventory adjustments with a mandatory reason and responsible user. | Must |
| FR-16 | The data model shall permit future tax configuration and tax snapshots without requiring a redesign of historical sale records. | Must (design requirement) |
| FR-17 | The data model shall permit future multiple payments and outstanding balances, while MVP workflows remain cash-settled. | Must (design requirement) |
| FR-18 | The payment method model shall be extensible, but only Cash shall be enabled in MVP. | Must |

## 6. Product and quantity requirements

### 6.1 Product categories

Products must support at least these conceptual types:

- **Countable / normal:** sold in whole units such as piece, pack, box or bottle.
- **Measurement-based:** sold in fractional quantities such as kg, g, litre or ml.

The database should store a unit code and a quantity precision (or equivalent unit metadata). Examples:

| Product example | Unit | Example sale quantity |
|---|---|---:|
| Soap | piece | 2 |
| Rice | kg | 1.250 |
| Cooking oil | litre | 0.750 |
| Spice packet | pack | 3 |

A product's stock unit and sale unit should be the same in the MVP. If conversion is later required (e.g. buying in sacks and selling in kg), it must be introduced with explicit conversion rules and tested rounding behavior. Do not silently convert incompatible units.

### 6.2 Quantity validation

- Countable products accept whole-number quantities only unless a specific unit definition explicitly permits fractions.
- Measurement-based products accept positive decimal quantities up to the configured precision.
- Quantity must be greater than zero for sale lines and stock movements.
- Floating-point arithmetic must not be used for money. Use fixed-precision decimal/numeric types for money and quantities.

## 7. Billing, payment and future tax requirements

### 7.1 MVP billing

- Calculate each line amount from quantity × unit price using decimal arithmetic.
- Calculate subtotal from line amounts.
- If discounts are supported, validate them and show them explicitly.
- Calculate final amount as subtotal minus discount.
- Do not apply GST in MVP calculations.
- Invoice numbering must be unique within a shop.
- Historical invoices must preserve the product description, unit, quantity and unit price used at the time of sale.

### 7.2 GST-aware design boundary

The system should be designed so a later release can introduce tax configuration at the appropriate product/shop/document level. Future sale records should be able to preserve tax category/rate and calculated tax amounts as immutable snapshots. The MVP must not invent tax rates, tax classifications, place-of-supply behavior or statutory invoice wording. These require a separate requirements and compliance review before GST functionality is enabled.

### 7.3 MVP payment behavior

- Cash is the only enabled payment method.
- A sale marked paid/settled must have a corresponding cash payment record.
- Payment amount must match the amount settled under the MVP's immediate-payment workflow.
- Do not expose UPI/card or online payment options in the UI.

### 7.4 Credit sales — deferred

The MVP does not permit a sale to remain unpaid as a credit sale. The data model should avoid assuming that every sale can only ever have exactly one payment row. Future credit functionality may require payment status, amount due, due dates, multiple payment allocations and customer receivable records. Do not build credit limits, ageing reports or collection workflows in the MVP.

## 8. Inventory requirements and business rules

### 8.1 Ledger-first inventory

The inventory movement ledger is the auditable record of stock changes. The stock dashboard is a convenient current-state view and may use a maintained balance/cache for performance, provided it can be reconciled against the ledger.

Movement types should include at minimum:

- `OPENING`: initial stock when a product is introduced.
- `PURCHASE_IN`: stock received from a supplier.
- `SALE_OUT`: stock deducted for a completed sale.
- `CUSTOMER_RETURN_IN`: stock returned and accepted back into sellable inventory.
- `SUPPLIER_RETURN_OUT`: stock returned to a supplier.
- `ADJUSTMENT_IN` / `ADJUSTMENT_OUT`: authorized correction with a reason.

Damaged, expired or otherwise unsellable stock should be recorded distinctly (or with a clear adjustment reason) so it is not silently treated as available sellable stock. The precise treatment can be finalized during ERD review.

### 8.2 Inventory business rules

1. On-hand quantity is derived from the sum of signed inventory movements for a product and shop, or from a maintained balance kept transactionally consistent with that sum.
2. Every stock change must create a movement record; direct edits to a product's stock quantity are not allowed.
3. Opening stock must be represented by an opening movement, not merely typed into a product field without history.
4. Every manual adjustment requires a reason and the user who performed it.
5. Sale creation and stock deduction must occur in one database transaction.
6. If stock is insufficient, the sale must be rejected unless a future, explicitly approved back-order/negative-stock policy is introduced.
7. A cancelled or reversed sale must create compensating inventory movement(s); historical movements must not be deleted or rewritten.
8. Returns must reference the original sale where applicable and only accepted quantities may return to sellable stock.
9. All movement quantities must use the product's stock unit and permitted precision.
10. Shop/tenant ownership must be validated for every product, movement and sale reference.

### 8.3 Stock dashboard

The dashboard should show current stock by product, unit, low-stock status and optionally recent movements. It should not replace the ledger or allow users to edit the balance directly. A reconciliation report or administrative check should be available during testing and operations.

## 9. Business rules — consolidated

| ID | Rule |
|---|---|
| BR-01 | Every business record belongs to one shop/tenant. |
| BR-02 | A user may access only shops to which they have an authorized membership. |
| BR-03 | Each product has one configured stock unit in the MVP. |
| BR-04 | Countable products use whole quantities; measurement-based products may use configured decimal precision. |
| BR-05 | Sale quantities and inventory movements must use compatible units. |
| BR-06 | Money uses fixed-precision decimal/numeric values, never binary floating point. |
| BR-07 | Line amount = quantity × unit price, rounded under one documented currency precision policy. |
| BR-08 | MVP grand total = subtotal − discount; GST is not calculated in the MVP. |
| BR-09 | Every invoice number is unique within its shop. |
| BR-10 | Sale lines preserve product name, unit, quantity and unit-price snapshots. |
| BR-11 | Only cash is an enabled payment method in MVP. |
| BR-12 | MVP sales are immediately settled; credit sales are not enabled. |
| BR-13 | Every stock change is represented by an immutable inventory movement record. |
| BR-14 | Manual stock adjustments require a reason and actor. |
| BR-15 | Sale creation, sale lines, payment record and stock deduction are committed atomically. |
| BR-16 | Insufficient stock prevents sale completion under the MVP policy. |
| BR-17 | Reversals/cancellations use compensating records; historical financial and inventory records are not silently deleted. |
| BR-18 | Future tax and payment capabilities must not change the meaning of already-issued historical invoices or payments. |

## 10. Database design implications

The following is a logical design direction for ERD review. Exact column types, constraints and indexes should be finalized before migrations are written.

### 10.1 Core entities

| Entity | Purpose / key implications |
|---|---|
| `shops` | Tenant/business profile, currency and settings. |
| `users` | Login identity and password hash. |
| `shop_memberships` | Maps users to shops and roles. |
| `categories` | Shop-scoped product categories. |
| `products` | Shop, category, SKU, name, active state, unit code, product/quantity type, precision, selling price and reorder threshold. Avoid treating a manually editable stock field as source of truth. |
| `suppliers` | Shop-scoped supplier details. |
| `customers` | Shop-scoped customer details. |
| `inventory_movements` | Immutable stock movement with product, movement type, signed or directional quantity, unit, reason, reference, actor and timestamp. |
| `sales` | Invoice header, shop, customer (optional), invoice number, status, subtotal, discount, total and timestamps. |
| `sale_items` | Sale line snapshots: product reference, product name, unit, quantity, unit price and line total. |
| `payments` | Sale reference, amount, method, status and paid-at timestamp. MVP permits Cash only, but schema supports multiple rows and future methods. |

### 10.2 Important schema details

**Products**
- Store a controlled unit code (e.g. `piece`, `pack`, `kg`, `g`, `litre`, `ml`) rather than arbitrary free text alone.
- Store quantity precision or reference a units table that defines precision and whether fractional quantities are permitted.
- Store selling price as `NUMERIC/DECIMAL`, not `FLOAT/REAL`.
- SKU should be unique within a shop when present.

**Inventory movements**
- Suggested fields: `id`, `shop_id`, `product_id`, `movement_type`, `quantity`, `unit_code`, `reason`, `reference_type`, `reference_id`, `created_by`, `created_at`.
- Choose one consistent quantity convention: either positive quantity plus movement type/direction, or signed quantity. Document it and enforce it in service/database constraints.
- Index at least `(shop_id, product_id, created_at)` for history queries.
- Never update/delete posted movements during ordinary operations; use reversal/compensating movements.

**Sales and sale items**
- `sales`: `id`, `shop_id`, `customer_id` nullable, `invoice_number`, `status`, `subtotal`, `discount_total`, `grand_total`, timestamps.
- `sale_items`: `id`, `sale_id`, `product_id` nullable or retained according to deletion policy, `product_name_snapshot`, `unit_code_snapshot`, `quantity`, `unit_price_snapshot`, `line_total`.
- Product deletion should normally be deactivation, preserving historical references.
- Unique constraint on `(shop_id, invoice_number)`.

**Payments**
- Use a separate `payments` table instead of a single `payment_method` and `paid_amount` field on `sales`. This supports future partial/multiple payments and credit settlement.
- MVP validation must restrict new payment records to `CASH` and require full immediate settlement.
- Keep the method field extensible, but do not enable other values in the UI or API until a later release.

**Future tax support**
- Consider future `tax_categories` / tax configuration and tax snapshot columns on `sale_items` or a dedicated tax-lines table.
- Preserve the tax rate/category and calculated amount used at issue time on the sale document. Do not calculate historical invoices from current product tax settings.
- Do not add unverified GST assumptions or hard-coded statutory rules now.

**Future credit support**
- Sale status/payment status and payment rows should allow a future outstanding balance calculation.
- Later design may add `due_date`, credit approval/limit, receivable ledger and payment allocations. These are not MVP requirements.

### 10.3 Transaction boundaries

Creating a completed MVP sale must be one database transaction:

1. Validate user/shop access.
2. Load and validate products, units, prices and available stock.
3. Calculate line amounts and invoice totals on the server.
4. Create sale header and immutable sale-line snapshots.
5. Create cash payment record for the full amount.
6. Create `SALE_OUT` inventory movements and update any maintained stock balance.
7. Commit all changes together; rollback all if any step fails.

Use row-level locking or another concurrency-safe stock reservation/update strategy so two simultaneous checkouts cannot sell the same available stock.

## 11. Non-functional requirements

- **Security:** Passwords must be securely hashed; enforce authorization and tenant isolation on the backend; validate all input; protect secrets; use HTTPS in deployment.
- **Integrity:** Sales, payments and inventory changes must be transactional and auditable.
- **Reliability:** Failed transactions must not leave partial sales or stock deductions.
- **Usability:** Billing and stock screens must be understandable to non-technical shop staff.
- **Performance:** Common product search, billing and dashboard operations should feel responsive for a small shop's normal workload.
- **Maintainability:** Keep business logic in service/domain layers rather than route handlers or UI components.
- **Auditability:** Preserve who performed important stock and sales actions and when.
- **Portability:** Provide repeatable local setup and documented database migrations.

## 12. Proposed architecture and technology baseline

- Frontend: Next.js + TypeScript.
- Styling/components: Tailwind CSS and shadcn/ui.
- Backend: Python + FastAPI + Pydantic.
- ORM/migrations: SQLAlchemy 2.x + Alembic.
- Database: PostgreSQL.
- Backend tests: Pytest.
- Browser end-to-end tests: Playwright.
- Version control: Git + GitHub.
- Local environment: Docker Compose where useful; keep the development stack lightweight.

Use a modular monolith for the MVP. Do not introduce microservices, Kubernetes, Redis or a message broker without a demonstrated requirement.

## 13. MVP acceptance criteria

The MVP is ready for a controlled demo when:

1. An authorized shop administrator can sign in and manage products/categories.
2. The system can create both countable and measurement-based products.
3. Fractional quantities work correctly for measurement-based items and are rejected for whole-unit products.
4. Authorized users can record opening stock, stock-in and reasoned adjustments.
5. The stock dashboard agrees with the inventory ledger for test scenarios.
6. A cashier can create a bill containing multiple products and valid quantities.
7. The server calculates totals and records a cash payment.
8. Sale creation deducts stock exactly once and atomically.
9. Insufficient stock prevents completion.
10. Invoice history preserves the product/unit/price details that applied at the time of sale.
11. Sales and stock reports show consistent figures.
12. Tenant isolation and role permissions are covered by automated tests.
13. GST, credit sales and non-cash payment methods are not exposed as active MVP functionality.

## 14. Recommended next planning deliverables

Before coding:

1. Review this SRS together and mark it approved or record changes.
2. Produce an ER diagram reflecting units, movement ledger, sales snapshots and separate payments.
3. Define exact unit catalog and quantity precision rules for the first demo dataset.
4. Draw wireframes for product creation, billing/POS, inventory ledger, stock dashboard and sales history.
5. Draft API contracts and error cases, especially insufficient stock and invalid unit precision.
6. Record the five decisions in `docs/DECISIONS.md` and create GitHub issues only after review.

## 15. Open questions not settled by the five decisions

These remain design questions and must not be silently assumed:

- Whether discounts are required in the first billing release, and which roles may apply them.
- Whether stock can ever be negative (recommended: no for MVP).
- Whether supplier purchases need full purchase-order/invoice workflows or only stock-in recording initially.
- Whether returns are in MVP and the approval process for returning goods to sellable stock.
- Whether one product may be sold in a unit different from its stock unit (recommended: defer conversion).
- Whether invoice printing/export is required for the first demo.
- Whether low-stock thresholds are configured per product.

---

**Planning note:** This document captures the confirmed business decisions and their design implications. It should be reviewed by both founders before implementation. GST functionality, credit workflows and non-cash payments require separate future requirements and validation before release.
