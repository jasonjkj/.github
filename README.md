# jasonjkj

个人开源的小工具合集。都是可以独立安装的 Python 库，从一个自用项目里拆出来的通用部分——标准库优先，能用 stdlib 就不引第三方依赖。

## 库

| 仓库 | 一句话 |
|---|---|
| [roundtable](https://github.com/jasonjkj/roundtable) | 多 agent 对抗式评审引擎：澄清 → 方案风暴 → 评审归并 → 收敛 → 排序 → 纪要。只讨论，不执行 |
| [imagepool](https://github.com/jasonjkj/imagepool) | 文生图 provider 池：多源有序消费 + 轮换 + 配额回退 + 取景检索，带 MCP 入口 |
| [greetings](https://github.com/jasonjkj/greetings) | 宿主无关的定时投递引擎：注册表 + atom 协议 + 池 DSL + 渲染管线 |
| [free-models](https://github.com/jasonjkj/free-models) | 免费 LLM 模型池：自适应后端排序、OpenAI 兼容调用、每周探活刷新 |
| [agent-utils](https://github.com/jasonjkj/agent-utils) | 面向中文 / Agent 的工具函数库：CJK 断句、markdown 化简、模型输出清洗 |
| [realphoto](https://github.com/jasonjkj/realphoto) | 素材抓取与可选视觉验货：本地相册直发 + provider 链抓图。纯资源获取，不生成图像 |
| [travel](https://github.com/jasonjkj/travel) | 旅行玩法内核：路线状态机 + 报站推进循环，出图 / 素材 / 情绪 / LLM 全注入 |
| [voice-skill](https://github.com/jasonjkj/voice-skill) | 语音合成与声线克隆的统一入口，多 provider 自动回退 |

## 约定

- **MIT**，版权归 jasonjkj
- **纯 Python**，标准库优先；确实需要时只加一两个轻依赖
- 每个库自带测试，`pytest -q` 直接跑
- 版本走 tag，依赖侧用 `git+https://github.com/jasonjkj/<repo>@vX.Y.Z` 固定
