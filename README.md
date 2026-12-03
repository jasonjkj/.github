# jasonjkj

个人开源的小工具合集。多数是从自用项目里拆出来的通用部分——标准库优先，能用 stdlib 就不引第三方依赖。

## 库

| 仓库 | 一句话 |
|---|---|
| [roundtable](https://github.com/jasonjkj/roundtable) | 多 agent 对抗性 review 引擎：澄清 → 方案风暴 → 评审归并 → 收敛 → 排序 → 纪要。只讨论，不执行 |
| [imagepool](https://github.com/jasonjkj/imagepool) | 文生图 / 图生图 provider 池：多源有序消费 + 轮换 + 配额回退 + 画面组装 + 取景检索，带 MCP 入口 |
| [greetings](https://github.com/jasonjkj/greetings) | 宿主无关的定时投递引擎：注册表 + atom 协议 + 池 DSL + 渲染管线（纯 stdlib） |
| [free-models](https://github.com/jasonjkj/free-models) | 免费 LLM 模型池：自适应权重排序、OpenAI 兼容调用、每周探活换新、额度扫描 |
| [agent-utils](https://github.com/jasonjkj/agent-utils) | 像 lodash 一样的中文 / Agent 工具函数库：CJK 断句、markdown 化简、模型输出清洗（stdlib-only） |
| [realphoto](https://github.com/jasonjkj/realphoto) | 真人素材抓取与可选视觉验货：本地相簿直发 + provider 链抓图。纯资源获取，不生成图像 |
| [travel](https://github.com/jasonjkj/travel) | 旅行玩法内核：路线状态机 + 报站推进循环，出图 / 素材 / 情绪 / LLM 全注入，可独立运行 |
| [voice-skill](https://github.com/jasonjkj/voice-skill) | 八声线 TTS：情绪声线切换 + 声线克隆主线 + edge 免费兜底 |

## 应用 / 服务

| 仓库 | 一句话 |
|---|---|
| [multi-ai-workbench](https://github.com/jasonjkj/multi-ai-workbench) | 本机多站 AI 工作台：在豆包 / Kimi / 千问等真实网页里机械提问并取回答案，产物落本地 |
| [full-duplex-voice](https://github.com/jasonjkj/full-duplex-voice) | 自建全双工语音对话服务：WebSocket 接入、能量 VAD、可插拔 ASR / LLM / TTS、打断与代播仲裁，附 Android 与网页客户端 |
| [zhiqiu-agent](https://github.com/jasonjkj/zhiqiu-agent) | 可自托管的个人 AI 助手运行时：人格、技能、记忆分层管理（基于 hermes-agent 扩展，非官方项目） |

## Skill / 素材

| 仓库 | 一句话 |
|---|---|
| [soyeon](https://github.com/jasonjkj/soyeon) | 真人素材 Skill：本地库 / B 站 / 抽帧，clone 即用，不必打包 |

## 约定

- **MIT**，版权归 jasonjkj
- 库以纯 Python、标准库优先为主；应用与服务按各自 README 安装
- 每个仓库自带测试
- 版本走 tag，依赖侧用 `git+https://github.com/jasonjkj/<repo>@vX.Y.Z` 固定

## 维护

以上仓库均为公开仓库，但不承诺维护：Issue 与 PR 会看，不保证响应时间、更新频率或向后兼容。实验性项目会在各自 README 顶部标注状态，停止维护时不再另行通知。
