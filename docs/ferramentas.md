# Ferramentas

MCP.AI connector for QuickBooks Desktop expõe 65 ferramentas.

### 1. `quickbooks_desktop_list_company_files`
**Input**: nenhum input

List the QuickBooks Desktop company files connected here (id and name).

### 2. `quickbooks_desktop_status`
**Input**: `account` (opcional)

Check whether the QuickBooks Desktop connection is live: last contact from the Web Connector, company file, QuickBooks version and last error.

### 3. `quickbooks_desktop_company`
**Input**: `account` (opcional)

Company information from QuickBooks Desktop: legal name, address, fiscal year, tax form, QuickBooks product and version, enabled features (multicurrency, inventory, classes, sales tax) and preferences.

### 4. `quickbooks_desktop_list_customers`
**Input**: `ids` (opcional), `names` (opcional), `name_contains` (opcional), `active` (opcional), `modified_since` (opcional), `modified_until` (opcional), `limit` (opcional), `cursor` (opcional), `fields` (opcional), `filters` (opcional), `account` (opcional)

List customers and jobs (name, contact, balance, terms) from QuickBooks Desktop.

### 5. `quickbooks_desktop_list_vendors`
**Input**: `ids` (opcional), `names` (opcional), `name_contains` (opcional), `active` (opcional), `modified_since` (opcional), `modified_until` (opcional), `limit` (opcional), `cursor` (opcional), `fields` (opcional), `filters` (opcional), `account` (opcional)

List vendors (name, contact, balance, 1099 flag) from QuickBooks Desktop.

### 6. `quickbooks_desktop_list_employees`
**Input**: `ids` (opcional), `names` (opcional), `name_contains` (opcional), `active` (opcional), `modified_since` (opcional), `modified_until` (opcional), `limit` (opcional), `cursor` (opcional), `fields` (opcional), `filters` (opcional), `account` (opcional)

List employees from QuickBooks Desktop.

### 7. `quickbooks_desktop_list_other_names`
**Input**: `ids` (opcional), `names` (opcional), `name_contains` (opcional), `active` (opcional), `modified_since` (opcional), `modified_until` (opcional), `limit` (opcional), `cursor` (opcional), `fields` (opcional), `filters` (opcional), `account` (opcional)

List other names from QuickBooks Desktop.

### 8. `quickbooks_desktop_list_accounts`
**Input**: `ids` (opcional), `names` (opcional), `name_contains` (opcional), `active` (opcional), `modified_since` (opcional), `modified_until` (opcional), `limit` (opcional), `cursor` (opcional), `fields` (opcional), `filters` (opcional), `account` (opcional)

List the chart of accounts with type and balance from QuickBooks Desktop.

### 9. `quickbooks_desktop_list_items`
**Input**: `ids` (opcional), `names` (opcional), `name_contains` (opcional), `active` (opcional), `modified_since` (opcional), `modified_until` (opcional), `limit` (opcional), `cursor` (opcional), `fields` (opcional), `filters` (opcional), `account` (opcional)

List items of every type (service, inventory, non-inventory, assembly, discount, group, tax…) from QuickBooks Desktop.

### 10. `quickbooks_desktop_list_inventory_items`
**Input**: `ids` (opcional), `names` (opcional), `name_contains` (opcional), `active` (opcional), `modified_since` (opcional), `modified_until` (opcional), `limit` (opcional), `cursor` (opcional), `fields` (opcional), `filters` (opcional), `account` (opcional)

List inventory items with quantity on hand, cost and price from QuickBooks Desktop.

### 11. `quickbooks_desktop_list_service_items`
**Input**: `ids` (opcional), `names` (opcional), `name_contains` (opcional), `active` (opcional), `modified_since` (opcional), `modified_until` (opcional), `limit` (opcional), `cursor` (opcional), `fields` (opcional), `filters` (opcional), `account` (opcional)

List service items with rate and income account from QuickBooks Desktop.

### 12. `quickbooks_desktop_list_assembly_items`
**Input**: `ids` (opcional), `names` (opcional), `name_contains` (opcional), `active` (opcional), `modified_since` (opcional), `modified_until` (opcional), `limit` (opcional), `cursor` (opcional), `fields` (opcional), `filters` (opcional), `account` (opcional)

List inventory assembly items with their bill of materials from QuickBooks Desktop.

### 13. `quickbooks_desktop_list_classes`
**Input**: `ids` (opcional), `names` (opcional), `name_contains` (opcional), `active` (opcional), `modified_since` (opcional), `modified_until` (opcional), `limit` (opcional), `cursor` (opcional), `fields` (opcional), `filters` (opcional), `account` (opcional)

List classes from QuickBooks Desktop.

### 14. `quickbooks_desktop_list_terms`
**Input**: `ids` (opcional), `names` (opcional), `name_contains` (opcional), `active` (opcional), `modified_since` (opcional), `modified_until` (opcional), `limit` (opcional), `cursor` (opcional), `fields` (opcional), `filters` (opcional), `account` (opcional)

List payment terms from QuickBooks Desktop.

### 15. `quickbooks_desktop_list_payment_methods`
**Input**: `ids` (opcional), `names` (opcional), `name_contains` (opcional), `active` (opcional), `modified_since` (opcional), `modified_until` (opcional), `limit` (opcional), `cursor` (opcional), `fields` (opcional), `filters` (opcional), `account` (opcional)

List payment methods from QuickBooks Desktop.

### 16. `quickbooks_desktop_list_sales_reps`
**Input**: `ids` (opcional), `names` (opcional), `name_contains` (opcional), `active` (opcional), `modified_since` (opcional), `modified_until` (opcional), `limit` (opcional), `cursor` (opcional), `fields` (opcional), `filters` (opcional), `account` (opcional)

List sales reps from QuickBooks Desktop.

### 17. `quickbooks_desktop_list_sales_tax_codes`
**Input**: `ids` (opcional), `names` (opcional), `name_contains` (opcional), `active` (opcional), `modified_since` (opcional), `modified_until` (opcional), `limit` (opcional), `cursor` (opcional), `fields` (opcional), `filters` (opcional), `account` (opcional)

List sales tax codes from QuickBooks Desktop.

### 18. `quickbooks_desktop_list_customer_types`
**Input**: `ids` (opcional), `names` (opcional), `name_contains` (opcional), `active` (opcional), `modified_since` (opcional), `modified_until` (opcional), `limit` (opcional), `cursor` (opcional), `fields` (opcional), `filters` (opcional), `account` (opcional)

List customer types from QuickBooks Desktop.

### 19. `quickbooks_desktop_list_vendor_types`
**Input**: `ids` (opcional), `names` (opcional), `name_contains` (opcional), `active` (opcional), `modified_since` (opcional), `modified_until` (opcional), `limit` (opcional), `cursor` (opcional), `fields` (opcional), `filters` (opcional), `account` (opcional)

List vendor types from QuickBooks Desktop.

### 20. `quickbooks_desktop_list_job_types`
**Input**: `ids` (opcional), `names` (opcional), `name_contains` (opcional), `active` (opcional), `modified_since` (opcional), `modified_until` (opcional), `limit` (opcional), `cursor` (opcional), `fields` (opcional), `filters` (opcional), `account` (opcional)

List job types from QuickBooks Desktop.

### 21. `quickbooks_desktop_list_price_levels`
**Input**: `ids` (opcional), `names` (opcional), `name_contains` (opcional), `active` (opcional), `modified_since` (opcional), `modified_until` (opcional), `limit` (opcional), `cursor` (opcional), `fields` (opcional), `filters` (opcional), `account` (opcional)

List price levels from QuickBooks Desktop.

### 22. `quickbooks_desktop_list_currencies`
**Input**: `ids` (opcional), `names` (opcional), `name_contains` (opcional), `active` (opcional), `modified_since` (opcional), `modified_until` (opcional), `limit` (opcional), `cursor` (opcional), `fields` (opcional), `filters` (opcional), `account` (opcional)

List currencies and exchange rates (multicurrency files) from QuickBooks Desktop.

### 23. `quickbooks_desktop_list_inventory_sites`
**Input**: `ids` (opcional), `names` (opcional), `name_contains` (opcional), `active` (opcional), `modified_since` (opcional), `modified_until` (opcional), `limit` (opcional), `cursor` (opcional), `fields` (opcional), `filters` (opcional), `account` (opcional)

List inventory sites (Enterprise advanced inventory) from QuickBooks Desktop.

### 24. `quickbooks_desktop_list_units_of_measure`
**Input**: `ids` (opcional), `names` (opcional), `name_contains` (opcional), `active` (opcional), `modified_since` (opcional), `modified_until` (opcional), `limit` (opcional), `cursor` (opcional), `fields` (opcional), `filters` (opcional), `account` (opcional)

List unit of measure sets from QuickBooks Desktop.

### 25. `quickbooks_desktop_list_ship_methods`
**Input**: `ids` (opcional), `names` (opcional), `name_contains` (opcional), `active` (opcional), `modified_since` (opcional), `modified_until` (opcional), `limit` (opcional), `cursor` (opcional), `fields` (opcional), `filters` (opcional), `account` (opcional)

List shipping methods from QuickBooks Desktop.

### 26. `quickbooks_desktop_list_templates`
**Input**: `ids` (opcional), `names` (opcional), `name_contains` (opcional), `active` (opcional), `modified_since` (opcional), `modified_until` (opcional), `limit` (opcional), `cursor` (opcional), `fields` (opcional), `filters` (opcional), `account` (opcional)

List form templates from QuickBooks Desktop.

### 27. `quickbooks_desktop_list_todos`
**Input**: `ids` (opcional), `names` (opcional), `name_contains` (opcional), `active` (opcional), `modified_since` (opcional), `modified_until` (opcional), `limit` (opcional), `cursor` (opcional), `fields` (opcional), `filters` (opcional), `account` (opcional)

List to-do notes from QuickBooks Desktop.

### 28. `quickbooks_desktop_list_vehicles`
**Input**: `ids` (opcional), `names` (opcional), `name_contains` (opcional), `active` (opcional), `modified_since` (opcional), `modified_until` (opcional), `limit` (opcional), `cursor` (opcional), `fields` (opcional), `filters` (opcional), `account` (opcional)

List vehicles from QuickBooks Desktop.

### 29. `quickbooks_desktop_list_payroll_wage_items`
**Input**: `ids` (opcional), `names` (opcional), `name_contains` (opcional), `active` (opcional), `modified_since` (opcional), `modified_until` (opcional), `limit` (opcional), `cursor` (opcional), `fields` (opcional), `filters` (opcional), `account` (opcional)

List payroll wage items from QuickBooks Desktop.

### 30. `quickbooks_desktop_list_workers_comp_codes`
**Input**: `ids` (opcional), `names` (opcional), `name_contains` (opcional), `active` (opcional), `modified_since` (opcional), `modified_until` (opcional), `limit` (opcional), `cursor` (opcional), `fields` (opcional), `filters` (opcional), `account` (opcional)

List workers comp codes from QuickBooks Desktop.

### 31. `quickbooks_desktop_list_invoices`
**Input**: `ids` (opcional), `ref_numbers` (opcional), `date_from` (opcional), `date_to` (opcional), `modified_since` (opcional), `modified_until` (opcional), `entity` (opcional), `account` (opcional), `paid_status` (opcional), `include_lines` (opcional), `include_linked` (opcional), `limit` (opcional), `cursor` (opcional), `fields` (opcional), `filters` (opcional)

List invoices (customer, date, due date, lines, balance remaining, paid status) from QuickBooks Desktop.

### 32. `quickbooks_desktop_list_estimates`
**Input**: `ids` (opcional), `ref_numbers` (opcional), `date_from` (opcional), `date_to` (opcional), `modified_since` (opcional), `modified_until` (opcional), `entity` (opcional), `account` (opcional), `paid_status` (opcional), `include_lines` (opcional), `include_linked` (opcional), `limit` (opcional), `cursor` (opcional), `fields` (opcional), `filters` (opcional)

List estimates from QuickBooks Desktop.

### 33. `quickbooks_desktop_list_sales_orders`
**Input**: `ids` (opcional), `ref_numbers` (opcional), `date_from` (opcional), `date_to` (opcional), `modified_since` (opcional), `modified_until` (opcional), `entity` (opcional), `account` (opcional), `paid_status` (opcional), `include_lines` (opcional), `include_linked` (opcional), `limit` (opcional), `cursor` (opcional), `fields` (opcional), `filters` (opcional)

List sales orders from QuickBooks Desktop.

### 34. `quickbooks_desktop_list_sales_receipts`
**Input**: `ids` (opcional), `ref_numbers` (opcional), `date_from` (opcional), `date_to` (opcional), `modified_since` (opcional), `modified_until` (opcional), `entity` (opcional), `account` (opcional), `paid_status` (opcional), `include_lines` (opcional), `include_linked` (opcional), `limit` (opcional), `cursor` (opcional), `fields` (opcional), `filters` (opcional)

List sales receipts from QuickBooks Desktop.

### 35. `quickbooks_desktop_list_credit_memos`
**Input**: `ids` (opcional), `ref_numbers` (opcional), `date_from` (opcional), `date_to` (opcional), `modified_since` (opcional), `modified_until` (opcional), `entity` (opcional), `account` (opcional), `paid_status` (opcional), `include_lines` (opcional), `include_linked` (opcional), `limit` (opcional), `cursor` (opcional), `fields` (opcional), `filters` (opcional)

List credit memos from QuickBooks Desktop.

### 36. `quickbooks_desktop_list_received_payments`
**Input**: `ids` (opcional), `ref_numbers` (opcional), `date_from` (opcional), `date_to` (opcional), `modified_since` (opcional), `modified_until` (opcional), `entity` (opcional), `account` (opcional), `paid_status` (opcional), `include_lines` (opcional), `include_linked` (opcional), `limit` (opcional), `cursor` (opcional), `fields` (opcional), `filters` (opcional)

List customer payments and the invoices they were applied to from QuickBooks Desktop.

### 37. `quickbooks_desktop_list_statement_charges`
**Input**: `ids` (opcional), `ref_numbers` (opcional), `date_from` (opcional), `date_to` (opcional), `modified_since` (opcional), `modified_until` (opcional), `entity` (opcional), `account` (opcional), `paid_status` (opcional), `include_lines` (opcional), `include_linked` (opcional), `limit` (opcional), `cursor` (opcional), `fields` (opcional), `filters` (opcional)

List statement charges from QuickBooks Desktop.

### 38. `quickbooks_desktop_list_bills`
**Input**: `ids` (opcional), `ref_numbers` (opcional), `date_from` (opcional), `date_to` (opcional), `modified_since` (opcional), `modified_until` (opcional), `entity` (opcional), `account` (opcional), `paid_status` (opcional), `include_lines` (opcional), `include_linked` (opcional), `limit` (opcional), `cursor` (opcional), `fields` (opcional), `filters` (opcional)

List vendor bills (vendor, due date, amount due, paid status, expense and item lines) from QuickBooks Desktop.

### 39. `quickbooks_desktop_list_bill_payment_checks`
**Input**: `ids` (opcional), `ref_numbers` (opcional), `date_from` (opcional), `date_to` (opcional), `modified_since` (opcional), `modified_until` (opcional), `entity` (opcional), `account` (opcional), `paid_status` (opcional), `include_lines` (opcional), `include_linked` (opcional), `limit` (opcional), `cursor` (opcional), `fields` (opcional), `filters` (opcional)

List bill payments made by check from QuickBooks Desktop.

### 40. `quickbooks_desktop_list_bill_payment_credit_cards`
**Input**: `ids` (opcional), `ref_numbers` (opcional), `date_from` (opcional), `date_to` (opcional), `modified_since` (opcional), `modified_until` (opcional), `entity` (opcional), `account` (opcional), `paid_status` (opcional), `include_lines` (opcional), `include_linked` (opcional), `limit` (opcional), `cursor` (opcional), `fields` (opcional), `filters` (opcional)

List bill payments made by credit card from QuickBooks Desktop.

### 41. `quickbooks_desktop_list_vendor_credits`
**Input**: `ids` (opcional), `ref_numbers` (opcional), `date_from` (opcional), `date_to` (opcional), `modified_since` (opcional), `modified_until` (opcional), `entity` (opcional), `account` (opcional), `paid_status` (opcional), `include_lines` (opcional), `include_linked` (opcional), `limit` (opcional), `cursor` (opcional), `fields` (opcional), `filters` (opcional)

List vendor credits from QuickBooks Desktop.

### 42. `quickbooks_desktop_list_purchase_orders`
**Input**: `ids` (opcional), `ref_numbers` (opcional), `date_from` (opcional), `date_to` (opcional), `modified_since` (opcional), `modified_until` (opcional), `entity` (opcional), `account` (opcional), `paid_status` (opcional), `include_lines` (opcional), `include_linked` (opcional), `limit` (opcional), `cursor` (opcional), `fields` (opcional), `filters` (opcional)

List purchase orders from QuickBooks Desktop.

### 43. `quickbooks_desktop_list_item_receipts`
**Input**: `ids` (opcional), `ref_numbers` (opcional), `date_from` (opcional), `date_to` (opcional), `modified_since` (opcional), `modified_until` (opcional), `entity` (opcional), `account` (opcional), `paid_status` (opcional), `include_lines` (opcional), `include_linked` (opcional), `limit` (opcional), `cursor` (opcional), `fields` (opcional), `filters` (opcional)

List item receipts from QuickBooks Desktop.

### 44. `quickbooks_desktop_list_checks`
**Input**: `ids` (opcional), `ref_numbers` (opcional), `date_from` (opcional), `date_to` (opcional), `modified_since` (opcional), `modified_until` (opcional), `entity` (opcional), `account` (opcional), `paid_status` (opcional), `include_lines` (opcional), `include_linked` (opcional), `limit` (opcional), `cursor` (opcional), `fields` (opcional), `filters` (opcional)

List checks from QuickBooks Desktop.

### 45. `quickbooks_desktop_list_credit_card_charges`
**Input**: `ids` (opcional), `ref_numbers` (opcional), `date_from` (opcional), `date_to` (opcional), `modified_since` (opcional), `modified_until` (opcional), `entity` (opcional), `account` (opcional), `paid_status` (opcional), `include_lines` (opcional), `include_linked` (opcional), `limit` (opcional), `cursor` (opcional), `fields` (opcional), `filters` (opcional)

List credit card charges from QuickBooks Desktop.

### 46. `quickbooks_desktop_list_credit_card_credits`
**Input**: `ids` (opcional), `ref_numbers` (opcional), `date_from` (opcional), `date_to` (opcional), `modified_since` (opcional), `modified_until` (opcional), `entity` (opcional), `account` (opcional), `paid_status` (opcional), `include_lines` (opcional), `include_linked` (opcional), `limit` (opcional), `cursor` (opcional), `fields` (opcional), `filters` (opcional)

List credit card credits from QuickBooks Desktop.

### 47. `quickbooks_desktop_list_deposits`
**Input**: `ids` (opcional), `ref_numbers` (opcional), `date_from` (opcional), `date_to` (opcional), `modified_since` (opcional), `modified_until` (opcional), `entity` (opcional), `account` (opcional), `paid_status` (opcional), `include_lines` (opcional), `include_linked` (opcional), `limit` (opcional), `cursor` (opcional), `fields` (opcional), `filters` (opcional)

List bank deposits from QuickBooks Desktop.

### 48. `quickbooks_desktop_list_transfers`
**Input**: `ids` (opcional), `ref_numbers` (opcional), `date_from` (opcional), `date_to` (opcional), `modified_since` (opcional), `modified_until` (opcional), `entity` (opcional), `account` (opcional), `paid_status` (opcional), `include_lines` (opcional), `include_linked` (opcional), `limit` (opcional), `cursor` (opcional), `fields` (opcional), `filters` (opcional)

List transfers between accounts from QuickBooks Desktop.

### 49. `quickbooks_desktop_list_journal_entries`
**Input**: `ids` (opcional), `ref_numbers` (opcional), `date_from` (opcional), `date_to` (opcional), `modified_since` (opcional), `modified_until` (opcional), `entity` (opcional), `account` (opcional), `paid_status` (opcional), `include_lines` (opcional), `include_linked` (opcional), `limit` (opcional), `cursor` (opcional), `fields` (opcional), `filters` (opcional)

List general journal entries with debit and credit lines from QuickBooks Desktop.

### 50. `quickbooks_desktop_list_sales_tax_payments`
**Input**: `ids` (opcional), `ref_numbers` (opcional), `date_from` (opcional), `date_to` (opcional), `modified_since` (opcional), `modified_until` (opcional), `entity` (opcional), `account` (opcional), `paid_status` (opcional), `include_lines` (opcional), `include_linked` (opcional), `limit` (opcional), `cursor` (opcional), `fields` (opcional), `filters` (opcional)

List sales tax payment checks from QuickBooks Desktop.

### 51. `quickbooks_desktop_list_inventory_adjustments`
**Input**: `ids` (opcional), `ref_numbers` (opcional), `date_from` (opcional), `date_to` (opcional), `modified_since` (opcional), `modified_until` (opcional), `entity` (opcional), `account` (opcional), `paid_status` (opcional), `include_lines` (opcional), `include_linked` (opcional), `limit` (opcional), `cursor` (opcional), `fields` (opcional), `filters` (opcional)

List inventory adjustments from QuickBooks Desktop.

### 52. `quickbooks_desktop_list_build_assemblies`
**Input**: `ids` (opcional), `ref_numbers` (opcional), `date_from` (opcional), `date_to` (opcional), `modified_since` (opcional), `modified_until` (opcional), `entity` (opcional), `account` (opcional), `paid_status` (opcional), `include_lines` (opcional), `include_linked` (opcional), `limit` (opcional), `cursor` (opcional), `fields` (opcional), `filters` (opcional)

List build assembly transactions from QuickBooks Desktop.

### 53. `quickbooks_desktop_list_inventory_transfers`
**Input**: `ids` (opcional), `ref_numbers` (opcional), `date_from` (opcional), `date_to` (opcional), `modified_since` (opcional), `modified_until` (opcional), `entity` (opcional), `account` (opcional), `paid_status` (opcional), `include_lines` (opcional), `include_linked` (opcional), `limit` (opcional), `cursor` (opcional), `fields` (opcional), `filters` (opcional)

List inventory transfers between sites from QuickBooks Desktop.

### 54. `quickbooks_desktop_list_time_entries`
**Input**: `ids` (opcional), `ref_numbers` (opcional), `date_from` (opcional), `date_to` (opcional), `modified_since` (opcional), `modified_until` (opcional), `entity` (opcional), `account` (opcional), `paid_status` (opcional), `include_lines` (opcional), `include_linked` (opcional), `limit` (opcional), `cursor` (opcional), `fields` (opcional), `filters` (opcional)

List time tracking entries from QuickBooks Desktop.

### 55. `quickbooks_desktop_list_vehicle_mileage`
**Input**: `ids` (opcional), `ref_numbers` (opcional), `date_from` (opcional), `date_to` (opcional), `modified_since` (opcional), `modified_until` (opcional), `entity` (opcional), `account` (opcional), `paid_status` (opcional), `include_lines` (opcional), `include_linked` (opcional), `limit` (opcional), `cursor` (opcional), `fields` (opcional), `filters` (opcional)

List vehicle mileage entries from QuickBooks Desktop.

### 56. `quickbooks_desktop_list_transactions`
**Input**: `ids` (opcional), `ref_numbers` (opcional), `date_from` (opcional), `date_to` (opcional), `modified_since` (opcional), `modified_until` (opcional), `entity` (opcional), `account` (opcional), `paid_status` (opcional), `include_lines` (opcional), `include_linked` (opcional), `limit` (opcional), `cursor` (opcional), `fields` (opcional), `filters` (opcional), `txn_types` (opcional)

List transactions of ANY type in one call (type, date, entity, account, amount).

### 57. `quickbooks_desktop_query`
**Input**: `object`, `filters` (opcional), `limit` (opcional), `cursor` (opcional), `fields` (opcional), `account` (opcional)

Query ANY QuickBooks Desktop object, including the ones without a dedicated list tool (85 objects).

### 58. `quickbooks_desktop_report`
**Input**: `report`, `date_from` (opcional), `date_to` (opcional), `date_macro` (opcional), `basis` (opcional), `summarize_by` (opcional), `options` (opcional), `account` (opcional)

Run a QuickBooks Desktop report and get it as a table (columns and rows, with subtotal and total rows marked).

### 59. `quickbooks_desktop_describe`
**Input**: `operation` (opcional), `path` (opcional), `depth` (opcional), `list` (opcional), `account` (opcional)

Show what QuickBooks Desktop operations exist and the exact fields of one of them, so you can build the JSON for query, report, create or update.

### 60. `quickbooks_desktop_qbxml_read`
**Input**: `qbxml`, `account` (opcional)

Escape hatch: run a raw qbXML document that contains only queries (requests ending in QueryRq) and get the parsed answer.

### 61. `quickbooks_desktop_create`
**Input**: `object`, `records`, `account` (opcional)

Create records in QuickBooks Desktop: invoices, bills, customers, vendors, items, payments, checks, journal entries, estimates, purchase orders, time entries and 58 more.

### 62. `quickbooks_desktop_update`
**Input**: `object`, `records`, `account` (opcional)

Update existing records in QuickBooks Desktop.

### 63. `quickbooks_desktop_delete`
**Input**: `type`, `ids`, `confirm`, `account` (opcional)

Permanently delete list records or transactions from QuickBooks Desktop.

### 64. `quickbooks_desktop_void`
**Input**: `type`, `ids`, `confirm`, `account` (opcional)

Void transactions in QuickBooks Desktop: the amount goes to zero and the record stays for the audit trail.

### 65. `quickbooks_desktop_qbxml_write`
**Input**: `qbxml`, `confirm`, `account` (opcional)

Escape hatch: run any raw qbXML document, including requests that change data.

## Prompts de exemplo

```
Quais faturas estão vencidas há mais de 30 dias, por cliente?
Rode o DRE deste ano por mês
Quanto temos a pagar a fornecedores nesta semana?
Crie uma fatura para a Acme com 10 horas de consultoria
```
