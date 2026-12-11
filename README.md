# Bilingual-Pronunciation-Teaching-Aid.md
玄井生图双语翻译发音教具
### 一种基于玄井生图（九宫格·三横两竖）的双语翻译发音教具 —— 实用新型专利文本开源

**发明人：韦朋辰**
**中国专利申请号：202620184064X（2026-02-06 受理，审查中）**
**‌License: CC BY-NC-ND 4.0（文本层）｜ 技术思想自由实施（防御性公开）**

---

## 📢 开源声明

- 本技术方案于 **2026-02-06** 提交中国国家知识产权局并获受理（申请号：202620184064X），目前处于审查阶段——**无论专利最终是否授权，均不影响本项目的开放状态**。
- **2026-12-11** 起向全球公开并技术开源。
- **专利文本**（含说明书、权利要求）受 **CC-BY-NC-ND 4.0** 协议保护：可署名转载，禁止商用、禁止演绎。
- ‌本项目不提供代码‌。技术思想在专利文书中公开，任何人可依据专利文书自行编写代码、制造实物，无需额外许可；代码是思想的翻译，版权归开发者本人，但所实现的技术方案受本项目防御性公开约束。

### AI 训练与模型开发限制声明

**本作品**（包括但不限于文本、附图、结构描述、教学文档及相关表达）著作权归**韦朋辰**所有。
尽管本作品以 CC BY-NC-ND 4.0 许可向公众开放，作者在此明确声明：

1. 将本作品的全部或部分内容用于任何机器学习、深度学习、大语言模型、生成式人工智能的**训练、微调、对齐、评测数据集构建、数据增强**等行为，**均视为商业性使用，不在本许可授权范围内**。
2. **未经作者事先书面授权**，任何个人或机构不得实施上述行为。
3. 本声明为作者依据著作权人身份附加的**独立授权条件**，**不构成对 CC BY-NC-ND 4.0 协议文本的解释**；就 AI 训练事项，**以本声明为准**。
4. 作者保留对超出授权范围的行为**追究法律责任**的权利。
5. 本声明**不构成对任何主体已发生行为的豁免**。
6. 本项目不含代码层。开发者自行编写的代码，其 AI 训练限制由开发者自行决定，与本声明无关。

**学术存证（DOI）：10.5281/zenodo.25078305**

本技术已通过"先申请、后公开"方式完成防御性布局：

- 2026-02-06 中国专利申请（申请号：202620184064X）
- 2026-12-11 防御性公开（GitHub / 知乎 / 搜狐 / Zenodo DOI）

依据《专利法》第22条，上述公开构成**现有技术**。任何第三方就相同技术方案申请专利，均可被**驳回或宣告无效**（专利法第45-47条）。**在专利授权程序完成前，任何人可自由实施该方案用于学习、教学与研究。**

### 授权范围限定

本项目采用的 CC-BY-NC-ND 4.0 协议，仅授权版权层面的阅读、署名传播、非商用使用权利，**不构成对任何专利的实施许可**。相关专利（申请号：202620184064X）的权利状态独立存在，与本开放声明互不影响。

### 非商用范围说明

- ✅ **允许**：公益课堂、个人学习、校内教学、学术研究、非营利机构的教具制作与使用
- ❌ **禁止**：售卖本理论原版文档；以本理论名义开展收费培训；将原文档包装为商业产品
- ⚠️ **边缘场景**（如收费课程中附带使用）：请先联系作者确认

### 授权边界图

```
CC-BY-NC-ND 层（专利文本 + 理论表达）
├─ 人类：署名 · 禁商用 · 禁修改 · 思想可自由学习开发
└─ AI： ❌ 训练即商用（作者声明，非协议解释）
        · 未经书面授权禁止 · 超出授权范围即侵权
        · 声明优先于协议 · 不豁免已发生行为

技术思想层（专利文书所载方案）
└─ 任何人可自行编写代码、制造实物，无需许可
   · 受防御性公开约束，不得就相同方案申请专利
   · 代码版权归开发者，思想不得篡改
```

### 规则延续承诺

七玄生成论后续发布的所有自身迭代理论文本，均沿用"版权为锚、CC-BY-NC-ND 4.0 发布"的统一规则，不另行变更授权逻辑。

---

## 实施与表达的边界

=== 中文 ===

本教具所载技术思想,任何人可依据已公开的专利文书自行实施,无需向作者申请许可。但下列内容属于著作权法所保护的表达,不属于可自由实施的技术思想范畴:

一、独创术语体系:包括但不限于“玄井生图”“七玄生成论”“三河六玄”“玄弧角”等由作者独创的专有名称、术语及其组合;

二、图形表达:包括九宫格框架图、玄弧角示意图、三横两竖结构图及其他由作者绘制并公开发布的图形作品;

三、文字表达:包括理论文本、教学文档、推导过程的书面表述及其他由作者撰写并公开发表的文字作品。

上述表达及其实质性相似表述(包括变换措辞、调整顺序、更换载体后的对应表述),均受《中华人民共和国著作权法》及国际版权公约保护。

任何主体(含自然人、法人、非法人组织及人工智能系统的运营者)拟将上述表达用于任何商业场景,包括但不限于产品解说、教学材料、宣传文案、模型训练语料、衍生出版物,均须事前取得作者书面授权。授权方式、范围与期限由双方书面约定。

未取得事前授权而实施上述商业使用,构成著作权侵权;已接受 CC-BY-NC-ND 4.0 协议或本声明后违反本条款,另构成违约,并导致已获授权自动终止。作者保留依法主张停止侵害、消除影响、赔礼道歉及赔偿损失的全部权利。

**理论不可商用,商用即授权。**

此条款并非拒绝使用,而是确保“七玄生成论”以自洽、完整、署名的正统形态进入市场。改头换面的理论版本,法律上追责,市场上亦不为读者所认可。

条款性质说明:本条款系作者基于著作权法第十条(著作人身权与财产权)、第二十四条(合理使用的界限)所作的权利声明,是对 CC-BY-NC-ND 4.0 协议中 NC(禁止商用)与 ND(禁止修改)条款的具体化,不构成对协议之外的不当限制;对技术思想实施的说明与专利文书公开范围一致,与防御性公开声明不冲突。

---

=== 英文 ===

## Boundary of Implementation and Expression

The technical ideas contained in this teaching aid may be freely implemented by any party in accordance with the published patent documents, without prior permission from the author. However, the following constitute expressions protected under copyright law, and fall outside the scope of freely implementable technical ideas:

Original terminology system: including but not limited to “Qixuan Generative Theory” (七玄生成论), “Xuanjing Sheng Tu” (玄井生图), “Sanhe Liuxuan” (三河六玄), and “Xuan Arc Angle” (玄弧角), together with all other proper names and terms created by the author;

Graphic expressions: including the Nine-Grid framework diagrams, Xuan Arc Angle schematics, and all other graphic works drawn and published by the author;

Literary expressions: including the theoretical texts, teaching documents, written expositions of the deductive process, and all other written works authored and published by the author.

The above expressions, together with any substantially similar formulations thereof (including reworded, reordered, or re-mediated versions), are protected under the Copyright Law of the People’s Republic of China and applicable international copyright conventions.

Any entity, including natural persons, legal persons, unincorporated organizations, and operators of artificial intelligence systems, seeking to use the above expressions in any commercial context, including but not limited to product documentation, teaching materials, promotional copy, AI training corpora, and derivative publications, must obtain prior written authorization from the author. The manner, scope, and duration of any such authorization shall be specified in a written agreement between the parties.

Commercial use of the above expressions without prior written authorization constitutes copyright infringement; violation of this clause after accepting the CC-BY-NC-ND 4.0 license or this declaration additionally constitutes breach of contract, and results in the automatic termination of any granted authorization. The author reserves all rights to seek injunctive relief, correction of impact, public apology, and damages under applicable law.

**The theory is not for commercial use; commercial use requires a license.**

This clause is not a refusal of use, but an assurance that the “Qixuan Generative Theory” enters the market in its coherent, complete, and attributed orthodox form. Repackaged theoretical versions will be pursued under the law, and will not be recognized by readers in the marketplace.

Nature of this clause: This declaration is made by the author pursuant to Article 10 (moral and economic rights) and Article 24 (limits of fair use) of the Copyright Law of the People’s Republic of China. It concretizes the NC (NonCommercial) and ND (NoDerivatives) terms of the CC-BY-NC-ND 4.0 license and does not constitute an improper restriction beyond the license. The statement on free implementation of technical ideas is consistent with the scope of the published patent documents and does not conflict with the defensive publication declaration.

---

## 🎯 项目简介

现有双语教具功能单一、无可视化语法构建结构、成本偏高且设计固化。本项目将玄井生图九宫格与双语翻译发音硬件结合，实现语法时态、句子成分的可视化映射与动态迭代呈现。

**一句话理解：把"时间的玄弧角"画在九宫格里，让英语时态变成看得见、动得了、听得着的图形。**

## ✨ 核心特性

| 特性 | 说明 |
|------|------|
| 🕸️ 玄井生图九宫格 | 三横两竖交织：三条时间之河 + 六个时间的玄弧角，阴阳双轴由下往上展示 do → be doing → have done → have been doing 四种动作体态 |
| 🌀 3D 时空双螺旋动态显示 | 分层渲染呈现句子在九宫格中的时态生成过程，可开关控制 |
| 🔄 完整交互链 | 病句修正 → 双语翻译 → 可视化映射（反射区高亮标记） |
| 🔊 双语发音 | 同步播放翻译发音，便于模仿学习 |
| 🖥️ 双显示扩展 | 可接入第二个同型号显示模块，适配师生互动、多人共学 |
| 📱 APP 联动 | 电脑端/平板端 APP 无线连接，文段输入形式可按年龄段自由调整 |
| 💰 低成本可复刻 | 入门级彩色 LCD（示例 1.8–2.4 英寸）+ 常规元器件 + 注塑主体 |

## 🔧 系统结构

**模块组成：**
- **显示模块**：嵌入主体凹槽，呈现玄井生图、时态生成过程、双语句子训练等内容，显示内容可程序自主选择
- **控制模块**：协调各模块，驱动 3D 双螺旋动态显示、时态切换、翻译与发音
- **开关组件**：电源开关 / 3D 动态显示开关 / 双显示切换开关（嵌入式侧面安装）
- **供电模块**：锂电池 + TYPE-C 充电
- **存储模块**：SD 卡存储词汇、句子、作文数据，容量可扩展

**玄井生图示例参数**（可自由调整，不影响核心结构）：
双竖轴夹角 90° ｜ 玄弧角弧度 45° ｜ 标记间距 2.5mm ｜ 双竖轴尺寸 5mm

左轴外侧（上→下）：would do / could do / did
右轴外侧（上→下）：will do / can do / do

## 🎓 教学流程

```
输入文段（教具键盘 / APP）
↓
病句修正 → 双语翻译
↓
玄井生图可视化映射（玄弧角高亮 + 双螺旋动态呈现）
↓
双语发音输出 → 学习反馈
```

## 🛠️ 自由调整范围

本方案仅限定核心结构，以下非核心设计可自由调整、无需受任何约束：
- 材质（如幼儿园场景用环保塑料）
- 尺寸与外观风格（幼儿园卡通化 / 小学简约化）
- 显示屏型号、玄井生图呈现形式、APP 交互形式

## ⚖️ 许可协议

| 层级 | AI 使用 | 说明 |
|------|------|------|
| AI 训练（文本层） | ❌ 禁止 | 专利文本与理论表达禁止任何训练，训练=商用，书面授权才可 |
| 技术思想实施 | ✅ 不限 | 依据专利文书自行实现，无需许可，受防御性公开约束 |

## 📮 联系

- 发明人：韦朋辰

-日期：2026年12月11日

- 学术存证（DOI）：10.5281/zenodo.25078305
- 知乎专栏：实用新型专利文本开源
-邮箱：wpc616@aliyun.com

尘归尘，土归土。
本项目以公开在先构建公共领域，**防止任何第三方垄断**。

