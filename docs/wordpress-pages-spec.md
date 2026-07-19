# WordPress Page 与发布接入规范

## 1. 本文职责

本文是以下内容的唯一规范来源：

- WordPress 产品 Page 与分析 Page；
- 两个 Astra Child Page 模板的职责；
- Mac `publish/` 与 Hostinger uploads 目录；
- 产品页面、分析页面和发布资源的线上 URL。
- Mac `test_html/` 完整浏览器预览文件。

产品原始资料和多规格结构只在 [development-spec.md](development-spec.md) 中定义，本文不重复。产品页面的HTML章节、发布资源和基础响应式模板在本文固定；分析页面详细内容仍延后。

## 2. 简化原则

- 网站主要供个人查看，优先简单、快速、少量操作。
- 每个产品手工创建两个 WordPress Page。
- 发布文件可以通过 Hostinger File Manager 手工拖拽，不设计自动同步。
- AI 生成的 HTML 视为本地可信内容；详细过滤策略延后。
- PHP 模板未来必须把 HTML 当作文本读取和输出，不能执行生成文件中的 PHP 代码。

## 3. WordPress Page

### 3.1 产品 Page

```text
Page title: LISTING_ID
Slug: LISTING_ID
Parent: None
Template: Etsy Product
URL: https://etsyproducts.siweiglobal.com/LISTING_ID/
Body: empty
```

程序只使用 Slug 识别 Listing ID。发布前确认 Slug 没有被 WordPress 改成 `LISTING_ID-2`。

### 3.2 分析 Page

```text
Page title: Analyze
Slug: analyze
Parent: LISTING_ID
Template: Etsy Analysis
URL: https://etsyproducts.siweiglobal.com/LISTING_ID/analyze/
Body: empty
```

发布前确认父页面正确，且 Slug 没有被改成 `analyze-2`。

### 3.3 Page 与生成 HTML

每个产品最终只有两个网站页面：

```text
产品 WordPress Page + product.html = /{listing_id}/
分析 WordPress Page + analyze.html = /{listing_id}/analyze/
```

WordPress Page 负责 URL、父子关系和 Astra 外框；生成 HTML 负责正文。两个 Page 的后台正文保持为空。

## 4. Astra Child 模板

```text
public_html/wp-content/themes/astra-child/
├── style.css
├── functions.php
└── page-templates/
    ├── etsy-product.php
    └── etsy-analysis.php
```

后台模板名称固定为：

```text
Etsy Product
Etsy Analysis
```

### Etsy Product

- 获取当前 Page Slug。
- 验证 Slug 只包含数字，并作为 Listing ID。
- 读取 uploads 下 `etsy-products/products/{listing_id}/product.html`。
- 使用 Astra 页眉、正文容器和页脚输出内容。
- 文件不存在或 Slug 无效时显示明确提示，不猜测其他路径。

### Etsy Analysis

- 确认当前 Page Slug 是 `analyze`。
- 获取父页面 Slug，验证只包含数字，并作为 Listing ID。
- 读取 uploads 下 `etsy-products/products/{listing_id}/analyze.html`。
- 使用 Astra 页眉、正文容器和页脚输出内容。
- 父页面或文件不存在时显示明确提示。

Astra Child 只保存模板代码和未来公共样式，不保存产品 HTML、图片或分析结果。

## 5. 发布目录

Mac：

```text
~/EtsyProductWorkspace/publish/
└── products/
    └── LISTING_ID/
        ├── product.html
        ├── analyze.html
        ├── images/
        ├── review-images/
        └── analysis-images/
```

Hostinger：

```text
public_html/wp-content/uploads/etsy-products/
└── products/
    └── LISTING_ID/
        ├── product.html
        ├── analyze.html
        ├── images/
        ├── review-images/
        └── analysis-images/
```

Mac `publish/` 内部结构与 Hostinger `wp-content/uploads/etsy-products/` 内部结构完全一致。当前只规定手工上传，不规定 SFTP、自动同步、删除或回滚。

## 6. HTML 与线上 URL

`product.html` 和 `analyze.html` 是正文片段，不包含 `<!doctype html>`、`<html>`、`<head>` 或 `<body>`。

产品页固定使用 [product-fragment.html](../templates/html/product-fragment.html)。全部规格价格直接放在产品概要的标题正下方、主价格之前；后续章节依次为原始详情、配送退换、评论汇总、已保存评论明细、店铺快照和采集信息，不再重复独立规格章节。店铺快照始终位于页面末尾；评论明细只来自 `reviews.md`，客户评论图片复制到 `review-images/`，评论文字截图不发布。页面只做资料还原，不进行产品分析。

产品正文片段允许包含模板内作用域限定的 `<style>`，但不依赖JavaScript。未来迁移到Astra Child公共样式时可以移除片段内样式，不改变HTML类名和章节结构。

为减少模板处理和上传后的修改，发布 HTML 中的图片与图表统一使用站点根路径。

产品图片：

```html
<img src="/wp-content/uploads/etsy-products/products/LISTING_ID/images/01.webp" alt="Product image 1">
```

客户评论图片：

```html
<img src="/wp-content/uploads/etsy-products/products/LISTING_ID/review-images/001-image-01.webp" alt="Review customer image 1">
```

分析图片：

```html
<img src="/wp-content/uploads/etsy-products/products/LISTING_ID/analysis-images/01.png" alt="Analysis image 1">
```

产品页链接分析页：

```html
<a href="/LISTING_ID/analyze/">Analyze</a>
```

分析页返回产品页：

```html
<a href="/LISTING_ID/">Back to product</a>
```

生成程序必须用当前 Listing ID 替换 `LISTING_ID` 占位符。禁止输出 `/Users/...` 等 Mac 绝对路径。

此方案接受 uploads 中的图片和 HTML 文件能够通过直接 URL 访问，符合当前私人、低访问量网站的简化目标。更严格的访问控制以后如有需要再设计。

## 7. 本地完整 HTML 预览

每生成一个 WordPress 正文片段时，必须额外生成对应的完整 HTML 预览。产品与分析正文都存在时，目录中共有两份预览：

```text
~/EtsyProductWorkspace/test_html/
└── products/
    └── LISTING_ID/
        ├── product-preview.html
        └── analyze-preview.html
```

对应关系：

```text
publish/products/LISTING_ID/product.html
→ test_html/products/LISTING_ID/product-preview.html

publish/products/LISTING_ID/analyze.html
→ test_html/products/LISTING_ID/analyze-preview.html
```

两份预览文件必须是可以在 Mac Finder 中双击并由浏览器直接打开的完整 HTML 文档，必须包含：

```html
<!doctype html>
<html>
<head>
<body>
```

预览文件使用本地相对资源路径。以 `product-preview.html` 为例，产品图片路径为：

```html
<img src="../../../publish/products/LISTING_ID/images/01.webp" alt="Product image 1">
```

生成预览文件时，需要将正文片段中的线上资源前缀：

```text
/wp-content/uploads/etsy-products/products/LISTING_ID/
```

替换为：

```text
../../../publish/products/LISTING_ID/
```

本地产品预览链接到本地分析预览：

```html
<a href="analyze-preview.html">Analyze</a>
```

本地分析预览返回本地产品预览：

```html
<a href="product-preview.html">Back to product</a>
```

`test_html/` 必须与 `publish/` 平级，不能放进 `publish/`，避免手工拖拽上传时误上传。上传 Hostinger 时只选择 `publish/` 中的内容，禁止上传 `test_html/`。

## 8. 手工使用流程

1. AI 从 `catalog/products/YYYYMMDD-LISTING_ID/` 读取原始资料。
2. 生成 `publish/products/LISTING_ID/product.html`，复制产品图片及 `reviews.md` 实际引用的客户评论图片；评论文字截图不进入发布目录。
3. 分析后生成 `publish/products/LISTING_ID/analyze.html` 和分析图片。
4. 同时生成 `test_html/products/LISTING_ID/product-preview.html` 和 `analyze-preview.html`。
5. 在 Mac 中双击两个预览文件，检查文字、图片和页面跳转。
6. 只将 `publish/` 中的内容手工拖拽到 Hostinger `wp-content/uploads/etsy-products/`，不上传 `test_html/`。
7. 创建正文为空的 Listing ID 产品 Page，选择 `Etsy Product`。
8. 创建正文为空的 `Analyze` 子 Page，选择 `Etsy Analysis`，父页面选择产品 Page。
9. 检查两个 Page 的 Slug、父子关系和 URL。

## 9. 当前阶段延后内容

- PHP Page 模板实现；
- 分析页HTML详细内容和视觉；
- 正式 Schema；
- 自动同步、回滚和备份；
- 更严格的内容过滤和访问控制；
- 缓存和性能优化。
