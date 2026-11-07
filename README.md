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

## Sources and licenses

These files were not written by us. They come from official and open-source projects and keep their original licenses – see [NOTICE.md](NOTICE.md). Only the file names were changed.

The texts in this repository (README, NOTICE) are licensed under the [Apache License 2.0](LICENSE).

## Contributing

Know a good public sample (Peppol BIS, Factur-X, FatturaPA, …) with a clear open license? [Open an issue](../../issues) with the link and the license.
