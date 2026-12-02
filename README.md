# academic-editor-zh

面向中文学术论文、技术论文与 LaTeX 稿件的深度编辑 skill。它不以逐句改病句为主，而先确定目标读者与作者语体，再检查章节结构、论证链、重复解释与证据边界，最后做句子级精修。

核心目标：让论文清晰、准确、连贯、克制，同时减少英文句法直译、AI 套路、抽象黑话、防御性写作和项目内部实现细节对正文的污染。

从无到有起草或续写论文，请用配套的写作 skill [`academic-writer-zh`](https://github.com/modenicheng/academic-writer-zh)。本 skill 只负责修改、润色、审阅已有文本。

## 主要能力

- **用最少的话讲明白**：能用更少的话讲明白就不用更多的话。删掉不参与论证的内容、合并重复、把展开缩为回指，都优先于改写和补充。"更少的话"指读者理解成本低，不指文本短；该定义的术语、该加的例子照加。
- **读者画像与信息取舍**：动笔前确认目标读者是谁、已知什么、想得到什么、怎么读；背景解释量、术语处理、公式与细节的保留量都随之调整。
- **作者语体保护**：默认保留作者的人称、主被动、句长、用词习惯，只改超出目标场合语体域的部分；语体与读者或场合不匹配时询问而非直接改。
- 章节级、段落级重构：先判断是否应删除、合并、拆分、重排或移入附录，再做句子精修。
- 严格评审：检查"问题—缺口—方法—证据—结论"五个环节是否齐全，贡献是否可检验，对比是否公平。
- 中文学术语体：减少名词化、长前置定语、机械被动、无信息量连接词、翻译腔与 AI 腔。
- 防御性写作：识别散布的免责、自我削弱、预先辩解、叠加对冲；把负向限定改为正面范围，把局限集中到限制节，保留有依据的限定。
- 抽象黑话清理：警惕"口径、门禁、闭环、链路、基座、赋能、沉淀、对齐、颗粒度、兜底"等抽象词，要求还原成具体条件、动作、对象与结果。
- 项目特化信息清理：变量名、字段名、枚举值、错误码、文件名、配置项、内部代号原则上不进入论文正文。
- LaTeX 完整性：保护 citation key、label key、公式、宏、路径等非自然语言对象；章间引用使用 `\label{}` + `\ref{}` / `\cref{}`。
- 独立 subagent 审稿：环境支持时，将不同问题类型交给互相隔离的 subagent；不向它们泄露主审结论和拟修改方案，降低锚定偏差。

## 边界与输出约定

这个 skill 会改什么、不会改什么：

- **不改**：数值、单位、公式、引用指向、实验结论、事实关系。无法确认的地方标 `[待确认]`。
- **会问**：目标读者与实际写法不一致（`[待确认-读者]`）；作者语体与目标场合不匹配（`[待确认-语体]`）。这两类标记出现在改后稿里时，需要作者决定。
- **会删**：删掉后论证仍成立的内容。修改报告里每处删减都附前后对比和理由，作者可以逐条回退。
- **不用于**：英文稿件、纯排版任务、科普写作（后者可以处理，但精确性要求优先于通俗性）；从无到有起草或续写（用 [`academic-writer-zh`](https://github.com/modenicheng/academic-writer-zh)）。

## 安装

前置条件：已安装 Node.js（用于 `npx`），并且你使用的 AI 编程或写作工具支持加载 skill 目录。本仓库按 [skills.sh](https://skills.sh) 规范组织，可被支持该规范的工具直接安装；各工具的 skill 目录位置以各自官方文档为准。

### skills.sh / Skills CLI

```bash
npx skills add modenicheng/academic-editor-zh
```

也可使用完整仓库地址：

```bash
npx skills add https://github.com/modenicheng/academic-editor-zh
```

### Git 克隆

```bash
git clone https://github.com/modenicheng/academic-editor-zh.git
```

随后将仓库目录放入所用工具的 skills 目录。

安装后，在对话中直接描述改稿需求即可触发；也可以用 `/academic-editor-zh` 显式调用。

## 使用示例

```text
深度审阅并修改这篇中文论文。目标读者是《计算机学报》的审稿人。先检查结构和论证，再润色；不要改变技术事实、数据和引用。
```

```text
只做严格审稿，不改文件。重点检查贡献证据、比较公平性、重复解释、防御性写作和工程文档语气。
```

```text
这篇技术报告要给不熟悉机器学习的项目评审看。检查哪些地方需要补背景、哪些术语需要换成日常说法。
```

```text
扫描全文中的"口径、门禁、闭环、链路、基座、能力、对齐"等抽象词。有明确学科含义的保留，其余改成具体条件和动作。
```

## 设计原则

本 skill 吸收 [`humanizer-yu`](https://github.com/modenicheng/humanizer-yu) 中适合学术中文的直接动词、去名词化、去翻译腔和去 AI 套路原则，但不会机械执行"凡被动必改""凡'的'必删"或固定字数阈值。论文准确性与领域术语优先。

对于"统计口径""闭环控制""通信链路""序列对齐""理论框架"等已有稳定专业含义的词，不因命中警报词而删除。具体规则见 [`references/anti-calques-and-jargon.md`](references/anti-calques-and-jargon.md)。

读者和语体是两条贯穿全文的线，不是并列的检查项：读者决定写什么、写多深，语体决定怎么写。其他规则（去黑话、被动语态、项目特化信息清理、限制写法）的阈值都随读者移动，移动方向见 [`references/audience-profile.md`](references/audience-profile.md)。

## 仓库结构

```text
SKILL.md
README.md
LICENSE
agents/
  openai.yaml                 OpenAI Codex 等 harness 读取的界面元数据，agent 不读
references/
  audience-profile.md        读者画像与信息取舍
  author-register.md         作者语体：默认保留，不匹配时询问
  anti-calques-and-jargon.md 抽象黑话与英文直译
  chinese-academic-style.md  中文学术语体
  defensive-writing.md       防御性写作与过度对冲
  global-maps.md             全局地图：术语表、声明清单、重复地图、结构图
  latex-integrity.md         LaTeX 源码完整性
  output-contract.md         输出协议
  parallel-review.md         独立并行审稿
  project-pollution.md       项目特化信息清理
  restructuring.md           重构与改写（含五步决策顺序）
  review-protocol.md         严格评审协议
  sources.md                 外部来源清单，维护者用
```

## License

MIT. See [LICENSE](LICENSE).
