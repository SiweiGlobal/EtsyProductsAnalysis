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

- 数据由用户手工浏览 Etsy 后保存；本项目不自动抓取 Etsy 页面。
- Git 仓库只保存规范、模板和未来的程序代码。
- 真实产品资料、产品图片、评论图片、分析结果和生成 HTML 全部保存在仓库外。
- 当前网站以私人查看为主要用途，规范优先选择简单、快速、少操作的方案。
- 正式 Schema、HTML 内容章节、页面视觉和自动同步留到对应开发阶段确定。
- 不保存产品视频文件；即使 Etsy 页面存在视频，也不下载、不记录和不发布视频。

## 3. Listing ID 与目录命名

Etsy 产品链接格式：

```text
https://www.etsy.com/listing/{listing_id}/{product-slug}
```

例如 `https://www.etsy.com/listing/4305022710/...` 中的 `4305022710` 是 Listing ID。URL 中 `?` 后面的跟踪参数不属于 Listing ID，保存链接时删除。

原始产品目录固定为：

```text
YYYYMMDD-LISTING_ID
```

例如：

```text
20260718-4305022710
```

- 日期是第一次保存产品的 Mac 本地日期。
- 后续检查同一 Listing 继续使用原目录。
- Listing ID 在 YAML 中使用带引号的字符串。

## 4. 单个产品原始目录

```text
20260718-4305022710/
├── product.yaml
├── description.md
├── images/
│   ├── 01.jpg
│   ├── 02.jpg
│   └── 03.jpg
└── reviews/
    ├── 001/
    │   ├── review.md
    │   └── images/
    │       ├── 01.jpg
    │       └── 02.jpg
    └── 002/
        └── review.md
```

- 不创建 `notes.md`。
- 不创建产品图片 `metadata.yaml`。
- 不创建视频目录。

## 5. product.yaml 通用规则

可填写模板位于 [templates/product/product.yaml](../templates/product/product.yaml)。

- YAML 键名固定使用英文小写。
- 中文注释帮助用户填写，不参与程序判断。
- 原始文本使用 `original`；需要中英文时使用 `zh` 和 `en`。
- 未翻译的 `zh` 或 `en` 可以留空，不能捏造内容。
- 未显示、不确定或不适用的值使用 `null`。
- 布尔值只使用 `true`、`false` 或 `null`。
- 日期使用 `YYYY-MM-DD`。
- 金额与三位货币代码分开保存。
- 店铺累计销量不得记录为单个产品销量。
- 正式必填字段、字段类型、枚举和验证 Schema 延后到数据读取程序开发阶段定义。

## 6. 多规格、价格与规格图片

一个 Listing 可以没有规格、只有一个规格，也可以同时包含颜色、尺寸、材料、数量、款式等多个规格。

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
      original: "Color"
      zh: "颜色"
      en: "Color"
    values:
      - value_id: "01"
        name:
          original: "Gold"
          zh: "金色"
          en: "Gold"
        image_files:
          - "images/02.jpg"
      - value_id: "02"
        name:
          original: "Silver"
          zh: "银色"
          en: "Silver"
        image_files: []
```

- 产品图片仍统一按 Etsy 页面顺序保存为 `images/01.jpg`、`images/02.jpg`。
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
      current: 28.00
      original: 35.00
      discount_percent: 20
    available: true
    sku_original: ""
    image_files:
      - "images/02.jpg"
```

- 每个不同价格的规格组合单独记录。
- `selections` 明确引用对应 `option_id` 和 `value_id`。
- 组合没有专属图片时使用 `image_files: []`。
- 组合图片同样引用产品 `images/` 中的顺序文件。
- 只记录页面实际显示或用户实际观察到的组合，不推测不存在的组合。
- 如果页面只显示价格范围而无法逐项确认，顶层 `price.min`、`price.max` 记录范围，未知组合价格保持 `null`。

## 7. description.md

可填写模板位于 [templates/product/description.md](../templates/product/description.md)。该文件只保存 Etsy 页面原文，不要求翻译。

页面存在时应保存：产品描述、Highlights、Item details、材料、尺寸、颜色、规格、个性化、实体或数字产品信息、配送与退换政策、预计送达、处理时间、运费、发货地、配送目的地、取消政策及其他相关原文。

- 没有出现的信息保持占位符或空白，不自行补充。
- `captured_at` 记录查看日期。
- `deliver_to` 记录预计送达信息所使用的目的地。
- 模板不得包含可能被误认为真实资料的示例地点、日期、价格或政策。

## 8. 评论

每条评论使用独立三位编号目录 `reviews/001/`、`reviews/002/`。模板位于 [templates/product/reviews/001/review.md](../templates/product/reviews/001/review.md)。

- `review.md` 只保存评论原文，不翻译。
- 评论图片保存在该评论自己的 `images/` 目录。
- `review.md` 的 `images` 列表引用对应图片；无图片时使用 `images: []`。
- 不保存评论者姓名、头像、个人主页或其他分析不需要的个人资料。

## 9. 图片

- 产品图片按 Etsy 页面顺序保存为 `01`、`02`、`03`……。
- 支持 `.jpg`、`.jpeg`、`.png`、`.webp`；实际扩展名必须与文件格式一致。
- 同一产品尽量使用一致格式，但程序必须按实际文件名读取。
- 评论图片在各自评论目录内重新从 `01` 开始。
- 规格图片不重复保存，只通过 `product.yaml` 引用产品顺序图片。

## 10. Mac 外部工作目录

```text
~/EtsyProductWorkspace/
├── catalog/
│   └── products/
│       └── 20260718-4305022710/
├── results/
│   └── products/
│       └── 20260718-4305022710/
├── publish/
│   └── products/
│       └── 4305022710/
└── test_html/
    └── products/
        └── 4305022710/
```

- `catalog/`：用户手工维护的原始资料，程序只读。
- `results/`：AI 和分析程序生成的中间结果与报告。
- `publish/`：可手工拖拽上传到 Hostinger 的发布文件。
- `test_html/`：只供 Mac 本地直接打开检查的完整 HTML，不上传 Hostinger；详细规则由 `wordpress-pages-spec.md` 定义。
- `results/`、`publish/` 与 `test_html/` 可以重新生成。
- 发布目录只使用 Listing ID，不包含首次保存日期。

## 11. 分析结果高层规则

```text
results/products/20260718-4305022710/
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
- `product.html` 和 `analyze.html` 的详细章节；
- 页面视觉与交互；
- 自动上传、同步、回滚和备份；
- 深入的安全过滤策略；
- 缓存和性能优化。
