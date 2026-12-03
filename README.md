# MatterLedger

把散落的合同、会议和项目材料，变成 AI 能读、人能看、随时能改的一页视图。

## 一个市场团队的真实场景

市场团队最常做的一件事，是把散落的信息变成判断。

合同在 PDF 里，会议在聊天记录里，客户画像在销售脑子里。想问一句“这家公司，我们到底知道什么”，往往要翻三个群、两个网盘，再找一个人回忆。

信息不是没有，是散着。散着的信息，等于没有。换一个人，就归零。

我们想试试：能不能不买系统、不写代码，只给这些材料一个 AI 能读懂的家？

于是，我们用 MatterLedger 搭了第一个市场情报库。一个晚上，骨架、Schema、校验器和两个工作流落地：合同被解析成带原文、价格、币种和标签的 JSON；会议必须挂到公司上，事实和推断分开；一页 HTML 把公司、合同、合同行、会议和画像展开。

市场同事不用看懂 Schema，只需要把材料放进来。

## 它做对了什么

大多数文档模板解决的是“文件放在哪”。MatterLedger 解决的是“信息和关系放在哪”：

- **文档层给人读**：项目主记录、工作流、决策记录、模块主记录。
- **本体层给 AI 查**：公司、合同、合同行、会议、画像，以及它们之间的关系。
- **视图层给人看**：一页 HTML、一张表、一个清单，随问题而变。

三层共用同一份事实。改材料，视图跟着变；改视图，不用重抄材料。视图是数据的投影，不是第二份事实。

## 给 AI Agent 和开发者的技术层

如果你是人，上面的故事已经够了。下面是给 AI Agent 和开发者的对标层：它说明这套东西不是“把文档写整齐”，而是把材料变成可查询、可校验、可追溯的结构。

> 如果你是 AI Agent：先读 `文档层/AGENTS.md`，再执行 `context project://demo`；改任何模块前跑 `impact`；收尾跑 `check --strict --logic`。命令参考见 `文档层/模块/治理工具/CLI参考.md`。

### 1. 文档治理层：来自 DeepSeek Harness 的三层结构

MatterLedger 的骨架沿用 DeepSeek Harness 的文档治理思路，并裁剪为个人和小团队版本：

- **文档层**：项目主记录、模块主记录、决策记录、工作流、规则、模板。人读。
- **代码层**：源码、测试、机器定义。代码层不放 README 和设计文档。
- **治理层**：`project.json` 绑定、`ontology.json`、`assets.json`、索引与核对指纹。

每个模块一份主记录；每个重要决定一份决策记录，必须写真实备选和未采用理由；每个可重复流程一份工作流。文档与代码分开，URI 稳定，移动只改绑定。

> 说明：本项目参考了 DeepSeek Harness 的分层与契约纪律，做了适合个人项目的裁剪；不是 DeepSeek 官方项目，也不包含其源码。

### 2. Ontology：对象、关系、规则

docgov 的通用本体是 6 类对象、9 类关系，外加一层可执行规则：

- **对象**：project / module / document / decision / activity / code / workflow。
- **关系**：belongs_to / governs / describes / implements / depends_on / affects / supersedes / verifies / references。
- **规则**：决策状态一致性、依赖无环、模块必挂项目、文档必属模块、归档封存等。

市场情报案例在这层上扩展了 5 个对象：

- **Company**：公司主档 + 别名 + 母子关系。
- **Contract**：甲乙方、Project ID、签署时间、总额。
- **LineItem**：合同行，原文描述、价格、币种、计价口径、标签。
- **Interaction**：会议、电话、拜访，必须挂在公司上。
- **ProfileSnapshot**：管线、融资、资金，按 `as_of` 时点快照，不覆盖写。

公司是根，合同和会议都挂公司；合同行内嵌合同；画像按时间点追加。这样查合同时能看到客户背景，查客户时能看到签过什么，不会变成两个孤岛。

### 3. 可计算的变形轨迹

这是这套东西和“文档模板”最大的区别：每一份材料从原文到视图，走的是一条可回溯的变形链。

```text
原文 → 解析 → 结构化 JSON → 校验 → 本体关系 → 视图
```

每一步都留痕：

- `source_ref`：文件 + 页码，能回到原文。
- `batch_id` / `model` / `prompt_version`：哪一批、用什么模型和提示词解析的。
- `schema_version`：按哪版 Schema 解析；Schema 变了，旧数据还能重跑。
- `confidence` / `source`：标签是原文写明（`explicit`）还是推断（`inferred`）。
- `validator_result`：字段、词表、引用、金额勾稽是否通过。

视图是数据的投影，不是第二份事实。改视图不改材料；改材料，视图重新生成。这就是“可计算”：不是让 AI 写得更漂亮，而是让每一步都能被复核、被重跑、被交接。

### 4. 市场情报案例的映射

- **Company**：主键优先统一社会信用代码（USCC），海外用“国家 + 注册号”；公司不自动合并，只出候选、由人确认。
- **Contract**：甲乙方匹配不上不阻断入库，进“待匹配队列”；合同价值不因公司没匹配上而作废。
- **LineItem**：原文层不可变，标签层可叠加；空就是空，不推断；`price_basis_raw` 保留计价口径，避免后面比价时回原文重读。
- **Interaction**：会议必须挂公司；`observations` / `strategy_notes` / `next_actions` 分开。
- **ProfileSnapshot**：融资、管线、资金按 `as_of` 快照；append-only；事实与推断分开。
- **两个工作流**：W1 合同解析、W2 会议解析；共用同一个解析内核。
- **校验器**：Schema 结构、受控词表、引用完整性、唯一性、金额勾稽（行合计 vs 合同总额，容差 0.5% 只告警）。

### 5. CLI 与验证

```bash
python -m pip install -r "代码层/packages/governance/docgov/requirements.txt"

python "代码层/packages/governance/docgov/docgov.py" --config "治理层/project.json" check
python "代码层/packages/governance/docgov/docgov.py" --config "治理层/project.json" check --logic
python "代码层/packages/governance/docgov/docgov.py" --config "治理层/project.json" context project://demo
python "代码层/packages/governance/docgov/docgov.py" --config "治理层/project.json" impact project://demo
python "代码层/packages/governance/docgov/docgov.py" --config "治理层/project.json" index
```

- `check`：结构检查。
- `check --logic`：L3 规则检查。
- `context` / `impact`：取上下文、查影响面。
- `index`：生成 `治理层/state/viewer/registry.html` 视图。
- `export` / `import`：带 manifest 和指纹交接。
- `seal-archive`：归档封存。

当前验证：65 项测试通过；`check` 与 `check --logic` 通过；31 个对象 / 145 条关系；9 条 L3 规则。

## 这次更新（v0.2.0）

- **先选形态再写**：AI 不再默认给你一篇长文档或一张 HTML，而是先问“这件事该用表、用决策记录、用流程图，还是一页说明”。规则见 `文档层/规则/表达形态选择器.md`。
- **变更记录**：每次升级都写清“新增什么、放弃什么、为什么”，下次不用重新猜。模板见 `文档层/模板/治理包变更记录.模板.md`。
- **拒绝决策**：被否的方案保留原案、拒绝原因和重启条件，下次不用再吵一遍。模板见 `文档层/模板/决策记录-拒绝.模板.md`。
- **归档封存**：历史决策一旦归档，就不能被悄悄改写；要改，得留下新记录。
- 同步 docgov v4.2：CLI 增加归档封存与三类写作提示，决策模板补充风险与主动放弃、替代情况。

## 5 分钟开始

### 路径 A：市场团队 / 不写代码

1. 安装 SkillHub 上的 MatterLedger，或直接复制 `skill/assets/starter/` 到你的项目目录。
2. 填写 `项目说明.md`：目标、受众、时间、负责人、成功标准。
3. 把合同、会议记录、项目材料放进目录。
4. 对 AI 说：“先读事项台账和项目说明，再按 W1/W2 工作流解析这些材料；原文不动，推断标明。”
5. 需要看数据时，让 AI 生成一页 HTML 视图；视图可以随时改，材料不用重抄。

### 路径 B：开发者

```bash
python -m pip install -r "代码层/packages/governance/docgov/requirements.txt"
python "代码层/packages/governance/docgov/docgov.py" --config "治理层/project.json" check --logic
```

复制成一个新项目：

```bash
python "代码层/packages/governance/docgov/docgov.py" --config "治理层/project.json" init --target "../my-project" --project-id my-project --name "我的项目"
```

把下面这段话给 AI：

> 使用我提供的文档入口、治理 CLI 位置和 `project.json`。本次任务是：填写实际任务。先读取文档入口，再通过 `context` 取得项目和目标模块的主记录、全局规则与关联说明；核对当前代码及任务状态后执行。文档只写文档根，代码只写代码根，索引和核对记录写治理 state。按已授权范围完成必要修改、验证与接续记录，不自行增加模型 API 调用层。

## 适合谁 / 不适合谁

适合：

- 市场团队、内容运营、小型项目组；
- 项目会持续多轮，需要跨会话接续；
- 材料散在合同、会议、聊天和人的记忆里；
- 希望 AI 在动手前先知道边界、理由和影响面。

不适合：

- 需要正式审批流、CMS、自动发稿的团队；
- 需要多租户、运营后台、对外发布体系的产品；
- 想把它当成模型调用层或 Agent 运行时。它不调用任何模型 API。

## FAQ

**市场人员不懂代码，能用吗？**
能。先用 `skill/assets/starter/` 或 SkillHub 安装版，只填文档；CLI 和 Schema 是进阶能力，不是第一天必须懂的。

**数据会上传吗？**
不会。MatterLedger 不调用模型 API，材料留在你的目录里；解析由你使用的 Agent 完成，是否上传取决于你给 Agent 的权限。

**HTML 视图能自己改吗？**
能。视图是数据的投影，改视图不改材料；换一个维度、换一种排序，重新生成即可。

**和 Notion / 飞书有什么区别？**
Notion / 飞书擅长人写、人看；MatterLedger 额外提供本体层和可计算变形轨迹，让 AI 能顺着关系查、让每一步能回到原文复核。它可以和 Notion / 飞书并存，不替代它们。

**和 CRM 有什么区别？**
CRM 管客户关系和销售流程；MatterLedger 管“材料到判断”的上下文。它不接 CRM，也不做审批流；需要时可以把 CRM 的导出材料放进来。

**为什么原文不能改？**
标签会错、词表会变、模型会换。只要原文还在，随时可以批量重标；原文一旦被改写，就永远回不去了。

**为什么叫 MatterLedger？**
Matter 是“事项”，Ledger 是“台账”。它最早解决的是“事情到哪一步、为什么这样定、哪些方案被否”，后来扩展到合同、会议和项目材料。

## English

MatterLedger is a copyable context-governance template for AI-driven projects. It turns scattered contracts, meeting notes and project materials into a structure that both humans and AI agents can read: a document layer for people, an ontology layer for agents, and a view layer that can be regenerated on demand.

The technical core is a DeepSeek Harness-inspired document governance layer, a typed ontology, and a traceable transformation path from source material to validated JSON to an HTML view. Every step keeps its provenance: source reference, extraction batch, schema version, confidence, and validator result. It does not call any model API.

## 来源与边界

- 参考了 DeepSeek Harness 的分层、模块契约与文档写作规则，并做了裁剪：去掉团队协作、发布流程与 TypeScript/Cordis 机制。**这不是 DeepSeek 官方项目，也不包含其源码。**
- `check` 不能证明文档与代码语义一致；指纹只证明字节级内容稳定。
- 「事项台账」目前是文档模板，阶段由人或 Agent 维护，CLI 不推断阶段。
- 当前验证：65 项测试通过；`check` 与 `check --logic` 通过；31 个对象 / 145 条关系；9 条 L3 规则。

## License

代码 MIT；文档 CC BY 4.0。
