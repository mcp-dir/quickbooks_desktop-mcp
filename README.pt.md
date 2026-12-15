# MCP.AI connector for QuickBooks Desktop

### QuickBooks Desktop no Claude, ChatGPT e agentes de IA, pelo Web Connector

> ⚠️ A MCP.AI não é afiliada, patrocinada nem endossada pela Intuit. QuickBooks é marca registrada da Intuit Inc. e é citada apenas para indicar com qual produto este conector funciona. O acesso acontece pelo QuickBooks Web Connector, no computador do próprio cliente.

Conecte o **QuickBooks Desktop** (Pro, Premier e Enterprise) ao Claude, ChatGPT e agentes de IA. Consulte faturas, contas a pagar, clientes e estoque, rode 93 relatórios e crie lançamentos, direto do arquivo da empresa. Funciona pelo QuickBooks Web Connector, que já vem com o QuickBooks: nada novo para instalar.

- 📒 **Pro, Premier e Enterprise** para Windows, em qualquer ano que tenha Web Connector
- 🔎 **53 listagens prontas**: faturas, contas a pagar, clientes, fornecedores, itens, cheques, lançamentos e mais
- 📊 **93 relatórios em tabela**: DRE, balanço, balancete, aging, vendas por cliente, razão geral
- ✍️ **Cria e altera** mais de 60 tipos de registro. Apagar e anular pedem confirmação
- 🧩 **Cobre o qbXML 13.0 inteiro**: o servidor põe os campos na ordem que o QuickBooks exige
- 🖥️ **Nada novo no computador**: usa o Web Connector da própria Intuit

[English version](README.md) · [Documentação completa](docs/) · [Skill pra agentes](skills/)

---

## Instalar em 1 clique

### Claude (Web e Desktop)

A Anthropic unificou a instalação de MCPs em `claude.ai/customize/connectors`. **O mesmo link serve pra Claude Web e Claude Desktop** (basta estar logado):

[➕ Abrir no Claude e conectar](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

**Manual** (se o deeplink não abrir): [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Adicionar conector personalizado** → cole **Nome** `MCP.AI connector for QuickBooks Desktop` e **URL** `https://api.mcp.ai/p_quickbooks_desktop`.

### Cursor

[➕ Instalar MCP.AI connector for QuickBooks Desktop no Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=quickbooks_desktop&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9xdWlja2Jvb2tzX2Rlc2t0b3AifQ==)

### VS Code (Copilot Chat)

[➕ Instalar MCP.AI connector for QuickBooks Desktop no VS Code](vscode:mcp/install?name=quickbooks_desktop&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_quickbooks_desktop%22%7D)

### ChatGPT, Manus, OpenClaw e mais 40+ clientes

Funciona em qualquer cliente MCP que suporte **MCP over HTTP**. A URL do servidor é sempre:

```
https://api.mcp.ai/p_quickbooks_desktop
```

Detalhes por cliente: [INSTALL.md](INSTALL.md).

---

## Exemplos de uso

```
Quais faturas estão vencidas há mais de 30 dias, por cliente?
Rode o DRE deste ano por mês
Quanto temos a pagar a fornecedores nesta semana?
Crie uma fatura para a Acme com 10 horas de consultoria
```

---

## 65 ferramentas disponíveis

| Tool | Descrição |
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

Detalhe de cada tool: [docs/ferramentas.md](docs/ferramentas.md)

---

## Preços

Grátis.

---

## Privacidade & LGPD

- **Sub-processadores**: Intuit QuickBooks Desktop, o LLM host que você escolher (Claude, ChatGPT, Cursor, agente próprio). Lista completa em [docs/privacidade-lgpd.md](docs/privacidade-lgpd.md).
- Os dados retornados pelas tools são enviados ao **LLM host que você escolher**, sub-processador fora do nosso controle. Recomendamos planos com opt-out de treinamento.

---

## Perguntas frequentes

**A MCP.AI é afiliada à Intuit?**
Não. É um conector não oficial. QuickBooks é marca registrada da Intuit Inc.

**Como funciona sem API?**
O QuickBooks Desktop não tem API de nuvem. O QuickBooks Web Connector, programa da Intuit que já vem instalado, consulta o servidor da MCP.AI a cada 10 segundos, executa o pedido no QuickBooks e devolve a resposta.

**Preciso instalar alguma coisa?**
Não. Você baixa um arquivo de conexão (.qwc), abre no computador do QuickBooks e digita a senha que criou.

**O computador precisa ficar ligado?**
Sim, ligado e com a sessão do Windows aberta. Com ele desligado, a ferramenta avisa que o Web Connector não respondeu.

**Funciona com QuickBooks Online ou Mac?**
Não. Para o QuickBooks Online use o conector da Intuit. O QuickBooks para Mac não tem Web Connector.

**A IA pode alterar a contabilidade?**
Pode criar e alterar registros se você deixar as ferramentas de escrita ligadas. Apagar e anular pedem confirmação. Para só consultar, habilite apenas as ferramentas de leitura.

**O servidor é open source?**
O servidor é proprietário (hosted). Este repositório é o wrapper público com manifestos, docs e skills, tudo MIT.


---

## Suporte

- 📧 [quickbooks_desktop@mcp.ai](mailto:quickbooks_desktop@mcp.ai)
- 🐛 [GitHub Issues](https://github.com/mcp-dir/quickbooks_desktop-mcp/issues)
- 📄 [docs/](docs/)

---

## Licença

MIT — veja [LICENSE](LICENSE). O servidor MCP em `api.mcp.ai/p_quickbooks_desktop` é proprietário (hosted); este repositório (manifestos, docs, skills) é MIT.
