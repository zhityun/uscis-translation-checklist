# USCIS Translation Checklist

A practical, source-cited checklist for translating Chinese immigration documents — civil documents (birth certificates, hukou/household registers, marriage certificates, ID cards), academic documents (diplomas and transcripts), EB-5 source-of-funds financial records (bank statements, reconciliation/credit card statements, tax records, real estate ownership certificates), and EB-1A/NIW business & IP evidence (patents, trademarks, business licenses, software copyright, accounting firm certificates) — for USCIS filings. Includes ready-to-adapt field-mapping templates and a translator's declaration template that meets the federal certification requirement.

This is not legal advice. It is a reference checklist compiled from the regulatory text and from patterns seen across hundreds of real USCIS immigration filings. Always confirm current requirements with your attorney or accredited representative.

## Why this exists

Under **8 CFR 103.2(b)(3)**, USCIS regulations state:

> *"Any document containing foreign language submitted to USCIS shall be accompanied by a full English language translation which the translator has certified as complete and accurate, and by the translator's certification that he or she is competent to translate from the foreign language into English."*

That means a translation is only useful to a petition if it (a) is complete, (b) is accompanied by a signed certification of the translator's competence and accuracy, and (c) preserves the information USCIS officers actually check against the source document (seals, certificate numbers, dates, names). A plain machine translation with no certification statement does not satisfy this requirement, and inconsistent translation of the same name/institution across multiple exhibits in the same case is one of the more common reasons officers issue a Request for Evidence (RFE) on translated documents.

## Checklist by document type

### Birth certificate (出生证明)
- [ ] Full text of the issuing authority's seal/stamp translated or explicitly noted (not left as an unexplained image)
- [ ] Certificate/registration number transcribed exactly as printed
- [ ] Applicant name romanized consistently with the passport and every other filing in the case
- [ ] Parent names romanized consistently with any other document where they appear (e.g. marriage certificate, hukou)
- [ ] Translator's certification attached (see `templates/translators-declaration.md`)

### Hukou / household register (户口本)
- [ ] Cover page translated
- [ ] Each relevant family member's page translated in full, including the household-relationship field (户主关系)
- [ ] Move-in/move-out history (迁入迁出) rows translated, not skipped as "not relevant"
- [ ] ID number transcribed exactly
- [ ] Household-relationship terms mapped to standard English equivalents consistently across every member's page (see `templates/hukou-field-mapping.md`)

### Marriage certificate (结婚证)
- [ ] Both the photo page and the internal registration-details page translated (the registration page carries the certificate number and issuing authority — officers often check both)
- [ ] Both spouses' names romanized consistently with their passports and the petition
- [ ] Dates translated unambiguously (e.g. "March 5, 2019", not "3/5/2019")
- [ ] Registration-authority seal text translated in full, not left as an unexplained stamp (see `templates/marriage-certificate-field-mapping.md`)

### Diploma & transcript (毕业证 / 成绩单, incl. for WES or similar evaluation)
- [ ] Course names translated consistently between the diploma and the transcript
- [ ] Grading scale stated as-is (100-point, 5-point GPA, pass/fail), not converted — conversion is the evaluator's job, not the translator's
- [ ] Degree title translated using its accepted standard English equivalent rather than a literal word-for-word translation
- [ ] If the translation will also be used in a USCIS filing (e.g. EB-2 NIW), it additionally carries the 8 CFR 103.2(b)(3) certification, not just the credential-evaluator's required format

### ID card (身份证)
- [ ] ID number transcribed exactly and consistently with every other document in the case (see `templates/identification-card-field-mapping.md`)
- [ ] Name romanized consistently with the passport

### EB-5 source of funds (bank statements, reconciliation statements, credit card statements & tax records)
- [ ] Every transaction row translated, not summarized — officers may trace specific transactions back to the source-of-funds narrative
- [ ] Numeric fields (amounts, balances) go through a dedicated numbers-focused review, separate from language proofreading
- [ ] Bank/branch names and tax authority names translated consistently across every statement and letter in the same bundle
- [ ] Verification codes and record numbers preserved, not treated as decorative
- [ ] Reconciliation statements (period balances/totals) not forced into a transaction-list format, or vice versa (see `templates/eb5-source-of-funds-field-mapping.md`)

### Patents (专利证书 / 专利公开文献 / 专利登记簿副本)
- [ ] Patentee name and patent number translated identically across the certificate, any gazette/specification page, and any register extract
- [ ] Patent type suffix (A/B/U/S) matches the translated type label (invention application / invention patent / utility model / design)
- [ ] INID-coded bibliographic fields ((21) filing number, (54) title, (57) abstract, etc.) mapped using standard WIPO labels, not ad hoc phrasing
- [ ] If a register extract is submitted, its "Legal Status" is understood as a later snapshot than the certificate's grant date, not a discrepancy (see `templates/patent-field-mapping.md`)

### Trademark registration certificate (商标注册证)
- [ ] Nice Classification number preserved as a number; the approved goods/services description translated in full
- [ ] Registrant name translated identically to the business license and other exhibits (see `templates/trademark-registration-field-mapping.md`)

### Business license, high-tech enterprise certificate, software copyright, accounting firm certificate (营业执照 / 高新技术企业证书 / 软件著作权登记证书 / 会计师事务所执业证)
- [ ] Company name translated identically across the license, any letters of support, and the applicant's resume
- [ ] Registered capital, dates, and registration/certificate numbers transcribed exactly
- [ ] Software copyright registration number and certificate number kept as two distinct identifiers, not merged
- [ ] Development-environment and runtime-environment fields on a software registration confirmation not swapped with each other (see `templates/business-credentials-field-mapping.md`)

### Real estate / property ownership certificate (房屋所有权证 / 不动产权证书)
- [ ] Certificate number and "real property city and number" kept as two distinct identifiers
- [ ] Correct certificate format identified (older 房屋所有权证 vs. current unified 不动产权证书) rather than assuming missing fields are errors (see `templates/real-estate-ownership-certificate-field-mapping.md`)

## Templates in this repo

- [`templates/translators-declaration.md`](templates/translators-declaration.md) — a translator's certification statement structured to satisfy the "competent to translate" + "complete and accurate" language of 8 CFR 103.2(b)(3)
- [`templates/hukou-field-mapping.md`](templates/hukou-field-mapping.md) — Chinese hukou field → standard English field mapping
- [`templates/birth-certificate-field-mapping.md`](templates/birth-certificate-field-mapping.md) — Chinese birth certificate field → standard English field mapping
- [`templates/marriage-certificate-field-mapping.md`](templates/marriage-certificate-field-mapping.md) — Chinese marriage certificate field → standard English field mapping
- [`templates/diploma-transcript-field-mapping.md`](templates/diploma-transcript-field-mapping.md) — Chinese diploma/transcript field → standard English field mapping, with notes for WES-style credential evaluation
- [`templates/identification-card-field-mapping.md`](templates/identification-card-field-mapping.md) — Chinese Resident Identity Card field mapping
- [`templates/eb5-source-of-funds-field-mapping.md`](templates/eb5-source-of-funds-field-mapping.md) — bank statement, bank reconciliation statement, credit card statement, and tax record field mapping for EB-5 source-of-funds bundles
- [`templates/patent-field-mapping.md`](templates/patent-field-mapping.md) — patent certificate, gazette/specification, and register-extract field mapping, including standard WIPO INID codes
- [`templates/trademark-registration-field-mapping.md`](templates/trademark-registration-field-mapping.md) — trademark registration certificate field mapping
- [`templates/business-credentials-field-mapping.md`](templates/business-credentials-field-mapping.md) — business license, high-tech enterprise certificate, software copyright registration (certificate + detailed registry record), and accounting firm practicing certificate field mapping
- [`templates/real-estate-ownership-certificate-field-mapping.md`](templates/real-estate-ownership-certificate-field-mapping.md) — real estate/property ownership certificate field mapping (both historical and current certificate formats)

These are starting points, not final legal documents — always have the specific format reviewed against the current requirements of the receiving agency (USCIS, IRCC, UKVI, WES, etc.) before submission.

## Contributing

Corrections and additional document types (recommendation letters, judging/media evidence for EB-1A, vehicle registration certificates, etc.) are welcome via pull request. Please cite the specific regulation, form instructions, or agency guidance behind any change — this repo intentionally avoids unsourced claims.

## About

Maintained by [Smartlink Translation (智通翻译)](https://zhityun.com) — certified Chinese-to-English translation for USCIS / IRCC / UKVI immigration filings, delivered with a translator's declaration, bilingual company seal, and in-place image translation on every order. See [zhityun.com/en](https://zhityun.com/en) for the English-language service overview, or [zhityun.com/en/eb1a-niw-checklist](https://zhityun.com/en/eb1a-niw-checklist) for the EB-1A / NIW document checklist.

If you're tracking this checklist across a real case with dozens of exhibits rather than a single document, that's the exact workflow [ImmiFlo](https://zhityun.com/ImmiFlo) is built for — a case-index workbench for immigration case preparers that keeps evidence, translated exhibits, and consistency checks (matching names/institutions across documents) organized in one place.

## License

Content in this repository (README and templates) is released under [CC BY 4.0](LICENSE) — reuse and adapt freely with attribution.
