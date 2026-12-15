---
name: quickbooks_desktop-mcp
description: QuickBooks Desktop (Pro, Premier, Enterprise) data through the QuickBooks Web Connector: invoices, bills, customers, vendors, items, payments, journal entries and 93 reports, plus creating and updating records. Use when the user asks about their QuickBooks Desktop company file. Unofficial MCP.AI connector, not affiliated with Intuit.
---

# MCP.AI connector for QuickBooks Desktop — REST API skill

Você tem acesso à **MCP.AI connector for QuickBooks Desktop** REST API na MCP.AI.

> Conecte o **QuickBooks Desktop** (Pro, Premier e Enterprise) ao Claude, ChatGPT e agentes de IA. Consulte faturas, contas a pagar, clientes e estoque, rode 93 relatórios e crie lançamentos, direto do arquivo da empresa. Funciona pelo QuickBooks Web Connector, que já vem com o QuickBooks: nada novo para instalar.

## Base URL

```
https://api.mcp.ai/api/quickbooks_desktop
```

Todo endpoint é um **POST** na Base URL + o path abaixo. Os parâmetros vão no corpo JSON.

## Autenticação

Inclua em toda request:

```
Authorization: Bearer sk_live_...
Content-Type: application/json
```

> Gere sua chave em **https://app.mcp.ai/settings/api-keys** (workspace API key `sk_live_…`, não expira, revogável). Uma única chave serve pra todos os seus MCPs.

## Formato de resposta

```json
{ "ok": true, "tool": "<tool_id>", "result": <payload> }
```

## Exemplo cURL

```bash
curl -X POST https://api.mcp.ai/api/quickbooks_desktop/company \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{}'
```

## Reportar problemas

Se um endpoint retornar erro, vazio ou dado inesperado, reporte (não desista calado): **POST /api/quickbooks_desktop/report** com `{ "message": "...", "context"?: "...", "conversation"?: [...] }`. Isso notifica o time da MCP.AI.

## Endpoints (65)

#### `quickbooks_desktop_company`

Company information from QuickBooks Desktop: legal name, address, fiscal year, tax form, QuickBooks product and version, enabled features (multicurrency, inventory, classes, sales tax) and preferences _(POST /api/quickbooks_desktop/company)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |

#### `quickbooks_desktop_create`

Create records in QuickBooks Desktop: invoices, bills, customers, vendors, items, payments, checks, journal entries, estimates, purchase orders, time entries and 58 more. _(POST /api/quickbooks_desktop/create)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `object` | string | Sim | Object to create, e.g. Invoice, Customer, Bill, ReceivePayment, JournalEntry. (ARRefundCreditCard, Account, Bill, BillPaymentCheck, BillPaymentCreditCard, BillingRate, BuildAssembly, Charge, Check, Class, CreditCardCharge, CreditCardCredit, CreditMemo, Currency, Customer, CustomerMsg, CustomerType, DataExt, DataExtDef, DateDrivenTerms, Deposit, Employee, Estimate, InventoryAdjustment, InventorySite, Invoice, ItemDiscount, ItemFixedAsset, ItemGroup, ItemInventory, ItemInventoryAssembly, ItemNonInventory, ItemOtherCharge, ItemPayment, ItemReceipt, ItemSalesTax, ItemSalesTaxGroup, ItemService, ItemSubtotal, JobType, JournalEntry, Lead, ListDisplay, OtherName, PaymentMethod, PayrollItemWage, PriceLevel, PurchaseOrder, ReceivePayment, SalesOrder, SalesReceipt, SalesRep, SalesTaxCode, SalesTaxPaymentCheck, ShipMethod, SpecialAccount, SpecialItem, StandardTerms, TimeTracking, ToDo, Transfer, TransferInventory, TxnDisplay, UnitOfMeasureSet, Vehicle, VehicleMileage, Vendor, VendorCredit, VendorType, WorkersCompCode) |
| `records` | object[] | Sim | Records to create. Each record is a JSON object with qbXML field names, in any order (the server puts them in the order QuickBooks requires). Call quickbooks_desktop_describe first to see the fields. References use {"FullName": "..."} or {"ListID": "..."}; repeat a line by passing an array. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |

#### `quickbooks_desktop_delete`

Permanently delete list records or transactions from QuickBooks Desktop. _(POST /api/quickbooks_desktop/delete)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `type` | string | Sim | Type of the records, e.g. Invoice, Bill, Customer, Vendor. (Account, BillingRate, Class, Currency, Customer, CustomerMsg, CustomerType, DateDrivenTerms, Employee, InventorySite, ItemDiscount, ItemFixedAsset, ItemGroup, ItemInventory, ItemInventoryAssembly, ItemNonInventory, ItemOtherCharge, ItemPayment, ItemSalesTax, ItemSalesTaxGroup, ItemService, ItemSubtotal, JobType, OtherName, PaymentMethod, PayrollItemNonWage, PayrollItemWage, PriceLevel, SalesRep, SalesTaxCode, ShipMethod, StandardTerms, ToDo, UnitOfMeasureSet, Vehicle, Vendor, VendorType, WorkersCompCode, ARRefundCreditCard, Bill, BillPaymentCheck, BillPaymentCreditCard, BuildAssembly, Charge, Check, CreditCardCharge, CreditCardCredit, CreditMemo, Deposit, Estimate, InventoryAdjustment, Invoice, ItemReceipt, JournalEntry, PurchaseOrder, ReceivePayment, SalesOrder, SalesReceipt, SalesTaxPaymentCheck, TimeTracking, TransferInventory, VehicleMileage, VendorCredit) |
| `ids` | string[] | Sim | ListIDs (list records) or TxnIDs (transactions) to delete. |
| `confirm` | boolean | Sim | true only after the user saw exactly what will change and approved it. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |

#### `quickbooks_desktop_describe`

Show what QuickBooks Desktop operations exist and the exact fields of one of them, so you can build the JSON for query, report, create or update. _(POST /api/quickbooks_desktop/describe)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `operation` | string | Não | Operation name, e.g. InvoiceAddRq, CustomerModRq, BillQueryRq, GeneralSummaryReportQueryRq. |
| `path` | string | Não | Nested object to expand, e.g. InvoiceAdd.InvoiceLineAdd. |
| `depth` | integer | Não | Levels of nesting to show. Default 2. |
| `list` | string | Não | Which catalog to list when no operation is given. (all, queries, creates, updates, reports, deletes) |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |

#### `quickbooks_desktop_list_accounts`

List the chart of accounts with type and balance from QuickBooks Desktop. _(POST /api/quickbooks_desktop/list/accounts)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ids` | string[] | Não | ListIDs to fetch. When set, other filters are ignored. |
| `names` | string[] | Não | Exact full names to fetch (e.g. "Acme Corp:Job 12"). When set, other filters are ignored. |
| `name_contains` | string | Não | Text the name must contain. |
| `active` | string | Não | Default: active only. (active, inactive, all) |
| `modified_since` | string | Não | Only records changed on or after this moment, YYYY-MM-DD or ISO datetime. |
| `modified_until` | string | Não | Only records changed on or before this moment, YYYY-MM-DD or ISO datetime. |
| `limit` | integer | Não | Records per page. Default 25, max 100. |
| `cursor` | string | Não | next_cursor from the previous answer, to get the next page. It expires about 20 seconds after that answer, so ask right away. Send only cursor and limit. |
| `fields` | string[] | Não | Return only these fields (qbXML names, e.g. ["FullName","Balance"]). Cuts the answer size a lot on big lists. |
| `filters` | object | Não | Extra filters as raw qbXML fields of this query, in any order (see quickbooks_desktop_describe). They override the friendly filters. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |

#### `quickbooks_desktop_list_assembly_items`

List inventory assembly items with their bill of materials from QuickBooks Desktop. _(POST /api/quickbooks_desktop/list/assembly/items)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ids` | string[] | Não | ListIDs to fetch. When set, other filters are ignored. |
| `names` | string[] | Não | Exact full names to fetch (e.g. "Acme Corp:Job 12"). When set, other filters are ignored. |
| `name_contains` | string | Não | Text the name must contain. |
| `active` | string | Não | Default: active only. (active, inactive, all) |
| `modified_since` | string | Não | Only records changed on or after this moment, YYYY-MM-DD or ISO datetime. |
| `modified_until` | string | Não | Only records changed on or before this moment, YYYY-MM-DD or ISO datetime. |
| `limit` | integer | Não | Records per page. Default 25, max 100. |
| `cursor` | string | Não | next_cursor from the previous answer, to get the next page. It expires about 20 seconds after that answer, so ask right away. Send only cursor and limit. |
| `fields` | string[] | Não | Return only these fields (qbXML names, e.g. ["FullName","Balance"]). Cuts the answer size a lot on big lists. |
| `filters` | object | Não | Extra filters as raw qbXML fields of this query, in any order (see quickbooks_desktop_describe). They override the friendly filters. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |

#### `quickbooks_desktop_list_bill_payment_checks`

List bill payments made by check from QuickBooks Desktop. _(POST /api/quickbooks_desktop/list/bill/payment/checks)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ids` | string[] | Não | TxnIDs to fetch. When set, other filters are ignored. |
| `ref_numbers` | string[] | Não | Document numbers to fetch (invoice number, check number…). When set, other filters are ignored. |
| `date_from` | string | Não | Transaction date from, YYYY-MM-DD. |
| `date_to` | string | Não | Transaction date to, YYYY-MM-DD. |
| `modified_since` | string | Não | Only transactions changed on or after this moment, YYYY-MM-DD or ISO datetime. |
| `modified_until` | string | Não | Only transactions changed on or before this moment, YYYY-MM-DD or ISO datetime. |
| `entity` | string | Não | Full name of the customer, vendor, employee or other name on the transaction. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |
| `paid_status` | string | Não | Invoices and bills only. (paid, unpaid, all) |
| `include_lines` | boolean | Não | Include line items. Off by default because it makes the answer much larger. |
| `include_linked` | boolean | Não | Include linked transactions (e.g. payments applied to an invoice). |
| `limit` | integer | Não | Records per page. Default 25, max 100. |
| `cursor` | string | Não | next_cursor from the previous answer, to get the next page. It expires about 20 seconds after that answer, so ask right away. Send only cursor and limit. |
| `fields` | string[] | Não | Return only these fields (qbXML names, e.g. ["FullName","Balance"]). Cuts the answer size a lot on big lists. |
| `filters` | object | Não | Extra filters as raw qbXML fields of this query, in any order (see quickbooks_desktop_describe). They override the friendly filters. |

#### `quickbooks_desktop_list_bill_payment_credit_cards`

List bill payments made by credit card from QuickBooks Desktop. _(POST /api/quickbooks_desktop/list/bill/payment/credit/cards)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ids` | string[] | Não | TxnIDs to fetch. When set, other filters are ignored. |
| `ref_numbers` | string[] | Não | Document numbers to fetch (invoice number, check number…). When set, other filters are ignored. |
| `date_from` | string | Não | Transaction date from, YYYY-MM-DD. |
| `date_to` | string | Não | Transaction date to, YYYY-MM-DD. |
| `modified_since` | string | Não | Only transactions changed on or after this moment, YYYY-MM-DD or ISO datetime. |
| `modified_until` | string | Não | Only transactions changed on or before this moment, YYYY-MM-DD or ISO datetime. |
| `entity` | string | Não | Full name of the customer, vendor, employee or other name on the transaction. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |
| `paid_status` | string | Não | Invoices and bills only. (paid, unpaid, all) |
| `include_lines` | boolean | Não | Include line items. Off by default because it makes the answer much larger. |
| `include_linked` | boolean | Não | Include linked transactions (e.g. payments applied to an invoice). |
| `limit` | integer | Não | Records per page. Default 25, max 100. |
| `cursor` | string | Não | next_cursor from the previous answer, to get the next page. It expires about 20 seconds after that answer, so ask right away. Send only cursor and limit. |
| `fields` | string[] | Não | Return only these fields (qbXML names, e.g. ["FullName","Balance"]). Cuts the answer size a lot on big lists. |
| `filters` | object | Não | Extra filters as raw qbXML fields of this query, in any order (see quickbooks_desktop_describe). They override the friendly filters. |

#### `quickbooks_desktop_list_bills`

List vendor bills (vendor, due date, amount due, paid status, expense and item lines) from QuickBooks Desktop. _(POST /api/quickbooks_desktop/list/bills)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ids` | string[] | Não | TxnIDs to fetch. When set, other filters are ignored. |
| `ref_numbers` | string[] | Não | Document numbers to fetch (invoice number, check number…). When set, other filters are ignored. |
| `date_from` | string | Não | Transaction date from, YYYY-MM-DD. |
| `date_to` | string | Não | Transaction date to, YYYY-MM-DD. |
| `modified_since` | string | Não | Only transactions changed on or after this moment, YYYY-MM-DD or ISO datetime. |
| `modified_until` | string | Não | Only transactions changed on or before this moment, YYYY-MM-DD or ISO datetime. |
| `entity` | string | Não | Full name of the customer, vendor, employee or other name on the transaction. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |
| `paid_status` | string | Não | Invoices and bills only. (paid, unpaid, all) |
| `include_lines` | boolean | Não | Include line items. Off by default because it makes the answer much larger. |
| `include_linked` | boolean | Não | Include linked transactions (e.g. payments applied to an invoice). |
| `limit` | integer | Não | Records per page. Default 25, max 100. |
| `cursor` | string | Não | next_cursor from the previous answer, to get the next page. It expires about 20 seconds after that answer, so ask right away. Send only cursor and limit. |
| `fields` | string[] | Não | Return only these fields (qbXML names, e.g. ["FullName","Balance"]). Cuts the answer size a lot on big lists. |
| `filters` | object | Não | Extra filters as raw qbXML fields of this query, in any order (see quickbooks_desktop_describe). They override the friendly filters. |

#### `quickbooks_desktop_list_build_assemblies`

List build assembly transactions from QuickBooks Desktop. _(POST /api/quickbooks_desktop/list/build/assemblies)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ids` | string[] | Não | TxnIDs to fetch. When set, other filters are ignored. |
| `ref_numbers` | string[] | Não | Document numbers to fetch (invoice number, check number…). When set, other filters are ignored. |
| `date_from` | string | Não | Transaction date from, YYYY-MM-DD. |
| `date_to` | string | Não | Transaction date to, YYYY-MM-DD. |
| `modified_since` | string | Não | Only transactions changed on or after this moment, YYYY-MM-DD or ISO datetime. |
| `modified_until` | string | Não | Only transactions changed on or before this moment, YYYY-MM-DD or ISO datetime. |
| `entity` | string | Não | Full name of the customer, vendor, employee or other name on the transaction. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |
| `paid_status` | string | Não | Invoices and bills only. (paid, unpaid, all) |
| `include_lines` | boolean | Não | Include line items. Off by default because it makes the answer much larger. |
| `include_linked` | boolean | Não | Include linked transactions (e.g. payments applied to an invoice). |
| `limit` | integer | Não | Records per page. Default 25, max 100. |
| `cursor` | string | Não | next_cursor from the previous answer, to get the next page. It expires about 20 seconds after that answer, so ask right away. Send only cursor and limit. |
| `fields` | string[] | Não | Return only these fields (qbXML names, e.g. ["FullName","Balance"]). Cuts the answer size a lot on big lists. |
| `filters` | object | Não | Extra filters as raw qbXML fields of this query, in any order (see quickbooks_desktop_describe). They override the friendly filters. |

#### `quickbooks_desktop_list_checks`

List checks from QuickBooks Desktop. _(POST /api/quickbooks_desktop/list/checks)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ids` | string[] | Não | TxnIDs to fetch. When set, other filters are ignored. |
| `ref_numbers` | string[] | Não | Document numbers to fetch (invoice number, check number…). When set, other filters are ignored. |
| `date_from` | string | Não | Transaction date from, YYYY-MM-DD. |
| `date_to` | string | Não | Transaction date to, YYYY-MM-DD. |
| `modified_since` | string | Não | Only transactions changed on or after this moment, YYYY-MM-DD or ISO datetime. |
| `modified_until` | string | Não | Only transactions changed on or before this moment, YYYY-MM-DD or ISO datetime. |
| `entity` | string | Não | Full name of the customer, vendor, employee or other name on the transaction. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |
| `paid_status` | string | Não | Invoices and bills only. (paid, unpaid, all) |
| `include_lines` | boolean | Não | Include line items. Off by default because it makes the answer much larger. |
| `include_linked` | boolean | Não | Include linked transactions (e.g. payments applied to an invoice). |
| `limit` | integer | Não | Records per page. Default 25, max 100. |
| `cursor` | string | Não | next_cursor from the previous answer, to get the next page. It expires about 20 seconds after that answer, so ask right away. Send only cursor and limit. |
| `fields` | string[] | Não | Return only these fields (qbXML names, e.g. ["FullName","Balance"]). Cuts the answer size a lot on big lists. |
| `filters` | object | Não | Extra filters as raw qbXML fields of this query, in any order (see quickbooks_desktop_describe). They override the friendly filters. |

#### `quickbooks_desktop_list_classes`

List classes from QuickBooks Desktop. _(POST /api/quickbooks_desktop/list/classes)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ids` | string[] | Não | ListIDs to fetch. When set, other filters are ignored. |
| `names` | string[] | Não | Exact full names to fetch (e.g. "Acme Corp:Job 12"). When set, other filters are ignored. |
| `name_contains` | string | Não | Text the name must contain. |
| `active` | string | Não | Default: active only. (active, inactive, all) |
| `modified_since` | string | Não | Only records changed on or after this moment, YYYY-MM-DD or ISO datetime. |
| `modified_until` | string | Não | Only records changed on or before this moment, YYYY-MM-DD or ISO datetime. |
| `limit` | integer | Não | Records per page. Default 25, max 100. |
| `cursor` | string | Não | next_cursor from the previous answer, to get the next page. It expires about 20 seconds after that answer, so ask right away. Send only cursor and limit. |
| `fields` | string[] | Não | Return only these fields (qbXML names, e.g. ["FullName","Balance"]). Cuts the answer size a lot on big lists. |
| `filters` | object | Não | Extra filters as raw qbXML fields of this query, in any order (see quickbooks_desktop_describe). They override the friendly filters. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |

#### `quickbooks_desktop_list_company_files`

List the QuickBooks Desktop company files connected here (id and name). _(POST /api/quickbooks_desktop/list/company/files)_

#### `quickbooks_desktop_list_credit_card_charges`

List credit card charges from QuickBooks Desktop. _(POST /api/quickbooks_desktop/list/credit/card/charges)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ids` | string[] | Não | TxnIDs to fetch. When set, other filters are ignored. |
| `ref_numbers` | string[] | Não | Document numbers to fetch (invoice number, check number…). When set, other filters are ignored. |
| `date_from` | string | Não | Transaction date from, YYYY-MM-DD. |
| `date_to` | string | Não | Transaction date to, YYYY-MM-DD. |
| `modified_since` | string | Não | Only transactions changed on or after this moment, YYYY-MM-DD or ISO datetime. |
| `modified_until` | string | Não | Only transactions changed on or before this moment, YYYY-MM-DD or ISO datetime. |
| `entity` | string | Não | Full name of the customer, vendor, employee or other name on the transaction. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |
| `paid_status` | string | Não | Invoices and bills only. (paid, unpaid, all) |
| `include_lines` | boolean | Não | Include line items. Off by default because it makes the answer much larger. |
| `include_linked` | boolean | Não | Include linked transactions (e.g. payments applied to an invoice). |
| `limit` | integer | Não | Records per page. Default 25, max 100. |
| `cursor` | string | Não | next_cursor from the previous answer, to get the next page. It expires about 20 seconds after that answer, so ask right away. Send only cursor and limit. |
| `fields` | string[] | Não | Return only these fields (qbXML names, e.g. ["FullName","Balance"]). Cuts the answer size a lot on big lists. |
| `filters` | object | Não | Extra filters as raw qbXML fields of this query, in any order (see quickbooks_desktop_describe). They override the friendly filters. |

#### `quickbooks_desktop_list_credit_card_credits`

List credit card credits from QuickBooks Desktop. _(POST /api/quickbooks_desktop/list/credit/card/credits)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ids` | string[] | Não | TxnIDs to fetch. When set, other filters are ignored. |
| `ref_numbers` | string[] | Não | Document numbers to fetch (invoice number, check number…). When set, other filters are ignored. |
| `date_from` | string | Não | Transaction date from, YYYY-MM-DD. |
| `date_to` | string | Não | Transaction date to, YYYY-MM-DD. |
| `modified_since` | string | Não | Only transactions changed on or after this moment, YYYY-MM-DD or ISO datetime. |
| `modified_until` | string | Não | Only transactions changed on or before this moment, YYYY-MM-DD or ISO datetime. |
| `entity` | string | Não | Full name of the customer, vendor, employee or other name on the transaction. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |
| `paid_status` | string | Não | Invoices and bills only. (paid, unpaid, all) |
| `include_lines` | boolean | Não | Include line items. Off by default because it makes the answer much larger. |
| `include_linked` | boolean | Não | Include linked transactions (e.g. payments applied to an invoice). |
| `limit` | integer | Não | Records per page. Default 25, max 100. |
| `cursor` | string | Não | next_cursor from the previous answer, to get the next page. It expires about 20 seconds after that answer, so ask right away. Send only cursor and limit. |
| `fields` | string[] | Não | Return only these fields (qbXML names, e.g. ["FullName","Balance"]). Cuts the answer size a lot on big lists. |
| `filters` | object | Não | Extra filters as raw qbXML fields of this query, in any order (see quickbooks_desktop_describe). They override the friendly filters. |

#### `quickbooks_desktop_list_credit_memos`

List credit memos from QuickBooks Desktop. _(POST /api/quickbooks_desktop/list/credit/memos)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ids` | string[] | Não | TxnIDs to fetch. When set, other filters are ignored. |
| `ref_numbers` | string[] | Não | Document numbers to fetch (invoice number, check number…). When set, other filters are ignored. |
| `date_from` | string | Não | Transaction date from, YYYY-MM-DD. |
| `date_to` | string | Não | Transaction date to, YYYY-MM-DD. |
| `modified_since` | string | Não | Only transactions changed on or after this moment, YYYY-MM-DD or ISO datetime. |
| `modified_until` | string | Não | Only transactions changed on or before this moment, YYYY-MM-DD or ISO datetime. |
| `entity` | string | Não | Full name of the customer, vendor, employee or other name on the transaction. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |
| `paid_status` | string | Não | Invoices and bills only. (paid, unpaid, all) |
| `include_lines` | boolean | Não | Include line items. Off by default because it makes the answer much larger. |
| `include_linked` | boolean | Não | Include linked transactions (e.g. payments applied to an invoice). |
| `limit` | integer | Não | Records per page. Default 25, max 100. |
| `cursor` | string | Não | next_cursor from the previous answer, to get the next page. It expires about 20 seconds after that answer, so ask right away. Send only cursor and limit. |
| `fields` | string[] | Não | Return only these fields (qbXML names, e.g. ["FullName","Balance"]). Cuts the answer size a lot on big lists. |
| `filters` | object | Não | Extra filters as raw qbXML fields of this query, in any order (see quickbooks_desktop_describe). They override the friendly filters. |

#### `quickbooks_desktop_list_currencies`

List currencies and exchange rates (multicurrency files) from QuickBooks Desktop. _(POST /api/quickbooks_desktop/list/currencies)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ids` | string[] | Não | ListIDs to fetch. When set, other filters are ignored. |
| `names` | string[] | Não | Exact full names to fetch (e.g. "Acme Corp:Job 12"). When set, other filters are ignored. |
| `name_contains` | string | Não | Text the name must contain. |
| `active` | string | Não | Default: active only. (active, inactive, all) |
| `modified_since` | string | Não | Only records changed on or after this moment, YYYY-MM-DD or ISO datetime. |
| `modified_until` | string | Não | Only records changed on or before this moment, YYYY-MM-DD or ISO datetime. |
| `limit` | integer | Não | Records per page. Default 25, max 100. |
| `cursor` | string | Não | next_cursor from the previous answer, to get the next page. It expires about 20 seconds after that answer, so ask right away. Send only cursor and limit. |
| `fields` | string[] | Não | Return only these fields (qbXML names, e.g. ["FullName","Balance"]). Cuts the answer size a lot on big lists. |
| `filters` | object | Não | Extra filters as raw qbXML fields of this query, in any order (see quickbooks_desktop_describe). They override the friendly filters. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |

#### `quickbooks_desktop_list_customer_types`

List customer types from QuickBooks Desktop. _(POST /api/quickbooks_desktop/list/customer/types)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ids` | string[] | Não | ListIDs to fetch. When set, other filters are ignored. |
| `names` | string[] | Não | Exact full names to fetch (e.g. "Acme Corp:Job 12"). When set, other filters are ignored. |
| `name_contains` | string | Não | Text the name must contain. |
| `active` | string | Não | Default: active only. (active, inactive, all) |
| `modified_since` | string | Não | Only records changed on or after this moment, YYYY-MM-DD or ISO datetime. |
| `modified_until` | string | Não | Only records changed on or before this moment, YYYY-MM-DD or ISO datetime. |
| `limit` | integer | Não | Records per page. Default 25, max 100. |
| `cursor` | string | Não | next_cursor from the previous answer, to get the next page. It expires about 20 seconds after that answer, so ask right away. Send only cursor and limit. |
| `fields` | string[] | Não | Return only these fields (qbXML names, e.g. ["FullName","Balance"]). Cuts the answer size a lot on big lists. |
| `filters` | object | Não | Extra filters as raw qbXML fields of this query, in any order (see quickbooks_desktop_describe). They override the friendly filters. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |

#### `quickbooks_desktop_list_customers`

List customers and jobs (name, contact, balance, terms) from QuickBooks Desktop. _(POST /api/quickbooks_desktop/list/customers)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ids` | string[] | Não | ListIDs to fetch. When set, other filters are ignored. |
| `names` | string[] | Não | Exact full names to fetch (e.g. "Acme Corp:Job 12"). When set, other filters are ignored. |
| `name_contains` | string | Não | Text the name must contain. |
| `active` | string | Não | Default: active only. (active, inactive, all) |
| `modified_since` | string | Não | Only records changed on or after this moment, YYYY-MM-DD or ISO datetime. |
| `modified_until` | string | Não | Only records changed on or before this moment, YYYY-MM-DD or ISO datetime. |
| `limit` | integer | Não | Records per page. Default 25, max 100. |
| `cursor` | string | Não | next_cursor from the previous answer, to get the next page. It expires about 20 seconds after that answer, so ask right away. Send only cursor and limit. |
| `fields` | string[] | Não | Return only these fields (qbXML names, e.g. ["FullName","Balance"]). Cuts the answer size a lot on big lists. |
| `filters` | object | Não | Extra filters as raw qbXML fields of this query, in any order (see quickbooks_desktop_describe). They override the friendly filters. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |

#### `quickbooks_desktop_list_deposits`

List bank deposits from QuickBooks Desktop. _(POST /api/quickbooks_desktop/list/deposits)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ids` | string[] | Não | TxnIDs to fetch. When set, other filters are ignored. |
| `ref_numbers` | string[] | Não | Document numbers to fetch (invoice number, check number…). When set, other filters are ignored. |
| `date_from` | string | Não | Transaction date from, YYYY-MM-DD. |
| `date_to` | string | Não | Transaction date to, YYYY-MM-DD. |
| `modified_since` | string | Não | Only transactions changed on or after this moment, YYYY-MM-DD or ISO datetime. |
| `modified_until` | string | Não | Only transactions changed on or before this moment, YYYY-MM-DD or ISO datetime. |
| `entity` | string | Não | Full name of the customer, vendor, employee or other name on the transaction. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |
| `paid_status` | string | Não | Invoices and bills only. (paid, unpaid, all) |
| `include_lines` | boolean | Não | Include line items. Off by default because it makes the answer much larger. |
| `include_linked` | boolean | Não | Include linked transactions (e.g. payments applied to an invoice). |
| `limit` | integer | Não | Records per page. Default 25, max 100. |
| `cursor` | string | Não | next_cursor from the previous answer, to get the next page. It expires about 20 seconds after that answer, so ask right away. Send only cursor and limit. |
| `fields` | string[] | Não | Return only these fields (qbXML names, e.g. ["FullName","Balance"]). Cuts the answer size a lot on big lists. |
| `filters` | object | Não | Extra filters as raw qbXML fields of this query, in any order (see quickbooks_desktop_describe). They override the friendly filters. |

#### `quickbooks_desktop_list_employees`

List employees from QuickBooks Desktop. _(POST /api/quickbooks_desktop/list/employees)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ids` | string[] | Não | ListIDs to fetch. When set, other filters are ignored. |
| `names` | string[] | Não | Exact full names to fetch (e.g. "Acme Corp:Job 12"). When set, other filters are ignored. |
| `name_contains` | string | Não | Text the name must contain. |
| `active` | string | Não | Default: active only. (active, inactive, all) |
| `modified_since` | string | Não | Only records changed on or after this moment, YYYY-MM-DD or ISO datetime. |
| `modified_until` | string | Não | Only records changed on or before this moment, YYYY-MM-DD or ISO datetime. |
| `limit` | integer | Não | Records per page. Default 25, max 100. |
| `cursor` | string | Não | next_cursor from the previous answer, to get the next page. It expires about 20 seconds after that answer, so ask right away. Send only cursor and limit. |
| `fields` | string[] | Não | Return only these fields (qbXML names, e.g. ["FullName","Balance"]). Cuts the answer size a lot on big lists. |
| `filters` | object | Não | Extra filters as raw qbXML fields of this query, in any order (see quickbooks_desktop_describe). They override the friendly filters. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |

#### `quickbooks_desktop_list_estimates`

List estimates from QuickBooks Desktop. _(POST /api/quickbooks_desktop/list/estimates)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ids` | string[] | Não | TxnIDs to fetch. When set, other filters are ignored. |
| `ref_numbers` | string[] | Não | Document numbers to fetch (invoice number, check number…). When set, other filters are ignored. |
| `date_from` | string | Não | Transaction date from, YYYY-MM-DD. |
| `date_to` | string | Não | Transaction date to, YYYY-MM-DD. |
| `modified_since` | string | Não | Only transactions changed on or after this moment, YYYY-MM-DD or ISO datetime. |
| `modified_until` | string | Não | Only transactions changed on or before this moment, YYYY-MM-DD or ISO datetime. |
| `entity` | string | Não | Full name of the customer, vendor, employee or other name on the transaction. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |
| `paid_status` | string | Não | Invoices and bills only. (paid, unpaid, all) |
| `include_lines` | boolean | Não | Include line items. Off by default because it makes the answer much larger. |
| `include_linked` | boolean | Não | Include linked transactions (e.g. payments applied to an invoice). |
| `limit` | integer | Não | Records per page. Default 25, max 100. |
| `cursor` | string | Não | next_cursor from the previous answer, to get the next page. It expires about 20 seconds after that answer, so ask right away. Send only cursor and limit. |
| `fields` | string[] | Não | Return only these fields (qbXML names, e.g. ["FullName","Balance"]). Cuts the answer size a lot on big lists. |
| `filters` | object | Não | Extra filters as raw qbXML fields of this query, in any order (see quickbooks_desktop_describe). They override the friendly filters. |

#### `quickbooks_desktop_list_inventory_adjustments`

List inventory adjustments from QuickBooks Desktop. _(POST /api/quickbooks_desktop/list/inventory/adjustments)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ids` | string[] | Não | TxnIDs to fetch. When set, other filters are ignored. |
| `ref_numbers` | string[] | Não | Document numbers to fetch (invoice number, check number…). When set, other filters are ignored. |
| `date_from` | string | Não | Transaction date from, YYYY-MM-DD. |
| `date_to` | string | Não | Transaction date to, YYYY-MM-DD. |
| `modified_since` | string | Não | Only transactions changed on or after this moment, YYYY-MM-DD or ISO datetime. |
| `modified_until` | string | Não | Only transactions changed on or before this moment, YYYY-MM-DD or ISO datetime. |
| `entity` | string | Não | Full name of the customer, vendor, employee or other name on the transaction. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |
| `paid_status` | string | Não | Invoices and bills only. (paid, unpaid, all) |
| `include_lines` | boolean | Não | Include line items. Off by default because it makes the answer much larger. |
| `include_linked` | boolean | Não | Include linked transactions (e.g. payments applied to an invoice). |
| `limit` | integer | Não | Records per page. Default 25, max 100. |
| `cursor` | string | Não | next_cursor from the previous answer, to get the next page. It expires about 20 seconds after that answer, so ask right away. Send only cursor and limit. |
| `fields` | string[] | Não | Return only these fields (qbXML names, e.g. ["FullName","Balance"]). Cuts the answer size a lot on big lists. |
| `filters` | object | Não | Extra filters as raw qbXML fields of this query, in any order (see quickbooks_desktop_describe). They override the friendly filters. |

#### `quickbooks_desktop_list_inventory_items`

List inventory items with quantity on hand, cost and price from QuickBooks Desktop. _(POST /api/quickbooks_desktop/list/inventory/items)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ids` | string[] | Não | ListIDs to fetch. When set, other filters are ignored. |
| `names` | string[] | Não | Exact full names to fetch (e.g. "Acme Corp:Job 12"). When set, other filters are ignored. |
| `name_contains` | string | Não | Text the name must contain. |
| `active` | string | Não | Default: active only. (active, inactive, all) |
| `modified_since` | string | Não | Only records changed on or after this moment, YYYY-MM-DD or ISO datetime. |
| `modified_until` | string | Não | Only records changed on or before this moment, YYYY-MM-DD or ISO datetime. |
| `limit` | integer | Não | Records per page. Default 25, max 100. |
| `cursor` | string | Não | next_cursor from the previous answer, to get the next page. It expires about 20 seconds after that answer, so ask right away. Send only cursor and limit. |
| `fields` | string[] | Não | Return only these fields (qbXML names, e.g. ["FullName","Balance"]). Cuts the answer size a lot on big lists. |
| `filters` | object | Não | Extra filters as raw qbXML fields of this query, in any order (see quickbooks_desktop_describe). They override the friendly filters. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |

#### `quickbooks_desktop_list_inventory_sites`

List inventory sites (Enterprise advanced inventory) from QuickBooks Desktop. _(POST /api/quickbooks_desktop/list/inventory/sites)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ids` | string[] | Não | ListIDs to fetch. When set, other filters are ignored. |
| `names` | string[] | Não | Exact full names to fetch (e.g. "Acme Corp:Job 12"). When set, other filters are ignored. |
| `name_contains` | string | Não | Text the name must contain. |
| `active` | string | Não | Default: active only. (active, inactive, all) |
| `modified_since` | string | Não | Only records changed on or after this moment, YYYY-MM-DD or ISO datetime. |
| `modified_until` | string | Não | Only records changed on or before this moment, YYYY-MM-DD or ISO datetime. |
| `limit` | integer | Não | Records per page. Default 25, max 100. |
| `cursor` | string | Não | next_cursor from the previous answer, to get the next page. It expires about 20 seconds after that answer, so ask right away. Send only cursor and limit. |
| `fields` | string[] | Não | Return only these fields (qbXML names, e.g. ["FullName","Balance"]). Cuts the answer size a lot on big lists. |
| `filters` | object | Não | Extra filters as raw qbXML fields of this query, in any order (see quickbooks_desktop_describe). They override the friendly filters. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |

#### `quickbooks_desktop_list_inventory_transfers`

List inventory transfers between sites from QuickBooks Desktop. _(POST /api/quickbooks_desktop/list/inventory/transfers)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ids` | string[] | Não | TxnIDs to fetch. When set, other filters are ignored. |
| `ref_numbers` | string[] | Não | Document numbers to fetch (invoice number, check number…). When set, other filters are ignored. |
| `date_from` | string | Não | Transaction date from, YYYY-MM-DD. |
| `date_to` | string | Não | Transaction date to, YYYY-MM-DD. |
| `modified_since` | string | Não | Only transactions changed on or after this moment, YYYY-MM-DD or ISO datetime. |
| `modified_until` | string | Não | Only transactions changed on or before this moment, YYYY-MM-DD or ISO datetime. |
| `entity` | string | Não | Full name of the customer, vendor, employee or other name on the transaction. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |
| `paid_status` | string | Não | Invoices and bills only. (paid, unpaid, all) |
| `include_lines` | boolean | Não | Include line items. Off by default because it makes the answer much larger. |
| `include_linked` | boolean | Não | Include linked transactions (e.g. payments applied to an invoice). |
| `limit` | integer | Não | Records per page. Default 25, max 100. |
| `cursor` | string | Não | next_cursor from the previous answer, to get the next page. It expires about 20 seconds after that answer, so ask right away. Send only cursor and limit. |
| `fields` | string[] | Não | Return only these fields (qbXML names, e.g. ["FullName","Balance"]). Cuts the answer size a lot on big lists. |
| `filters` | object | Não | Extra filters as raw qbXML fields of this query, in any order (see quickbooks_desktop_describe). They override the friendly filters. |

#### `quickbooks_desktop_list_invoices`

List invoices (customer, date, due date, lines, balance remaining, paid status) from QuickBooks Desktop. _(POST /api/quickbooks_desktop/list/invoices)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ids` | string[] | Não | TxnIDs to fetch. When set, other filters are ignored. |
| `ref_numbers` | string[] | Não | Document numbers to fetch (invoice number, check number…). When set, other filters are ignored. |
| `date_from` | string | Não | Transaction date from, YYYY-MM-DD. |
| `date_to` | string | Não | Transaction date to, YYYY-MM-DD. |
| `modified_since` | string | Não | Only transactions changed on or after this moment, YYYY-MM-DD or ISO datetime. |
| `modified_until` | string | Não | Only transactions changed on or before this moment, YYYY-MM-DD or ISO datetime. |
| `entity` | string | Não | Full name of the customer, vendor, employee or other name on the transaction. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |
| `paid_status` | string | Não | Invoices and bills only. (paid, unpaid, all) |
| `include_lines` | boolean | Não | Include line items. Off by default because it makes the answer much larger. |
| `include_linked` | boolean | Não | Include linked transactions (e.g. payments applied to an invoice). |
| `limit` | integer | Não | Records per page. Default 25, max 100. |
| `cursor` | string | Não | next_cursor from the previous answer, to get the next page. It expires about 20 seconds after that answer, so ask right away. Send only cursor and limit. |
| `fields` | string[] | Não | Return only these fields (qbXML names, e.g. ["FullName","Balance"]). Cuts the answer size a lot on big lists. |
| `filters` | object | Não | Extra filters as raw qbXML fields of this query, in any order (see quickbooks_desktop_describe). They override the friendly filters. |

#### `quickbooks_desktop_list_item_receipts`

List item receipts from QuickBooks Desktop. _(POST /api/quickbooks_desktop/list/item/receipts)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ids` | string[] | Não | TxnIDs to fetch. When set, other filters are ignored. |
| `ref_numbers` | string[] | Não | Document numbers to fetch (invoice number, check number…). When set, other filters are ignored. |
| `date_from` | string | Não | Transaction date from, YYYY-MM-DD. |
| `date_to` | string | Não | Transaction date to, YYYY-MM-DD. |
| `modified_since` | string | Não | Only transactions changed on or after this moment, YYYY-MM-DD or ISO datetime. |
| `modified_until` | string | Não | Only transactions changed on or before this moment, YYYY-MM-DD or ISO datetime. |
| `entity` | string | Não | Full name of the customer, vendor, employee or other name on the transaction. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |
| `paid_status` | string | Não | Invoices and bills only. (paid, unpaid, all) |
| `include_lines` | boolean | Não | Include line items. Off by default because it makes the answer much larger. |
| `include_linked` | boolean | Não | Include linked transactions (e.g. payments applied to an invoice). |
| `limit` | integer | Não | Records per page. Default 25, max 100. |
| `cursor` | string | Não | next_cursor from the previous answer, to get the next page. It expires about 20 seconds after that answer, so ask right away. Send only cursor and limit. |
| `fields` | string[] | Não | Return only these fields (qbXML names, e.g. ["FullName","Balance"]). Cuts the answer size a lot on big lists. |
| `filters` | object | Não | Extra filters as raw qbXML fields of this query, in any order (see quickbooks_desktop_describe). They override the friendly filters. |

#### `quickbooks_desktop_list_items`

List items of every type (service, inventory, non-inventory, assembly, discount, group, tax…) from QuickBooks Desktop. _(POST /api/quickbooks_desktop/list/items)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ids` | string[] | Não | ListIDs to fetch. When set, other filters are ignored. |
| `names` | string[] | Não | Exact full names to fetch (e.g. "Acme Corp:Job 12"). When set, other filters are ignored. |
| `name_contains` | string | Não | Text the name must contain. |
| `active` | string | Não | Default: active only. (active, inactive, all) |
| `modified_since` | string | Não | Only records changed on or after this moment, YYYY-MM-DD or ISO datetime. |
| `modified_until` | string | Não | Only records changed on or before this moment, YYYY-MM-DD or ISO datetime. |
| `limit` | integer | Não | Records per page. Default 25, max 100. |
| `cursor` | string | Não | next_cursor from the previous answer, to get the next page. It expires about 20 seconds after that answer, so ask right away. Send only cursor and limit. |
| `fields` | string[] | Não | Return only these fields (qbXML names, e.g. ["FullName","Balance"]). Cuts the answer size a lot on big lists. |
| `filters` | object | Não | Extra filters as raw qbXML fields of this query, in any order (see quickbooks_desktop_describe). They override the friendly filters. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |

#### `quickbooks_desktop_list_job_types`

List job types from QuickBooks Desktop. _(POST /api/quickbooks_desktop/list/job/types)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ids` | string[] | Não | ListIDs to fetch. When set, other filters are ignored. |
| `names` | string[] | Não | Exact full names to fetch (e.g. "Acme Corp:Job 12"). When set, other filters are ignored. |
| `name_contains` | string | Não | Text the name must contain. |
| `active` | string | Não | Default: active only. (active, inactive, all) |
| `modified_since` | string | Não | Only records changed on or after this moment, YYYY-MM-DD or ISO datetime. |
| `modified_until` | string | Não | Only records changed on or before this moment, YYYY-MM-DD or ISO datetime. |
| `limit` | integer | Não | Records per page. Default 25, max 100. |
| `cursor` | string | Não | next_cursor from the previous answer, to get the next page. It expires about 20 seconds after that answer, so ask right away. Send only cursor and limit. |
| `fields` | string[] | Não | Return only these fields (qbXML names, e.g. ["FullName","Balance"]). Cuts the answer size a lot on big lists. |
| `filters` | object | Não | Extra filters as raw qbXML fields of this query, in any order (see quickbooks_desktop_describe). They override the friendly filters. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |

#### `quickbooks_desktop_list_journal_entries`

List general journal entries with debit and credit lines from QuickBooks Desktop. _(POST /api/quickbooks_desktop/list/journal/entries)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ids` | string[] | Não | TxnIDs to fetch. When set, other filters are ignored. |
| `ref_numbers` | string[] | Não | Document numbers to fetch (invoice number, check number…). When set, other filters are ignored. |
| `date_from` | string | Não | Transaction date from, YYYY-MM-DD. |
| `date_to` | string | Não | Transaction date to, YYYY-MM-DD. |
| `modified_since` | string | Não | Only transactions changed on or after this moment, YYYY-MM-DD or ISO datetime. |
| `modified_until` | string | Não | Only transactions changed on or before this moment, YYYY-MM-DD or ISO datetime. |
| `entity` | string | Não | Full name of the customer, vendor, employee or other name on the transaction. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |
| `paid_status` | string | Não | Invoices and bills only. (paid, unpaid, all) |
| `include_lines` | boolean | Não | Include line items. Off by default because it makes the answer much larger. |
| `include_linked` | boolean | Não | Include linked transactions (e.g. payments applied to an invoice). |
| `limit` | integer | Não | Records per page. Default 25, max 100. |
| `cursor` | string | Não | next_cursor from the previous answer, to get the next page. It expires about 20 seconds after that answer, so ask right away. Send only cursor and limit. |
| `fields` | string[] | Não | Return only these fields (qbXML names, e.g. ["FullName","Balance"]). Cuts the answer size a lot on big lists. |
| `filters` | object | Não | Extra filters as raw qbXML fields of this query, in any order (see quickbooks_desktop_describe). They override the friendly filters. |

#### `quickbooks_desktop_list_other_names`

List other names from QuickBooks Desktop. _(POST /api/quickbooks_desktop/list/other/names)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ids` | string[] | Não | ListIDs to fetch. When set, other filters are ignored. |
| `names` | string[] | Não | Exact full names to fetch (e.g. "Acme Corp:Job 12"). When set, other filters are ignored. |
| `name_contains` | string | Não | Text the name must contain. |
| `active` | string | Não | Default: active only. (active, inactive, all) |
| `modified_since` | string | Não | Only records changed on or after this moment, YYYY-MM-DD or ISO datetime. |
| `modified_until` | string | Não | Only records changed on or before this moment, YYYY-MM-DD or ISO datetime. |
| `limit` | integer | Não | Records per page. Default 25, max 100. |
| `cursor` | string | Não | next_cursor from the previous answer, to get the next page. It expires about 20 seconds after that answer, so ask right away. Send only cursor and limit. |
| `fields` | string[] | Não | Return only these fields (qbXML names, e.g. ["FullName","Balance"]). Cuts the answer size a lot on big lists. |
| `filters` | object | Não | Extra filters as raw qbXML fields of this query, in any order (see quickbooks_desktop_describe). They override the friendly filters. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |

#### `quickbooks_desktop_list_payment_methods`

List payment methods from QuickBooks Desktop. _(POST /api/quickbooks_desktop/list/payment/methods)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ids` | string[] | Não | ListIDs to fetch. When set, other filters are ignored. |
| `names` | string[] | Não | Exact full names to fetch (e.g. "Acme Corp:Job 12"). When set, other filters are ignored. |
| `name_contains` | string | Não | Text the name must contain. |
| `active` | string | Não | Default: active only. (active, inactive, all) |
| `modified_since` | string | Não | Only records changed on or after this moment, YYYY-MM-DD or ISO datetime. |
| `modified_until` | string | Não | Only records changed on or before this moment, YYYY-MM-DD or ISO datetime. |
| `limit` | integer | Não | Records per page. Default 25, max 100. |
| `cursor` | string | Não | next_cursor from the previous answer, to get the next page. It expires about 20 seconds after that answer, so ask right away. Send only cursor and limit. |
| `fields` | string[] | Não | Return only these fields (qbXML names, e.g. ["FullName","Balance"]). Cuts the answer size a lot on big lists. |
| `filters` | object | Não | Extra filters as raw qbXML fields of this query, in any order (see quickbooks_desktop_describe). They override the friendly filters. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |

#### `quickbooks_desktop_list_payroll_wage_items`

List payroll wage items from QuickBooks Desktop. _(POST /api/quickbooks_desktop/list/payroll/wage/items)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ids` | string[] | Não | ListIDs to fetch. When set, other filters are ignored. |
| `names` | string[] | Não | Exact full names to fetch (e.g. "Acme Corp:Job 12"). When set, other filters are ignored. |
| `name_contains` | string | Não | Text the name must contain. |
| `active` | string | Não | Default: active only. (active, inactive, all) |
| `modified_since` | string | Não | Only records changed on or after this moment, YYYY-MM-DD or ISO datetime. |
| `modified_until` | string | Não | Only records changed on or before this moment, YYYY-MM-DD or ISO datetime. |
| `limit` | integer | Não | Records per page. Default 25, max 100. |
| `cursor` | string | Não | next_cursor from the previous answer, to get the next page. It expires about 20 seconds after that answer, so ask right away. Send only cursor and limit. |
| `fields` | string[] | Não | Return only these fields (qbXML names, e.g. ["FullName","Balance"]). Cuts the answer size a lot on big lists. |
| `filters` | object | Não | Extra filters as raw qbXML fields of this query, in any order (see quickbooks_desktop_describe). They override the friendly filters. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |

#### `quickbooks_desktop_list_price_levels`

List price levels from QuickBooks Desktop. _(POST /api/quickbooks_desktop/list/price/levels)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ids` | string[] | Não | ListIDs to fetch. When set, other filters are ignored. |
| `names` | string[] | Não | Exact full names to fetch (e.g. "Acme Corp:Job 12"). When set, other filters are ignored. |
| `name_contains` | string | Não | Text the name must contain. |
| `active` | string | Não | Default: active only. (active, inactive, all) |
| `modified_since` | string | Não | Only records changed on or after this moment, YYYY-MM-DD or ISO datetime. |
| `modified_until` | string | Não | Only records changed on or before this moment, YYYY-MM-DD or ISO datetime. |
| `limit` | integer | Não | Records per page. Default 25, max 100. |
| `cursor` | string | Não | next_cursor from the previous answer, to get the next page. It expires about 20 seconds after that answer, so ask right away. Send only cursor and limit. |
| `fields` | string[] | Não | Return only these fields (qbXML names, e.g. ["FullName","Balance"]). Cuts the answer size a lot on big lists. |
| `filters` | object | Não | Extra filters as raw qbXML fields of this query, in any order (see quickbooks_desktop_describe). They override the friendly filters. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |

#### `quickbooks_desktop_list_purchase_orders`

List purchase orders from QuickBooks Desktop. _(POST /api/quickbooks_desktop/list/purchase/orders)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ids` | string[] | Não | TxnIDs to fetch. When set, other filters are ignored. |
| `ref_numbers` | string[] | Não | Document numbers to fetch (invoice number, check number…). When set, other filters are ignored. |
| `date_from` | string | Não | Transaction date from, YYYY-MM-DD. |
| `date_to` | string | Não | Transaction date to, YYYY-MM-DD. |
| `modified_since` | string | Não | Only transactions changed on or after this moment, YYYY-MM-DD or ISO datetime. |
| `modified_until` | string | Não | Only transactions changed on or before this moment, YYYY-MM-DD or ISO datetime. |
| `entity` | string | Não | Full name of the customer, vendor, employee or other name on the transaction. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |
| `paid_status` | string | Não | Invoices and bills only. (paid, unpaid, all) |
| `include_lines` | boolean | Não | Include line items. Off by default because it makes the answer much larger. |
| `include_linked` | boolean | Não | Include linked transactions (e.g. payments applied to an invoice). |
| `limit` | integer | Não | Records per page. Default 25, max 100. |
| `cursor` | string | Não | next_cursor from the previous answer, to get the next page. It expires about 20 seconds after that answer, so ask right away. Send only cursor and limit. |
| `fields` | string[] | Não | Return only these fields (qbXML names, e.g. ["FullName","Balance"]). Cuts the answer size a lot on big lists. |
| `filters` | object | Não | Extra filters as raw qbXML fields of this query, in any order (see quickbooks_desktop_describe). They override the friendly filters. |

#### `quickbooks_desktop_list_received_payments`

List customer payments and the invoices they were applied to from QuickBooks Desktop. _(POST /api/quickbooks_desktop/list/received/payments)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ids` | string[] | Não | TxnIDs to fetch. When set, other filters are ignored. |
| `ref_numbers` | string[] | Não | Document numbers to fetch (invoice number, check number…). When set, other filters are ignored. |
| `date_from` | string | Não | Transaction date from, YYYY-MM-DD. |
| `date_to` | string | Não | Transaction date to, YYYY-MM-DD. |
| `modified_since` | string | Não | Only transactions changed on or after this moment, YYYY-MM-DD or ISO datetime. |
| `modified_until` | string | Não | Only transactions changed on or before this moment, YYYY-MM-DD or ISO datetime. |
| `entity` | string | Não | Full name of the customer, vendor, employee or other name on the transaction. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |
| `paid_status` | string | Não | Invoices and bills only. (paid, unpaid, all) |
| `include_lines` | boolean | Não | Include line items. Off by default because it makes the answer much larger. |
| `include_linked` | boolean | Não | Include linked transactions (e.g. payments applied to an invoice). |
| `limit` | integer | Não | Records per page. Default 25, max 100. |
| `cursor` | string | Não | next_cursor from the previous answer, to get the next page. It expires about 20 seconds after that answer, so ask right away. Send only cursor and limit. |
| `fields` | string[] | Não | Return only these fields (qbXML names, e.g. ["FullName","Balance"]). Cuts the answer size a lot on big lists. |
| `filters` | object | Não | Extra filters as raw qbXML fields of this query, in any order (see quickbooks_desktop_describe). They override the friendly filters. |

#### `quickbooks_desktop_list_sales_orders`

List sales orders from QuickBooks Desktop. _(POST /api/quickbooks_desktop/list/sales/orders)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ids` | string[] | Não | TxnIDs to fetch. When set, other filters are ignored. |
| `ref_numbers` | string[] | Não | Document numbers to fetch (invoice number, check number…). When set, other filters are ignored. |
| `date_from` | string | Não | Transaction date from, YYYY-MM-DD. |
| `date_to` | string | Não | Transaction date to, YYYY-MM-DD. |
| `modified_since` | string | Não | Only transactions changed on or after this moment, YYYY-MM-DD or ISO datetime. |
| `modified_until` | string | Não | Only transactions changed on or before this moment, YYYY-MM-DD or ISO datetime. |
| `entity` | string | Não | Full name of the customer, vendor, employee or other name on the transaction. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |
| `paid_status` | string | Não | Invoices and bills only. (paid, unpaid, all) |
| `include_lines` | boolean | Não | Include line items. Off by default because it makes the answer much larger. |
| `include_linked` | boolean | Não | Include linked transactions (e.g. payments applied to an invoice). |
| `limit` | integer | Não | Records per page. Default 25, max 100. |
| `cursor` | string | Não | next_cursor from the previous answer, to get the next page. It expires about 20 seconds after that answer, so ask right away. Send only cursor and limit. |
| `fields` | string[] | Não | Return only these fields (qbXML names, e.g. ["FullName","Balance"]). Cuts the answer size a lot on big lists. |
| `filters` | object | Não | Extra filters as raw qbXML fields of this query, in any order (see quickbooks_desktop_describe). They override the friendly filters. |

#### `quickbooks_desktop_list_sales_receipts`

List sales receipts from QuickBooks Desktop. _(POST /api/quickbooks_desktop/list/sales/receipts)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ids` | string[] | Não | TxnIDs to fetch. When set, other filters are ignored. |
| `ref_numbers` | string[] | Não | Document numbers to fetch (invoice number, check number…). When set, other filters are ignored. |
| `date_from` | string | Não | Transaction date from, YYYY-MM-DD. |
| `date_to` | string | Não | Transaction date to, YYYY-MM-DD. |
| `modified_since` | string | Não | Only transactions changed on or after this moment, YYYY-MM-DD or ISO datetime. |
| `modified_until` | string | Não | Only transactions changed on or before this moment, YYYY-MM-DD or ISO datetime. |
| `entity` | string | Não | Full name of the customer, vendor, employee or other name on the transaction. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |
| `paid_status` | string | Não | Invoices and bills only. (paid, unpaid, all) |
| `include_lines` | boolean | Não | Include line items. Off by default because it makes the answer much larger. |
| `include_linked` | boolean | Não | Include linked transactions (e.g. payments applied to an invoice). |
| `limit` | integer | Não | Records per page. Default 25, max 100. |
| `cursor` | string | Não | next_cursor from the previous answer, to get the next page. It expires about 20 seconds after that answer, so ask right away. Send only cursor and limit. |
| `fields` | string[] | Não | Return only these fields (qbXML names, e.g. ["FullName","Balance"]). Cuts the answer size a lot on big lists. |
| `filters` | object | Não | Extra filters as raw qbXML fields of this query, in any order (see quickbooks_desktop_describe). They override the friendly filters. |

#### `quickbooks_desktop_list_sales_reps`

List sales reps from QuickBooks Desktop. _(POST /api/quickbooks_desktop/list/sales/reps)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ids` | string[] | Não | ListIDs to fetch. When set, other filters are ignored. |
| `names` | string[] | Não | Exact full names to fetch (e.g. "Acme Corp:Job 12"). When set, other filters are ignored. |
| `name_contains` | string | Não | Text the name must contain. |
| `active` | string | Não | Default: active only. (active, inactive, all) |
| `modified_since` | string | Não | Only records changed on or after this moment, YYYY-MM-DD or ISO datetime. |
| `modified_until` | string | Não | Only records changed on or before this moment, YYYY-MM-DD or ISO datetime. |
| `limit` | integer | Não | Records per page. Default 25, max 100. |
| `cursor` | string | Não | next_cursor from the previous answer, to get the next page. It expires about 20 seconds after that answer, so ask right away. Send only cursor and limit. |
| `fields` | string[] | Não | Return only these fields (qbXML names, e.g. ["FullName","Balance"]). Cuts the answer size a lot on big lists. |
| `filters` | object | Não | Extra filters as raw qbXML fields of this query, in any order (see quickbooks_desktop_describe). They override the friendly filters. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |

#### `quickbooks_desktop_list_sales_tax_codes`

List sales tax codes from QuickBooks Desktop. _(POST /api/quickbooks_desktop/list/sales/tax/codes)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ids` | string[] | Não | ListIDs to fetch. When set, other filters are ignored. |
| `names` | string[] | Não | Exact full names to fetch (e.g. "Acme Corp:Job 12"). When set, other filters are ignored. |
| `name_contains` | string | Não | Text the name must contain. |
| `active` | string | Não | Default: active only. (active, inactive, all) |
| `modified_since` | string | Não | Only records changed on or after this moment, YYYY-MM-DD or ISO datetime. |
| `modified_until` | string | Não | Only records changed on or before this moment, YYYY-MM-DD or ISO datetime. |
| `limit` | integer | Não | Records per page. Default 25, max 100. |
| `cursor` | string | Não | next_cursor from the previous answer, to get the next page. It expires about 20 seconds after that answer, so ask right away. Send only cursor and limit. |
| `fields` | string[] | Não | Return only these fields (qbXML names, e.g. ["FullName","Balance"]). Cuts the answer size a lot on big lists. |
| `filters` | object | Não | Extra filters as raw qbXML fields of this query, in any order (see quickbooks_desktop_describe). They override the friendly filters. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |

#### `quickbooks_desktop_list_sales_tax_payments`

List sales tax payment checks from QuickBooks Desktop. _(POST /api/quickbooks_desktop/list/sales/tax/payments)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ids` | string[] | Não | TxnIDs to fetch. When set, other filters are ignored. |
| `ref_numbers` | string[] | Não | Document numbers to fetch (invoice number, check number…). When set, other filters are ignored. |
| `date_from` | string | Não | Transaction date from, YYYY-MM-DD. |
| `date_to` | string | Não | Transaction date to, YYYY-MM-DD. |
| `modified_since` | string | Não | Only transactions changed on or after this moment, YYYY-MM-DD or ISO datetime. |
| `modified_until` | string | Não | Only transactions changed on or before this moment, YYYY-MM-DD or ISO datetime. |
| `entity` | string | Não | Full name of the customer, vendor, employee or other name on the transaction. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |
| `paid_status` | string | Não | Invoices and bills only. (paid, unpaid, all) |
| `include_lines` | boolean | Não | Include line items. Off by default because it makes the answer much larger. |
| `include_linked` | boolean | Não | Include linked transactions (e.g. payments applied to an invoice). |
| `limit` | integer | Não | Records per page. Default 25, max 100. |
| `cursor` | string | Não | next_cursor from the previous answer, to get the next page. It expires about 20 seconds after that answer, so ask right away. Send only cursor and limit. |
| `fields` | string[] | Não | Return only these fields (qbXML names, e.g. ["FullName","Balance"]). Cuts the answer size a lot on big lists. |
| `filters` | object | Não | Extra filters as raw qbXML fields of this query, in any order (see quickbooks_desktop_describe). They override the friendly filters. |

#### `quickbooks_desktop_list_service_items`

List service items with rate and income account from QuickBooks Desktop. _(POST /api/quickbooks_desktop/list/service/items)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ids` | string[] | Não | ListIDs to fetch. When set, other filters are ignored. |
| `names` | string[] | Não | Exact full names to fetch (e.g. "Acme Corp:Job 12"). When set, other filters are ignored. |
| `name_contains` | string | Não | Text the name must contain. |
| `active` | string | Não | Default: active only. (active, inactive, all) |
| `modified_since` | string | Não | Only records changed on or after this moment, YYYY-MM-DD or ISO datetime. |
| `modified_until` | string | Não | Only records changed on or before this moment, YYYY-MM-DD or ISO datetime. |
| `limit` | integer | Não | Records per page. Default 25, max 100. |
| `cursor` | string | Não | next_cursor from the previous answer, to get the next page. It expires about 20 seconds after that answer, so ask right away. Send only cursor and limit. |
| `fields` | string[] | Não | Return only these fields (qbXML names, e.g. ["FullName","Balance"]). Cuts the answer size a lot on big lists. |
| `filters` | object | Não | Extra filters as raw qbXML fields of this query, in any order (see quickbooks_desktop_describe). They override the friendly filters. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |

#### `quickbooks_desktop_list_ship_methods`

List shipping methods from QuickBooks Desktop. _(POST /api/quickbooks_desktop/list/ship/methods)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ids` | string[] | Não | ListIDs to fetch. When set, other filters are ignored. |
| `names` | string[] | Não | Exact full names to fetch (e.g. "Acme Corp:Job 12"). When set, other filters are ignored. |
| `name_contains` | string | Não | Text the name must contain. |
| `active` | string | Não | Default: active only. (active, inactive, all) |
| `modified_since` | string | Não | Only records changed on or after this moment, YYYY-MM-DD or ISO datetime. |
| `modified_until` | string | Não | Only records changed on or before this moment, YYYY-MM-DD or ISO datetime. |
| `limit` | integer | Não | Records per page. Default 25, max 100. |
| `cursor` | string | Não | next_cursor from the previous answer, to get the next page. It expires about 20 seconds after that answer, so ask right away. Send only cursor and limit. |
| `fields` | string[] | Não | Return only these fields (qbXML names, e.g. ["FullName","Balance"]). Cuts the answer size a lot on big lists. |
| `filters` | object | Não | Extra filters as raw qbXML fields of this query, in any order (see quickbooks_desktop_describe). They override the friendly filters. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |

#### `quickbooks_desktop_list_statement_charges`

List statement charges from QuickBooks Desktop. _(POST /api/quickbooks_desktop/list/statement/charges)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ids` | string[] | Não | TxnIDs to fetch. When set, other filters are ignored. |
| `ref_numbers` | string[] | Não | Document numbers to fetch (invoice number, check number…). When set, other filters are ignored. |
| `date_from` | string | Não | Transaction date from, YYYY-MM-DD. |
| `date_to` | string | Não | Transaction date to, YYYY-MM-DD. |
| `modified_since` | string | Não | Only transactions changed on or after this moment, YYYY-MM-DD or ISO datetime. |
| `modified_until` | string | Não | Only transactions changed on or before this moment, YYYY-MM-DD or ISO datetime. |
| `entity` | string | Não | Full name of the customer, vendor, employee or other name on the transaction. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |
| `paid_status` | string | Não | Invoices and bills only. (paid, unpaid, all) |
| `include_lines` | boolean | Não | Include line items. Off by default because it makes the answer much larger. |
| `include_linked` | boolean | Não | Include linked transactions (e.g. payments applied to an invoice). |
| `limit` | integer | Não | Records per page. Default 25, max 100. |
| `cursor` | string | Não | next_cursor from the previous answer, to get the next page. It expires about 20 seconds after that answer, so ask right away. Send only cursor and limit. |
| `fields` | string[] | Não | Return only these fields (qbXML names, e.g. ["FullName","Balance"]). Cuts the answer size a lot on big lists. |
| `filters` | object | Não | Extra filters as raw qbXML fields of this query, in any order (see quickbooks_desktop_describe). They override the friendly filters. |

#### `quickbooks_desktop_list_templates`

List form templates from QuickBooks Desktop. _(POST /api/quickbooks_desktop/list/templates)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ids` | string[] | Não | ListIDs to fetch. When set, other filters are ignored. |
| `names` | string[] | Não | Exact full names to fetch (e.g. "Acme Corp:Job 12"). When set, other filters are ignored. |
| `name_contains` | string | Não | Text the name must contain. |
| `active` | string | Não | Default: active only. (active, inactive, all) |
| `modified_since` | string | Não | Only records changed on or after this moment, YYYY-MM-DD or ISO datetime. |
| `modified_until` | string | Não | Only records changed on or before this moment, YYYY-MM-DD or ISO datetime. |
| `limit` | integer | Não | Records per page. Default 25, max 100. |
| `cursor` | string | Não | next_cursor from the previous answer, to get the next page. It expires about 20 seconds after that answer, so ask right away. Send only cursor and limit. |
| `fields` | string[] | Não | Return only these fields (qbXML names, e.g. ["FullName","Balance"]). Cuts the answer size a lot on big lists. |
| `filters` | object | Não | Extra filters as raw qbXML fields of this query, in any order (see quickbooks_desktop_describe). They override the friendly filters. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |

#### `quickbooks_desktop_list_terms`

List payment terms from QuickBooks Desktop. _(POST /api/quickbooks_desktop/list/terms)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ids` | string[] | Não | ListIDs to fetch. When set, other filters are ignored. |
| `names` | string[] | Não | Exact full names to fetch (e.g. "Acme Corp:Job 12"). When set, other filters are ignored. |
| `name_contains` | string | Não | Text the name must contain. |
| `active` | string | Não | Default: active only. (active, inactive, all) |
| `modified_since` | string | Não | Only records changed on or after this moment, YYYY-MM-DD or ISO datetime. |
| `modified_until` | string | Não | Only records changed on or before this moment, YYYY-MM-DD or ISO datetime. |
| `limit` | integer | Não | Records per page. Default 25, max 100. |
| `cursor` | string | Não | next_cursor from the previous answer, to get the next page. It expires about 20 seconds after that answer, so ask right away. Send only cursor and limit. |
| `fields` | string[] | Não | Return only these fields (qbXML names, e.g. ["FullName","Balance"]). Cuts the answer size a lot on big lists. |
| `filters` | object | Não | Extra filters as raw qbXML fields of this query, in any order (see quickbooks_desktop_describe). They override the friendly filters. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |

#### `quickbooks_desktop_list_time_entries`

List time tracking entries from QuickBooks Desktop. _(POST /api/quickbooks_desktop/list/time/entries)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ids` | string[] | Não | TxnIDs to fetch. When set, other filters are ignored. |
| `ref_numbers` | string[] | Não | Document numbers to fetch (invoice number, check number…). When set, other filters are ignored. |
| `date_from` | string | Não | Transaction date from, YYYY-MM-DD. |
| `date_to` | string | Não | Transaction date to, YYYY-MM-DD. |
| `modified_since` | string | Não | Only transactions changed on or after this moment, YYYY-MM-DD or ISO datetime. |
| `modified_until` | string | Não | Only transactions changed on or before this moment, YYYY-MM-DD or ISO datetime. |
| `entity` | string | Não | Full name of the customer, vendor, employee or other name on the transaction. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |
| `paid_status` | string | Não | Invoices and bills only. (paid, unpaid, all) |
| `include_lines` | boolean | Não | Include line items. Off by default because it makes the answer much larger. |
| `include_linked` | boolean | Não | Include linked transactions (e.g. payments applied to an invoice). |
| `limit` | integer | Não | Records per page. Default 25, max 100. |
| `cursor` | string | Não | next_cursor from the previous answer, to get the next page. It expires about 20 seconds after that answer, so ask right away. Send only cursor and limit. |
| `fields` | string[] | Não | Return only these fields (qbXML names, e.g. ["FullName","Balance"]). Cuts the answer size a lot on big lists. |
| `filters` | object | Não | Extra filters as raw qbXML fields of this query, in any order (see quickbooks_desktop_describe). They override the friendly filters. |

#### `quickbooks_desktop_list_todos`

List to-do notes from QuickBooks Desktop. _(POST /api/quickbooks_desktop/list/todos)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ids` | string[] | Não | ListIDs to fetch. When set, other filters are ignored. |
| `names` | string[] | Não | Exact full names to fetch (e.g. "Acme Corp:Job 12"). When set, other filters are ignored. |
| `name_contains` | string | Não | Text the name must contain. |
| `active` | string | Não | Default: active only. (active, inactive, all) |
| `modified_since` | string | Não | Only records changed on or after this moment, YYYY-MM-DD or ISO datetime. |
| `modified_until` | string | Não | Only records changed on or before this moment, YYYY-MM-DD or ISO datetime. |
| `limit` | integer | Não | Records per page. Default 25, max 100. |
| `cursor` | string | Não | next_cursor from the previous answer, to get the next page. It expires about 20 seconds after that answer, so ask right away. Send only cursor and limit. |
| `fields` | string[] | Não | Return only these fields (qbXML names, e.g. ["FullName","Balance"]). Cuts the answer size a lot on big lists. |
| `filters` | object | Não | Extra filters as raw qbXML fields of this query, in any order (see quickbooks_desktop_describe). They override the friendly filters. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |

#### `quickbooks_desktop_list_transactions`

List transactions of ANY type in one call (type, date, entity, account, amount). _(POST /api/quickbooks_desktop/list/transactions)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ids` | string[] | Não | TxnIDs to fetch. When set, other filters are ignored. |
| `ref_numbers` | string[] | Não | Document numbers to fetch (invoice number, check number…). When set, other filters are ignored. |
| `date_from` | string | Não | Transaction date from, YYYY-MM-DD. |
| `date_to` | string | Não | Transaction date to, YYYY-MM-DD. |
| `modified_since` | string | Não | Only transactions changed on or after this moment, YYYY-MM-DD or ISO datetime. |
| `modified_until` | string | Não | Only transactions changed on or before this moment, YYYY-MM-DD or ISO datetime. |
| `entity` | string | Não | Full name of the customer, vendor, employee or other name on the transaction. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |
| `paid_status` | string | Não | Invoices and bills only. (paid, unpaid, all) |
| `include_lines` | boolean | Não | Include line items. Off by default because it makes the answer much larger. |
| `include_linked` | boolean | Não | Include linked transactions (e.g. payments applied to an invoice). |
| `limit` | integer | Não | Records per page. Default 25, max 100. |
| `cursor` | string | Não | next_cursor from the previous answer, to get the next page. It expires about 20 seconds after that answer, so ask right away. Send only cursor and limit. |
| `fields` | string[] | Não | Return only these fields (qbXML names, e.g. ["FullName","Balance"]). Cuts the answer size a lot on big lists. |
| `filters` | object | Não | Extra filters as raw qbXML fields of this query, in any order (see quickbooks_desktop_describe). They override the friendly filters. |
| `txn_types` | string[] | Não | Transaction types to include, e.g. Invoice, Bill, Check, Deposit, JournalEntry. |

#### `quickbooks_desktop_list_transfers`

List transfers between accounts from QuickBooks Desktop. _(POST /api/quickbooks_desktop/list/transfers)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ids` | string[] | Não | TxnIDs to fetch. When set, other filters are ignored. |
| `ref_numbers` | string[] | Não | Document numbers to fetch (invoice number, check number…). When set, other filters are ignored. |
| `date_from` | string | Não | Transaction date from, YYYY-MM-DD. |
| `date_to` | string | Não | Transaction date to, YYYY-MM-DD. |
| `modified_since` | string | Não | Only transactions changed on or after this moment, YYYY-MM-DD or ISO datetime. |
| `modified_until` | string | Não | Only transactions changed on or before this moment, YYYY-MM-DD or ISO datetime. |
| `entity` | string | Não | Full name of the customer, vendor, employee or other name on the transaction. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |
| `paid_status` | string | Não | Invoices and bills only. (paid, unpaid, all) |
| `include_lines` | boolean | Não | Include line items. Off by default because it makes the answer much larger. |
| `include_linked` | boolean | Não | Include linked transactions (e.g. payments applied to an invoice). |
| `limit` | integer | Não | Records per page. Default 25, max 100. |
| `cursor` | string | Não | next_cursor from the previous answer, to get the next page. It expires about 20 seconds after that answer, so ask right away. Send only cursor and limit. |
| `fields` | string[] | Não | Return only these fields (qbXML names, e.g. ["FullName","Balance"]). Cuts the answer size a lot on big lists. |
| `filters` | object | Não | Extra filters as raw qbXML fields of this query, in any order (see quickbooks_desktop_describe). They override the friendly filters. |

#### `quickbooks_desktop_list_units_of_measure`

List unit of measure sets from QuickBooks Desktop. _(POST /api/quickbooks_desktop/list/units/of/measure)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ids` | string[] | Não | ListIDs to fetch. When set, other filters are ignored. |
| `names` | string[] | Não | Exact full names to fetch (e.g. "Acme Corp:Job 12"). When set, other filters are ignored. |
| `name_contains` | string | Não | Text the name must contain. |
| `active` | string | Não | Default: active only. (active, inactive, all) |
| `modified_since` | string | Não | Only records changed on or after this moment, YYYY-MM-DD or ISO datetime. |
| `modified_until` | string | Não | Only records changed on or before this moment, YYYY-MM-DD or ISO datetime. |
| `limit` | integer | Não | Records per page. Default 25, max 100. |
| `cursor` | string | Não | next_cursor from the previous answer, to get the next page. It expires about 20 seconds after that answer, so ask right away. Send only cursor and limit. |
| `fields` | string[] | Não | Return only these fields (qbXML names, e.g. ["FullName","Balance"]). Cuts the answer size a lot on big lists. |
| `filters` | object | Não | Extra filters as raw qbXML fields of this query, in any order (see quickbooks_desktop_describe). They override the friendly filters. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |

#### `quickbooks_desktop_list_vehicle_mileage`

List vehicle mileage entries from QuickBooks Desktop. _(POST /api/quickbooks_desktop/list/vehicle/mileage)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ids` | string[] | Não | TxnIDs to fetch. When set, other filters are ignored. |
| `ref_numbers` | string[] | Não | Document numbers to fetch (invoice number, check number…). When set, other filters are ignored. |
| `date_from` | string | Não | Transaction date from, YYYY-MM-DD. |
| `date_to` | string | Não | Transaction date to, YYYY-MM-DD. |
| `modified_since` | string | Não | Only transactions changed on or after this moment, YYYY-MM-DD or ISO datetime. |
| `modified_until` | string | Não | Only transactions changed on or before this moment, YYYY-MM-DD or ISO datetime. |
| `entity` | string | Não | Full name of the customer, vendor, employee or other name on the transaction. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |
| `paid_status` | string | Não | Invoices and bills only. (paid, unpaid, all) |
| `include_lines` | boolean | Não | Include line items. Off by default because it makes the answer much larger. |
| `include_linked` | boolean | Não | Include linked transactions (e.g. payments applied to an invoice). |
| `limit` | integer | Não | Records per page. Default 25, max 100. |
| `cursor` | string | Não | next_cursor from the previous answer, to get the next page. It expires about 20 seconds after that answer, so ask right away. Send only cursor and limit. |
| `fields` | string[] | Não | Return only these fields (qbXML names, e.g. ["FullName","Balance"]). Cuts the answer size a lot on big lists. |
| `filters` | object | Não | Extra filters as raw qbXML fields of this query, in any order (see quickbooks_desktop_describe). They override the friendly filters. |

#### `quickbooks_desktop_list_vehicles`

List vehicles from QuickBooks Desktop. _(POST /api/quickbooks_desktop/list/vehicles)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ids` | string[] | Não | ListIDs to fetch. When set, other filters are ignored. |
| `names` | string[] | Não | Exact full names to fetch (e.g. "Acme Corp:Job 12"). When set, other filters are ignored. |
| `name_contains` | string | Não | Text the name must contain. |
| `active` | string | Não | Default: active only. (active, inactive, all) |
| `modified_since` | string | Não | Only records changed on or after this moment, YYYY-MM-DD or ISO datetime. |
| `modified_until` | string | Não | Only records changed on or before this moment, YYYY-MM-DD or ISO datetime. |
| `limit` | integer | Não | Records per page. Default 25, max 100. |
| `cursor` | string | Não | next_cursor from the previous answer, to get the next page. It expires about 20 seconds after that answer, so ask right away. Send only cursor and limit. |
| `fields` | string[] | Não | Return only these fields (qbXML names, e.g. ["FullName","Balance"]). Cuts the answer size a lot on big lists. |
| `filters` | object | Não | Extra filters as raw qbXML fields of this query, in any order (see quickbooks_desktop_describe). They override the friendly filters. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |

#### `quickbooks_desktop_list_vendor_credits`

List vendor credits from QuickBooks Desktop. _(POST /api/quickbooks_desktop/list/vendor/credits)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ids` | string[] | Não | TxnIDs to fetch. When set, other filters are ignored. |
| `ref_numbers` | string[] | Não | Document numbers to fetch (invoice number, check number…). When set, other filters are ignored. |
| `date_from` | string | Não | Transaction date from, YYYY-MM-DD. |
| `date_to` | string | Não | Transaction date to, YYYY-MM-DD. |
| `modified_since` | string | Não | Only transactions changed on or after this moment, YYYY-MM-DD or ISO datetime. |
| `modified_until` | string | Não | Only transactions changed on or before this moment, YYYY-MM-DD or ISO datetime. |
| `entity` | string | Não | Full name of the customer, vendor, employee or other name on the transaction. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |
| `paid_status` | string | Não | Invoices and bills only. (paid, unpaid, all) |
| `include_lines` | boolean | Não | Include line items. Off by default because it makes the answer much larger. |
| `include_linked` | boolean | Não | Include linked transactions (e.g. payments applied to an invoice). |
| `limit` | integer | Não | Records per page. Default 25, max 100. |
| `cursor` | string | Não | next_cursor from the previous answer, to get the next page. It expires about 20 seconds after that answer, so ask right away. Send only cursor and limit. |
| `fields` | string[] | Não | Return only these fields (qbXML names, e.g. ["FullName","Balance"]). Cuts the answer size a lot on big lists. |
| `filters` | object | Não | Extra filters as raw qbXML fields of this query, in any order (see quickbooks_desktop_describe). They override the friendly filters. |

#### `quickbooks_desktop_list_vendor_types`

List vendor types from QuickBooks Desktop. _(POST /api/quickbooks_desktop/list/vendor/types)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ids` | string[] | Não | ListIDs to fetch. When set, other filters are ignored. |
| `names` | string[] | Não | Exact full names to fetch (e.g. "Acme Corp:Job 12"). When set, other filters are ignored. |
| `name_contains` | string | Não | Text the name must contain. |
| `active` | string | Não | Default: active only. (active, inactive, all) |
| `modified_since` | string | Não | Only records changed on or after this moment, YYYY-MM-DD or ISO datetime. |
| `modified_until` | string | Não | Only records changed on or before this moment, YYYY-MM-DD or ISO datetime. |
| `limit` | integer | Não | Records per page. Default 25, max 100. |
| `cursor` | string | Não | next_cursor from the previous answer, to get the next page. It expires about 20 seconds after that answer, so ask right away. Send only cursor and limit. |
| `fields` | string[] | Não | Return only these fields (qbXML names, e.g. ["FullName","Balance"]). Cuts the answer size a lot on big lists. |
| `filters` | object | Não | Extra filters as raw qbXML fields of this query, in any order (see quickbooks_desktop_describe). They override the friendly filters. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |

#### `quickbooks_desktop_list_vendors`

List vendors (name, contact, balance, 1099 flag) from QuickBooks Desktop. _(POST /api/quickbooks_desktop/list/vendors)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ids` | string[] | Não | ListIDs to fetch. When set, other filters are ignored. |
| `names` | string[] | Não | Exact full names to fetch (e.g. "Acme Corp:Job 12"). When set, other filters are ignored. |
| `name_contains` | string | Não | Text the name must contain. |
| `active` | string | Não | Default: active only. (active, inactive, all) |
| `modified_since` | string | Não | Only records changed on or after this moment, YYYY-MM-DD or ISO datetime. |
| `modified_until` | string | Não | Only records changed on or before this moment, YYYY-MM-DD or ISO datetime. |
| `limit` | integer | Não | Records per page. Default 25, max 100. |
| `cursor` | string | Não | next_cursor from the previous answer, to get the next page. It expires about 20 seconds after that answer, so ask right away. Send only cursor and limit. |
| `fields` | string[] | Não | Return only these fields (qbXML names, e.g. ["FullName","Balance"]). Cuts the answer size a lot on big lists. |
| `filters` | object | Não | Extra filters as raw qbXML fields of this query, in any order (see quickbooks_desktop_describe). They override the friendly filters. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |

#### `quickbooks_desktop_list_workers_comp_codes`

List workers comp codes from QuickBooks Desktop. _(POST /api/quickbooks_desktop/list/workers/comp/codes)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ids` | string[] | Não | ListIDs to fetch. When set, other filters are ignored. |
| `names` | string[] | Não | Exact full names to fetch (e.g. "Acme Corp:Job 12"). When set, other filters are ignored. |
| `name_contains` | string | Não | Text the name must contain. |
| `active` | string | Não | Default: active only. (active, inactive, all) |
| `modified_since` | string | Não | Only records changed on or after this moment, YYYY-MM-DD or ISO datetime. |
| `modified_until` | string | Não | Only records changed on or before this moment, YYYY-MM-DD or ISO datetime. |
| `limit` | integer | Não | Records per page. Default 25, max 100. |
| `cursor` | string | Não | next_cursor from the previous answer, to get the next page. It expires about 20 seconds after that answer, so ask right away. Send only cursor and limit. |
| `fields` | string[] | Não | Return only these fields (qbXML names, e.g. ["FullName","Balance"]). Cuts the answer size a lot on big lists. |
| `filters` | object | Não | Extra filters as raw qbXML fields of this query, in any order (see quickbooks_desktop_describe). They override the friendly filters. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |

#### `quickbooks_desktop_qbxml_read`

Escape hatch: run a raw qbXML document that contains only queries (requests ending in QueryRq) and get the parsed answer. _(POST /api/quickbooks_desktop/qbxml/read)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `qbxml` | string | Sim | Full document: <QBXML><QBXMLMsgsRq onError="stopOnError">…</QBXMLMsgsRq></QBXML>. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |

#### `quickbooks_desktop_qbxml_write`

Escape hatch: run any raw qbXML document, including requests that change data. _(POST /api/quickbooks_desktop/qbxml/write)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `qbxml` | string | Sim | Full document: <QBXML><QBXMLMsgsRq onError="stopOnError">…</QBXMLMsgsRq></QBXML>. |
| `confirm` | boolean | Sim | true only after the user saw exactly what will change and approved it. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |

#### `quickbooks_desktop_query`

Query ANY QuickBooks Desktop object, including the ones without a dedicated list tool (85 objects). _(POST /api/quickbooks_desktop/query)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `object` | string | Sim | Object to query. (ARRefundCreditCard, Account, BarCode, Bill, BillPaymentCheck, BillPaymentCreditCard, BillToPay, BillingRate, BuildAssembly, Charge, Check, Class, Company, CompanyActivity, CreditCardCharge, CreditCardCredit, CreditMemo, Currency, Customer, CustomerMsg, CustomerType, DataEventRecoveryInfo, DataExtDef, DateDrivenTerms, Deposit, Employee, Entity, Estimate, Form1099CategoryAccountMapping, Host, InventoryAdjustment, InventorySite, Invoice, Item, ItemAssembliesCanBuild, ItemDiscount, ItemFixedAsset, ItemGroup, ItemInventory, ItemInventoryAssembly, ItemNonInventory, ItemOtherCharge, ItemPayment, ItemReceipt, ItemSalesTax, ItemSalesTaxGroup, ItemService, ItemSites, ItemSubtotal, JobType, JournalEntry, Lead, ListDeleted, OtherName, PaymentMethod, PayrollItemNonWage, PayrollItemWage, Preferences, PriceLevel, PurchaseOrder, ReceivePayment, ReceivePaymentToDeposit, SalesOrder, SalesReceipt, SalesRep, SalesTaxCode, SalesTaxPayable, SalesTaxPaymentCheck, ShipMethod, StandardTerms, Template, Terms, TimeTracking, ToDo, Transaction, Transfer, TransferInventory, TxnDeleted, UnitOfMeasureSet, Vehicle, VehicleMileage, Vendor, VendorCredit, VendorType, WorkersCompCode) |
| `filters` | object | Não | Extra filters as raw qbXML fields of this query, in any order (see quickbooks_desktop_describe). They override the friendly filters. |
| `limit` | integer | Não | Records per page. Default 25, max 100. |
| `cursor` | string | Não | next_cursor from the previous answer, to get the next page. It expires about 20 seconds after that answer, so ask right away. Send only cursor and limit. |
| `fields` | string[] | Não | Return only these fields (qbXML names, e.g. ["FullName","Balance"]). Cuts the answer size a lot on big lists. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |

#### `quickbooks_desktop_report`

Run a QuickBooks Desktop report and get it as a table (columns and rows, with subtotal and total rows marked). _(POST /api/quickbooks_desktop/report)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `report` | string | Sim | Report to run, e.g. ProfitAndLossStandard, BalanceSheetStandard, ARAgingSummary, APAgingDetail, TrialBalance, GeneralLedger. (1099Detail, APAgingDetail, APAgingSummary, ARAgingDetail, ARAgingSummary, AuditTrail, BalanceSheetBudgetOverview, BalanceSheetBudgetVsActual, BalanceSheetByClass, BalanceSheetDetail, BalanceSheetPrevYearComp, BalanceSheetStandard, BalanceSheetSummary, CheckDetail, CollectionsReport, CustomSummary, CustomTxnDetail, CustomerBalanceDetail, CustomerBalanceSummary, DepositDetail, EmployeeEarningsSummary, EmployeeStateTaxesDetail, EstimatesByJob, ExpenseByVendorDetail, ExpenseByVendorSummary, GeneralLedger, IncomeByCustomerDetail, IncomeByCustomerSummary, IncomeTaxDetail, IncomeTaxSummary, InventoryStockStatusByItem, InventoryStockStatusByVendor, InventoryValuationDetail, InventoryValuationSummary, InventoryValuationSummaryBySite, ItemEstimatesVsActuals, ItemProfitability, JobEstimatesVsActualsDetail, JobEstimatesVsActualsSummary, JobProfitabilityDetail, JobProfitabilitySummary, JobProgressInvoicesVsEstimates, Journal, LotNumberInStockBySite, MissingChecks, OpenInvoices, OpenPOs, OpenPOsByJob, OpenSalesOrderByCustomer, OpenSalesOrderByItem, PayrollItemDetail, PayrollLiabilityBalances, PayrollReviewDetail, PayrollSummary, PayrollTransactionDetail, PayrollTransactionsByPayee, PendingSales, PhysicalInventoryWorksheet, ProfitAndLossBudgetOverview, ProfitAndLossBudgetPerformance, ProfitAndLossBudgetVsActual, ProfitAndLossByClass, ProfitAndLossByJob, ProfitAndLossDetail, ProfitAndLossPrevYearComp, ProfitAndLossStandard, ProfitAndLossYTDComp, PurchaseByItemDetail, PurchaseByItemSummary, PurchaseByVendorDetail, PurchaseByVendorSummary, SalesByCustomerDetail, SalesByCustomerSummary, SalesByItemDetail, SalesByItemSummary, SalesByRepDetail, SalesByRepSummary, SalesTaxLiability, SalesTaxRevenueSummary, SerialNumberInStockBySite, TimeByItem, TimeByJobDetail, TimeByJobSummary, TimeByName, TrialBalance, TxnDetailByAccount, TxnListByCustomer, TxnListByDate, TxnListByVendor, UnbilledCostsByJob, UnpaidBillsDetail, VendorBalanceDetail, VendorBalanceSummary) |
| `date_from` | string | Não | Period start, YYYY-MM-DD. |
| `date_to` | string | Não | Period end, YYYY-MM-DD. |
| `date_macro` | string | Não | Instead of dates: ThisMonth, LastMonth, ThisQuarter, ThisYear, ThisYearToDate, LastYear, All… |
| `basis` | string | Não |  (accrual, cash) |
| `summarize_by` | string | Não | Column breakdown: Month, Quarter, Year, Customer, Class, TotalOnly… |
| `options` | object | Não | Other raw qbXML fields of the report request (filters by account, entity, class…). See quickbooks_desktop_describe. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |

#### `quickbooks_desktop_status`

Check whether the QuickBooks Desktop connection is live: last contact from the Web Connector, company file, QuickBooks version and last error. _(POST /api/quickbooks_desktop/status)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |

#### `quickbooks_desktop_update`

Update existing records in QuickBooks Desktop. _(POST /api/quickbooks_desktop/update)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `object` | string | Sim | Object to update, e.g. Customer, Invoice, Bill, ItemInventory. (Account, Bill, BillPaymentCheck, BuildAssembly, Charge, Check, Class, ClearedStatus, CreditCardCharge, CreditCardCredit, CreditMemo, Currency, Customer, DataExt, DataExtDef, Deposit, Employee, Estimate, Form1099CategoryAccountMapping, InventoryAdjustment, InventorySite, Invoice, ItemDiscount, ItemFixedAsset, ItemGroup, ItemInventory, ItemInventoryAssembly, ItemNonInventory, ItemOtherCharge, ItemPayment, ItemReceipt, ItemSalesTax, ItemSalesTaxGroup, ItemService, ItemSubtotal, JournalEntry, Lead, ListDisplay, OtherName, PriceLevel, PurchaseOrder, ReceivePayment, SalesOrder, SalesReceipt, SalesRep, SalesTaxCode, SalesTaxPaymentCheck, TimeTracking, ToDo, Transfer, TransferInventory, TxnDisplay, Vehicle, Vendor, VendorCredit, WorkersCompCode) |
| `records` | object[] | Sim | Records to update. Each record is a JSON object with qbXML field names, in any order (the server puts them in the order QuickBooks requires). Call quickbooks_desktop_describe first to see the fields. References use {"FullName": "..."} or {"ListID": "..."}; repeat a line by passing an array. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |

#### `quickbooks_desktop_void`

Void transactions in QuickBooks Desktop: the amount goes to zero and the record stays for the audit trail. _(POST /api/quickbooks_desktop/void)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `type` | string | Sim | Transaction type, e.g. Invoice, Check, Bill. (ARRefundCreditCard, Bill, BillPaymentCheck, BillPaymentCreditCard, Charge, Check, CreditCardCharge, CreditCardCredit, CreditMemo, Deposit, InventoryAdjustment, Invoice, ItemReceipt, JournalEntry, SalesReceipt, VendorCredit) |
| `ids` | string[] | Sim | TxnIDs to void. |
| `confirm` | boolean | Sim | true only after the user saw exactly what will change and approved it. |
| `account` | string | Não | When several company files are connected: connection id or name (see quickbooks_desktop_list_company_files). Omit when there is only one. |

---

Este MCP também funciona via **conexão MCP** (Claude / Cursor) em `https://api.mcp.ai/p_quickbooks_desktop` — veja o [README](../../README.md). A skill acima é pra consumir a **REST API** direto (agente próprio / código).
