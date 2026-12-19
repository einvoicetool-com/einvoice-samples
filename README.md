# E-invoice sample files

Real, valid sample e-invoices for **KSeF (Poland)**, **XRechnung** and **ZUGFeRD / Factur-X (Germany)** – for testing, learning and demos.

Every file can be opened as a readable invoice in a free online viewer: no upload, no sign-up, the file stays in your browser.

## Files

| Format | Country | Syntax | File | Open as readable invoice |
|---|---|---|---|---|
| KSeF FA(3) | 🇵🇱 Poland | XML (FA(3)) | [ksef/ksef-fa3-example.xml](ksef/ksef-fa3-example.xml) | [Open in KSeF viewer](https://einvoicetool.com/ksef-invoice-viewer/?sample=ksef-fa3-przyklad.xml) |
| XRechnung 3.0 | 🇩🇪 Germany | UBL 2.1 | [xrechnung/xrechnung-3.0-ubl-example.xml](xrechnung/xrechnung-3.0-ubl-example.xml) | [Open in XRechnung viewer](https://einvoicetool.com/xrechnung-file-viewer/?sample=xrechnung-3.0-ubl-beispiel.xml) |
| XRechnung 3.0 (several lines) | 🇩🇪 Germany | UBL 2.1 | [xrechnung/xrechnung-3.0-ubl-multiple-lines.xml](xrechnung/xrechnung-3.0-ubl-multiple-lines.xml) | [Open in XRechnung viewer](https://einvoicetool.com/xrechnung-file-viewer/?sample=xrechnung-3.0-ubl-mehrere-positionen.xml) |
| XRechnung 3.0 | 🇩🇪 Germany | UN/CEFACT CII | [xrechnung/xrechnung-3.0-cii-example.xml](xrechnung/xrechnung-3.0-cii-example.xml) | [Open in XRechnung viewer](https://einvoicetool.com/xrechnung-file-viewer/?sample=xrechnung-3.0-cii-beispiel.xml) |
| ZUGFeRD 2 / Factur-X – EN 16931 | 🇩🇪 🇫🇷 | PDF/A-3 + CII | [zugferd/zugferd-en16931-example.pdf](zugferd/zugferd-en16931-example.pdf) | [Open in ZUGFeRD viewer](https://einvoicetool.com/zugferd-invoice-viewer/?sample=zugferd-en16931-beispiel.pdf) |
| ZUGFeRD 2 / Factur-X – EXTENDED, foreign currency | 🇩🇪 🇫🇷 | PDF/A + CII | [zugferd/zugferd-extended-foreign-currency.pdf](zugferd/zugferd-extended-foreign-currency.pdf) | [Open in ZUGFeRD viewer](https://einvoicetool.com/zugferd-invoice-viewer/?sample=zugferd-extended-fremdwaehrung.pdf) |

## What are these formats?

**KSeF FA(3)** – Since 2026, B2B invoices in Poland are issued as structured XML files in the national e-invoicing system KSeF (Krajowy System e-Faktur). FA(3) is the only valid structure since 1 February 2026.
→ [Faktura ustrukturyzowana – co to jest?](https://einvoicetool.com/pl/poradnik/faktura-ustrukturyzowana/) (PL)

**XRechnung** – The German standard for e-invoices based on EN 16931. It is a pure XML file, in either UBL or CII syntax. Every German business must be able to receive e-invoices since 2025.
→ [XRechnung oder ZUGFeRD?](https://einvoicetool.com/de/ratgeber/xrechnung-oder-zugferd/) (DE)

**ZUGFeRD / Factur-X** – A hybrid format: a normal-looking PDF with the structured invoice data (CII XML) embedded inside. Used in Germany (ZUGFeRD) and France (Factur-X); both are technically the same.
→ [Wie sieht eine E-Rechnung aus?](https://einvoicetool.com/de/ratgeber/wie-sieht-eine-e-rechnung-aus/) (DE)

## Check your own invoice

- **View** any e-invoice as a readable document: [einvoicetool.com](https://einvoicetool.com/)
- **Validate** against the XML schemas and the EN 16931, XRechnung and Peppol business rules: [E-invoice validator](https://einvoicetool.com/e-invoice-validator/) · [XRechnung Validator](https://einvoicetool.com/de/xrechnung-validator/) · [Walidator faktury KSeF](https://einvoicetool.com/pl/walidator-faktury-ksef/)
- **Extract** the embedded XML from a ZUGFeRD / Factur-X PDF: [Extract XML](https://einvoicetool.com/zugferd-invoice-viewer/extract-xml/)
- **Check a Leitweg-ID** (structure and check digit) for invoices to German authorities: [Leitweg-ID prüfen](https://einvoicetool.com/de/leitweg-id/) (DE)
- **Look up a Peppol ID** in the official Peppol Directory: [Peppol-ID suchen](https://einvoicetool.com/de/ratgeber/peppol-id/) (DE)

## Common validation errors explained

A validator tells you *which* rule failed – but not always what it means or how to fix it. Each page below explains one rule in plain language, with the official rule text, the XML field, and the fix.

| Rule | What it means | Explained |
|---|---|---|
| BR-DE-15 | Buyer reference (BT-10) missing – for authorities this is the Leitweg-ID | [EN](https://einvoicetool.com/e-invoice-validator/error-codes/br-de-15/) · [DE](https://einvoicetool.com/de/xrechnung-validator/fehlercodes/br-de-15/) |
| BR-DE-18 | Cash discount (Skonto) in the wrong format (BT-20) | [EN](https://einvoicetool.com/e-invoice-validator/error-codes/br-de-18/) · [DE](https://einvoicetool.com/de/xrechnung-validator/fehlercodes/br-de-18/) |
| BR-DE-21 | Wrong specification identifier (BT-24) | [EN](https://einvoicetool.com/e-invoice-validator/error-codes/br-de-21/) · [DE](https://einvoicetool.com/de/xrechnung-validator/fehlercodes/br-de-21/) |
| BR-DE-27 | Seller phone number (BT-42) has fewer than 3 digits | [EN](https://einvoicetool.com/e-invoice-validator/error-codes/br-de-27/) · [DE](https://einvoicetool.com/de/xrechnung-validator/fehlercodes/br-de-27/) |
| BR-DE-1 | Payment instructions (BG-16) missing | [EN](https://einvoicetool.com/e-invoice-validator/error-codes/br-de-1/) |
| BR-DE-17 | Invoice type code (BT-3) not allowed | [EN](https://einvoicetool.com/e-invoice-validator/error-codes/br-de-17/) |
| BR-DE-TMP-32 | Delivery or service date missing (notice) | [EN](https://einvoicetool.com/e-invoice-validator/error-codes/br-de-tmp-32/) |
| BR-CO-09 | VAT ID without country prefix | [EN](https://einvoicetool.com/e-invoice-validator/error-codes/br-co-09/) |
| BR-CO-10 | Sum of line net amounts (BT-106) wrong | [EN](https://einvoicetool.com/e-invoice-validator/error-codes/br-co-10/) |
| BR-CO-15 | Total with VAT (BT-112) wrong | [EN](https://einvoicetool.com/e-invoice-validator/error-codes/br-co-15/) |
| BR-S-08 | Standard-rated taxable amount wrong | [EN](https://einvoicetool.com/e-invoice-validator/error-codes/br-s-08/) |
| BR-CL-23 | Unit code (BT-130) not allowed | [EN](https://einvoicetool.com/e-invoice-validator/error-codes/br-cl-23/) |
| BR-62 / BR-63 | Electronic address without scheme ID | [EN](https://einvoicetool.com/e-invoice-validator/error-codes/br-62/) |
| PEPPOL-EN16931-R003 | Buyer reference or order number missing | [EN](https://einvoicetool.com/e-invoice-validator/error-codes/peppol-en16931-r003/) |
| PEPPOL-EN16931-R008 | Empty elements in the XML | [EN](https://einvoicetool.com/e-invoice-validator/error-codes/peppol-en16931-r008/) |
| PEPPOL-EN16931-R010 | Buyer electronic address missing | [EN](https://einvoicetool.com/e-invoice-validator/error-codes/peppol-en16931-r010/) |
| PEPPOL-EN16931-R020 | Seller electronic address missing | [EN](https://einvoicetool.com/e-invoice-validator/error-codes/peppol-en16931-r020/) |
| PEPPOL-COMMON-R043 | Belgian enterprise number in the wrong format | [EN](https://einvoicetool.com/e-invoice-validator/error-codes/peppol-common-r043/) |

All error codes: [English](https://einvoicetool.com/e-invoice-validator/error-codes/) · [Deutsch](https://einvoicetool.com/de/xrechnung-validator/fehlercodes/)

## Sources and licenses

These files were not written by us. They come from official and open-source projects and keep their original licenses – see [NOTICE.md](NOTICE.md). Only the file names were changed.

The texts in this repository (README, NOTICE) are licensed under the [Apache License 2.0](LICENSE).

## Contributing

Know a good public sample (Peppol BIS, Factur-X, FatturaPA, …) with a clear open license? [Open an issue](../../issues) with the link and the license.
