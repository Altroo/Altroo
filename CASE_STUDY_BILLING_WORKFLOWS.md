# Billing platform workflows

## What this demonstrates

I built the backend and frontend foundations for a business billing platform that manages clients, articles, quotes, delivery notes, pro forma invoices, customer invoices, credit notes, and payments.

## The engineering problem

Billing documents look similar, but small inconsistencies create expensive failures: incorrect totals, broken create/edit behavior, missing permissions, invalid status transitions, lost line items, or payments linked to the wrong invoice.

The platform treats these as connected workflows instead of unrelated CRUD screens:

- shared document forms and line-item behavior across quotes, delivery notes, and invoices;
- company-scoped API access and role-aware payment controls;
- create, edit, status-change, search, pagination, and document-number flows;
- totals, discounts, PDF/export paths, unpaid invoices, and document conversions;
- explicit loading, empty-data, API-error, and permission-denied states.

## Frontend verification

On 11 December 2026, the TypeScript check passed and all **63 tests** in four Jest form suites passed on [frontend commit `71ee59d`](https://github.com/Altroo/facturation_frontend/commit/71ee59dfdc6a3eb15b0b5f69caf845f20e9395a6). The four suites cover [quotes](https://github.com/Altroo/facturation_frontend/blob/71ee59dfdc6a3eb15b0b5f69caf845f20e9395a6/src/components/pages/dashboard/devis/devis-form.test.tsx), [customer invoices](https://github.com/Altroo/facturation_frontend/blob/71ee59dfdc6a3eb15b0b5f69caf845f20e9395a6/src/components/pages/dashboard/facture-client/facture-client-form.test.tsx), [delivery notes](https://github.com/Altroo/facturation_frontend/blob/71ee59dfdc6a3eb15b0b5f69caf845f20e9395a6/src/components/pages/dashboard/bon-de-livraison/bon-de-livraison-form.test.tsx), and [payments](https://github.com/Altroo/facturation_frontend/blob/71ee59dfdc6a3eb15b0b5f69caf845f20e9395a6/src/components/pages/dashboard/reglements/reglement-form.test.tsx).

The targeted tests cover add/edit modes, API query and mutation wiring, status updates, validation and routes, permission gates, loading states, empty data, API errors, and payment-data variations.

## Public code

- [Django REST backend](https://github.com/Altroo/facturation_backend)
- [Next.js frontend](https://github.com/Altroo/facturation_frontend)

## Relevance to client work

This is the kind of system I can rescue or extend for an agency or product team: business-critical Django/React workflows where permissions, state, calculations, tests, and a clean handoff matter more than a superficial demo.
