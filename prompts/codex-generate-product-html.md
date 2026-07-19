# Codex：输入 Listing ID 自动生成产品页面和本地预览

读取本提示词后，只从用户当前对话取得一个纯数字 Listing ID，然后自动定位对应产品目录。不要要求用户再次提供产品链接、标题、价格、规格、评论、店铺信息或输出路径，也不要修改本提示词文件本身。

任务目标：读取产品目录中的结构化资料和原图，使用项目固定模板生成WordPress产品正文片段与Mac完整预览页面。当前只还原和展示原始产品资料，不进行产品分析。

## 一、输入与目录定位

用户只需提供纯数字 Listing ID。取得 Listing ID 后，在以下常用目录中查找名称以 `-LISTING_ID` 结尾的唯一产品目录：

- `~/Codex/EtsyProductWorkspace/catalog/products/`；
- `~/EtsyProductWorkspace/catalog/products/`。

找到产品目录后，将它所在的 `EtsyProductWorkspace` 目录记为 `WORKSPACE_ROOT`。后续输入和输出都以这个根目录为准。

找不到产品目录时停止并报告已检查的位置；找到多个匹配目录时停止并列出候选目录，不猜测。除此以外，不向用户询问已经保存在产品目录中的信息。

## 二、读取的数据

必须读取：

- `product.yaml`；
- `description.md`；
- `images/` 中全部真实产品原图。

存在时读取：

- `reviews.md`；
- `source-screenshots/reviews/` 中被 `reviews.md` 引用的客户评论图片。

不得读取或发布：

- 产品页面截图；
- 评论文字截图；
- Etsy推荐商品；
- 店铺其他商品评论；
- 产品视频；
- 未被 `reviews.md` 引用的文件。

## 三、固定模板

生成前必须读取：

- `templates/html/product-fragment.html`；
- `templates/html/product-preview.html`。

保留模板的类名、章节顺序、响应式规则和总体结构。替换全部双花括号占位符，最终文件不得残留 `{{...}}`。

## 四、输出目录

WordPress正文片段：

```text
WORKSPACE_ROOT/publish/products/LISTING_ID/product.html
```

产品图片复制到：

```text
WORKSPACE_ROOT/publish/products/LISTING_ID/images/
```

被评论引用的客户图片复制到：

```text
WORKSPACE_ROOT/publish/products/LISTING_ID/review-images/
```

Mac完整预览：

```text
WORKSPACE_ROOT/test_html/products/LISTING_ID/product-preview.html
```

只允许修改本次 Listing ID 对应的上述生成目录。已有同名生成文件可以覆盖；禁止修改 `catalog/` 原始资料、GitHub提示词和GitHub模板。

如果某个非必填字段缺失，继续使用其余资料完成页面并省略空内容，最后报告缺失项。只有产品目录、`product.yaml`、`description.md`或产品原图不存在时才停止生成。

## 五、product.html内容规则

`product.html` 是WordPress正文片段：

- 不包含 `<!doctype html>`、`<html>`、`<head>` 或 `<body>`；
- 包含模板中的作用域样式与一个 `<article>`；
- 不包含PHP；
- 不依赖JavaScript；
- 不写Mac绝对路径；
- 文本写入HTML前进行必要转义；
- Etsy原文不翻译、不改写、不纠错；
- 空字段、`null`和未出现的Markdown占位注释不显示；
- 动态价格、折扣、送达时间、评分和销量明确作为采集快照展示。

章节顺序固定为：

1. 分类路径；
2. 产品图片与产品概要；
3. 标题正下方、主价格之前的全部规格和对应价格；
4. 原始产品详情；
5. 配送与退换政策；
6. 当前产品评论汇总；
7. 已保存的评论明细和客户评论图片；
8. 店铺快照；
9. 数据采集时间与原始Etsy链接。

### 产品图片

- 读取 `images/` 的真实文件列表并自然排序；
- 展示全部产品图片；
- 第一张使用 `loading="eager"`，其他使用 `loading="lazy"`；
- 每张图片可以链接到原尺寸文件；
- 不根据图片内容编造说明，alt只使用 `Product image N`；
- 发布片段使用：

```text
/wp-content/uploads/etsy-products/products/LISTING_ID/images/FILENAME
```

### 价格和规格

- 顶层价格显示当前价、原价和折扣；
- 规格价格表直接放在产品概要内的标题正下方、主价格之前，不在页面下方重复生成独立规格章节；
- 币种使用 `product.yaml` 的三位代码；
- 显示全部 `variation_options` 和全部 `offerings`；
- 同价规格也必须分别展示；
- 不显示可购买、缺货或库存状态。

### 产品详情

- 将 `description.md` 的实际原文内容转换为语义化HTML；
- 保留原章节顺序、段落、列表和符号；
- 不显示front matter；
- 不显示HTML占位注释；
- 不复制相同内容填充空章节。

### 配送退换

- 使用 `product.yaml` 的结构化字段和 `description.md` 原文；
- 相同信息只展示一次；
- 显示发货地、配送目的地、预计送达、运费、退货、换货和处理时间中实际存在的字段。

### 评论

- 总评分、总评论数、质量、物流、客服、推荐比例和Etsy AI摘要来自 `product.yaml.review_summary`；
- 评论明细只来自 `reviews.md`；
- 明确区分“Etsy评论汇总数量”和“本地已保存评论数量”；
- 每条评论显示星级、姓名、时间、购买规格、原始文字、推荐标记和卖家回复中实际存在的内容；
- 不显示评论截图路径或截图批次等内部采集字段；
- 客户评论图片只引用 `reviews.md` 中已有的图片，发布路径为：

```text
/wp-content/uploads/etsy-products/products/LISTING_ID/review-images/FILENAME
```

- 不描述或分析客户图片内容。

### 店铺快照

- 店铺区域必须位于产品页末尾；
- 显示店铺名称、标准链接、地点、评分、评论数、精确销量、开店年数、Star Seller、回复速度和采集时间中实际存在的内容；
- 明确标注这是随产品采集的店铺快照，不是单个产品销量。

## 六、本地完整预览

`product-preview.html` 必须是包含doctype、html、head和body的完整文档。

把发布片段中的线上资源前缀：

```text
/wp-content/uploads/etsy-products/products/LISTING_ID/
```

替换为：

```text
../../../publish/products/LISTING_ID/
```

同时把分析链接：

```text
/LISTING_ID/analyze/
```

替换为：

```text
analyze-preview.html
```

将替换路径后的完整产品片段放入 `product-preview.html` 模板的 `{{PRODUCT_FRAGMENT_HTML}}`。

## 七、验证

生成后必须检查：

1. `product.yaml`、`description.md`和存在的`reviews.md`能够正常读取；
2. 产品Listing ID在所有输入和输出中一致；
3. `product.html`没有doctype、html、head或body标签；
4. `product-preview.html`包含完整HTML文档标签；
5. 两个文件都没有残留双花括号占位符；
6. HTML标签结构有效；
7. 发布HTML中没有Mac绝对路径；
8. 产品图片数量与发布目录复制数量一致；
9. 被引用客户图片数量与发布目录复制数量一致；
10. 本地预览中的每个相对图片路径都真实存在；
11. 发布片段中的图片路径都使用固定站点根路径；
12. 评论汇总数量与已保存评论数量没有混淆；
13. 最终改动只涉及本次Listing的`publish/`和`test_html/`生成目录。

## 八、完成后回复

只需报告：

- Listing ID；
- 生成的WordPress正文片段路径；
- 生成的Mac完整预览路径；
- 产品图片和客户评论图片复制数量；
- 展示的评论明细数量；
- HTML结构和图片路径是否验证通过；
- 仍缺少、未显示或需要人工核对的数据。

## 九、用户输入格式

本提示词已经在当前任务中被指定时，用户只需输入：

```text
Listing ID：<LISTING_ID>
```

示例中的尖括号内容必须替换为真实纯数字 Listing ID。不要把示例值或任何产品数据写入固定HTML模板。
