# ApplyFlow 校招填表助手

用一份本地求职档案，填写不同招聘表单里的重复信息。ApplyFlow 面向校招网申，支持填写姓名、联系方式、教育、实习、工作和项目经历等通用字段。你主动点击填写，核对结果后自行提交申请。

[下载源码 ZIP](https://github.com/liaoyiming222-art/applyflow-campus-autofill/archive/refs/heads/main.zip) · [Edge 安装与试用](docs/getting-started.md) · [兼容性与限制](docs/compatibility.md) · [隐私说明](PRIVACY.md)

当前仓库版本为 **0.7.8**。源码 ZIP 解压后可按指南在桌面版 Microsoft Edge 中加载。

## 一次填表是怎么完成的

1. 在「我的档案」手动录入资料，或导入结构清晰的 DOCX／TXT 简历。
2. 打开招聘表单，启用 ApplyFlow，打开侧栏并点击「智能填写字段」。
3. 查看页面上的填写结果和侧栏里的待处理项，补充信息后自行提交。

![ApplyFlow 侧栏与模拟招聘表单并排显示，已填写字段标绿，招聘来源留待人工选择](docs/brand/review.jpg)

图为 0.7.8 的本地受控演示。扩展的识别与填写代码向模拟招聘表单写入了 8 个字段，档案里缺少的招聘来源留待人工选择。[演示环境与复现方式](docs/brand/README.md)

## 能填哪些内容

- **常见简历字段**：基本信息、教育、实习、工作、项目、外语、奖项和求职意向。能识别的重复区块可按档案补齐；高度定制的表单可能需要手动新增。
- **常见表单控件**：文本、日期、下拉和明确的单选项。匹配情况取决于网页结构和控件实现。[查看兼容性与限制](docs/compatibility.md)
- **档案保存在本地**：支持 JSON 档案导入与导出。主动填写时，匹配到的内容会写入当前招聘网页。开放性问题、验证码、附件上传和提交由用户处理。[查看隐私说明](PRIVACY.md)

## 源码与贡献

| 入口 | 内容 |
| --- | --- |
| [`shared/schema.js`](shared/schema.js) | 档案结构、字段别名与匹配所用的规则 |
| [`content/`](content/) | 招聘页面的字段识别、填入和反馈 |
| [`profile/`](profile/) · [`sidepanel/`](sidepanel/) | 本地档案与填写侧栏 |
| [`tests/`](tests/) · [贡献指南](CONTRIBUTING.md) | 虚构样例、回归用例与开发流程 |
| [商店提交资料](store/EDGE_SUBMISSION.md) | Edge 打包、商店文案与审核流程 |

[MIT License](LICENSE) · [反馈问题](https://github.com/liaoyiming222-art/applyflow-campus-autofill/issues)
