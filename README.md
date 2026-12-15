# MCP.AI connector for QuickBooks Desktop (unofficial)

### QuickBooks Desktop in Claude, ChatGPT and AI agents, through the Web Connector

> ⚠️ MCP.AI is not affiliated with, sponsored or endorsed by Intuit. QuickBooks is a registered trademark of Intuit Inc. and is mentioned only to indicate which product this connector works with. Access happens through the QuickBooks Web Connector, on the customer's own computer.

Connect **QuickBooks Desktop** (Pro, Premier and Enterprise) to Claude, ChatGPT and AI agents. Look up invoices, bills, customers and inventory, run 93 reports and create entries, straight from your company file. It works through the QuickBooks Web Connector that already ships with QuickBooks: nothing new to install.

- 📒 **Pro, Premier and Enterprise** for Windows, any year that has the Web Connector
- 🔎 **53 ready-made lists**: invoices, bills, customers, vendors, items, checks, journal entries and more
- 📊 **93 reports as tables**: profit and loss, balance sheet, trial balance, aging, sales by customer, general ledger
- ✍️ **Creates and updates** over 60 record types. Deleting and voiding ask for confirmation
- 🧩 **Covers all of qbXML 13.0**: the server puts fields in the order QuickBooks requires
- 🖥️ **Nothing new on the computer**: it uses Intuit's own Web Connector

[Versão em português](README.pt.md) · [Full docs (PT-BR)](docs/) · [Agent skill](skills/)

---

## One-click install

### Claude (Web and Desktop)

Anthropic unified MCP installation at `claude.ai/customize/connectors`. **The same link works for Claude Web and Claude Desktop** (just be logged in):

[➕ Open in Claude and connect](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

**Manual** (if the deeplink does not open): [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Add custom connector** → paste **Name** `MCP.AI connector for QuickBooks Desktop` and **URL** `https://api.mcp.ai/p_quickbooks_desktop`.

### Cursor

[➕ Install MCP.AI connector for QuickBooks Desktop in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=quickbooks_desktop&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9xdWlja2Jvb2tzX2Rlc2t0b3AifQ==)

### VS Code (Copilot Chat)

[➕ Install MCP.AI connector for QuickBooks Desktop in VS Code](vscode:mcp/install?name=quickbooks_desktop&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_quickbooks_desktop%22%7D)

### ChatGPT, Manus, OpenClaw and 40+ other clients

Works with any MCP client that speaks **MCP over HTTP**. The server URL is always:

```
https://api.mcp.ai/p_quickbooks_desktop
```

Per-client details: [INSTALL.md](INSTALL.md).

---

## Example prompts

```
Which invoices are more than 30 days overdue, by customer?
Run this year's profit and loss by month
How much do we owe vendors this week?
Create an invoice for Acme with 10 hours of consulting
```

---

## 65 tools available

| Tool | Description |
|---|---|
| `quickbooks_desktop_list_company_files` | List the QuickBooks Desktop company files connected here (id and name). |
| `quickbooks_desktop_status` | Check whether the QuickBooks Desktop connection is live: last contact from the Web Connector, company file, QuickBooks version and last error. |
| `quickbooks_desktop_company` | Company information from QuickBooks Desktop: legal name, address, fiscal year, tax form, QuickBooks product and version, enabled features (multicurrency, inventory, classes, sales tax) and preferences. |
| `quickbooks_desktop_list_customers` | List customers and jobs (name, contact, balance, terms) from QuickBooks Desktop. |
| `quickbooks_desktop_list_vendors` | List vendors (name, contact, balance, 1099 flag) from QuickBooks Desktop. |
| `quickbooks_desktop_list_employees` | List employees from QuickBooks Desktop. |
| `quickbooks_desktop_list_other_names` | List other names from QuickBooks Desktop. |
| `quickbooks_desktop_list_accounts` | List the chart of accounts with type and balance from QuickBooks Desktop. |
| `quickbooks_desktop_list_items` | List items of every type (service, inventory, non-inventory, assembly, discount, group, tax…) from QuickBooks Desktop. |
| `quickbooks_desktop_list_inventory_items` | List inventory items with quantity on hand, cost and price from QuickBooks Desktop. |
| `quickbooks_desktop_list_service_items` | List service items with rate and income account from QuickBooks Desktop. |
| `quickbooks_desktop_list_assembly_items` | List inventory assembly items with their bill of materials from QuickBooks Desktop. |
| `quickbooks_desktop_list_classes` | List classes from QuickBooks Desktop. |
| `quickbooks_desktop_list_terms` | List payment terms from QuickBooks Desktop. |
| `quickbooks_desktop_list_payment_methods` | List payment methods from QuickBooks Desktop. |
| `quickbooks_desktop_list_sales_reps` | List sales reps from QuickBooks Desktop. |
| `quickbooks_desktop_list_sales_tax_codes` | List sales tax codes from QuickBooks Desktop. |
| `quickbooks_desktop_list_customer_types` | List customer types from QuickBooks Desktop. |
| `quickbooks_desktop_list_vendor_types` | List vendor types from QuickBooks Desktop. |
| `quickbooks_desktop_list_job_types` | List job types from QuickBooks Desktop. |
| `quickbooks_desktop_list_price_levels` | List price levels from QuickBooks Desktop. |
| `quickbooks_desktop_list_currencies` | List currencies and exchange rates (multicurrency files) from QuickBooks Desktop. |
| `quickbooks_desktop_list_inventory_sites` | List inventory sites (Enterprise advanced inventory) from QuickBooks Desktop. |
| `quickbooks_desktop_list_units_of_measure` | List unit of measure sets from QuickBooks Desktop. |
| `quickbooks_desktop_list_ship_methods` | List shipping methods from QuickBooks Desktop. |
| `quickbooks_desktop_list_templates` | List form templates from QuickBooks Desktop. |
| `quickbooks_desktop_list_todos` | List to-do notes from QuickBooks Desktop. |
| `quickbooks_desktop_list_vehicles` | List vehicles from QuickBooks Desktop. |
| `quickbooks_desktop_list_payroll_wage_items` | List payroll wage items from QuickBooks Desktop. |
| `quickbooks_desktop_list_workers_comp_codes` | List workers comp codes from QuickBooks Desktop. |
| `quickbooks_desktop_list_invoices` | List invoices (customer, date, due date, lines, balance remaining, paid status) from QuickBooks Desktop. |
| `quickbooks_desktop_list_estimates` | List estimates from QuickBooks Desktop. |
| `quickbooks_desktop_list_sales_orders` | List sales orders from QuickBooks Desktop. |
| `quickbooks_desktop_list_sales_receipts` | List sales receipts from QuickBooks Desktop. |
| `quickbooks_desktop_list_credit_memos` | List credit memos from QuickBooks Desktop. |
| `quickbooks_desktop_list_received_payments` | List customer payments and the invoices they were applied to from QuickBooks Desktop. |
| `quickbooks_desktop_list_statement_charges` | List statement charges from QuickBooks Desktop. |
| `quickbooks_desktop_list_bills` | List vendor bills (vendor, due date, amount due, paid status, expense and item lines) from QuickBooks Desktop. |
| `quickbooks_desktop_list_bill_payment_checks` | List bill payments made by check from QuickBooks Desktop. |
| `quickbooks_desktop_list_bill_payment_credit_cards` | List bill payments made by credit card from QuickBooks Desktop. |
| `quickbooks_desktop_list_vendor_credits` | List vendor credits from QuickBooks Desktop. |
| `quickbooks_desktop_list_purchase_orders` | List purchase orders from QuickBooks Desktop. |
| `quickbooks_desktop_list_item_receipts` | List item receipts from QuickBooks Desktop. |
| `quickbooks_desktop_list_checks` | List checks from QuickBooks Desktop. |
| `quickbooks_desktop_list_credit_card_charges` | List credit card charges from QuickBooks Desktop. |
| `quickbooks_desktop_list_credit_card_credits` | List credit card credits from QuickBooks Desktop. |
| `quickbooks_desktop_list_deposits` | List bank deposits from QuickBooks Desktop. |
| `quickbooks_desktop_list_transfers` | List transfers between accounts from QuickBooks Desktop. |
| `quickbooks_desktop_list_journal_entries` | List general journal entries with debit and credit lines from QuickBooks Desktop. |
| `quickbooks_desktop_list_sales_tax_payments` | List sales tax payment checks from QuickBooks Desktop. |
| `quickbooks_desktop_list_inventory_adjustments` | List inventory adjustments from QuickBooks Desktop. |
| `quickbooks_desktop_list_build_assemblies` | List build assembly transactions from QuickBooks Desktop. |
| `quickbooks_desktop_list_inventory_transfers` | List inventory transfers between sites from QuickBooks Desktop. |
| `quickbooks_desktop_list_time_entries` | List time tracking entries from QuickBooks Desktop. |
| `quickbooks_desktop_list_vehicle_mileage` | List vehicle mileage entries from QuickBooks Desktop. |
| `quickbooks_desktop_list_transactions` | List transactions of ANY type in one call (type, date, entity, account, amount). |
| `quickbooks_desktop_query` | Query ANY QuickBooks Desktop object, including the ones without a dedicated list tool (85 objects). |
| `quickbooks_desktop_report` | Run a QuickBooks Desktop report and get it as a table (columns and rows, with subtotal and total rows marked). |
| `quickbooks_desktop_describe` | Show what QuickBooks Desktop operations exist and the exact fields of one of them, so you can build the JSON for query, report, create or update. |
| `quickbooks_desktop_qbxml_read` | Escape hatch: run a raw qbXML document that contains only queries (requests ending in QueryRq) and get the parsed answer. |
| `quickbooks_desktop_create` | Create records in QuickBooks Desktop: invoices, bills, customers, vendors, items, payments, checks, journal entries, estimates, purchase orders, time entries and 58 more. |
| `quickbooks_desktop_update` | Update existing records in QuickBooks Desktop. |
| `quickbooks_desktop_delete` | Permanently delete list records or transactions from QuickBooks Desktop. |
| `quickbooks_desktop_void` | Void transactions in QuickBooks Desktop: the amount goes to zero and the record stays for the audit trail. |
| `quickbooks_desktop_qbxml_write` | Escape hatch: run any raw qbXML document, including requests that change data. |

Details for each tool: [docs/ferramentas.md](docs/ferramentas.md) (PT-BR)

---

## Pricing

Free.

---

## Privacy & data protection

- **Sub-processors**: Intuit QuickBooks Desktop, the LLM host you choose (Claude, ChatGPT, Cursor, your own agent). Full list in [docs/privacidade-lgpd.md](docs/privacidade-lgpd.md).
- Data returned by the tools is sent to **the LLM host you choose**, a sub-processor outside our control. We recommend plans with training opt-out.

---

## FAQ

**Is MCP.AI affiliated with Intuit?**
No. This is an unofficial connector. QuickBooks is a registered trademark of Intuit Inc.

**How does it work without an API?**
QuickBooks Desktop has no cloud API. The QuickBooks Web Connector, an Intuit program that is already installed, checks the MCP.AI server every 10 seconds, runs the request in QuickBooks and sends the answer back.

**Do I need to install anything?**
No. You download a connection file (.qwc), open it on the QuickBooks computer and type the password you created.

**Does the computer have to stay on?**
Yes, on and signed in to Windows. When it is off, the tool tells you the Web Connector did not answer.

**Does it work with QuickBooks Online or Mac?**
No. For QuickBooks Online use Intuit's own connector. QuickBooks for Mac has no Web Connector.

**Can the AI change my books?**
It can create and update records if you leave the write tools on. Deleting and voiding ask for confirmation. To only look things up, enable just the read tools.

**Is the server open source?**
The server is proprietary (hosted). This repository is the public wrapper with manifests, docs and skills, all MIT.


---

## Support

- 📧 [quickbooks_desktop@mcp.ai](mailto:quickbooks_desktop@mcp.ai)
- 🐛 [GitHub Issues](https://github.com/mcp-dir/quickbooks_desktop-mcp/issues)
- 📄 [docs/](docs/)

---

## License

MIT — see [LICENSE](LICENSE). The MCP server at `api.mcp.ai/p_quickbooks_desktop` is proprietary (hosted); this repo (manifests, docs, skills) is MIT.
