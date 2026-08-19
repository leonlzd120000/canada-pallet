---
name: canada-pallet-notion-info
description: Maintain the user's Canada palletizing information Notion document. Use when Codex needs to add, update, normalize, or sort Canada 打托信息 records; parse dated palletizing messages or screenshots with 商品明细; preserve the document field format instead of tables; calculate 支付金额 as 费用金额 * 1.01; and keep records sorted by 打托日期 newest first.
---

# Canada Pallet Notion Info

## Target Document

Use Notion MCP tools for the live document.

- Page title: `加拿大打托信息`
- Page ID: configure the target Notion page ID for the user's workspace.
- URL: configure the target Notion page URL for the user's workspace.

Always retrieve the current page Markdown before editing. Preserve existing records unless the user explicitly asks to delete or replace them.

## Record Format

Store records as document text, not as a Notion table. Use one block of fields per palletizing date:

```text
打托日期：YYYY-MM-DD

打托内容：

托号：

费用金额：

支付金额：

结算状态：待结算

结算日期：

商品明细：

SKU：quantity
SKU：quantity
总数：N

备注：
```

Separate records with:

```text
---
```

Keep the calculation rule at the bottom:

```text
支付金额计算规则：支付金额 = 费用金额 * 1.01
```

## Updating Records

When the user provides a new record:

1. Parse `打托日期`, optional `打托内容`, optional `托号`, optional `费用金额`, optional `结算状态`, optional `结算日期`, 商品明细 lines, and optional `备注`.
2. If `结算状态` is missing, default to `待结算`.
3. If `费用金额` is missing, leave both `费用金额` and `支付金额` blank.
4. If `费用金额` is present, compute `支付金额 = 费用金额 * 1.01`. Preserve currency if supplied; otherwise write the numeric amount. Round to 2 decimals unless the user specifies otherwise.
5. Sum all 商品明细 quantities and write `总数：N`.
6. If a record with the same `打托日期` already exists, update that record rather than creating a duplicate, unless the user says it is a second pallet on the same date.
7. If multiple pallets share a date, distinguish them with `托号` and update by date + 托号 when possible.
8. Sort all records by `打托日期` descending after every update.
9. Keep the calculation rule after all records.

Use `API_retrieve_page_markdown` to read the page and `API_update_page_markdown` with `replace_content` to write the full normalized document. Set `allow_deleting_content: true` only when replacing the whole page content intentionally.

## Parsing Notes

Accept either Chinese colon `：` or ASCII colon `:`. Normalize output to Chinese colon `：`.

Preserve SKU text as provided by the user unless matching an existing record requires a light normalization. Examples seen in this document:

- `S 1TB(White)`
- `S 512`
- `X2TB`
- `S1TB white`
- `S512`
- `X 1TB black`

If the user includes a screenshot checklist, read the visible SKU names and quantities from the image and combine them with the typed fields. Prefer typed text over screenshot text when they conflict.

## Response Style

After updating Notion, confirm the date, total, and any computed payment amount. Mention if fields were left blank because the user did not provide values.
