# 作者语体：默认保留，不匹配时询问

编辑改的是表达问题，不是作者的写作习惯。人称、主被动偏好、句长、用词、连接词习惯，这些在语体域内都是作者的选择，不因为"另一种写法更常见"就改。只有作者语体超出目标场合的语体域时才动，而且动之前先问。

## 为什么默认保留

- 论文的所有权属于作者。编辑把文风统一成自己的口味，是过度编辑（over-editing）：用编辑的取向取代了作者的。
- 作者的声音是可识别的，评审和读者从中判断作者的立场和可信度；抹平它损失的是作者的身份信息。
- AI 辅助润色会让作品趋同：实证研究显示 AI 辅助写作个体评分更高，但作品间相似度显著上升。本 skill 是 AI 执行的，这个风险必须主动控制。

## 语体域：什么保留、什么必改

判断标准：目标场合（期刊、学位论文、技术报告）和目标读者（见 [audience-profile.md](audience-profile.md)）划出一个语体域。域内两种写法都可接受时保留作者的选择；超出语体域的必改。

| 维度 | 域内，保留作者选择 | 超出语体域，必改或询问 |
|---|---|---|
| 人称 | `本文` / `我们` / 无主句，全文一致即可 | 口语化的 `我` `你` `大家`；人称在全文来回切换 |
| 语态 | 主动或被动偏好，按作者习惯 | 连续被动堆叠导致主干不清（见 [chinese-academic-style.md](chinese-academic-style.md)） |
| 句长 | 偏长句或偏短句 | 单句过载到需要回读才能找主干 |
| 用词 | 在术语正确前提下的用词偏好 | 口语词、情感词、文学化修饰、概念不清的流行词（如"抓手""锚定"）、翻译腔 |
| 连接词 | 习惯用 `首先/其次` 或 `一方面/另一方面` | 只做装饰、无逻辑作用的连接词 |
| 语气 | 平实克制是底线；一定程度的第一人称立场表达可接受 | 营销腔、宣传腔、自谦过头（见 [defensive-writing.md](defensive-writing.md)） |
| 学科惯例 | 工程类多用无主句和被动，人文类多用 `本文认为` | 与投稿期刊的明确规范冲突（以期刊投稿指南为准） |

中文规范层面的依据：GB/T 7713.1 和 CY/T 118—2015 要求文字简练、术语全文统一、符合国家通用语言文字规范，对人称、语态、语气没有强制条款；高校学位论文细则普遍要求"避免文学性质的带感情色彩的非学术性词语"。也就是说，语体域的下限是"书面、客观、无口语和宣传腔"，上限没有规定，作者选择空间很大。

## 询问还是直接改

沿用期刊编辑的 author query 惯例：机械性修改直接做，可能改变含义或立场、或涉及全文语体重定位的，先问。

### 直接改

- 语法错误、错别字、标点。
- 术语前后不一致（统一为作者首次使用的写法，不改成编辑偏好的写法）。
- 明显超出语体域的口语词、情感词、文学化修饰。
- 翻译腔导致的语法生硬、重心后置。
- AI 套语：`Moreover/Furthermore/Additionally` 式开头、三点式列举、段末升华句。
- 空泛修饰：`非常重要` `极大地` `有着深远意义`。

这些改动在修改报告里列出，让作者能看到改了什么。

### 先问

- 人称体系的整体切换（`我们` → `本文`）。
- 主被动偏好的整体调整。
- 句长风格的统一（作者习惯长短交错，编辑觉得应统一）。
- 任何会让文章"读起来不像作者"的整体改写。
- 作者语体与声明的目标读者不匹配，但不匹配点在语体域内（例如作者用词偏文雅，目标是工程期刊）。

问法：说清现状、目标场合的要求、建议方向、不改变的话的风险，让作者选。不要问"要不要改语体"这种没有信息的问题。

示例：本文全篇用"我们"，但投稿目标《X 学报》的投稿指南要求用"本文"。是否全文切换？切换不影响技术内容。

示例：本文句式偏短、口语化程度在学术语体域内偏松，目标读者是期刊审稿人。可以保留当前节奏，也可以适度收紧；收紧后更接近期刊常见文风，但会损失一些可读性。你倾向哪种？

### 不改也不问

- 作者在语体域内的稳定偏好，即使编辑个人不喜欢。
- 学科惯例内的写法。
- 作者有意为之的修辞（例如引言里用一个比喻建立直觉），只要不误导。

## 执行时的检查

1. 改稿前先读一遍全文，记录作者的语体特征：人称、主被动倾向、平均句长、习惯连接词、是否有稳定的用词偏好。写进全局地图（[global-maps.md](global-maps.md)）。
2. 每处句子级修改后，对照这份记录：改后的句子是否仍是作者会写的句子？若不是，回退或标记。
3. 全部改完后，抽三段对比原文：如果三段都读起来像另一个人写的，说明过度编辑了，回退部分语言修改。
4. 若判断需要整体调整语体，在修改报告里单列一节，附前后对比，等作者确认再执行。

## 与其他规则的衔接

- 句子级规则（[chinese-academic-style.md](chinese-academic-style.md)）和去黑话（[anti-calques-and-jargon.md](anti-calques-and-jargon.md)）都是"超出语体域才改"的规则，不是"改成某种标准文风"的规则。执行时以本文件的语体域为界。
- 读者变更导致的语体调整（例如从同僚读者改为交叉学科读者）走 [audience-profile.md](audience-profile.md) 的 `[待确认-读者]` 流程，先问作者。

## 来源

- 编辑分级（developmental / line / copyediting）与 copyeditor 不逐行重写的边界：[EFA Editorial Service Definitions](https://www.the-efa.org/editorial-services-definitions/)；[The Copyeditor's Handbook ch.1](http://www.ucpress.edu/books/pages/8429/8429.Ch01.pdf)，含"作者持续使用可接受的不同形式时，允许偏离 house style"。
- over-editing 定义：[Merriam-Webster](https://www.merriam-webster.com/dictionary/overediting)，引 Dessauer"用自己口味取代作者的"。
- 作者声音可被读者识别：[Matsuda, Identity in Written Discourse](https://www.cambridge.org/core/journals/annual-review-of-applied-linguistics/article/abs/identity-in-written-discourse/E3B907B38185BAF2E55A558A421DBCE3)。
- 第一人称与语态：[APA Style Blog](https://apastyle.apa.org/blog/first-person-myth)；Wiley-Blackwell 风格指南"跟随作者偏好"经 [JJET 论文](https://www.jstage.jst.go.jp/article/jjet/45/1/45_44078/_pdf/-char/ja) 引述。
- author query 制度：CMOS 17th §2.70；[AMA Manual §6.2.1](http://www.amamanualofstyle.com/fileasset/files/quizzes/2013_03_answers_AuthorEditorRelasionship.pdf)。
- 中文规范：[GB/T 7713.1-2006](https://www.xxmu.edu.cn/qks/GB_T7713.1-2006.pdf)（2025 版已发布，未读到全文是否新增语体条款）；[CY/T 118—2015](https://cbimg.cnki.net/Editor/2023/0102/ssxf/a1b211e6-2e05-4b79-b107-89848c6084e4.pdf)；[石河子大学学位论文规范](https://sem.shzu.edu.cn/2025/0411/c14822a218188/page.htm)。
- AI 趋同：[Doshi & Hauser, Science Advances 2024](https://discovery.ucl.ac.uk/id/eprint/10195027/)；AI 腔特征：[IEEE ComSoc CTN](https://www.comsoc.org/publications/ctn/ink-algorithms-writing-age-ai)。
- 未核实项："营销腔"无学术写作专门定义；"档案学通讯"的第一人称主张为讲座转述，非该刊书面规范。
