# Hukou (户口本) Field Mapping

A Chinese household register (户口本) has a cover page plus one page per registered household member. This mapping covers the fields that appear on the standard PRC household register booklet. Formatting varies slightly by province and issuance year — always cross-check field labels against the actual document rather than assuming this list is exhaustive.

## Cover page (户号页)

| Chinese field | Standard English translation |
|---|---|
| 户口本 / 居民户口簿 | Household Register / Residence Booklet |
| 户号 | Household Number |
| 户主姓名 | Head of Household |
| 住址 | Address |
| 集体户 | Collective Household (if applicable) |

## Individual member page (常住人口登记卡)

| Chinese field | Standard English translation |
|---|---|
| 姓名 | Name |
| 户主或与户主关系 | Relationship to Head of Household |
| 曾用名 | Former Name |
| 性别 | Sex |
| 出生地 | Place of Birth |
| 民族 | Ethnicity |
| 籍贯 | Native Place / Ancestral Home |
| 出生日期 | Date of Birth |
| 身份证号 / 公民身份号码 | ID Number / Citizen ID Number |
| 本市（县）其他住址 | Other Address in this City/County |
| 宗教信仰 | Religious Belief |
| 身高 | Height |
| 血型 | Blood Type |
| 文化程度 | Education Level |
| 婚姻状况 | Marital Status |
| 兵役状况 | Military Service Status |
| 服务处所 | Employer / Place of Work |
| 职业 | Occupation |
| 何时由何地迁来本市（县） | Date and Place of Migration to this City/County |
| 何时由何地迁来本址 | Date and Place of Migration to this Address |

## Relationship-to-household-head values (户主或与户主关系)

These standardized category values should be translated the same way across every family member's page in the same case:

| Chinese | English |
|---|---|
| 户主 | Head of Household |
| 配偶 | Spouse |
| 子 | Son |
| 女 | Daughter |
| 父 | Father |
| 母 | Mother |
| 孙子 / 孙女 | Grandson / Granddaughter |
| 兄 / 弟 | Older Brother / Younger Brother |
| 姐 / 妹 | Older Sister / Younger Sister |

## Common pitfalls

- The move-in/move-out history rows (迁入迁出) are sometimes skipped as "not relevant" — but they can matter for family-based petitions where residency history is part of the evidence.
- Provincial and year-of-issue format differences mean a field mapping built for one province's hukou template can misplace fields when applied to a hukou from a different province — verify against the actual layout.
- The relationship field should be translated consistently across every member's page in the same household — inconsistent translation of the same relationship term can read as a discrepancy to a reviewing officer.
