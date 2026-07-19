# Codex 产品截图录入提示词使用说明

## 1. 两类必填信息和一类可选信息

使用 `codex-fill-product-files.md` 时，只需要在 Codex 对话中提供：

1. Etsy 产品链接，或者纯数字 Listing ID，二选一；
2. 产品可选类别、全部可选项及对应价格。

还可以额外提供一类信息：进入 Etsy 店铺页面看到的精确店铺销量。没有提供时，Codex 仍然正常处理其他内容。

不需要提供产品目录。Codex 会根据 Listing ID 自动查找：

```text
EtsyProductWorkspace/catalog/products/YYYYMMDD-LISTING_ID/
```

产品标题、描述、配送政策、评论汇总和店铺信息都由 Codex 从固定截图中识别，不需要在对话中重复输入。

## 2. 使用产品链接

```text
请查看 prompts/codex-fill-product-files.md。

产品链接为：https://www.etsy.com/listing/LISTING_ID/product-name?ref=abc

产品可选类别是 <OPTION_NAME>：<VALUE_A>、<VALUE_B>。
所有选项价格相同，原价 <ORIGINAL_PRICE> USD，折后价 <CURRENT_PRICE> USD，折扣 <DISCOUNT_PERCENT>%。

店铺精确销量：<TOTAL_SALES> Sales。

请按照提示词读取截图并填充 product.yaml 和 description.md。
```

Codex 会从链接提取 `LISTING_ID`，删除问号及其后的跟踪参数，然后自动查找对应产品目录。

## 3. 只使用 Listing ID

```text
请查看 prompts/codex-fill-product-files.md。

Listing ID：LISTING_ID

产品可选类别是 <OPTION_NAME>：<VALUE_A>、<VALUE_B>。
所有选项价格相同，原价 <ORIGINAL_PRICE> USD，折后价 <CURRENT_PRICE> USD，折扣 <DISCOUNT_PERCENT>%。

店铺精确销量：<TOTAL_SALES> Sales。

请按照提示词读取截图并填充 product.yaml 和 description.md。
```

Codex 会生成标准链接：

```text
https://www.etsy.com/listing/LISTING_ID/
```

对话框提供精确店铺销量时，Codex 将整数写入 `shop.total_sales`，将完整原文写入 `shop.total_sales_original`，并把 `shop.total_sales_source` 标记为 `manual_dialog`。该精确值优先于店铺截图中的 `3.5k sales` 等缩写值。

## 4. 可选类别和价格怎么写

必须尽量提供：

- 可选类别名称；
- 每个类别的全部可选项；
- 每个选项或组合的原价；
- 每个选项或组合的折后价；
- 折扣比例；
- 币种；
- 不同选项的价格是否相同。

使用 `$` 符号且没有其他币种说明时，Codex 统一按 `USD` 保存。无需提供或确认规格是否可购买、是否缺货。

如果所有选项价格相同，可以合并写一次：

```text
产品可选类别是 <OPTION_NAME>：<VALUE_A>、<VALUE_B>。
所有选项价格相同，原价 <ORIGINAL_PRICE> USD，折后价 <CURRENT_PRICE> USD，折扣 <DISCOUNT_PERCENT>%。
```

如果价格不同，逐项填写：

```text
产品可选类别是 <OPTION_NAME>：
1. <VALUE_A>：原价 <ORIGINAL_PRICE_A> USD，折后价 <CURRENT_PRICE_A> USD，折扣 <DISCOUNT_PERCENT_A>%。
2. <VALUE_B>：原价 <ORIGINAL_PRICE_B> USD，折后价 <CURRENT_PRICE_B> USD，折扣 <DISCOUNT_PERCENT_B>%。
```

## 5. 多个可选类别

产品同时有颜色和尺寸时，先列出全部可选项，再列出组合价格：

```text
Listing ID：LISTING_ID

产品可选类别：
1. <OPTION_A>：<VALUE_A1>、<VALUE_A2>
2. <OPTION_B>：<VALUE_B1>、<VALUE_B2>、<VALUE_B3>

组合价格：
1. <VALUE_A1> + <VALUE_B1>：<CURRENT_PRICE_1> USD
2. <VALUE_A1> + <VALUE_B2>：<CURRENT_PRICE_2> USD
3. <VALUE_A1> + <VALUE_B3>：<CURRENT_PRICE_3> USD
4. <VALUE_A2> + <VALUE_B1>：<CURRENT_PRICE_4> USD
5. <VALUE_A2> + <VALUE_B2>：<CURRENT_PRICE_5> USD
6. <VALUE_A2> + <VALUE_B3>：<CURRENT_PRICE_6> USD
```

每个提供的规格组合都必须写明价格。没有提供价格的组合不会由 Codex 自行猜测，而会在完成结果中列为需要补充的内容。

## 6. 没有可选类别的产品

没有颜色、尺寸或其他可选项时，第二类信息写：

```text
这个产品没有可选类别。
产品原价 <ORIGINAL_PRICE> USD，当前价格 <CURRENT_PRICE> USD。
```

## 7. 最简短的实际输入

```text
请查看 prompts/codex-fill-product-files.md。
Listing ID：LISTING_ID。
产品可选类别有 <VALUE_A>、<VALUE_B>，价格相同，原价 <ORIGINAL_PRICE> USD，折后价 <CURRENT_PRICE> USD，折扣 <DISCOUNT_PERCENT>%。
请按照提示词分析并填充文件。
```

如果没有写类别名称，Codex 会尝试从 `01-overview.png` 识别页面显示的规格名称。无法确认时会完成其他内容，并在最后要求确认类别名称。

请严格使用 Etsy 页面中的原始拼写，不要自行改写规格名称或可选值。

## 8. Codex 自动完成的内容

Codex 会根据 Listing ID 自动找到产品目录，然后：

- 读取五组产品页面截图；
- 统计 `images/` 中的 WebP 产品原图；
- 填充 `product.yaml`；
- 填充 `description.md`；
- 验证 YAML；
- 最后报告缺失或不确定内容。

Codex 不会处理：

- `source-screenshots/reviews/` 中的评论明细；
- 客户评论图片；
- HTML；
- 产品分析报告；
- 网站上传。

## 9. 提交前检查

- 产品链接或 Listing ID 至少提供一个；
- 可选类别和全部可选项已经列出；
- 原价、折后价、折扣和币种已经说明；
- 多类别产品的组合价格已经说明；
- 所有已列出的规格组合都已经提供价格。
