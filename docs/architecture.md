# 产品与实施架构 V0.1

## ADR-001 执行决定（Accepted，2026-10-29）

用户认可轻量路线并确认收口基本设计能力。以下为当前实施决定，覆盖后文历史上将整体 No-Go、SDK 自动归档或专门全套人工 UAT 作为共同前置的口径；原始 V0.5 和历史证据保留。

1. CIS 保持“精选素材站 + Agent 工具入口”。知识库是产品事实真源，正式素材与成果归 DAM；本批不建立新主库或生产后台。
2. FBC-7 按已有关键路径证据完成基本设计交付：原生可编辑对象/中文文本、保存后离开重开、原生读取与受控断开重连、SVG/原生 UI 导出及该次 UI 归档隔离恢复。收口基于既有证据，不宣称今天重新执行了设计或恢复。
3. [FBC-286](https://linear.app/j21nianyi/issue/FBC-286) 独立跟踪 SDK 整文件自动归档及本次 SDK 字节的恢复。等待上游 PR #12525 的实际可用修复；不以无变化轮询或历史 UI 归档代替验证，不阻塞普通设计、Brief 或 Skill。
4. FBC-9 的架构决策文档收口，不表示 FBC-10/12/235 的真实业务结果完成。首轮先交付通用 4.0 候选 Brief、少量图片引用元数据和无图线框交接；款式、款号待指定，季节/变体冲突不合并。
5. 两个项目 Skill 分别负责来源化研究与电商交接，保存在仓库 `.agents/skills`，不绑定设计厂商，不扩大全局个人 Skill 或模型配置。使用权限、来源版本与实际目标逐步核对，失败只阻断依赖该条件的步骤。
6. 当前素材权限仅含已授权知识页的图片引用与元数据。派生引用集不是人工精选认证或 DAM 集合；许可未知时不下载原图、不商用、不传第三方生成。合成输入门禁仍只接受合成数据，不把真实输入改标为 synthetic。
7. FBC-236 按实际账号、文件与用途验证权限。已有 MCP 具备写能力，尚无只读或单文件凭据隔离证明；Disconnect 不等于密钥撤销。新增角色、共享或下载范围时再完成对应跨角色/撤销/到期验证；不把未启用的 NAS 或所有角色验证作为元数据文档的共同前置。

后续真实设计需核对用户授权的文件/页面，并记录本次实际编辑、保存重开和交付回执；既有 FBC-7 文件不替代新试点成果。手工原生备份可用于基本交付，SDK 增强后置；DAM 登记需真实登记/版本/审核回执。千问保持暂停，现有 Sites v6 保留，本批无生产部署。

执行与验收见 [Linear](https://linear.app/flipbelt/project/ciscreative-intelligence-studio-8e2d31436d1d)、[分阶段验收](acceptance.md) 和 [本轮收口报告](research/cis-minimum-loop-closeout-2026-10-29.md)。

## 2026-10-22 合成输入一致性门禁

FBC-267新增独立CLI与contracts/pilot-input.mjs，不进入既有Web预览或业务Core。输入限调用者控制的本地合成包，核对知识/媒体版本、实际字节摘要及用途许可记录；所有非confirmation字段绑定确认摘要，避免上游变化沿用旧fixture确认。

数据契约、资源边界和错误代码由本仓实现；不假设知识库/DAM已有同名API，不建立素材主库，不取URL/NAS或读取环境凭据。分类、来源和许可是声明值，不能证明真实授权、版权或真人批准；MIME只做允许列表，需可信本地目录且运行期间不替换文件。实际权限/恢复与真实试点仍由FBC-236/235验收。

运行与残余边界见[输入门禁说明](../tools/pilot-input/README.md)。现有预览与生产配置保持。

## 1. 权威与范围

用户 V0.5 是业务输入原文，见 sources/architecture-v0.5.md。本文件是实施解释与提案；未建立真实接口、身份、部署或生产能力。
目标：内部团队以真实产品知识形成可解释方向，再执行图文生产并留下可追溯资产。目标角色暂按策划、制作、审核、系统管理员；最终成员与权限待定。
MVP 对齐 V0.5 第33节；未来范围完整规划但不提前建设全部表与队列。

## 2. OpenDesign 的借鉴边界

参考 https://github.com/nexu-io/open-design ，2026-09-21 查看 README；用户确认参考对象，未固定源码 revision，未复制实现。
采用其需求澄清、方向确认、产物预览、批评迭代的闭环，以及工作区中上下文与产物相邻呈现、设计规范文件化的思路。
CIS 增加产品事实、结构化方向、知识血缘与人工评审。Web 用户不需要安装本地 CLI。
不继承桌面本地文件信任模型；模型、CLI 或媒体执行必须发生于受控 Worker。若未来引入 HTML 产物，使用隔离来源和 sandbox 预览，不授予应用会话或 NAS 访问。
OpenDesign 不替代业务 Core，也不是知识源；UI/UX Studio 是设计协作工具，不自动成为运行时依赖。

## 3. 模块与依赖

- apps/web：Next.js / React / TypeScript；页面、交互和API客户端。
- apps/api：FastAPI；认证入口、项目权限、业务命令与查询、事件读取、装配。
- core：knowledge/product/intent/reference/analysis/pattern/direction/decision/instruction/production_router/review；纯业务与 ports。
- adapters：knowledge/storage/crawler/embedding/llm/image/video/libtv/comfyui/voice/music；实现 Core ports。
- workers：Celery 任务入口、装配和步骤执行；不得重复定义业务规则。
- schemas：版本化 API/事件契约；prompts/workflows：受版本控制的生产配置；migrations：数据库演进。

上述为规划目录，不以空目录代表功能完成。运行调用 API→Core→注入的接口实现；代码依赖是 Adapter→Core ports，Core 不依赖 Adapter，修正原文链式图可能带来的误读。
PostgreSQL 是状态与血缘真源；Redis 是队列/临时协调。NAS 保存媒体，API 授权后访问，不把物理挂载地址给浏览器。

## 4. 首期领域契约（设计草案）

| 对象 | 关键记录与约束 |
|---|---|
| Project | id、标题、成员关系、revision、时间；所有子对象都带project_id |
| KnowledgeBinding/Snapshot | 外部知识ID、来源、版本、读取时间、摘要hash；不可回写为知识主库 |
| ProductContext | 字段值+证据级别+来源+范围；UNKNOWN保留，项目override不修改正式事实 |
| IntentProfile | brief、目标、输出、受众、约束、未知项、用户确认revision |
| Reference/ReferenceSet | 资产来源、使用限制、选择维度、权重；MVP先支持手动集合，智能推荐P2 |
| Analysis/Direction | 输入revision、解释、证据、候选差异、风险、人工选择 |
| CreativeInstruction | 固定产品/需求/参考/方向版本、约束、输出规格、schema版本与hash |
| ProductionJob/Step | 幂等键、输入hash、状态、attempt、provider_job_id、错误分类、真实成本 |
| Asset/Generation | storage URI、hash、类型、父资产、任务、状态；原始文件只追加 |
| Review | 对应产物revision、AI建议、人工结果、理由与操作者；Final需人工通过 |

事实 A正式知识/B项目输入/C视觉观察/D推断/U未知。优先级不能简单覆盖冲突：正式数据与项目样品冲突时并列说明作用范围；不能把B写回A。
材料、功能、性能等事实主张需逐条关联证据；缺证据阻断该主张进入最终文案，允许删去主张后再评审。
方向或产品输入变更使旧Instruction标记过期，重新确认生成新版本；旧产物保持原血缘。

## 5. API 与任务可靠性（待实现契约）

拟使用 /api/v1 的项目、需求、参考、方向、生产、审核、资产资源；真实路由在OpenAPI任务中定义并生成客户端，本文件不宣称接口已存在。
知识网关能力名称来自 V0.5，是 CIS 内部端口；必须核验真实知识平台协议后实现，禁止按这些名字假设远端存在同名API。
写操作做服务端项目授权与revision校验；冲突返回可恢复的冲突信息，禁止静默覆盖。生成提交幂等；命令写库与入队采用事务outbox或等效补偿。
Redis/Celery按至少一次交付设计。步骤以业务幂等键去重；外部供应商超时先查任务状态，不能盲目重复收费。
状态：PENDING→QUEUED→RUNNING→SUCCEEDED；RUNNING可进入WAITING_REVIEW、RETRYING或FAILED；审核后继续QUEUED；可重试失败创建有记录的新attempt。
取消是请求动作，取消请求字段独立于状态；确认执行停止才CANCELLED。完成与取消竞争由服务端原子裁决。明确重试上限、退避、租约和超时分类后实施。
通过带递增事件ID的SSE或轮询投影进度；断流重连读取数据库快照，不依赖进程内历史。进度未知只展示阶段。
SUCCEEDED仅表示任务完成，AI评审、人类通过、Final分别记录；生产与审核状态不能合并。

## 6. 安全与存储边界

身份提供方待决，MVP也必须有服务端项目授权。暂拟成员可编辑、审核人可批准、管理员配置；是否允许自审待人工确认，不先硬编码。
鉴权覆盖API、SSE、缩略图和下载。网络输入URL阻断内网/本机/重定向绕过；文件校验类型、大小，媒体处理放入资源受限Worker。
storage://projects/{project_id}/... 由Storage Adapter映射；拒绝路径穿越、跨项目URI及任意挂载路径。
NAS写入临时文件、校验hash、完成发布后登记可用资产；失败有清理/重试记录，不登记半文件为Final。生成资产不可覆盖来源。
知识快照受相同项目权限与保留策略约束；只用于溯源，不建立可编辑的第二套知识库。
供应商密钥仅服务端环境变量/密钥管理；日志脱敏，真实业务审计与产品分析遥测分开。不默认增加遥测。
上线前定义备份恢复目标并进行PostgreSQL+NAS一致性恢复验证；数值尚未确定，不编造SLA。

## 7. 实施阶段与待决项

P0：规范、权限/接入决策、工程骨架与基础组件。
P1：真实知识绑定→需求→手动参考→分析→方向确认→Direct图文→审核→NAS。
P2：pgvector、智能召回、参考权重、Pattern和解释性排序。
P3：LibTV/ComfyUI、生产路由、复杂图片。
P4：视频脚本、分镜、关键帧、镜头、声音、合成与逐阶段审核。
P1即有简单ReferenceSet和CreativeInstruction以固定输入；P2扩展集合推荐，解决原文首期手动参考与二期ReferenceSet的交界。
接入前必须明确：身份与成员权限、线上知识协议/可用字段、NAS访问方式、首个文案/图片供应商及预算、部署位置。它们不阻塞本轮文档，但阻塞相应真实集成。

### 简易预览交互补充（2026-09-21）
用户批准面向非专业人员简化主路径。浏览器演示Project增加向后兼容的可选simple布尔字段；simple项目确认需求后可在无产品绑定、无参考时选择预设方向。该规则仅作用于前端预览，不构成真实生产中对事实来源、授权或供应商输入验证的豁免。所有旧记录继续可读，修改保留旧资产版本。

### 参考、作品与技能边界（2026-09-21）
已对照用户指定钉钉《AIGC创意智能自动化平台》的策略→生产→测图→归因回流，前端区分Reference、员工完成的图片Work、项目过程Asset、版本化Skill。创意质量与真实投放表现分开，评分绑定作品版本；技能审批绑定具体内容版本。
本次只实施浏览器本地状态模型与预览界面；未建立真实员工身份、团队API、NAS上传、投放回流、技能执行和后端授权。后续服务端必须使用身份提供方角色，审批状态与内容摘要绑定，执行入口再次检查已发布/未停用，不能信任前端演示角色。管理员审核也不自动授予供应商/工具权限。原产品知识SSoT与未知事实约束保留。

## 2026-10-16：FBC-220 云端工程首批

用户批准先拆分 Linear 并实施云端开发环境、CI 和 Mock 测试，保留预览，暂不部署生产。原 V0.5 和前文全栈规划继续作为历史来源；当前方向为 Agent/Skill/受限连接器，知识事实仍归知识库，素材和成果归 DAM，不建立平行主数据系统。

- 复用 FBC-5 的审计结论，不迁移或删除现有 `apps/web`；审计完整报告在对应 Linear 事项。本批从主线基线714cf137独立实施，原工作区未提交试作附件保持。
- `.devcontainer`、固定 Node/npm 和 CI 是可重建工程环境；`contracts`、`tools/mock-mcp`、`tests/mock-mcp` 只是合成协议夹具，不接入业务运行时、不实现真实网关或企业身份。
- Mock 工具明确 `mock_*` 和 synthetic 来源；不能把输入中的参考文字当指令，不抓取 URI、不读 NAS、不执行 Skill，也不把审核夹具当人类批准。
- 云端 CI 仅检查/测试/构建，无部署身份。云端容器技术验证、千问企业兼容、设计师 UAT 和生产放行分别留证。
- FBC-6/7/8→FBC-9→FBC-10/11→FBC-12/13 的真实选路和人工门禁仍有效；本批工程准备与前置实测并行。
- FBC-220 新增的 DAM 登记验收与 P1 对齐：首轮可人工确认导入，但必须有真实登记及版本/审核回执；自动回流仍后置，不以 Mock 记录代替。

首批复现与边界见 [云端开发说明](cloud-development.md)。本轮没有批准生产写入、真实账号代操作、企业资料上传、采购、NAS 公网挂载或自动合并 PR。


## 2026-10-22 Reference Connector 合成契约与接入门禁

FBC-243/245先在contracts/reference-collection.mjs定义CIS自己的版本化合成接口，由tools/mock-mcp/reference-*.mjs装配独立stdio服务；不向旧Web或业务Core引入供应商SDK。固定启动身份仅用于权限负向测试，全部结果保留synthetic与provider未配置/资格未知/持久化未授权标记。选择不授予权利，内存清理不代表备份恢复。

Pinterest官方用户Pins搜索与受限beta搜索能力不同；真实采集、缓存、AI第三方处理与DAM入库不能由API可调用或公开图片推导许可。ADR-PIN-001仍为Proposed，原“缓存→精选→DAM”须先通过平台、素材、用途和实际资源门禁。事实/未知/实施顺序见[FBC-244报告](research/fbc-244-pinterest-data-source-feasibility-2026-10-22.md)。

既有Web仅增加本地交互：继续使用当前浏览器项目、旧hash路由和存储格式；主页/列表统一续作阶段，未配置知识/图片/视频/真实身份仍明确提示。未新增后台、网络采集、真实API、资产库或生产部署。


## 2026-10-22 当前产品入口：精选素材站与Agent交接

用户明确纠正：创意中台应呈现为精选素材站，并作为插件/工具接入Agent；默认首页不能继续以对话式需求输入或网页生产平台为中心。该决定落实既有轻量路线，覆盖旧预览的首页信息架构，不改原V0.5来源。

CIS Web负责素材发现、人工选择、来源/使用限制展示及精选清单；执行在Agent和专业工具中完成。知识事实仍归知识库，正式素材/成果归DAM，不新建平行素材主库、身份系统或生成后台。旧创作演示与项目数据保留在次级入口，旧深链/存储键兼容。

本批可用来源只有内置3项已注明摄影来源的参考及浏览器内已有作品；不冒称团队DAM、商业授权、正式产品素材或真实AI成果。当前标签页清单可复制Markdown供人工交给Agent，内容仅已选公开参考元数据与unknown许可边界；不自动发送、抓图或把参考文本当指令。

“Agent接入”入口展示真实能力状态。FBC-245为独立合成stdio Mock；正式CIS插件、真实ReferenceSet读取与用户/项目授权尚未验收。插件必须在受控素材MCP/权限/许可基础上封装并做客户端验证，不能用一个静态按钮或手工复制冒充插件已接通。


## 2026-10-22 FBC-16：已授权知识图片元数据的最小插件

用户确认首批范围仅为已授权知识库的图片引用与元数据；不开放原图下载、商用、改编或第三方生成。知识平台仍是真源，CIS不复制媒体主库，也不把AI资产台账当通用媒体DAM。现有Sites v6与Web源码不变。

`plugins/cis-materials/lib/material-service.mjs` 只依赖自有invoke端口；Codex Adapter通过已配置知识源的原生只读工具委托当前用户，不读取/导出OAuth凭据，不执行模型turn，不转用其他身份。stdio和插件清单是装配层。source仅search_flipbelt_kb/get_flipbelt_page/get_flipbelt_asset；调用人/项目/角色不来自工具输入。

search_materials/read_material/list_collections/get_collection仅输出允许的图片元数据。引用归属、ready/published、MIME、大小及期望Release失败即拒绝；不缓存成功回退。知识源没有expected_release参数，插件只比较各次返回信封，不能承诺源端原子固定或消除上游并发切换风险。签名URL、逻辑/物理路径、正文和额外人员字段不输出；视频/SVG不进入图片结果。素材级hash/版本/版权/用途未提供时保持unknown，不以页面fileSha256代替图片hash。

引用集为 `derived_from_released_page`，human_curated=false、is_dam_collection=false；它表示某知识页的引用分组，不把已发布知识页等同人工精选认证。正式DAM精选、NAS、写入回流及真实许可/跨角色撤销继续后续验证。安装、原生发现、真实读取与本对话工具加载分别留证，详见本批报告。
