# Chinese Patent Document Field Mapping

Chinese patent evidence usually comes in two different documents, and immigration petitions (most often EB-1A, citing the "original contributions of major significance" criterion) frequently need both translated:

1. **Patent certificate (专利证书)** — the certificate itself, issued once, naming the patentee/inventor.
2. **Patent gazette / specification front page (专利公开/公告文献首页)** — the bibliographic front page of the published patent document, which follows the internationally standardized **INID codes** (WIPO ST.9) — the same numbered-field system used on patent documents worldwide, so this mapping is not China-specific bureaucratic trivia, it is the same schema an examiner or attorney anywhere would recognize.

## Patent certificate (专利证书) fields

| Chinese field | Standard English translation |
|---|---|
| 证书号 | Certificate Number |
| 名称 | Title of Patent (may span multiple lines) |
| 发明人/设计人 | Inventor / Designer |
| 专利号 | Patent Number (format example: `ZL 2020 2 1004602.1`) |
| 申请日 | Filing/Application Date |
| 专利权人 | Patentee (there may be more than one; if unseparated in the source, treat each as a separate line) |
| 地址 | Address |
| 授权公告日 | Grant Publication Date |
| 授权公告号 | Grant Publication Number (format example: `CN 211956522 U`) |
| 缴费截止日 | Annual Fee Payment Deadline (typically stated as month and day only, e.g. "December 31") |

Chinese patent numbers/publication numbers carry a one-letter suffix that indicates the patent type — this is useful context when translating or verifying a certificate:
- `A` — invention patent application (published, not yet granted)
- `B` — invention patent (granted)
- `U` — utility model patent
- `S` — design patent

## Patent gazette / specification front page — INID codes

INID (Internationally agreed Numbers for the Identification of Data) codes are the bracketed numbers you see on the front page of a patent document, e.g. `(21)`, `(54)`, `(57)`. They are standardized by WIPO so the same code means the same thing across countries. The Chinese-language labels below are commonly paired with these codes on CNIPA (China National Intellectual Property Administration) documents:

| INID code | Chinese label | English label |
|---|---|---|
| (10) / (11) | 授权公告号 / 公开号 / 申请公布号 | Grant Publication No. / Publication No. / Application Publication No. |
| (12) | (patent type header) | e.g. "(12) Utility Model Patent" / "(12) Invention Patent" / "(12) Invention Patent Application Publication" / "(12) Design Patent" |
| (21) | 申请号 | Application Number |
| (22) | 申请日 | Application Date |
| (43) / (45) | 公开日 / 申请公布日 / 授权公告日 | Publication Date / Application Publication Date / Grant Publication Date |
| (51) | Int.Cl. (国际专利分类号) | International Patent Classification (IPC) code, with year of the classification edition in parentheses, e.g. "B65G 15/32 (2006.01)" |
| (54) | 发明名称 / 实用新型名称 / 外观设计名称 | Title of Invention / Utility Model / Design |
| (56) | 对比文件 | Reference Documents / Prior Art Cited |
| (57) | 摘要 | Abstract |
| (65) | 同一申请的已公布的文献号 | Publication Number of the Application Having the Same Filing Date (i.e. an earlier publication of the same application) |
| (71) | 申请人 | Applicant(s) |
| (72) | 发明人/设计人 | Inventor(s) / Designer(s) |
| (73) | 专利权人 | Patentee(s) — note this can differ from the (71) applicant if ownership was assigned after filing |
| (74) | 专利代理机构 / 专利代理师 | Patent Agency / Patent Attorney(s) or Agent(s) |

## Patent Register Extract (专利登记簿副本)

A separate document from the certificate and the gazette page — this is an official transcript of the patent's current legal status from the patent register, and is sometimes requested as stronger evidence than the certificate alone because it reflects the *current* state of the patent (ownership, legal status) rather than the state at the time of grant.

| Chinese field | Standard English translation |
|---|---|
| 专利号 | Patent Number |
| 证书号 | Certificate Number |
| 发明名称 | Title of Invention |
| 申请日 | Application Date |
| 公开日 | Publication Date |
| 授权日 | Grant Date |
| 主分类号 | Main Classification Number |
| 发明人 | Inventor(s) |
| 专利权人（含地址、邮政编码、国籍或注册的国家或地区） | Patentee (including Address, Postal Code, and Nationality or Country/Region of Registration) — if there is more than one patentee, list each with their own address/postal code/nationality rather than merging them |
| 法律状态 | Legal Status (e.g. "valid," "lapsed due to non-payment of annual fee," "pending") — translate exactly as stated; this field can change between when the certificate was issued and when the register extract was requested |
| 其他登记事项 | Other Registration Matters (e.g. recorded pledges, licenses, or ownership transfers — translate in full if present, since this is often exactly why an extract was requested instead of just the certificate) |

## Common pitfalls

- **(71) Applicant vs. (73) Patentee are not always the same entity.** If a document only has (73) with no (71), or vice versa, don't infer the missing one — leave it blank if the source doesn't state it, since ownership can change between filing and grant.
- The **patent type suffix letter** (A/B/U/S) and the **(12) header phrase** should agree — a mismatch (e.g. calling a `U`-suffix number an "invention patent" instead of a "utility model patent") is a factual error, not a stylistic choice.
- When both a certificate and a gazette page exist for the same patent, cross-check that the patentee name and patent number are translated identically across both documents.
- For a design patent (外观设计, suffix `S`), the "abstract" position is sometimes replaced by representative drawings rather than text — don't force an "Abstract" translation where the original has none.
- If both a certificate/gazette page and a register extract are submitted in the same case, the "Legal Status" on the extract reflects a *later* point in time than the certificate's grant date — don't assume the two documents are redundant or that any apparent discrepancy is a translation error; the register extract is meant to show the current status.
