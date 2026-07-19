# EtsyProductsAnalysis

用于记录 Etsy 产品资料格式、分析结果结构，以及 WordPress/Astra 页面接入规范。

## 当前仓库内容

当前阶段只包含：

- 开发规范；
- WordPress Page 与发布目录规范；
- 产品资料录入模板；
- 产品资料、评论资料和产品 HTML 的 AI 执行提示词；
- 产品正文片段与本地完整预览的固定 HTML 模板。

分析程序、自动化 HTML 生成程序、Astra Child PHP 模板和分析页面的详细样式将在后续开发阶段增加；README 不把尚未存在的内容描述为已经完成。

真实产品资料、图片、分析结果和生成的 HTML 必须保存在仓库外，不得提交到 Git。

## 文件职责

- [docs/development-spec.md](docs/development-spec.md)：唯一负责原始资料、字段规则、多规格结构、Mac 工作目录和分析结果的总体规范。
- [docs/product-capture-guide.md](docs/product-capture-guide.md)：按照 Etsy 产品页面从上到下逐项保存资料的中文操作说明。
- [docs/wordpress-pages-spec.md](docs/wordpress-pages-spec.md)：唯一负责 WordPress Page、Astra Child 模板职责、发布目录、线上 URL 和图片 URL 的规范。
- [prompts/codex-fill-product-files-guide.md](prompts/codex-fill-product-files-guide.md)：通用提示词的中文使用说明和对话输入示例。
- [prompts/codex-fill-product-files.md](prompts/codex-fill-product-files.md)：让 Codex 读取固定截图并自动填充 `product.yaml` 和 `description.md` 的纯执行提示词。
- [prompts/codex-fill-reviews.md](prompts/codex-fill-reviews.md)：单独读取当前产品全部评论截图，生成 `reviews.md` 并引用客户评论图片的执行提示词。
- [prompts/codex-generate-product-html.md](prompts/codex-generate-product-html.md)：读取产品资料、原图和评论资料，生成WordPress产品正文片段与Mac完整预览的执行提示词。
- [templates/html/product-fragment.html](templates/html/product-fragment.html)：产品WordPress正文片段的固定结构与作用域样式。
- [templates/html/product-preview.html](templates/html/product-preview.html)：Mac本地完整产品预览的固定外层模板。
- [templates/product](templates/product)：复制到产品目录后由 AI 自动录入的产品资料模板；模板不重复解释完整规范。
- [.env.example](.env.example)：本地与 Hostinger 路径配置示例。
- [.gitignore](.gitignore)：阻止真实资料、结果和生成文件进入 Git。

## AI 提示词使用方法

产品资料录入和评论录入是两个相互独立的步骤。先运行产品资料提示词生成 `product.yaml` 和 `description.md`，需要处理全部评论时再运行评论提示词生成 `reviews.md`。

### 1. 产品资料录入提示词

使用 [prompts/codex-fill-product-files.md](prompts/codex-fill-product-files.md)。对话中必须提供产品链接或 Listing ID，以及全部可选类别、可选项和对应价格；店铺精确销量是可选信息。

推荐使用以下固定格式，并将尖括号中的占位符替换为真实信息：

```text
请查看 prompts/codex-fill-product-files.md。

Listing ID：<LISTING_ID>

产品可选类别是 <OPTION_NAME>：<VALUE_1>、<VALUE_2>。
所有选项价格相同，原价 $<ORIGINAL_PRICE>，折后价 $<CURRENT_PRICE>，折扣 <DISCOUNT>%。

店铺精确销量：<TOTAL_SALES> Sales。

请按照提示词读取截图并填充 product.yaml 和 description.md。
```

使用规则：

- 可以用完整 Etsy 产品链接代替纯数字 Listing ID；
- 有多个可选类别时，必须列出全部类别、全部选项及每个组合的价格；
- 不同选项价格不同时，逐项写明原价、折后价和折扣；
- `$` 统一按 `USD` 保存；
- 不需要提供或记录规格是否可购买、是否缺货；
- 没有精确店铺销量时，删除“店铺精确销量”一行；
- AI 只修改仓库外目标产品目录中的 `product.yaml` 和 `description.md`；
- 产品资料录入阶段不处理 `source-screenshots/reviews/` 中的评论明细。

更详细的输入示例见 [prompts/codex-fill-product-files-guide.md](prompts/codex-fill-product-files-guide.md)。

### 2. 全部评论录入提示词

使用 [prompts/codex-fill-reviews.md](prompts/codex-fill-reviews.md)。评论截图必须已经保存在目标产品目录的 `source-screenshots/reviews/` 中。

固定输入格式：

```text
请查看 prompts/codex-fill-reviews.md。

Listing ID：<LISTING_ID>

请识别并保存该产品的全部评论。
```

使用其他产品时，只需替换 Listing ID。该提示词会：

- 按 `001.png`、`002.png` 的截图批次顺序识别评论；连续多条无客户图片的评论可以合并在同一张截图中；
- 合并 `001-part-02.png` 等长评论续图；
- 带客户图片的评论必须单独截图，并将 `001-image-01.webp` 等客户图片关联到相同截图批次中的唯一评论；
- 在仓库外的产品目录根部生成唯一的 `reviews.md`；
- 使用相对路径引用客户评论图片；
- 保留评论原文，不翻译、不总结、不分类、不分析；
- 不修改评论截图、客户图片、`product.yaml` 或 `description.md`。

### 3. 产品 HTML 生成提示词

产品资料和评论录入完成后，先让 Codex 查看 [prompts/codex-generate-product-html.md](prompts/codex-generate-product-html.md)。提示词载入后，固定输入只有 Listing ID：

```text
Listing ID：<LISTING_ID>
```

使用其他产品时，只需替换 Listing ID，不需要再次提供产品链接、标题、价格、规格、评论、店铺信息或输出路径。该提示词会按 Listing ID 自动定位产品目录，读取目标产品的 `product.yaml`、`description.md`、`reviews.md`、产品原图和客户评论图片，并在同一个 `EtsyProductWorkspace` 中生成：

- `publish/products/<LISTING_ID>/product.html`：粘贴到 WordPress 产品 Page 的正文片段，不包含 `html`、`head`、`body` 等完整页面标签；
- `test_html/products/<LISTING_ID>/product-preview.html`：可在 Mac 浏览器直接打开的完整测试页面，不上传网站；
- `publish/products/<LISTING_ID>/images/`：页面使用的产品图片副本；
- `publish/products/<LISTING_ID>/review-images/`：页面使用的客户评论图片副本。

产品标题使用紧凑字号；`Variations and prices` 必须紧跟在标题正下方、主价格之前，不在页面其他位置重复。产品 HTML 只还原原始产品资料，不添加产品分析结论。

[templates/html/product-fragment.html](templates/html/product-fragment.html) 和 [templates/html/product-preview.html](templates/html/product-preview.html) 是固定空模板，只保存页面结构、样式、固定栏目名称和占位符，禁止写入任何 Listing ID、产品标题、价格、规格、评论或店铺等具体产品数据。每次生成的真实内容只能写入仓库外的 `publish/` 和 `test_html/`。

网站地址固定为 `https://etsyproducts.siweiglobal.com/`。产品页面使用当前固定HTML模板；分析页面的具体视觉效果和正式 Schema 仍延后。

每生成一个 WordPress 正文片段，就在仓库外的 `test_html/` 生成对应的完整 HTML 预览；当前产品正文对应 `product-preview.html`。`test_html/` 不上传网站。
