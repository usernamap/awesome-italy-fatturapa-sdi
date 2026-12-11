# Awesome Italy FatturaPA v1.2 (SdI) & Cross-Border EU E-Invoicing (2026)

A curated pure-documentation developer & FinOps reference for **Italian FatturaPA v1.2 (`FPR12` / `FPA12` — Sistema di Interscambio SdI)**, **Partita IVA / Codice Fiscale validation**, **cross-border Peppol BIS 3.0 UBL / Factur-X conversion**, and **ISO 20022 SEPA XML (`pain.001`, `pain.008`, `camt.053`)**.

> **Free Stateless Tools, REST API (OpenAPI 3.1) & Remote MCP (26 Read-Only Tools)**:
> - **Visual FatturaPA v1.2 XML Viewer & Converter -> ERP JSON / Peppol UBL / Printable PDF/A-3**: [Lettore Fattura Elettronica XML](https://compliance.bltech.tech/it/lettore-fattura-elettronica-xml)
> - **Partita IVA, Live EU VIES Art. 138 & OpenPeppol Checker**: [Verifica Partita IVA, VIES & Peppol IT](https://compliance.bltech.tech/it/verifica-partita-iva-vies-peppol) · [Italian VAT Check-Digit Spec (`/vat/it`)](https://compliance.bltech.tech/vat/it)
> - **API Docs & 1-Click Cursor/VS Code Remote MCP**: [27 REST Endpoints](https://compliance.bltech.tech/docs/api) · [Remote MCP Setup](https://compliance.bltech.tech/docs/mcp) · [Live Status & GDPR Trust Center](https://compliance.bltech.tech/status)

---

## 1. Key FatturaPA v1.2 (`FPR12` / `FPA12`) XML Fields Mapped to ERP JSON / EN 16931

| FatturaPA XML Path | Meaning | Mapped EN 16931 / ERP Field |
| --- | --- | --- |
| `DatiTrasmissione/FormatoTrasmissione` | `FPR12` (B2B/B2C) or `FPA12` (Public Admin) | `national_meta.schema_version` |
| `DatiTrasmissione/CodiceDestinatario` | 7-char SdI recipient code (`0000000` with PEC or `XXXXXXX` foreign) | `buyer_reference` & `national_meta.sdi_codice_destinatario` |
| `CedentePrestatore/DatiAnagrafici/IdFiscaleIVA` | Seller Partita IVA (`IT` + 11 digits, official province `001..100` + Luhn) | `invoice.seller.vat` |
| `DatiGeneraliDocumento/TipoDocumento` | `TD01` Invoice, `TD04` Credit Note (`381`), `TD24` Deferred | `invoice.type_code` (`380` / `381`) |
| `DatiBeniServizi/DettaglioLinee` | Line items (`Descrizione`, `Quantita`, `PrezzoUnitario`, `AliquotaIVA`, `Natura`) | `invoice.lines[]` |
| `DatiBeniServizi/DatiRiepilogo` | VAT breakdown (`ImponibileImporto`, `Imposta`, `AliquotaIVA`, `Natura` `N1..N7`) | `vat_breakdown[]` |
| `DatiPagamento/DettaglioPagamento/IBAN` | Payment IBAN + `DataScadenzaPagamento` | `invoice.payment_iban`, `invoice.due_date` |

---

## 2. Copy-Paste Zero-Dependency API Examples

### Parse FatturaPA v1.2 XML -> Canonical ERP JSON (cURL)
```bash
curl -sS -X POST https://compliance.bltech.tech/v1/parse/einvoice \
  -H "Content-Type: application/xml" \
  --data-binary @IT00743110157_00001.xml
```

### Convert Italian FatturaPA v1.2 XML -> Printable Hybrid PDF/A-3 (+ Vector EPC SEPA QR)
```bash
curl -sS -X POST https://compliance.bltech.tech/v1/convert/einvoice \
  -H "Content-Type: application/json" \
  -H "Accept: application/pdf" \
  -o fattura_leggibile_pdfa3.pdf \
  -d '{"xml":"<p:FatturaElettronica ...>...</p:FatturaElettronica>","target_format":"pdfa3"}'
```

---

## 3. Related European E-Invoicing & SEPA Reference Hubs
- [eu-b2b-compliance-mcp](https://github.com/usernamap/eu-b2b-compliance-mcp) — Universal 5-Format E-Invoice Parser/Converter & 26-Tool Remote MCP
- [awesome-iso20022-sepa-xml](https://github.com/usernamap/awesome-iso20022-sepa-xml) — ISO 20022 SEPA `pain.001`, `pain.008`, `camt.053`, `camt.054` & EPC QR Hub
- [awesome-eu-peppol-einvoicing-2026](https://github.com/usernamap/awesome-eu-peppol-einvoicing-2026) — Pan-EU Peppol BIS 3.0 & EN 16931 Hub
- [awesome-france-facturx-2026](https://github.com/usernamap/awesome-france-facturx-2026) · [awesome-germany-erechnung-xrechnung-zugferd-2026](https://github.com/usernamap/awesome-germany-erechnung-xrechnung-zugferd-2026) · [awesome-belgium-peppol-2026](https://github.com/usernamap/awesome-belgium-peppol-2026) · [awesome-poland-ksef-2026](https://github.com/usernamap/awesome-poland-ksef-2026)
