# Etsy 产品截图采集与 AI 自动录入规范

## 1. 目的

本规范用于用尽量少的操作保存 Etsy 单个产品的关键信息。

新的工作方式是：

1. 用户创建产品目录；
2. 用户按固定顺序截取少量页面截图；
3. 用户单独保存产品原图；
4. 用户在对话框中输入截图无法完整显示的规格选项；
5. 用户进入 `View all reviews for this item`，从第一条到最后一条连续截图；
6. AI 读取截图和用户补充文字；
7. 产品资料提示词自动填写 `product.yaml` 和 `description.md`，不处理全部评论截图；
8. 需要评论原文时，单独运行评论提示词生成 `reviews.md`；
9. 用户只检查 AI 标记为不确定或缺失的内容。

用户不再逐字段手工填写 YAML，也不再逐段复制产品描述。

## 2. 核心原则

- 截图是原始证据，AI 生成的 YAML 和 Markdown 是结构化结果。
- AI 只能录入截图中能够看清的内容和用户明确输入的内容。
- 截图中没有显示、被遮挡或无法确认的信息必须使用空值或 `null`，不能猜测。
- 产品原文不翻译；AI 必须把 Etsy 原文保存到 `original` 字段或 `description.md`。
- 当前产品数据、当前产品评论和店铺辅助信息必须分开。
- 店铺不作为产品目录的上级层级。
- 产品视频不保存。
- Etsy 推荐商品、平台广告和其他商品评论不保存。

## 3. 产品目录

目录仍然使用：

```text
~/EtsyProductWorkspace/catalog/products/YYYYMMDD-LISTING_ID/
```

例如：

```text
~/EtsyProductWorkspace/catalog/products/YYYYMMDD-LISTING_ID/
```

目录结构固定为：

```text
YYYYMMDD-LISTING_ID/
├── product.yaml
├── description.md
├── reviews.md              # 运行独立评论提示词后生成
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

说明：

- `source-screenshots/` 保存 Etsy 页面截图，只作为 AI 识别证据；
- `source-screenshots/截图范围说明.md` 是随产品目录保留的中文截图速查文件；
- `images/` 保存产品原图，用于图片分析和以后生成 HTML；
- `source-screenshots/reviews/` 保存当前产品的全部评论列表截图；
- 不建立逐条评论目录，也不生成单条 `review.md`；独立评论提示词只在产品根部生成一个 `reviews.md`；有客户评论图片时下载并保留真实图片格式；
- 原始截图不复制到 `publish/`，也不上传网站；
- 不创建店铺层级目录。

## 4. 截图前的统一设置

每次截图前按照以下规则准备浏览器：

1. 打开需要保存的 Etsy 产品页面；
2. 确认网址中的 Listing ID 与产品目录一致；
3. 删除或忽略网址问号后的跟踪参数；
4. 浏览器页面缩放优先使用 100%；
5. 页面宽度保持能够同时看清图片区域和右侧产品信息；
6. 等待产品图片和文字加载完成；
7. 关闭遮挡内容的登录提示、Cookie 提示、聊天窗口和其他弹窗；
8. 截图前展开需要保存的折叠区域；
9. 保证每行文字完整，不在句子中间截断；
10. 优先保存 PNG，避免文字因压缩而模糊。

截图允许包含少量无关边缘内容，但必须保证需要识别的文字清楚完整。

### 4.1 产品链接的取得方式

产品总览截图不要求包含浏览器地址栏。AI 按以下顺序取得产品链接：

1. 从产品目录名 `YYYYMMDD-LISTING_ID` 取得 Listing ID，并生成标准链接 `https://www.etsy.com/listing/LISTING_ID/`；
2. 用户在对话框中提供完整 Etsy 产品链接时，优先使用该链接中的 Listing ID，并删除问号及其后的跟踪参数；
3. 目录名和对话框链接同时存在时，AI 必须核对两个 Listing ID 是否一致；
4. 两者不一致时，AI 继续处理不依赖 Listing ID 的资料，但必须在最终补充清单中标记冲突，不能自行选择其中一个覆盖另一个。

因此，不需要为了保存链接而专门截图浏览器地址栏。

## 5. 截图的通用质量要求

每张截图必须满足：

- 文字能够放大后清楚阅读；
- 不使用手机拍摄电脑屏幕；
- 不出现鼠标提示框遮挡价格或文字；
- 不把下拉框、弹窗或固定菜单挡在关键信息上；
- 长内容使用多张连续截图；
- 连续截图之间保留一小部分重复内容，方便 AI 确认上下衔接；
- 同一部分超过一张时使用两位顺序编号；
- 不为了减少截图数量而把页面缩得非常小。

正确的连续命名：

```text
02-product-details-01.png
02-product-details-02.png
02-product-details-03.png
```

错误命名：

```text
截图1.png
新截图.png
产品信息最终版.png
```

## 6. 必须保存的产品原图

截图只能用于识别文字和页面状态，不能替代产品原图。

仍然需要把 Etsy 当前 Listing 的产品图片按页面顺序保存到：

```text
images/01.webp
images/02.webp
images/03.webp
```

规则：

- 第一张主图固定为 `01`；
- 其他图片完全按照 Etsy 显示顺序编号；
- Etsy 默认下载为 WebP 时直接保存为 `01.webp`、`02.webp`，不转换为 PNG 或 JPG；
- 如果某张原图实际是 JPG、JPEG 或 PNG，保留它的真实扩展名；
- 不能只修改文件名扩展名来伪装格式；
- 不需要手工填写图片说明；
- 不保存视频；
- 不保存页面顶部推荐商品的图片；
- 规格选项有对应图片时，用户在对话框中说明对应关系；
- AI 根据用户说明把图片路径写入规格字段。

## 7. 第一张截图：产品总览

文件名固定为：

```text
source-screenshots/01-overview.png
```

这张截图尽量同时包含：

- 页面顶部分类路径；
- 产品主图的一部分；
- Etsy’s Pick 等产品标记；
- 购物车热度；
- 当前价格；
- 划线原价；
- 折扣比例；
- 促销结束提示；
- 完整产品标题；
- 店铺名称；
- 标题附近的评分或 Star Seller 标记；
- 发货地区；
- 预计送达提示；
- 规格选择框的名称，例如 `Primary color`；
- 页面能够看到的产品状态。

如果一张截图无法保证标题、价格和分类都清楚，可以增加：

```text
source-screenshots/01-overview-02.png
```

AI 从这部分截图写入：

- `title`；
- `category`；
- `price`；
- `promotion`；
- `status`；
- `shipping` 中页面顶部能够确认的字段；
- `shop.name`；
- `media.product_image_count`，但只有截图或本地文件能够确认时才填写。

页面顶部的推荐商品、广告商品和推荐价格不得录入当前产品。

## 8. 第二组截图：产品详细信息

Etsy 经常把 Highlights、Item details 和完整产品描述放在同一个区域，因此不再拆成两组截图。

先展开 `Item details`、`Learn more about this item` 或其他显示完整内容的按钮。文件名固定为：

```text
source-screenshots/02-product-details-01.png
```

内容较长时继续：

```text
source-screenshots/02-product-details-02.png
source-screenshots/02-product-details-03.png
```

从该产品详细信息区域第一行开始，一直截到最后一行。截图尽量包含：

- Highlights；
- Materials；
- Made to Order；
- Handmade；
- 完整产品描述；
- 尺寸；
- 颜色说明；
- 数量；
- 个性化说明；
- 制作方法；
- 包装内容；
- 使用场景；
- 产品类型；
- 其他与当前商品有关的细节。

截图规则：

- 必须展开被折叠的完整描述；
- 每张截图与上一张保留少量重复文字；
- 不漏掉展开后的隐藏部分；
- 不把 Related searches 或推荐商品混入；
- 不需要由用户判断一段文字属于 Highlights、Item details 还是 Product description，AI 负责分类；
- AI 不翻译、不总结、不修正卖家拼写。

AI 将识别结果写入：

- `description.md → Product description`；
- `description.md → Highlights`；
- `description.md → Item details`；
- `product.yaml → attributes`；
- `product.yaml → materials`；
- `product.yaml → tags`，但只有页面明确显示产品标签时才写；
- `product.yaml → product_type`。

Related searches 不是卖家产品标签，不写入 `tags`。

## 9. 第三组截图：配送与退换政策

展开 `Shipping and return policies`，文件名固定为：

```text
source-screenshots/03-shipping-returns.png
```

必须尽量包含：

- 预计送达日期；
- 是否接受退货；
- 是否接受换货；
- 退货期限；
- 是否免邮；
- 具体运费；
- 发货城市、州或国家；
- 配送目的地；
- 处理时间；
- 取消政策；
- 当前产品的其他店铺政策。

如果一张无法完整显示，继续使用：

```text
source-screenshots/03-shipping-returns-02.png
```

AI 把结构化数据写入：

- `product.yaml → shipping`；
- `product.yaml → returns`。

AI 把全部可见原文写入：

```text
description.md → Shipping and return policies
```

预计送达与配送目的地相关，因此截图必须尽量让配送目的地同时可见。

## 10. 第四组截图：当前产品评论汇总

文件名固定为：

```text
source-screenshots/04-reviews-summary.png
```

只截取 `Reviews for this item` 区域，尽量包含：

- 当前商品平均评分；
- 当前商品评论总数；
- Item quality；
- Shipping；
- Customer service；
- Buyers recommend；
- Etsy 自动生成的买家意见摘要；
- Appearance、Quality、Shipping & Packaging 等主题计数。

AI 把这些内容写入：

```text
product.yaml → review_summary
```

必须区分：

- `Reviews for this item` 是当前产品评论；
- `All reviews from this shop` 是店铺所有商品评论。

后者不能写入当前产品的 `review_summary` 或 `reviews/`。

## 11. 第五组截图：页面底部店铺快照

文件名固定为：

```text
source-screenshots/05-shop.png
```

截图只需要包含店铺辅助信息：

- 店铺名称；
- 店铺名称后面显示的地点原文，包括国家、地区或城市和州；
- 店铺平均评分；
- 店铺评论数；
- 店铺累计销量；
- 开店年数；
- Star Seller；
- 回复速度；
- 店铺成员数量。

AI 把这些信息写入：

```text
product.yaml → shop
```

AI 识别店铺名称后，同时生成标准店铺链接：

```text
https://www.etsy.com/shop/{店铺名称}
```

识别截图中的店铺名称后，按以下结构填写：

```yaml
shop:
  name: "SHOP_NAME"
  url: "https://www.etsy.com/shop/SHOP_NAME"
```

店铺名称必须取自 `05-shop.png` 或总览截图，保持原文和大小写，不翻译、不自行改写。

店铺名称后面的地点写入 `shop.country_original`。页面显示什么地点就保存什么原文，不要根据常识补写国家名称。

如果需要精确店铺销量，手动进入 Etsy 店铺页面，将完整销量文字输入对话框，例如：

```text
店铺精确销量：<TOTAL_SALES> Sales。
```

AI 将整数 `<TOTAL_SALES_INTEGER>` 写入 `shop.total_sales`，将 `<TOTAL_SALES> Sales` 原样写入 `shop.total_sales_original`，并设置 `shop.total_sales_source: "manual_dialog"`。对话框提供的精确值优先于 `05-shop.png` 中的缩写销量。

店铺信息只是产品背景，未来放在产品页面最后。不要截取或保存：

- 店铺成员头像；
- Follow shop；
- Message seller；
- 店铺其他商品；
- 店铺全部评论正文。

如果第一页总览已经清楚显示全部需要的店铺信息，可以不保存 `05-shop.png`；但一般仍建议保存，因为页面底部的数据更完整。

## 12. 可选截图

只有页面确实出现相应内容时才增加以下截图。

### 12.1 个性化输入要求

```text
source-screenshots/06-personalization.png
```

保存输入说明、字符限制、是否必填等内容。

### 12.2 其他重要政策

```text
source-screenshots/07-additional-policy.png
```

只保存与当前商品直接相关、但未出现在配送退换截图中的政策。

### 12.3 页面异常或缺货

```text
source-screenshots/08-status.png
```

用于保存已下架、售罄、部分规格不可用或其他异常状态。

## 13. 规格选项和价格必须由用户在对话框中输入

下拉框中的隐藏值不适合依赖普通页面截图识别，因此颜色、尺寸、材料、数量、款式等规格必须由用户手工输入给 AI。截图中显示了某个已选值，也不能代替完整的对话框输入。

对话框输入必须同时包括：

- 所有规格名称；
- 每个规格的全部可选项；
- 每个选项或组合的价格；
- 币种或页面使用的标准货币符号；
- 规格与产品图片的对应关系。

使用 `$` 且没有其他币种说明时按 `USD` 保存。规格录入不要求检查或记录是否可购买、是否缺货。

如果所有选项价格相同，也必须明确写“所有选项价格相同”并给出价格，不能只提供选项名称。

推荐使用以下固定格式：

```text
规格：
1. OPTION_A：VALUE_A1、VALUE_A2、VALUE_A3
2. OPTION_B：VALUE_B1、VALUE_B2、VALUE_B3

组合与价格：
1. VALUE_A1 + VALUE_B1：$<PRICE_A>，无独立图片
2. VALUE_A1 + VALUE_B2：$<PRICE_B>，对应 images/04.webp
3. VALUE_A2 + VALUE_B1：$<PRICE_A>，无独立图片
4. VALUE_A3 + VALUE_B3：$<PRICE_B>，无独立图片
```

如果只有一个规格：

```text
规格：
1. OPTION_A：VALUE_A1、VALUE_A2、VALUE_A3

价格：
所有选项均为 <CURRENT_PRICE> USD。

图片对应：
VALUE_A1 对应 images/02.webp；VALUE_A2 和 VALUE_A3 没有独立图片。
```

输入时必须说明：

- Etsy 显示的规格名称原文；
- 每个可见选项原文；
- 不同组合的价格；
- 是否有对应产品图片；
- 个性化内容是否影响价格。

AI 将用户输入写入：

- `product.yaml → variation_options`；
- `product.yaml → offerings`。

AI 不得补全用户没有明确提供的规格组合，也不添加可购买、缺货、可用状态或是否实际选中过等字段。

用户没有提供规格和价格文字时，AI 仍然继续识别标题、描述、配送、评论和店铺等其他信息，但：

- `manual_variations_received` 保持 `false`；
- 不根据总览截图中当前选中的一个值推断完整规格；
- 不把顶层展示价格自动复制给所有规格；
- 最终必须要求用户补充完整规格、价格和无法由标准货币符号确定的币种。

## 14. 全部产品评论截图规范

本节首先规定截图范围和文件命名。产品资料录入提示词不处理评论；完成截图后，可以单独使用 `prompts/codex-fill-reviews.md` 识别评论原文并生成产品目录根部的 `reviews.md`。

### 14.1 打开正确的评论列表

在当前产品页面点击：

```text
View all reviews for this item
```

必须确认打开的是当前 Listing 的全部评论，而不是：

```text
All reviews from this shop
```

### 14.2 保存位置和命名

所有评论截图统一保存到：

```text
source-screenshots/reviews/
```

从页面最上方第一条评论开始，按照向下滚动的顺序命名：

```text
source-screenshots/reviews/001.png
source-screenshots/reviews/002.png
source-screenshots/reviews/003.png
```

三位编号代表截图批次顺序，不代表单条评论编号。连续多条评论都没有客户图片时，可以把页面中同时完整可见的多条评论合并保存到同一张截图中。下一次向下滚动后保存为 `002.png`，依次继续。

出现以下情况时不能合并：

- 某条评论显示客户上传图片；
- 合并后会截断评论文字；
- 为容纳更多评论需要把页面缩小到文字无法清楚识别；
- 无法明确区分每条评论的星级、姓名、日期、规格和正文。

### 14.3 每张截图必须尽量包含的信息

- 评论星级；
- 用户显示姓名；
- 评论时间；
- 买家购买的产品类型、颜色、尺寸或其他规格；
- 完整评论文字。

页面存在时，还应保留：

- `This item` 标记；
- 评论图片缩略图；
- 卖家回复；
- Etsy 页面显示的其他当前评论信息。

一张合并截图可以包含多条无图评论，但每一条都必须满足上述范围。

### 14.4 从第一条截到最后一条

- 从 `View all reviews for this item` 的第一条评论开始；
- 持续向下滚动并等待新评论加载完成；
- 一直截图到最后一条评论；
- 不使用星级、主题或是否带图等筛选条件；
- 保持同一种排序方式，不在截图途中切换排序；
- 如果页面有分页，按照第一页到最后一页的顺序截图；
- 第一张截图尽量包含 `View all reviews for this item` 标题或能够证明是当前产品评论的区域。

### 14.5 避免截断评论

- 合并截图必须从一条完整评论的开头开始，并在一条完整评论的结尾结束；
- 尽量让每条评论的星级、姓名、时间、购买类型和文字完整出现在同一张截图中；
- 一条长评论必须跨多张截图时，第一张使用 `001.png`，续图使用 `001-part-02.png`、`001-part-03.png`；
- 正文续图前后保留一部分重复文字；
- 不要在评论文字中间滚动过大而漏掉句子；
- 相邻截图批次之间允许少量页面内容重复，AI 会根据姓名、日期和正文去重。

### 14.6 客户评论图片命名

评论中显示客户上传图片时：

1. 把这条带图评论单独保存为一个截图批次，例如 `001.png`；截图中不要包含前后其他评论；
2. 点击评论图片，尽量打开到页面允许查看的最大尺寸；
3. 下载 Etsy 提供的图片文件；
4. Etsy 默认下载为 WebP 时，按图片显示顺序保存为：

```text
source-screenshots/reviews/001-image-01.webp
source-screenshots/reviews/001-image-02.webp
source-screenshots/reviews/001-image-03.webp
```

其中：

- `001` 表示图片属于单独截图批次 `001.png` 中的唯一评论；
- `image` 明确表示这是评论附图，不是长评论正文续图；
- 最后的 `01`、`02`、`03` 表示该评论附图顺序。

另一个单独截图批次中评论的第一张附图命名为：

```text
source-screenshots/reviews/002-image-01.webp
```

评论没有显示图片时，不创建任何 `001-image-*` 文件，并优先与前后连续的无图评论合并截图。

如果实际下载的评论图片是 JPG、JPEG 或 PNG，保留真实扩展名，例如：

```text
source-screenshots/reviews/001-image-01.jpg
```

禁止把 WebP 文件只改后缀为 PNG 或 JPG。

不要使用 `001-01.png` 表示评论图片，因为它容易与正文续图混淆。

### 14.7 产品资料录入阶段明确不做的事情

- 不生成 `reviews/001/` 等逐条评论目录；
- 不生成 `review.md`；
- 不单独识别评论字段；
- 不对评论翻译、总结或分类；
- 不进行评论分析；
- 不处理评论图片内容；只下载页面能够提供的客户评论图片并保留真实格式；
- 不把评论截图复制到发布目录。

上述限制适用于 `codex-fill-product-files.md`。需要处理评论时，改用独立的 `codex-fill-reviews.md`：它只生成一个 `reviews.md`，按截图批次读取多条评论，并将客户图片关联到带图评论的单独截图批次，不翻译、不总结、不分类、不进行评论分析。

## 15. 用户提交给 AI 时的固定说法

完成截图和产品图片后，可以直接告诉 AI：

```text
请读取这个 Etsy 产品目录中的 source-screenshots 和 images。
按照项目规范识别并填写 product.yaml 和 description.md。
source-screenshots/reviews 中是当前产品的全部评论截图。本次运行产品资料提示词，只保留原始截图，不识别、不拆分、不生成评论文件，也不分析评论。
页面原文不要翻译。无法确认的字段保持空值或 null，不要猜测。

产品链接：
可以留空，由产品目录名中的 Listing ID 生成；也可以在这里粘贴完整 Etsy 产品链接。

规格信息：
在这里填写规格名称、全部选项、每个选项或组合的价格、币种或货币符号，以及图片对应关系。

```

如果 AI 发现截图或对话输入缺少必要内容，不要中断整个录入任务。AI 应先完成所有能够可靠完成的字段，把缺失字段保留为空值或 `null`，然后在完成结果中统一列出缺失内容、补充方式和建议补截范围。

## 16. AI 自动录入规则

AI 收到产品目录后按照以下顺序处理：

1. 从目录名取得 Listing ID 并生成标准产品链接；对话中另有链接时核对两者；
2. 检查必需截图是否存在，记录缺失项但不中断后续识别；
3. 检查产品原图顺序和数量；
4. 识别 `01-overview` 并填写身份、分类、标题、价格和促销；
5. 识别 `02-product-details`，写入完整产品描述、Highlights、Item details、材料和属性；
6. 识别 `03-shipping-returns` 并填写配送与退换信息；
7. 识别 `04-reviews-summary` 并填写当前产品评论汇总；
8. 识别 `05-shop` 并填写精简店铺快照；
9. 读取用户提供的全部规格、选项及价格文字并生成 `variation_options` 和 `offerings`；未提供时跳过并记录缺失；
10. 确认 `source-screenshots/reviews/` 是否存在，但本次产品资料录入不识别或处理其中的评论截图；
11. 检查 YAML 和 Markdown 格式；
12. 完成所有可识别内容后，统一输出缺失字段、不确定字段、需要补截的页面范围和需要用户在对话框补充的内容。

AI 必须遵守：

- 不把推荐商品价格当作当前产品价格；
- 不把店铺评分当作产品评分；
- 不把店铺销量当作产品销量；
- 不把店铺所有评论当作当前产品评论；
- 不根据图片颜色猜测规格图片关系；
- 不根据划线原价自行计算页面未显示的折扣；
- 不把截图中被截断的文字自行补全；
- 不翻译 Etsy 原文；
- 不删除原始截图；
- 单个字段缺失时不中止其余字段录入；
- 不因为信息不完整而拒绝生成已经能够可靠完成的文件内容。

AI 完成录入后还必须更新 `product.yaml → capture`：

- `method` 保持 `screenshot_ai`；
- `source_screenshots` 列出本次实际读取的产品页面截图路径，不包含评论目录中的截图；
- 收到用户规格文字后把 `manual_variations_received` 改为 `true`；
- 全部完成且没有待确认内容时，把 `ai_extraction_status` 改为 `completed`；
- 存在需要用户确认的内容时，把 `ai_extraction_status` 改为 `needs_review`；
- `ai_processed_at` 记录 AI 完成录入的日期和时间；
- `uncertain_fields` 列出无法确认的 YAML 字段路径。

例如：

```yaml
capture:
  method: "screenshot_ai"
  source_screenshots:
    - "source-screenshots/01-overview.png"
    - "source-screenshots/02-product-details-01.png"
    - "source-screenshots/03-shipping-returns.png"
    - "source-screenshots/04-reviews-summary.png"
    - "source-screenshots/05-shop.png"
  manual_variations_received: true
  ai_extraction_status: "needs_review"
  ai_processed_at: "2026-07-19 16:30:00"
  uncertain_fields:
    - "shipping.processing_time_original"
```

## 17. 最少截图方案

普通产品在内容不长的情况下，最少保存以下五组产品页面截图：

```text
01-overview.png
02-product-details-01.png
03-shipping-returns.png
04-reviews-summary.png
05-shop.png
```

再加：

- 按 Etsy 顺序保存的产品原图；
- 用户在对话框中输入的规格信息；
- `View all reviews for this item` 中从第一条到最后一条的全部评论截图。

如果某一部分内容很长，就增加该部分的连续编号截图。不要为了严格保持五张而漏掉文字。

## 18. 可以省略的截图

以下情况可以省略对应截图：

- 页面没有产品描述、Highlights 和 Item details 时，可以省略 `02-product-details`，但必须确认相关折叠区域确实不存在；
- 页面没有评论，可以省略评论汇总和 `source-screenshots/reviews/`；
- 总览截图已经包含完整店铺快照时，可以省略 `05-shop`；
- 页面没有个性化和额外政策，不创建可选截图。

省略原因应在交给 AI 时说明，避免 AI 把“页面不存在”误判为“用户漏截”。

## 19. 不需要截图的内容

不要专门截图：

- 页面顶部推荐商品；
- 广告商品；
- Shopping for your big day；
- Related searches；
- More from this shop；
- Klarna 等付款宣传；
- Etsy Purchase Protection；
- Etsy 环保运输宣传；
- Report this item to Etsy；
- Follow shop；
- Message seller；
- 店铺其他商品的评论；
- 产品视频。

## 20. 用户完成采集后的检查清单

### 20.1 产品目录

- [ ] 目录名是 `YYYYMMDD-LISTING_ID`；
- [ ] 目录位于 `catalog/products/`；
- [ ] 没有店铺层级；
- [ ] 存在 `source-screenshots/`；
- [ ] 存在 `images/`；
- [ ] 没有视频。

### 20.2 产品截图

- [ ] 总览截图中的标题和价格清楚；
- [ ] 分类路径清楚；
- [ ] 完整描述已经展开；
- [ ] Item details 已经展开；
- [ ] 配送与退换政策已经展开；
- [ ] 当前产品评论汇总完整；
- [ ] 店铺快照信息清楚；
- [ ] 长内容的连续截图有少量重叠；
- [ ] 没有文字被弹窗遮挡。

### 20.3 产品图片

- [ ] 主图是 `images/01`；
- [ ] 所有图片按 Etsy 顺序保存；
- [ ] 没有混入推荐商品图片；
- [ ] 文件能够正常打开。

### 20.4 规格输入

- [ ] 已输入每个规格名称；
- [ ] 已输入每个可见选项；
- [ ] 已说明组合价格；
- [ ] 已说明规格与图片的对应关系。

### 20.5 评论

- [ ] 已点击 `View all reviews for this item`；
- [ ] 评论截图保存在 `source-screenshots/reviews/`；
- [ ] 截图从 `001.png` 开始连续编号；
- [ ] 连续无客户图片的评论已尽量合并截图；
- [ ] 带客户图片的评论已经单独截图；
- [ ] 已从第一条持续截图到最后一条；
- [ ] 星级、用户姓名、时间、购买类型和评论文字清楚；
- [ ] 长评论前后截图保留重叠内容；
- [ ] 长评论续图使用 `001-part-02.png` 格式；
- [ ] WebP 评论附图使用 `001-image-01.webp` 格式；
- [ ] 没有评论图片时没有创建空的图片文件；
- [ ] 没有混入店铺其他商品评论；
- [ ] 截图过程中没有切换筛选或排序方式。

## 21. AI 录入完成后的检查清单

- [ ] `product.yaml` 可以正常解析；
- [ ] `description.md` 保留完整 Etsy 原文；
- [ ] 标题没有被截断；
- [ ] 当前价格没有误取推荐商品价格；
- [ ] 产品评分和店铺评分没有混淆；
- [ ] 产品评论和店铺评论没有混淆；
- [ ] 所有规格选项已写入；
- [ ] 未检查的规格组合没有被猜测；
- [ ] AI 没有处理或改写 `source-screenshots/reviews/` 中的评论截图；
- [ ] AI 已列出不确定和缺失信息；
- [ ] 原始截图仍然保留。

## 22. 最终固定工作量

对一个普通 Etsy 产品，用户主要只做四件事：

1. 保存产品原图；
2. 按固定名称截取大约五组产品页面截图；
3. 在对话框中输入规格名称、选项和组合价格；
4. 在 `View all reviews for this item` 中把全部评论从第一条到最后一条连续截图。

其余产品 YAML、Markdown、字段对应和缺失检查由 AI 完成；评论处理留到后续阶段。
