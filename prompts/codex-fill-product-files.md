# Codex：从 Etsy 截图填充产品资料文件

读取本提示词后，从用户当前对话取得两类必填输入：产品链接或 Listing ID；产品可选类别、可选项及价格。用户还可以提供一类可选输入：从 Etsy 店铺页面取得的精确店铺销量。不要修改本提示词文件本身。

你的任务是从 Etsy 产品页面截图中识别信息，并填充目标产品目录中的 `product.yaml` 和 `description.md`。

## 一、从当前对话取得运行参数

### 1. 取得产品链接或 Listing ID，并自动定位产品目录

用户必须提供以下两者之一：

- 完整 Etsy 产品链接；
- 纯数字 Listing ID。

取得 Listing ID 后，在以下常用目录中查找目录名以 `-LISTING_ID` 结尾的唯一产品目录：

- `~/Codex/EtsyProductWorkspace/catalog/products/`；
- `~/EtsyProductWorkspace/catalog/products/`。

例如 Listing ID 是 `LISTING_ID`，应查找：

```text
YYYYMMDD-LISTING_ID
```

用户不需要提供产品目录。找不到匹配目录或找到多个匹配目录时，报告问题，不要猜测目标目录。

Etsy 完整链接中只保留：

```text
https://www.etsy.com/listing/LISTING_ID/
```

用户提供完整链接时，删除问号及其后的跟踪参数。用户只提供 Listing ID 时，生成上述标准链接。

用户说“产品链接为……”“改产品链接为……”或只输入一串 Listing ID，都表示使用该 Listing ID 自动查找产品目录并更新产品资料，不表示修改本提示词文件。

### 2. 解析用户提供的规格、选项和价格

第二类输入固定为产品可选类别、全部可选项及对应价格。把用户当前消息中的“可选类别”“可选项”“颜色”“尺寸”“规格”等表达都视为手动规格输入。

必须识别用户提供的：

- 规格名称；
- 全部可选值；
- 当前价或折后价；
- 原价；
- 折扣比例；
- 币种；
- 是否所有选项价格相同；
- 规格图片对应关系。

价格使用 `$` 符号且没有出现其他币种说明时，按国际货币符号记录为 `USD`，不再要求用户确认。规格数据不记录是否可购买、缺货、可用状态或是否实际选中过。

如果用户只提供可选值而没有重复写规格名称，可以使用 `01-overview.png` 中清楚显示的规格名称。截图中也无法确认规格名称时，将名称列入不确定字段，但仍继续处理其他内容。

用户明确表示“价格相同”时，将其提供的原价、折后价、折扣和币种应用到所有已列出的可选值。不得把价格自动应用到用户没有列出的隐藏选项。

用户提供的规格和价格信息优先于从折叠下拉框截图进行推断。若用户价格、折扣与截图明显冲突，保留能够确认的原始截图信息，暂不覆盖冲突字段，并在完成报告中列出冲突。

如果用户明确说产品没有规格，按无规格产品处理。如果用户没有提供任何规格信息，不从截图中的当前选中值推断完整规格。

### 3. 解析用户手动提供的店铺精确销量

用户可以进入 Etsy 店铺页面，把精确销量文字作为额外信息输入对话框。该数据不是从产品截图识别，而是以用户本次对话输入为准。

写入：

```yaml
shop:
  total_sales: <TOTAL_SALES_INTEGER>
  total_sales_original: "<TOTAL_SALES> Sales"
  total_sales_source: "manual_dialog"
```

- `total_sales` 保存可计算的整数；
- `total_sales_original` 保留用户输入的完整原文；
- `total_sales_source` 固定为 `manual_dialog`；
- 对话框提供的精确整数优先于 `05-shop.png` 中的 `3.5k sales` 等缩写值；
- 不得把店铺销量写成单个产品销量。

## 二、允许修改的文件

只允许修改产品目录中的：

```text
product.yaml
description.md
```

禁止修改、移动、重命名或删除：

- `source-screenshots/` 中的任何截图；
- `source-screenshots/reviews/` 中的任何评论截图和客户评论图片；
- `images/` 中的产品原图；
- 产品目录中的其他文件。

不要在 GitHub 代码仓库中写入真实产品资料。只能修改本次指定的仓库外产品目录。

## 三、开始前检查

执行前先完成以下检查，但不要因为单项缺失而停止整个任务：

1. 确认产品目录存在；
2. 确认目录名符合 `YYYYMMDD-LISTING_ID`；
3. 确认 `product.yaml` 存在；
4. 确认 `description.md` 存在；
5. 列出 `source-screenshots/` 中的产品页面截图；
6. 列出 `images/` 中的实际产品原图文件；
7. 忽略 `.DS_Store` 和其他系统文件；
8. 检查下列固定截图是否存在：
   - `01-overview.png`；
   - `02-product-details-01.png`，以及可能存在的连续截图；
   - `03-shipping-returns.png`，以及可能存在的连续截图；
   - `04-reviews-summary.png`；
   - `05-shop.png`；
9. 确认 `source-screenshots/reviews/` 只保存原始评论截图和客户评论图片，本次不读取或处理其中的内容；
10. 读取现有 `product.yaml` 和 `description.md`，保留已有字段结构、注释和章节顺序。

缺少某张截图时，继续处理其他截图。缺失截图对应字段保持空值或 `null`，最后统一报告。

## 四、截图读取顺序和字段对应

### 1. `01-overview.png`

识别并填入 `product.yaml`：

- `identity`；
- `title`；
- `category`；
- `product_type`；
- `status`；
- `price`；
- `promotion`；
- 页面顶部能够确认的 `shipping` 字段；
- 页面顶部能够确认的 `shop.name` 和 `shop.star_seller`；
- 页面能够确认的 `listing_metrics`。

识别限制：

- 不把页面顶部推荐商品的标题和价格当成当前产品；
- 不把 Klarna 等付款宣传写入产品字段；
- 截图中当前选中的一个规格值不代表全部规格；
- 不根据截图推测隐藏的规格选项和价格；
- 标题必须保存完整 Etsy 原文，不翻译、不改写；
- 页面价格使用 `$` 且没有其他币种说明时，统一按 `USD` 保存，不加入 `uncertain_fields`。

### 2. `02-product-details-01.png` 及其连续截图

按照文件名顺序读取：

```text
02-product-details-01.png
02-product-details-02.png
02-product-details-03.png
```

相邻截图可能包含重复文字。合并内容时删除截图重叠造成的重复，但不能遗漏或改写 Etsy 原文。

如果 Etsy 页面只显示完整展开的 `Item details`，而没有单独的 `Product description` 标题，应把可见原文按页面结构保存到 `Item details`，`Product description` 标题下保持为空；不要声称完整描述没有显示，也不要把同一段原文重复保存两次。

填入 `description.md`：

- `Product description`；
- `Highlights`；
- `Item details`；
- 页面中其他属于当前产品的原文说明。

同时把能够明确结构化的内容填入 `product.yaml`：

- `attributes.customizable`；
- `attributes.personalized`；
- `attributes.handmade`；
- `attributes.made_to_order`；
- `attributes.digital_download`；
- `materials`；
- `tags`，但只有页面明确显示产品标签时才填写；
- `product_type`。

不要把 Related searches 当作产品标签。

### 3. `03-shipping-returns.png` 及其连续截图

识别并填入 `product.yaml`：

- `shipping.ships_from_original`；
- `shipping.deliver_to_original`；
- `shipping.estimated_delivery_original`；
- `shipping.free_shipping`；
- `shipping.shipping_price`；
- `shipping.processing_time_original`；
- `returns.accepted`；
- `returns.exchanges_accepted`；
- `returns.return_window_days`；
- `returns.policy_original`。

把完整可见原文填入 `description.md`：

- `Estimated delivery`；
- `Returns and exchanges`；
- `Shipping price`；
- `Ships from`；
- `Deliver to`；
- `Processing time`；
- `Cancellation policy`；
- 其他与当前产品直接相关的政策。

不要保存 Etsy Purchase Protection、环保运输宣传等平台通用说明。

### 4. `04-reviews-summary.png`

只识别当前产品的评论汇总，填入 `product.yaml → review_summary`：

- `average_rating`；
- `total_review_count`；
- `item_quality_rating`；
- `shipping_rating`；
- `customer_service_rating`；
- `buyers_recommend_percent`；
- `etsy_ai_summary_original`；
- `topic_counts`。

必须确认区域标题是 `Reviews for this item`。不得把 `All reviews from this shop` 当成当前产品评论。

本次不要读取或处理：

```text
source-screenshots/reviews/
```

不要生成单条评论文件，不翻译、总结或分析评论明细。

### 5. `05-shop.png`

只识别精简店铺快照，填入 `product.yaml → shop`：

- `name`；
- `url`：从截图识别 `name` 后，按 `https://www.etsy.com/shop/{name}` 生成标准 Etsy 店铺链接；
- `country_original`：保存店铺名称后面显示的地点原文；即使页面显示的是城市和州而不是国家，也原样保存，不推断或改写；
- `total_sales`，只有能够获得明确整数时才填写；
- `total_sales_original`，保留页面缩写原文；
- `total_sales_source`：截图识别使用 `screenshot`，用户在对话框提供精确销量时使用 `manual_dialog`；
- `review_count`，只有能够获得明确整数时才填写；
- `review_count_original`，保留页面缩写原文；
- `average_rating`；
- `years_on_etsy_original`；
- `star_seller`；
- `response_time_original`；
- `member_count`；
- `captured_at`。

从 `05-shop.png` 识别店铺名称后，按以下结构写入：

```yaml
shop:
  name: "SHOP_NAME"
  url: "https://www.etsy.com/shop/SHOP_NAME"
```

店铺链接中的名称必须与截图识别出的 `shop.name` 完全一致，不猜测、不翻译、不改变大小写。

不要读取店铺其他商品、店铺全部评论正文、成员头像和关注按钮。

## 五、产品身份信息填写规则

从产品目录名称取得：

```text
YYYYMMDD-LISTING_ID
```

填写：

- `identity.listing_id`：目录名中的 Listing ID，保持带引号字符串；
- `identity.folder_id`：完整目录名；
- `identity.first_captured_date`：目录名前八位转换成 `YYYY-MM-DD`；
- `identity.last_checked_date`：本次处理日期，除非用户提供更准确的截图日期；
- `identity.source_url`：根据 Listing ID 生成的标准链接，或者使用经过清理且 Listing ID 一致的用户链接；
- `identity.timezone`：保留模板时区；
- `identity.captured_at`：只有能够可靠确认截图时间时才填写，否则使用 `null`，不要编造时间。

`description.md` 顶部的 Listing ID、产品链接、采集时间、时区和配送目的地必须与 `product.yaml` 一致。

## 六、产品图片规则

读取 `images/` 中的真实文件列表，不分析图片内容，只完成：

- 忽略 `.DS_Store`；
- 按文件名自然顺序排序；
- 统计产品原图数量；
- 把数量写入 `media.product_image_count`；
- 规格图片引用必须使用实际存在的文件名；
- Etsy 默认产品原图是 WebP 时，保持 `.webp`；
- 不转换图片格式；
- 不把 `.webp` 文件伪装成 `.jpg` 或 `.png`。

## 七、规格信息处理

规格、所有可选项及价格只使用用户当前对话中明确提供的手动规格文字。

### 用户明确说明没有规格

填写：

```yaml
variation_options: []
offerings: []
```

并设置：

```yaml
capture:
  manual_variations_received: true
```

### 用户提供完整规格信息

按照 `docs/development-spec.md` 的结构生成：

- `variation_options`；
- `offerings`；
- 每个组合的价格；
- 币种；
- 实际存在的规格图片路径。

设置：

```yaml
capture:
  manual_variations_received: true
```

### 用户没有提供规格信息

- 不根据截图中的当前选项补全规格；
- 不把页面顶层价格复制到所有规格；
- 保持 `manual_variations_received: false`；
- 保持 `variation_options: []` 和 `offerings: []`；
- 在 `capture.uncertain_fields` 中加入：

```text
variation_options
offerings
```

- 在最终结果中要求用户补充规格、全部选项、价格、币种和图片对应关系。

## 八、原文、翻译和空值规则

- Etsy 原文写入 `original` 字段或 `description.md`；
- 不翻译产品标题、描述、政策和评论摘要；
- 不主动填写 `zh` 或 `en` 翻译字段；
- 截图没有显示的信息使用模板允许的空字符串、空数组或 `null`；
- 布尔值不能确认时使用 `null`；
- 不根据常识推断材料、尺寸、手工状态、退货政策和发货地；
- 不修正 Etsy 原文中的拼写、标点或语法；
- 不把页面缩写值当成精确整数；缩写只写入对应的 `original` 字段，整数值保持 `null`。

## 九、更新 `capture` 状态

在 `product.yaml → capture` 中：

- `method` 保持 `screenshot_ai`；
- `source_screenshots` 列出本次实际读取的产品页面 PNG 截图；
- 不把 `source-screenshots/reviews/` 中的评论截图列入 `source_screenshots`；
- 不把 `截图范围说明.md` 和 `.DS_Store` 列入 `source_screenshots`；
- 根据规格输入设置 `manual_variations_received`；
- `ai_processed_at` 使用本次 AI 完成处理的日期和时间；
- `uncertain_fields` 使用 YAML 字段路径列出无法确认的字段；
- 没有缺失和待确认内容时设置 `ai_extraction_status: "completed"`；
- 存在缺失、冲突或不确定内容时设置 `ai_extraction_status: "needs_review"`。

## 十、写入要求

1. 保留 `product.yaml` 的现有键名、层级、注释和大体顺序；
2. 不删除模板字段；
3. 不为截图没有显示的信息创造新事实；
4. 如果文件中已经有用户填写的非空内容，只有在截图或用户当前对话输入能够明确证明需要更新时才修改；
5. 不用识别结果覆盖用户明确提供的规格文字；
6. `description.md` 保持现有章节顺序；
7. 删除模板占位注释时，只在对应内容已经成功识别后删除；
8. 没有识别到内容的章节保留标题和占位符；
9. 写入后验证 `product.yaml` 能够被 YAML 解析器正常读取；
10. 检查最终改动只涉及 `product.yaml` 和 `description.md`。

## 十一、缺失信息处理

发现缺失信息时不要暂停整个任务，也不要先要求用户补齐后才工作。

必须：

1. 先完成所有能够可靠识别和写入的内容；
2. 缺失字段保持空值或 `null`；
3. 把字段路径加入 `capture.uncertain_fields`；
4. 完成文件写入和 YAML 验证；
5. 最后统一报告需要补充的信息。

## 十二、完成后的回复格式

完成后只需要向用户报告：

### 已完成

- 已读取哪些产品页面截图；
- 已更新 `product.yaml`；
- 已更新 `description.md`；
- 产品原图数量；
- YAML 是否验证通过。

### 未处理

- 明确说明没有处理 `source-screenshots/reviews/`；
- 明确说明没有分析产品原图；
- 明确说明没有生成 HTML 和分析报告。

### 需要补充或确认

按字段列出：

- 缺失截图；
- 无法识别的文字；
- 根据 Listing ID 找不到产品目录或找到多个匹配目录；
- 未提供的规格和价格；
- 无法确认且没有使用标准货币符号的币种；
- 其他 `uncertain_fields`。

不要在回复中重复整份 YAML 或完整产品描述，除非用户明确要求。
