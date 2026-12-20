# Notice – sources and licenses of the sample files

The sample files in this repository were created by third parties. Files in `ksef/`, `zugferd/` and the three original `xrechnung/` examples are redistributed unchanged (only renamed) under their original licenses. Five files were modified by eInvoiceTool; they are listed under "Modified files" below, and each carries a notice at the top of the file (Apache License 2.0, section 4(b)).

## ksef/

| File | Original | Source | License |
|---|---|---|---|
| `ksef-fa3-example.xml` | FA(3) sample invoice (energy invoice, "Elektrownia S.A.") | Ministry of Finance of the Republic of Poland – KSeF documentation, https://github.com/CIRFMF/ksef-api (formerly `ksef-docs`) | MIT License, © Ministerstwo Finansów |

## xrechnung/

| File | Original name | Source | License |
|---|---|---|---|
| `xrechnung-3.0-ubl-example.xml` | `01.01a-INVOICE_ubl.xml` | KoSIT XRechnung test suite, https://github.com/itplr-kosit/xrechnung-testsuite | Apache License 2.0, © KoSIT (Koordinierungsstelle für IT-Standards) |
| `xrechnung-3.0-ubl-multiple-lines.xml` | `01.05a-INVOICE_ubl.xml` | same | Apache License 2.0 |
| `xrechnung-3.0-cii-example.xml` | `01.01a-INVOICE_uncefact.xml` | same | Apache License 2.0 |

## zugferd/

| File | Original name | Source | License |
|---|---|---|---|
| `zugferd-en16931-example.pdf` | `EN16931_Einfach.pdf` | Mustang project test resources, https://github.com/ZUGFeRD/mustangproject | Apache License 2.0 |
| `zugferd-extended-foreign-currency.pdf` | `EXTENDED_Fremdwaehrung_wdis_fx-pdfa4.pdf` | same | Apache License 2.0 |

## Modified files

All five are based on `01.01a-INVOICE_ubl.xml` from the KoSIT XRechnung test suite (https://github.com/itplr-kosit/xrechnung-testsuite), Apache License 2.0, © KoSIT. Changed by eInvoiceTool in December 2026; a comment at the top of each file states the change.

| File | Change |
|---|---|
| `xrechnung/xrechnung-3.0-ubl-with-attachments.xml` | Added three additional supporting documents (BG-24): an embedded PDF delivery note, an embedded PNG timesheet and an external link. The embedded PDF and PNG were created by eInvoiceTool and contain only fictitious data. |
| `invalid/xrechnung-br-de-15-buyer-reference-missing.xml` | Removed the buyer reference (BT-10). Intentionally invalid (BR-DE-15). |
| `invalid/xrechnung-br-de-18-skonto-wrong-format.xml` | Replaced the payment terms (BT-20) with `#SKONTO#TAGE=14#PROZENT=2,00#` (comma instead of dot). Intentionally invalid (BR-DE-18). |
| `invalid/xrechnung-br-de-21-wrong-specification-id.xml` | Changed the specification identifier (BT-24) to end in `xrechnung_3.0.2`. Triggers warning BR-DE-21. |
| `invalid/xrechnung-br-de-27-seller-phone-too-short.xml` | Replaced the seller contact phone (BT-42) with `-`. Triggers warning BR-DE-27. |
| `invalid/xrechnung-br-co-15-totals-off-by-one-cent.xml` | Changed the invoice total with VAT (BT-112) and the amount due (BT-115) from 336.90 to 336.91. Intentionally invalid (BR-CO-15). |
| `invalid/xrechnung-peppol-r010-buyer-electronic-address-missing.xml` | Removed the buyer electronic address (BT-49). Intentionally invalid (PEPPOL-EN16931-R010). |

All invoice data in these files (names, addresses, tax and bank numbers) is fictitious test data.

The full Apache License 2.0 text is in [LICENSE](LICENSE). The MIT License text applies to the KSeF file:

> Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions: The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software. THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND.
