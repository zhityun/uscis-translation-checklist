# EB-5 Source-of-Funds Document Field Mapping (Bank Statements & Tax Records)

EB-5 petitions need to document the lawful source of the investment funds, which usually means translating a bundle of Chinese bank transaction records and tax records covering several years. These documents are dense with numbers, so translation errors here have outsized consequences — a single transposed digit can create an apparent discrepancy with other exhibits in the same source-of-funds narrative.

## Bank statement / transaction record (银行流水/交易明细)

Chinese banks format their statements differently, but the following fields are common across most major banks:

| Chinese field | Standard English translation |
|---|---|
| 交易时间段 | Statement/Transaction Date Range |
| 户名 | Account Holder Name |
| 账号 | Account Number (may be partially masked on the original — preserve the masking, don't guess the hidden digits) |
| 账户类型 | Account Type |
| 开户行 / 开户网点 | Issuing Bank Branch / Sub-branch |
| 打印时间 / 申请时间 | Statement Print/Request Date and Time |
| 验证码 | Verification Code (a code printed on the statement that can be used to verify authenticity with the issuing bank — transcribe exactly, don't omit) |

The transaction table itself (date, amount, balance, counterparty, transaction type) should be translated as a table matching the original row-by-row, not summarized — officers and adjudicators may need to trace specific transactions back to the narrative in the source-of-funds letter.

## Tax filing record (完税记录 / 个人所得税记录)

| Chinese field | Standard English translation |
|---|---|
| 记录编号 | Record Number |
| 查询验证码 | Query Verification Code |
| 所属期间 | Tax Period Covered |
| 纳税人姓名 | Taxpayer Name |
| 身份证号 | ID Number |
| 出具日期 | Date of Issuance |
| 公章内容 | Seal Content (the issuing tax bureau's name, e.g. "State Taxation Administration [City/District] Tax Service") |

The record's transaction table (declaration date, amount paid/refunded, income category, tax period, tax authority, remarks) should preserve every row — the last row's "入库税务机关" (receiving tax authority) field is sometimes cut off on the original scan; if so, infer the same authority name shown in the earlier complete rows rather than guessing a different one.

## Tax payment certificate (纳税证明)

| Chinese field | Standard English translation |
|---|---|
| 证明编号 | Certificate Number |
| 税务机关 | Tax Authority |
| 纳税人姓名 | Taxpayer Name |
| 纳税人识别号 | Taxpayer Identification Number |
| 出具日期 | Date of Issuance |

Its table (tax type, tax period, payment/refund date, amount) should also list every row. Amounts are typically shown both as a numeral and spelled out (a common practice on official Chinese financial documents to prevent alteration) — both forms should be reflected: the numeral for readability, and a note that a written-out amount is also present if it differs materially.

## Common pitfalls

- **Numeric transcription errors** are the highest-risk mistake in this category — a mistyped digit in a balance or transaction amount can create an apparent conflict with the petitioner's own narrative or with other exhibits. Bank statement and tax record translations should go through a numbers-focused second review, separate from a general language proofread.
- **Bank and branch names should be translated consistently** across every statement and every supporting letter in the same source-of-funds bundle — referring to the same bank two different ways across documents can read as if two different institutions were involved.
- **Don't convert or reinterpret tax categories.** Chinese tax categories (e.g. 工资薪金所得, 偶然所得) don't map one-to-one onto US tax concepts — translate the category name accurately rather than substituting a US-equivalent term that could misstate what the underlying income actually was.
- **Verification codes and record numbers should never be omitted** even though they look like meaningless strings — they are what lets a reviewer independently confirm the document with the issuing bank or tax authority.
