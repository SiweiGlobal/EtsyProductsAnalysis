# Codex：从 Etsy 评论截图生成 reviews.md

读取本提示词后，从用户当前对话取得 Etsy 产品链接或纯数字 Listing ID，并自动定位对应产品目录。不要修改本提示词文件本身。

你的任务是读取目标产品目录中 `source-screenshots/reviews/` 的全部当前产品评论截图，识别每条评论的原文信息，并在产品目录根部生成或更新唯一的 `reviews.md`。如果存在客户评论图片，只在 `reviews.md` 中使用相对路径引用原文件，不复制、不转换、不重命名图片。

## 一、取得 Listing ID 并定位产品目录

用户必须提供以下两者之一：

- 完整 Etsy 产品链接；
- 纯数字 Listing ID。

从链接提取纯数字 Listing ID 后，在以下常用位置查找目录名以 `-LISTING_ID` 结尾的唯一产品目录：

- `~/Codex/EtsyProductWorkspace/catalog/products/`；
- `~/EtsyProductWorkspace/catalog/products/`。

例如 Listing ID 为 `LISTING_ID`，应匹配：

```text
YYYYMMDD-LISTING_ID
```

找不到目录或找到多个目录时，报告问题并停止，不猜测目标目录。

## 二、允许读取和修改的内容

允许读取：

```text
产品目录/source-screenshots/reviews/
产品目录/product.yaml
```

`product.yaml` 只用于核对 Listing ID，不得修改。

只允许创建或修改：

```text
产品目录/reviews.md
```

禁止修改、移动、重命名或删除：

- 评论截图批次；
- 长评论续图；
- 客户评论图片；
- `product.yaml`；
- `description.md`；
- 产品原图；
- 产品目录中的其他文件；
- GitHub 仓库中的模板和规范。

## 三、识别文件类型

忽略 `.DS_Store` 和其他系统文件。按照三位数字编号自然排序。

### 1. 评论截图批次

文件名必须符合：

```text
001.png
002.png
003.png
```

三位编号表示截图批次顺序，不再表示单条评论编号：

- 连续多条评论都没有客户图片时，可以完整合并在同一张截图中；
- 同一张截图里的每条评论都必须能够看清星级、姓名、时间、购买规格和完整文字；
- 不得为了减少截图数量而缩小到文字无法可靠识别；
- 只要其中一条评论显示客户图片，该条评论必须单独保存为一个截图批次，不能与前后评论合并。

### 2. 长评论正文续图

文件名必须符合：

```text
001-part-02.png
001-part-03.png
```

续图属于相同编号的截图批次。优先调整截图范围，避免在合并截图中截断评论；只有单条长评论确实无法完整放入一张截图时才使用续图。按 `part` 顺序合并文字，删除相邻截图重叠产生的重复内容，但不得改写或遗漏原文。

### 3. 客户评论图片

文件名必须符合：

```text
001-image-01.webp
001-image-02.webp
002-image-01.jpg
```

- 三位编号表示图片所属的单独截图批次；
- `image-01`、`image-02` 表示该评论图片顺序；
- 接受 `.webp`、`.jpg`、`.jpeg` 和 `.png`；
- 保留实际扩展名；
- 不把评论截图当成客户评论图片；
- 不识别、描述或分析客户评论图片里的视觉内容。

存在 `001-image-*` 文件时，`001.png` 必须只包含对应的一条带图评论。这样客户图片才能无歧义地关联到该评论。

## 四、开始前检查

1. 确认产品目录名中的 Listing ID 与用户输入一致；
2. 如果存在 `product.yaml`，确认其中的 `identity.listing_id` 一致；
3. 确认 `source-screenshots/reviews/` 存在；
4. 列出全部评论截图批次、续图和客户评论图片；
5. 检查截图批次编号是否从 `001` 开始且没有异常跳号；
6. 检查每张续图是否存在对应截图批次；
7. 检查每张客户评论图片是否存在对应截图批次，并确认该截图只包含一条带图评论；
8. 如果第一张截图能够看到页面标题，确认它属于 `View all reviews for this item`，不是 `All reviews from this shop`。

缺少单项信息时不要中断其他评论的识别。先完成能够可靠识别的评论，最后在 `reviews.md` 的“识别说明”中记录异常。

如果目录不存在、没有任何评论截图批次，或截图明确属于店铺全部评论，则不要创建空的 `reviews.md`，直接报告原因。

## 五、每条评论需要识别的字段

只识别截图中实际显示的内容：

- 评论星级；
- 用户显示姓名；
- 评论时间原文；
- 购买的产品类型、颜色、尺寸或其他规格原文；
- 完整评论文字原文；
- 是否显示 `This item` 标记；
- 卖家回复原文及回复时间原文；
- Etsy 页面显示的其他、明确属于该条评论的信息；
- 对应客户评论图片文件。

必须遵守：

- 不翻译；
- 不纠正拼写、标点或语法；
- 不总结；
- 不分类；
- 不分析情感；
- 不推断姓名、日期、规格或星级；
- 不根据客户图片猜测商品规格；
- 页面显示 `Etsy buyer` 时原样保存，不猜测真实姓名；
- 页面没有显示的字段保持空白；
- 同一条评论跨截图时只生成一条记录；
- 同一截图批次包含多条无图评论时，按截图内从上到下的顺序逐条生成记录；
- `Review 001`、`Review 002` 等是全部评论的全局顺序编号，与 `001.png` 等截图批次编号相互独立。

## 六、评论与客户图片的关联规则

按照以下规则关联：

- `001.png` 可以包含多条连续的无图评论，这些评论共享同一个 Source screenshot；
- `001-part-02.png` 是截图批次 `001` 的续图；
- 如果 `002.png` 是一条带图评论的单独截图，则 `002-image-01.webp`、`002-image-02.webp` 都属于该评论；
- 评论全局编号按所有截图中的页面顺序连续生成，不能直接用截图批次编号代替。

对带图评论，查找其单独截图批次相同三位前缀的所有 `-image-` 文件，按图片编号自然排序后写入 Markdown：

```markdown
![Review <GLOBAL_REVIEW_NUMBER> customer image 01](source-screenshots/reviews/<SCREENSHOT_BATCH>-image-01.webp)
```

相对路径必须从产品目录中的 `reviews.md` 出发。不得写绝对 Mac 路径。

截图显示评论带图但没有对应下载文件时，不创建虚假图片链接；在该评论的“识别备注”中写明“截图显示客户图片，但没有找到对应的本地图片文件”。

存在 `001-image-*` 文件但 `001.png` 中包含多条评论时，关联存在歧义，不得猜测图片属于哪一条评论。暂不写入图片链接，并在“识别备注”中要求将带图评论重新单独截图。

## 七、reviews.md 固定格式

文件开头使用以下 front matter；占位符必须替换为本次真实值：

```markdown
---
schema_version: 1
listing_id: "LISTING_ID"
generated_at: "YYYY-MM-DD HH:MM:SS"
timezone: "Asia/Kuala_Lumpur"
source_directory: "source-screenshots/reviews"
review_screenshot_count: 0
continuation_screenshot_count: 0
review_image_count: 0
extracted_review_count: 0
---

# Reviews for Listing LISTING_ID
```

先按截图批次编号排序，再按每张截图内部从上到下的顺序生成全局评论编号。多条评论可以引用同一张 Source screenshot。只保留适用于该评论的可选章节：

```markdown
## Review <GLOBAL_REVIEW_NUMBER>

- Screenshot batch: `<SCREENSHOT_BATCH>`
- Source screenshot: `source-screenshots/reviews/<SCREENSHOT_BATCH>.png`
- Continuation screenshots:
  - `source-screenshots/reviews/<SCREENSHOT_BATCH>-part-02.png`
- Rating: <RATING>
- Reviewer: <REVIEWER_ORIGINAL>
- Review date: <REVIEW_DATE_ORIGINAL>
- Purchased variation: <PURCHASED_VARIATION_ORIGINAL>
- This item: <true|false|留空>

### Original review

<REVIEW_TEXT_ORIGINAL>

### Seller response

- Response date: <RESPONSE_DATE_ORIGINAL>

<SELLER_RESPONSE_ORIGINAL>

### Customer images

![Review <GLOBAL_REVIEW_NUMBER> customer image 01](source-screenshots/reviews/<SCREENSHOT_BATCH>-image-01.webp)

### Recognition notes

<只写与无法识别、截图截断、文件缺失或文件关联有关的客观说明>
```

格式规则：

- `Rating` 保存截图显示的数字星级；无法可靠识别时留空；
- `Reviewer`、`Review date`、`Purchased variation` 保留页面原文；
- 截图没有 `This item` 标记时写 `false`，无法判断时留空；
- 没有续图时省略 `Continuation screenshots`；
- 没有评论文字时保留 `Original review` 标题并留空；
- 没有卖家回复时省略 `Seller response`；
- 没有客户图片时省略 `Customer images`；
- 没有异常时省略单条评论的 `Recognition notes`；
- 多条无图评论来自同一张合并截图时，每条评论分别生成一个 `Review NNN`，并填写相同的 `Screenshot batch` 和 `Source screenshot`；
- 只有单独截图的带图评论才能生成 `Customer images`；
- 不把示例中的姓名、日期、规格和评论文字复制到真实文件。

全部评论之后追加：

```markdown
# Recognition notes

- 按编号列出缺图、跳号、孤立续图、孤立评论图片、无法识别字段和其他客观问题。
```

没有任何问题时写：

```markdown
# Recognition notes

未发现文件或识别问题。
```

## 八、更新已有 reviews.md

如果 `reviews.md` 已存在：

1. 先读取现有文件；
2. 以当前截图顺序重新计算 `Review 001` 等全局评论编号；
3. 根据当前截图重新生成所有可自动识别的字段；
4. 不重复生成同一编号；
5. 不把已经消失的截图继续当作有效来源；
6. 如果现有文件包含明确标记为人工补充的内容，不覆盖该人工内容，在最终回复中说明。

## 九、完成后验证

必须完成以下检查：

1. `reviews.md` front matter 能被 YAML 解析；
2. `listing_id` 与目录名和 `product.yaml` 一致；
3. `review_screenshot_count` 等于评论截图批次数量；
4. `continuation_screenshot_count` 等于续图数量；
5. `review_image_count` 等于能够无歧义关联的客户评论图片文件数量；
6. `extracted_review_count` 等于生成的 `Review NNN` 数量；该数量可以大于截图批次数量；
7. 每个 Source screenshot 路径真实存在；
8. 每个 Continuation screenshot 路径真实存在；
9. 每个 Customer image 相对路径真实存在；
10. 带客户图片的截图批次只包含一条评论；
11. 评论编号按数字顺序排列且没有重复；
12. 最终改动只涉及产品目录中的 `reviews.md`。

## 十、完成后的回复

只需报告：

- 目标 Listing ID；
- 读取的评论截图批次数量；
- 读取的长评论续图数量；
- 关联的客户评论图片数量；
- 成功生成的评论数量；
- `reviews.md` 路径；
- YAML front matter 和图片路径是否验证通过；
- 需要人工核对的评论编号或文件问题。

不要在回复中重复全部评论原文。
