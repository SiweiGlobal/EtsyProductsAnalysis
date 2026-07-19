# Etsy 产品资料与分析开发规范

## 1. 本文职责

本文是以下内容的唯一规范来源：

- Etsy Listing ID 和原始产品目录命名；
- 产品资料、描述、图片和评论的保存方式；
- 多规格、组合价格和规格图片的记录方式；
- Mac 外部工作目录；
- 分析结果的高层保存规则。

WordPress Page、Astra Child、发布目录和线上 URL 只在 [wordpress-pages-spec.md](wordpress-pages-spec.md) 中定义，本文不重复。

## 2. 项目边界

- 数据由用户手工浏览 Etsy 后通过页面截图、产品原图和少量规格文字保存；本项目不自动抓取 Etsy 页面。
- Git 仓库只保存规范、模板和未来的程序代码。
- 真实产品资料、产品图片、评论截图、分析结果和生成 HTML 全部保存在仓库外。
- 当前网站以私人查看为主要用途，规范优先选择简单、快速、少操作的方案。
- 正式 Schema、分析页面详细内容与视觉、自动同步留到对应开发阶段确定；产品页面结构以现有固定HTML模板为准。
- 不保存产品视频文件；即使 Etsy 页面存在视频，也不下载、不记录和不发布视频。

## 3. Listing ID 与目录命名

Etsy 产品链接格式：

```text
https://www.etsy.com/listing/{listing_id}/{product-slug}
```

链接路径中 `{listing_id}` 对应的纯数字部分就是 Listing ID。URL 中 `?` 后面的跟踪参数不属于 Listing ID，保存链接时删除。

产品链接不要求通过截图保存。AI 优先从产品目录名取得 Listing ID 并生成标准链接 `https://www.etsy.com/listing/{listing_id}/`；用户也可以在对话框中提供完整链接。两者同时存在时必须核对 Listing ID，一致后再写入 `identity.source_url`。

原始产品目录固定为：

```text
YYYYMMDD-LISTING_ID
```

```text
YYYYMMDD-LISTING_ID
```

- 日期是第一次保存产品的 Mac 本地日期。
- 后续检查同一 Listing 继续使用原目录。
- Listing ID 在 YAML 中使用带引号的字符串。

## 4. 单个产品原始目录

```text
YYYYMMDD-LISTING_ID/
├── product.yaml
├── description.md
├── source-screenshots/
│   ├── 截图范围说明.md
│   ├── 01-overview.png
│   ├── 02-product-details-01.png
│   ├── 03-shipping-returns.png
│   ├── 04-reviews-summary.png
│   ├── 05-shop.png
│   └── reviews/
│       ├── 001.png
│       ├── 001-image-01.webp
│       ├── 001-image-02.webp
│       ├── 002.png
│       └── 003.png
├── images/
│   ├── 01.webp
│   ├── 02.webp
│   └── 03.webp
```

- 不创建 `notes.md`。
- 不创建产品图片 `metadata.yaml`。
- 不创建视频目录。
- `source-screenshots/` 只保存 Etsy 页面原始截图，供 AI 识别和核对，不进入发布目录。
- `source-screenshots/截图范围说明.md` 随模板复制到每个产品目录，作为截图范围和命名的现场速查文件；完整规则仍以 [产品截图采集与 AI 自动录入规范](product-capture-guide.md) 为准。
- `source-screenshots/reviews/` 只保存 `View all reviews for this item` 中的全部评论截图。截图采集阶段不识别或拆分；后续使用独立评论提示词在产品根目录生成单个 `reviews.md`。
- 产品原图仍保存在 `images/`；页面截图不能替代产品原图。

## 5. product.yaml 通用规则

AI 自动录入模板位于 [templates/product/product.yaml](../templates/product/product.yaml)。用户主要提供截图、产品原图和规格文字，只负责检查 AI 标记的不确定内容。

- YAML 键名固定使用英文小写。
- 中文注释帮助用户检查和理解字段，不参与程序判断。
- 原始文本使用 `original`；需要中英文时使用 `zh` 和 `en`。
- 未翻译的 `zh` 或 `en` 可以留空，不能捏造内容。
- 未显示、不确定或不适用的值使用 `null`。
- 布尔值只使用 `true`、`false` 或 `null`。
- 日期使用 `YYYY-MM-DD`。
- 动态页面信息使用 `YYYY-MM-DD HH:MM:SS` 和明确的 `timezone` 保存采集时间。
- 金额与三位货币代码分开保存。
- 店铺累计销量不得记录为单个产品销量。
- 同一信息只保存在一个权威字段：评论评分和数量使用 `review_summary`，购物车热度使用 `promotion.carts_text_original`。
- 正式必填字段、字段类型、枚举和验证 Schema 延后到数据读取程序开发阶段定义。

### 5.1 分类、促销和动态信息

- `category.breadcrumb_original` 按 Etsy 页面顺序保存完整分类路径；`leaf_original` 保存末级分类。
- 当前售价、原价、折扣比例和币种保存在 `price`。
- `promotion` 保存促销原文、页面显示的结束时间、购物车热度文字及 `Etsy's Pick` 等产品标记。
- 倒计时、购物车人数、折扣、配送日期和评分均属于采集快照，不能当作长期不变数据。
- 只记录当前 Listing 自身信息；推荐商品、Related searches、More from this shop、平台支付宣传和 Etsy 通用说明不保存。

### 5.2 店铺辅助快照

单个产品保留一份精简店铺快照，便于理解产品所处店铺背景，但店铺不是产品目录的上级层级，也不是产品页面的主要信息。

可记录店铺名称、原始链接、国家或地区、平均评分、店铺总评论数、累计销量、开店年数、Star Seller 状态、回复速度、成员数和采集时间。

识别到 Etsy 店铺名称后，标准店铺链接固定按 `https://www.etsy.com/shop/{shop.name}` 生成。链接中的名称保持截图原文及原始大小写。

`shop.country_original` 保存 `05-shop.png` 中店铺名称后面显示的地点原文。页面显示城市和州时也直接保存该原文，不擅自扩展成国家名称。

- 店铺累计销量、评分和评论数必须明确为店铺数据。
- 店铺精确销量可以由用户进入店铺页面后通过对话框提供。整数写入 `shop.total_sales`，原文写入 `shop.total_sales_original`，来源写入 `shop.total_sales_source: "manual_dialog"`。该精确值优先于截图中的缩写销量。
- 店铺数据会变化，必须保存 `shop.captured_at`。
- 保留 Etsy 页面显示的销量和评论数缩写原文；可同时记录能够可靠确认的数值。
- 不在单个产品中保存店铺全部商品、店铺成员头像或其他商品的评论。

## 6. 多规格、价格与规格图片

一个 Listing 可以没有规格、只有一个规格，也可以同时包含颜色、尺寸、材料、数量、款式等多个规格。

所有规格名称、全部可选项及其对应价格必须由用户在对话框中输入。即使所有选项价格相同，也必须提供统一价格。使用 `$` 且没有其他币种说明时按 `USD` 保存。AI 不依靠折叠状态的页面截图推测隐藏选项或价格。

### 6.1 无规格产品

- `variation_options` 使用空数组。
- `offerings` 使用空数组。
- 页面显示价格记录在顶层 `price`。

### 6.2 规格定义

`variation_options` 记录规格名称及其可选值。每个规格和值使用稳定的两位顺序编号：

```yaml
variation_options:
  - option_id: "01"
    name:
      original: "OPTION_NAME"
      zh: ""
      en: ""
    values:
      - value_id: "01"
        name:
          original: "VALUE_A"
          zh: ""
          en: ""
        image_files:
          - "images/02.webp"
      - value_id: "02"
        name:
          original: "VALUE_B"
          zh: ""
          en: ""
        image_files: []
```

- Etsy 默认下载的产品原图通常为 WebP，按页面顺序保存为 `images/01.webp`、`images/02.webp`。
- 不为规格图片另建命名体系。
- 规格值有对应图片时，在 `image_files` 中引用已有顺序图片。
- 没有规格图片时使用 `image_files: []`。
- 多个规格值可以引用同一张图片，一张图片也可以被多个值引用。

### 6.3 规格组合与一一对应价格

`offerings` 每一项代表页面能够选择或观察到的一个规格组合：

```yaml
offerings:
  - offering_id: "01"
    selections:
      - option_id: "01"
        value_id: "01"
      - option_id: "02"
        value_id: "03"
    price:
      currency: "USD"
      current: null
      original: null
      discount_percent: null
    sku_original: ""
    image_files:
      - "images/02.webp"
```

- 每个不同价格的规格组合单独记录。
- `selections` 明确引用对应 `option_id` 和 `value_id`。
- 组合没有专属图片时使用 `image_files: []`。
- 组合图片同样引用产品 `images/` 中的顺序文件。
- 只记录用户明确提供的规格组合，不推测不存在的组合。
- 不记录组合是否可购买、缺货、可用状态或是否实际选中过。
- 如果页面只显示价格范围而无法逐项确认，顶层 `price.min`、`price.max` 记录范围，未知组合价格保持 `null`。

## 7. description.md

AI 自动录入模板位于 [templates/product/description.md](../templates/product/description.md)。该文件只保存 Etsy 页面原文，不要求翻译。

页面存在时应保存：产品描述、Highlights、Item details、材料、尺寸、颜色、规格、个性化、实体或数字产品信息、配送与退换政策、预计送达、处理时间、运费、发货地、配送目的地、取消政策及其他相关原文。

- 没有出现的信息保持占位符或空白，不自行补充。
- `captured_at` 记录查看日期和时间。
- `deliver_to` 记录预计送达信息所使用的目的地。
- 模板不得包含可能被误认为真实资料的示例地点、日期、价格或政策。

## 8. 评论

产品资料录入阶段只保存评论截图，`codex-fill-product-files.md` 不处理评论。需要生成评论资料时，单独使用 `prompts/codex-fill-reviews.md` 读取评论截图，在产品目录根部生成唯一的 `reviews.md`；不生成 `reviews/001/` 等逐条评论目录。

- 进入 `View all reviews for this item`，只截取当前 Listing 的全部评论。
- 截图统一保存在 `source-screenshots/reviews/`。
- 按页面向下滚动的截图批次顺序命名为 `001.png`、`002.png`、`003.png`……；三位编号表示截图批次，不表示单条评论编号。
- 连续多条评论都没有客户图片时，可以合并在同一张截图中；每条评论的星级、用户显示姓名、评论时间、购买类型或规格和完整文字仍必须清楚。
- 评论显示客户上传图片时，该条评论必须单独截图，不能与前后评论合并。
- 页面存在时，同时保留 `This item` 标记、评论图片缩略图和卖家回复。
- 一条长评论需要多张正文截图时使用 `001-part-02.png`、`001-part-03.png`，相邻截图必须保留重叠内容。
- 评论存在客户上传图片时，下载 Etsy 提供的图片文件，默认保留 WebP，命名为 `001-image-01.webp`、`001-image-02.webp`；前面的 `001` 必须与该条带图评论的单独截图批次一致。
- 如果实际下载的评论图片不是 WebP，保留真实格式和扩展名；禁止只修改扩展名伪装格式。
- 必须从第一条持续截图到最后一条，并等待滚动加载完成。
- 不截取 `All reviews from this shop`，因为其中可能包含其他 Listing 的评论。
- 原始阶段只保存评论文字截图和页面能够下载的客户评论图片。后续独立评论提示词可以进行原文 OCR 并生成单个 `reviews.md`，但不翻译、不总结、不分类、不分析评论，也不建立逐条评论目录。
- 独立评论提示词按全部截图中从上到下的页面顺序生成 `Review 001`、`Review 002` 等评论编号；评论编号与截图批次编号相互独立，一张合并截图可以生成多条评论。
- `reviews.md` 中的客户图片使用 `source-screenshots/reviews/001-image-01.webp` 等相对路径引用原文件，不复制或转换图片。
- `review_summary` 保存当前 Listing 的总评分、评论总数、质量、物流、客服、推荐比例、Etsy AI 摘要原文和评论主题计数。
- Etsy AI 评论摘要必须标明来源，不能当作买家原始评论。

## 9. 图片

- 产品图片按 Etsy 页面顺序保存为 `01`、`02`、`03`……。
- Etsy 默认产品原图使用 `.webp`，因此默认命名为 `01.webp`、`02.webp`、`03.webp`……。
- 同时支持 `.jpg`、`.jpeg`、`.png`；如果实际下载文件不是 WebP，保留真实格式和扩展名。
- 禁止只把 `.webp` 文件名改成 `.jpg` 或 `.png`；需要转换格式时必须真正转换文件内容，但当前流程不要求转换。
- 同一产品尽量使用一致格式，但程序必须按实际文件名读取。
- 规格图片不重复保存，只通过 `product.yaml` 引用产品顺序图片。
- 产品页面截图固定使用 PNG，并按 [产品截图采集与 AI 自动录入规范](product-capture-guide.md) 命名。
- 页面长内容使用连续编号截图，相邻截图保留少量重复内容。
- 截图或对话输入存在缺失时，AI 先完成其他能够可靠识别的内容，再统一报告缺失字段和补充方式；不得因单项缺失中断整个录入任务。

## 10. Mac 外部工作目录

```text
~/EtsyProductWorkspace/
├── catalog/
│   └── products/
│       └── YYYYMMDD-LISTING_ID/
├── results/
│   └── products/
│       └── YYYYMMDD-LISTING_ID/
├── publish/
│   └── products/
│       └── LISTING_ID/
└── test_html/
    └── products/
        └── LISTING_ID/
```

产品目录不增加店铺层级，禁止改成 `catalog/shops/SHOP_NAME/products/` 或 `publish/shops/SHOP_NAME/products/`。Listing ID 比店铺名称稳定；同店铺产品以后通过 `product.yaml` 的 `shop.name` 聚合。

- `catalog/`：用户手工维护的原始资料，程序只读。
- `results/`：AI 和分析程序生成的中间结果与报告。
- `publish/`：可手工拖拽上传到 Hostinger 的发布文件。
- `test_html/`：只供 Mac 本地直接打开检查的完整 HTML，不上传 Hostinger；详细规则由 `wordpress-pages-spec.md` 定义。
- `results/`、`publish/` 与 `test_html/` 可以重新生成。
- 发布目录只使用 Listing ID，不包含首次保存日期。

## 11. 分析结果高层规则

```text
results/products/YYYYMMDD-LISTING_ID/
├── analysis.yaml
├── report.md
├── image-analysis.json
├── review-analysis.json
└── charts/
```

结果至少记录 Listing ID、产品目录 ID、分析时间、输入资料哈希、程序或提示版本、AI 模型名称、主要结论、置信度、缺失数据和限制。

分析章节、图表、证据引用以及 `analyze.html` 的详细内容契约延后到分析页面开发阶段定义。

## 12. 当前阶段延后内容

以下内容明确延后，不在当前总体规范中提前设计：

- 正式 Schema 与自动验证；
- `analyze.html` 的详细章节；
- 产品分析页面视觉与交互；
- 自动上传、同步、回滚和备份；
- 深入的安全过滤策略；
- 缓存和性能优化。
