---
name: Replace existing integrations
description: >-
  Use when an ISV already has ConnectWise, Halo, or other vendor
  clients and is replacing those with Bitlync. Not for first-day Quickstart,
  company-map import, or moving an MSP from one PSA to another.
---
# Replace existing integrations

Public title: **Replace existing integrations**. Not Import. Not Move your PSA. Not Direct in the title. Internal notes may say migration.

The job: they already wrote vendor clients. They change those calls to Bitlync. Bitlync does not ingest their old code or import their tokens.

## Rules

- Check coverage against what Bitlync actually ships. Do not invent objects or routes.
- Reads first. Then writes. Webhooks only if they already exist in product.
- Keep the old vendor clients until Bitlync matches in their environment.
- Use `dry_run` as the shadow pass on writes. Compare shape, do not cut over on a preview.
- Billing writes are quantity updates on lines the MSP matched. An unmatched company is Match, company import from PSA, or Skip.
- Update the quantity on an existing line the MSP matched on an existing agreement, with `POST /tenants/{tenant_id}/billing/quantities`. Quantity 0 stops billing. Ending a line is refused. Bitlync never creates agreements or lines. Public word is Agreement, not Contract. Site word for the line is Billing line item.
- MSP pastes their own keys. Name a missing permission in the connect flow. Do not claim OAuth unless that vendor actually publishes a partner app.
- No Rewst (or other vendor) screenshots in anything that ships.
- Do not add `pass_through`, Proxy, or vault token-import. Those are a different product.
- Do not turn on live PSA POST until HTTP retry is GET-only or vendor-idempotent.

## Phase 1 — Inventory

1. List the vendor APIs they call today (your stack first: Autotask, ConnectWise, Halo, SuperOps, Syncro). On sandbox, SuperOps checks the API key only and does not open a live connection. `POST /tenants/{tenant_id}/companies/write` can write the contract-link value to one existing SuperOps client custom field (`psa.company.update`, off by default). That write does not create the field or the company. `POST /tenants/{tenant_id}/companies/write` can also write the contract-link value to the existing Syncro customer field named "Contract Link" (`psa.company.update`, off by default). The MSP creates that field in Syncro first. Create a custom field named Contract Link in Syncro. Use a Web Link field on customers, under Admin → Customers → Customer Custom Fields. `POST /tenants/{tenant_id}/companies/write` can also write the contract-link value to an Autotask company user-defined field with the ASCII label you saved for Autotask (`psa.company.update`, off by default). If you saved no label, use Contract Link or one of its accepted variants. The MSP creates a writable text or URL field in Autotask first. Bitlync never creates the field. 422 `autotask_udf_missing_create_in_autotask`: you tried to write to an Autotask field that is missing or inactive. The MSP creates the field in Autotask first, then you retry. 422 `company_field_type_refused`: the Autotask field is not a writable text or URL field. This includes picklist, number, date, boolean, reference, and read-only fields. Use a writable text or URL field. 409 `hand_edit_kept`: the Autotask field contains a different value that Bitlync did not write. Autotask ignores `overwrite_hand_edit`. The MSP clears the field in Autotask, then you retry.
2. For each, list the operations they use (list/get/create/update/close) and the fields they depend on.
3. Map each to a Bitlync word: Ticket, Company, Contact, Device, Agreement, Billing line item, Project.
4. Mark a missing route as missing. Do not describe a route that is not in these docs.

## Phase 2 — Coverage

1. Confirm the connector is on the Connectors tile and the object is actually listed (Read, Write, or List).
2. Run connect. The probe must name a missing permission before they take a support ticket.
3. Customer map is ISV customer to PSA company: sure match auto-maps, leftover asks the MSP to create that company in the ISV, UNMAPPED is a human match. Ambiguous UNMAPPED is a human match.

## Phase 3 — Reads

Replace list/get first. Same Bitlync call for every vendor. Reads come from the store, not a live hit on every request.

Typical left-to-right:

- ConnectWise `service/tickets` / Halo `Tickets` → Ticket
- Company / Account / Client → Company
- Configuration / Asset (documented device) → Device
- Agreement / Contract → Agreement
- Addition / Contract charge → Billing line item

Keep `.raw` for vendor-only fields they still need. Do not log it. Do not put Hudu passwords on a public docs-read path.

## Phase 4 — Writes

Replace create/update only after reads match.

- Tickets are two-way when the MSP grants it. You can create, update, and close. You can subscribe to events when the MSP changes the ticket in their PSA. Grants: `psa.ticket.create`, `psa.ticket.update`, `psa.ticket.events`. When a ticket is created, updated, noted, closed, or reopened, you can list those events or get a signed webhook. After a tenant sync, `GET /tenants/{id}/connections/events?kind=ticket.closed` (also created, updated, noted, reopened). Optional signed webhook. Grant is the connection (`psa.ticket.events`). Missing is `grant_missing`. You can close a ticket once they accept the connection. Auto-close when a finding is fixed is a separate switch.
- Line items: quantity updates only, on lines the MSP matched. Send `POST /tenants/{tenant_id}/billing/quantities`. Quantity 0 stops billing. Ending a line is refused.
- Time on a ticket: hours the caller states, on a linked ticket.
- PSA company create is not supported (403 `company_create_not_supported`); the MSP creates companies. A distributor create is the distributor write.
- Device write runs when the MSP turns on that grant.

Every write: `dry_run` first, then apply. Same payload in sandbox. A refused write can return HTTP 422 when the request is invalid or attempts an operation that is not allowed, HTTP 403 when the key does not have access or the operation is not permitted, or HTTP 409 when a feature is off or the write conflicts with current settings or state. These refusals have a stable code, one English sentence, and a docs URL.

## Phase 5 — Webhooks

Subscribe with `psa.ticket.events` when granted. When a ticket is created, updated, noted, closed, or reopened, you can list those events or get a signed webhook. After a tenant sync, `GET /tenants/{id}/connections/events?kind=ticket.closed` (also created, updated, noted, reopened). Optional signed webhook. Grant is the connection (`psa.ticket.events`). Missing is `grant_missing`. Ticket, device, and company events are separate grants.

When a device is created or updated, you can list those events or get a signed webhook. After a tenant sync, `GET /tenants/{id}/connections/events?kind=device.updated` (also created). Optional signed webhook. Grant is the connection (`rmm.device.events`). Missing is `grant_missing`.

When a company is created or updated, you can list those events or get a signed webhook. After a tenant sync, `GET /tenants/{id}/connections/events?kind=company.updated` (also created). Optional signed webhook. Grant is the connection (`psa.company.events`). Missing is `grant_missing`.

## Done when

- Their app talks to Bitlync for the inventoried objects
- Old vendor clients are still in the repo until they verify
- Connect named any missing permission
- No Rewst pixels, no invented OAuth, no live POST retry duplicates
