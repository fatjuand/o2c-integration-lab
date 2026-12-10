# o2c-integration-lab

Personal integration lab for the SAP order-to-cash (O2C) process. A simulated sales channel sends orders through an integration layer to a simulated S/4HANA system built with SAP CAP. Events from that system feed extensions, analytics and a read-only agent gateway.

This is a learning project. It contains no employer or client data, and it does not use a real SAP system.

> **Status (10 Dec 2026): just started.** The repository structure and the CAP project skeleton exist. No service, data model or integration flow is implemented yet. The roadmap below shows what is planned, not what is done.

## Scenario

An omnichannel distributor of building materials receives orders from an external channel. The orders pass through an integration layer and reach the ERP. Events published by the ERP drive credit and SLA checks, analytics and an agent that queries order data.

## Target architecture

```mermaid
flowchart LR
  WEB[Simulated order channel] -->|REST JSON| APIM[API Management: OAuth and quota]
  APIM --> CPI[Cloud Integration: validate, map, handle errors]
  CPI -->|OData, API_SALES_ORDER_SRV style| S4[S/4 simulator on CAP]
  CPI -->|IDoc ORDERS05, simulated XML| LEG[Simulated legacy receiver]
  S4 -->|events| BR[Local event broker]
  BR --> EXT[CAP extension: credit and SLA]
  BR --> DATA[Analytics: Parquet and DuckDB]
  EXT --> UI[Fiori Elements]
  MCP[MCP agent gateway, read-only] --> S4
```

The diagram is a first version in text form. A designed version will replace it in `docs/`.

## Repository layout

| Folder | Purpose |
|---|---|
| `simulator-s4/` | S/4HANA simulator: CAP project (`@sap/cds`, SQLite) |
| `integration/` | Integration flows and mappings |
| `contracts/` | API contracts (OpenAPI) and message schemas |
| `docs/` | Architecture notes, diagrams, decisions |
| `tests/` | Contract and end-to-end tests |

## Roadmap

| Slice | Goal | Status |
|---|---|---|
| 1. API first | REST order to simulator order, with controlled errors | Planned |
| 2. Legacy compatibility | Same order sent as OData and as IDoc XML | Planned |
| 3. Events | The simulator publishes events; consumers are idempotent | Planned |
| 4. Clean core extension | CAP app with Fiori Elements, no change to the core | Planned |
| 5. Governed AI | Read-only MCP gateway with security evaluations | Planned |
| 6. Quality and operations | CI, structured logs, incident runbook | Planned |

## What this lab does not show

- There is no ECC or on-premise S/4HANA here. IDoc, RFC, BAPI and ALE are simulated with XML and fake receivers.
- Nothing in this repository is production experience with S/4HANA or SAP BTP. It is practice, described as such.
- Commercial products such as ASAPIO are not used. Only the pattern (SAP publishes events to a broker) is practiced.

## Getting started

Requirements: Node.js LTS, `@sap/cds-dk`, Docker Desktop.

```bash
cd simulator-s4
npm install
```

The simulator has no services yet, so `cds watch` will not serve anything until the first service is added.

## Résumé en français

Laboratoire personnel d'intégration SAP pour le processus commande-à-encaissement (O2C). Un canal de commandes simulé envoie des commandes à travers une couche d'intégration vers un système S/4HANA simulé construit avec SAP CAP. Les événements alimentent des extensions, de l'analytique et une passerelle d'agent en lecture seule.

C'est un projet d'apprentissage, sans données d'employeur ni de client, et sans système SAP réel. **Statut : début de projet.** Seuls la structure du dépôt et le squelette CAP existent.

## Authors

Juan David Betancur Molina.

## License

To be decided.
