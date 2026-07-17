# EtsyProductsAnalysis

用于记录 Etsy 产品资料格式、分析结果结构，以及 WordPress/Astra 页面接入规范。

## 当前仓库内容

当前阶段只包含：

- 开发规范；
- WordPress Page 与发布目录规范；
- 产品资料录入模板。

分析程序、HTML 生成程序、Astra Child PHP 模板、页面样式和测试数据将在后续开发阶段增加；README 不把尚未存在的内容描述为已经完成。

真实产品资料、图片、分析结果和生成的 HTML 必须保存在仓库外，不得提交到 Git。

## 文件职责

- [docs/development-spec.md](docs/development-spec.md)：唯一负责原始资料、字段规则、多规格结构、Mac 工作目录和分析结果的总体规范。
- [docs/wordpress-pages-spec.md](docs/wordpress-pages-spec.md)：唯一负责 WordPress Page、Astra Child 模板职责、发布目录、线上 URL 和图片 URL 的规范。
- [templates/product](templates/product)：可以复制填写的产品资料模板；模板不重复解释完整规范。
- [.env.example](.env.example)：本地与 Hostinger 路径配置示例。
- [.gitignore](.gitignore)：阻止真实资料、结果和生成文件进入 Git。

网站地址固定为 `https://etsyproducts.siweiglobal.com/`。当前阶段不设计产品页面和分析页面的具体视觉效果，也不定义正式 Schema。

每次生成产品与分析内容时，同时在仓库外的 `test_html/` 生成两份可直接用浏览器打开的完整 HTML 预览；`test_html/` 不上传网站。
