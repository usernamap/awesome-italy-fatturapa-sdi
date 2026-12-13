# Awesome Italy FatturaPA v1.2 (SdI) & Cross-Border EU E-Invoicing (2026)

A curated pure-documentation developer & FinOps reference for **Italian FatturaPA v1.2 (`FPR12` / `FPA12` — Sistema di Interscambio SdI)**, **Partita IVA / Codice Fiscale validation**, **cross-border Peppol BIS 3.0 UBL / Factur-X conversion**, and **ISO 20022 SEPA XML (`pain.001`, `pain.008`, `camt.053`)**.

> **BLTECH tools, REST API and [27 MCP tools](https://compliance.bltech.tech/docs/mcp)**
> - **Visual FatturaPA v1.2 XML Viewer & Converter -> ERP JSON / Peppol UBL / Printable PDF/A-3**: [Lettore Fattura Elettronica XML](https://compliance.bltech.tech/it/lettore-fattura-elettronica-xml)
> - **Partita IVA, Live EU VIES Art. 138 & OpenPeppol Checker**: [Verifica Partita IVA, VIES & Peppol IT](https://compliance.bltech.tech/it/verifica-partita-iva-vies-peppol) · [Italian VAT Check-Digit Spec (`/vat/it`)](https://compliance.bltech.tech/vat/it)
> - **API Docs & MCP configuration**: [REST examples](https://compliance.bltech.tech/docs/api) · [Remote MCP Setup](https://compliance.bltech.tech/docs/mcp) · [Service status](https://compliance.bltech.tech/status)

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

## 2. Try a FatturaPA conversion

**Prova con una fattura di esempio.** Nel [lettore italiano](https://compliance.bltech.tech/it/lettore-fattura-elettronica-xml), seleziona **Carica Esempio FatturaPA v1.2**. Confronta il totale e il saldo con il documento originale. La conversione non invia la fattura allo SdI.

BLTECH gestisce il servizio. Puoi provare senza chiave. [Consulta limiti e prezzi](https://compliance.bltech.tech/pricing) prima di elaborare un lotto.

### Read the sample XML as JSON

[Download the synthetic XML](https://github.com/usernamap/eu-b2b-compliance-mcp/blob/v2.28.8/examples/sample-fatturapa-v12.xml) and save the raw file as `sample-fatturapa-v12.xml`. The examples send that file to BLTECH. Inspect the returned `valid` field before using the extracted data.

```bash
curl -q -fsS -X POST https://compliance.bltech.tech/v1/parse/einvoice \
  -H "Content-Type: application/xml" \
  --data-binary @sample-fatturapa-v12.xml
```

### Convert FatturaPA to a printable PDF in Python

Use the same complete XML file as above. The request sends the full XML file to BLTECH. Use UTF-8 encoded test XML. This example keeps the payment QR code off, checks for a successful PDF response and refuses to replace an existing file. Check the invoice details before using the result.

```python
import http.client
import json
from pathlib import Path

def convert_example(source, destination):
    if destination.exists():
        raise FileExistsError(destination)
    xml = source.read_text(encoding="utf-8-sig")
    payload = {"xml": xml, "target_format": "pdfa3", "include_epc_qr": False}
    conn = http.client.HTTPSConnection("compliance.bltech.tech", timeout=20)
    try:
        conn.request("POST", "/v1/convert/einvoice", json.dumps(payload),
                     {"Content-Type": "application/json", "Accept": "application/pdf"})
        res = conn.getresponse()
        if res.status != 200 or res.headers.get_content_type() != "application/pdf":
            raise ValueError(f"Conversion refused (HTTP {res.status})")
        pdf = res.read()
    finally:
        conn.close()
    if not (pdf.startswith(b"%PDF-") and pdf.rstrip().endswith(b"%%EOF")):
        raise ValueError("Invalid or incomplete PDF response")
    with destination.open("xb") as out:
        out.write(pdf)

convert_example(Path("sample-fatturapa-v12.xml"), Path("sample-fatturapa-v12.pdf"))
```

---

## 3. Related European E-Invoicing & SEPA Reference Hubs
- [eu-b2b-compliance-mcp](https://github.com/usernamap/eu-b2b-compliance-mcp) — Universal 5-Format E-Invoice Parser/Converter & 26-Tool Remote MCP
- [awesome-iso20022-sepa-xml](https://github.com/usernamap/awesome-iso20022-sepa-xml) — ISO 20022 SEPA `pain.001`, `pain.008`, `camt.053`, `camt.054` & EPC QR Hub
- [awesome-eu-peppol-einvoicing-2026](https://github.com/usernamap/awesome-eu-peppol-einvoicing-2026) — Pan-EU Peppol BIS 3.0 & EN 16931 Hub
- [awesome-france-facturx-2026](https://github.com/usernamap/awesome-france-facturx-2026) · [awesome-germany-erechnung-xrechnung-zugferd-2026](https://github.com/usernamap/awesome-germany-erechnung-xrechnung-zugferd-2026) · [awesome-belgium-peppol-2026](https://github.com/usernamap/awesome-belgium-peppol-2026) · [awesome-poland-ksef-2026](https://github.com/usernamap/awesome-poland-ksef-2026)
