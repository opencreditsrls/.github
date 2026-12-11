# Open Credit | CRM & AI for the credit industry

**Open Credit S.r.l.s.** is an Italian software company developing CRM, conversational AI and intelligent automation for credit brokers, financial agents and banks.

[Official website](https://www.opencreditsrls.it/) · [Contact](https://www.opencreditsrls.it/contatti/)

## Products and documentation

| Product | Capabilities |
| --- | --- |
| [Open Credit CRM](https://www.opencreditsrls.it/gestionale-mediatori/) | SuiteCRM-based credit workflows, quotations, applications, leads, commissions, AML and electronic signature integrations. |
| [WA Giulia](https://www.opencreditsrls.it/wa-giulia/) | Conversational AI for telephone, WhatsApp and SMS, lead qualification and CRM handover. |
| [AI Bridge](https://www.opencreditsrls.it/ai-bridge/) | AI assistance integrated into CRM workflows. |
| [Doc AI Fast](https://www.opencreditsrls.it/doc-ai-fast/) | Intelligent document processing and data extraction for credit applications. |
| [Open Credit Sync](https://www.opencreditsrls.it/open-credit-sync/) | Mobile access for financial agents and collaborators connected to the CRM back office. |

## Credit workflows

- Salary-backed loans (Cessione del Quinto) and delegation loans
- Personal loans
- Residential mortgages and corporate financing
- Lead management, document collection, application processing and commissions

### Conceptual integration flow

```mermaid
flowchart LR
    A[Phone / WhatsApp / SMS] --> B[WA Giulia]
    B --> C[Open Credit CRM]
    D[Documents] --> E[Doc AI Fast]
    E --> C
    F[AI Bridge] --- C
    G[Open Credit Sync] --- C
    C --> H[Electronic signature integrations]
```

This is a conceptual overview, not a deployment diagram or an API contract.

---

## Italiano

Open Credit S.r.l.s. sviluppa software gestionale CRM e soluzioni di intelligenza artificiale per mediatori creditizi, agenti in attività finanziaria e banche.

La piattaforma supporta la gestione dei lead, dei preventivi, delle pratiche di finanziamento, della documentazione, delle provvigioni e dei processi antiriciclaggio e firma elettronica. WA Giulia integra telefonia, WhatsApp e SMS; AI Bridge supporta le attività operative nel CRM; Doc AI Fast assiste l'elaborazione documentale; Open Credit Sync collega la rete commerciale al back office.

### Approfondimenti

- [Gestionale per mediatori creditizi](https://www.opencreditsrls.it/gestionale-mediatori/)
- [Guide per il settore del credito](https://www.opencreditsrls.it/guide/)
- [Come scegliere un CRM per mediatori creditizi](https://www.opencreditsrls.it/guide/scegliere-crm-mediatori/)
- [Telefonia AI nel credito](https://www.opencreditsrls.it/guide/telefonia-ai-credito/)
- [AI e documenti di istruttoria](https://www.opencreditsrls.it/guide/documenti-istruttoria-ai/)

## About this organization

This organization hosts public product information and technical documentation. Commercial product source code, customer data and production configuration are not published here. Public documentation does not imply an open-source license for the commercial products.

**Open Credit S.r.l.s. — Italy** · [www.opencreditsrls.it](https://www.opencreditsrls.it/) · info@opencreditsrls.it
