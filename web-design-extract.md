# 同驰 Web 规范的 MasterGo 绘稿参考

## 来源与使用

本资料从 `Davidli9596/tc-gui-web-skills` 提取，审阅版本为 `232f4b73d5b3aaeedde305afe1e676e424fe2c4e`。保留仓库 alpha／审阅状态。下列数值属于仓库记载，本次核对范围为仓库文本。远端 MasterGo 图层参数需要绘稿时进一步核对。

使用顺序延续主 skill。先阅读用户指定的典型业务模版，再阅读组件应用，交互问题直接查设计指南。本资料用于定位和补充阅读。明确的当前任务要求优先，来源冲突需记录具体差异和采用依据。

仓库中的 React 组件名、CSS 类、CLI 验收命令和浏览器测量步骤，可用于理解原实现。应用到 MasterGo 时转为组件实例、变量、自动布局、约束、溢出设置、原型连接和画布检查。

## 视觉基础候选值

| 角色 | 仓库记载 |
| --- | --- |
| 品牌主色／信息 | `#3370FF` |
| 成功 | `#31CC29` |
| 警告 | `#F28830` |
| 错误 | `#F2303A` |
| 页面底色 | `#F7F8FA` |
| 内容面板／浮层底色 | `#FFFFFF` |
| 主文字／次文字／禁用文字白底合成色 | `#1F1F1F`／`#595959`／`#BFBFBF` |
| 常规边框／弱分隔 | `#D9D9D9`／`#F0F0F0` |
| 正文字号／行高 | 14／22 px |
| 辅助文字字号／行高 | 12／20 px |
| 小标题字号／行高 | 16／24 px |
| 常规／强调字重 | 400／600 |
| 间距基准 | 4 px，常用 4、8、12、16、24、32 px |
| 默认控件高度 | 32 px |
| 控件／标签圆角 | 4 px |
| 常规卡片／弹窗／抽屉圆角 | 8 px，具体组件与专项另行核对 |

在 MasterGo 中优先绑定同名角色的设计变量与文字样式。仓库记录的 CSS 字体栈需要转换为设计文件已有且当前环境可用的实际字体，并检查中文和数字排版。阴影主要用于浮层，普通页面层级优先依靠边框和底色。UI 语义色和图表系列色按各自用途核对。

[视觉基础来源](https://github.com/Davidli9596/tc-gui-web-skills/blob/232f4b73d5b3aaeedde305afe1e676e424fe2c4e/common/visual-foundation.md)

## 框架与常规列表

- 顶栏高 48 px，侧栏展开宽 240 px、收起宽 64 px。系统内页签位于顶栏下方。
- 工作区四边净留白为 12 px，框架层提供一层。分区间距为 8 px。在 MasterGo 中检查实际面板边界与父容器间距。
- 常规列表从查询区或结果区开始。页内任务标题用于新增和编辑。独立系统页签的退出入口使用页签关闭。
- 查询区在白色结果区上方。结果区依次组织工具栏、表格、按需显示的分页，并填满剩余高度。
- 结果工具栏左侧放业务操作，常规顺序为新增、导入、导出、批量操作。按钮间距 8 px。右侧放快速搜索、全屏、行密度、列设置。具体入口按需求和权限裁剪。
- 工具栏上下内距 8 px、左右 12 px。表格左右内缩共用容器已有的 12 px。分页上下 8 px、左右 12 px，分页整组右对齐。
- 表头高 48 px。普通单行默认行高 48 px，密度档为 48／56／64 px。行内操作使用文字链接，相邻可见操作文字间距 12 px。
- 查询区采用左标签右控件，标签默认宽 112 px，控件高 32 px，行列间距 12 px。单项最小宽 350 px。按查询容器实际宽度排版，736／1098／1460／1822 px 对应两／三／四／五列的仓库口径需结合实际稿件核对。
- 查询与重置按钮作为操作组随字段排列，有余位时跟随末项，空间不足时另起一行靠右。查询使用主色实心，重置使用白底灰边，两者间距 8 px。
- 表体独立滚动，表头与分页保持可见。固定列表头与表体对齐，固定区填充不透明背景。
- 缺失单元格默认显示 `-`，有效的 `0` 和 `false` 保留业务语义。零条数据时表头仍显示，分页省略，空态在表体区域居中。空态插画常规尺寸 248 × 160 px，图文间距 8 px。

[框架布局来源](https://github.com/Davidli9596/tc-gui-web-skills/blob/232f4b73d5b3aaeedde305afe1e676e424fe2c4e/common/layout.md)

[常规列表来源](https://github.com/Davidli9596/tc-gui-web-skills/blob/232f4b73d5b3aaeedde305afe1e676e424fe2c4e/common/patterns/list.md)

## 交互与状态绘制

- 为新增、编辑和详情明确承载形式、进入入口、成功后的返回目标及取消路径。同一业务新增与编辑保持承载一致。新增按钮文案为提交／取消，编辑为保存／取消。
- 普通详情默认使用抽屉。流程相关或复杂详情采用独立系统页签。高频记录对比需要底表联动时，核对非模态抽屉的适用规则。
- 当前操作反馈采用 Message，系统异步事件采用 Notification，局部持续信息采用 Alert，常规就近确认采用 Popconfirm，必须立即处理的确认采用 Dialog。按场景选择并绘制相应状态。
- Message 顶部居中、距视口顶部 64 px、最大宽 800 px。新消息覆盖旧消息。15 字及以内且无操作时默认 3 秒关闭，长文案或含操作时保留关闭方式。
- Notification 距视口顶部 64 px、右侧 24 px，宽 400 px。标题最多两行、正文最多三行，超出省略并提供全文查看方式。
- 常规模态蒙层为黑色 50%。对话框点击遮罩保持打开，取消、关闭按钮及 Esc 触发关闭流程。未保存修改时提供保存／不保存／取消，并绘制保存失败后仍停留的状态。
- Tooltip 常规最大宽 240 px，详情型默认宽 400 px，最大高 480 px。原型或说明中记录悬停 300 ms 显示、离开触发器与浮层共同区域后 150 ms 关闭，焦点进入立即显示，Esc 关闭。工具能力不足时通过交互说明交付该规则并标记原型未验证。
- 选择器按业务确定单选或多选、筛选字段及结果列。两模块／三模块选择器的已选区默认宽 220 px，可配置范围 200–320 px。再次打开回显已提交结果，临时选择的退出处理需查指南。

[消息交互来源](https://github.com/Davidli9596/tc-gui-web-skills/blob/232f4b73d5b3aaeedde305afe1e676e424fe2c4e/common/interaction.md)

[弹窗与跳转来源](https://github.com/Davidli9596/tc-gui-web-skills/blob/232f4b73d5b3aaeedde305afe1e676e424fe2c4e/common/patterns/overlay-guidelines.md)

## 可定位的 MasterGo 补充材料

这些链接来自仓库，使用前读取相关画布与图层。前三份用户指定材料仍按主 skill 的顺序优先阅读。

| 用途 | 定位 |
| --- | --- |
| 设计稿制作专用组件入口 | [设计组件](https://mastergo.com/goto/YBX8n26x?page_id=1020:050222&file=152702635293674) |
| 消息提示规范 | [消息提示规范](https://mastergo.com/goto/XTzoOBWO?page_id=378:0671967&file=154565845141502) |
| 弹窗五档尺寸 | [尺寸图层](https://mastergo.com/goto/Y7KksPMu?page_id=378:0669070&layer_id=1027:529305&file=154565845141502) |
| 普通详情抽屉 | [普通详情](https://mastergo.com/goto/Y7Ium2Z0?page_id=752:440456&layer_id=1225:677066&file=190082428488758) |
| 标题分块详情抽屉 | [标题分块](https://mastergo.com/goto/Y7IzOPlj?page_id=3:014&layer_id=3:0072694&file=210280029663181) |
| 复杂详情与锚点 | [复杂详情](https://mastergo.com/goto/Y7IH3BjH?page_id=3:014&layer_id=15:445633&file=210280029663181) |
| 流程单据详情页签 | [流程详情](https://mastergo.com/goto/Y7J098b9?page_id=1246:602179&layer_id=1271:733105&file=190082428488758) |
| 业务对象详情页签 | [对象详情](https://mastergo.com/goto/Y7J4tw1o?page_id=1409:028582&layer_id=1414:955644&file=182489235626033) |
| 空状态尺寸参考 | [空状态](https://mastergo.com/goto/Y7IsrfO0?page_id=752:440456&layer_id=1500:189444&file=190082428488758) |
| 两模块选择器 | [两模块](https://mastergo.com/goto/Y9jscslH?page_id=928:330450&layer_id=928:373934&file=154565845141502) |
| 三模块选择器 | [三模块](https://mastergo.com/goto/Y9jug35p?page_id=928:330450&layer_id=928:372972&file=154565845141502) |
| 业务选择器集合 | [业务组件](https://mastergo.com/goto/Y9jv6Qum?page_id=928:330450&layer_id=928:431943&file=154565845141502) |

[组件入口来源](https://github.com/Davidli9596/tc-gui-web-skills/blob/232f4b73d5b3aaeedde305afe1e676e424fe2c4e/references/design-components.md)

[样板索引来源](https://github.com/Davidli9596/tc-gui-web-skills/blob/232f4b73d5b3aaeedde305afe1e676e424fe2c4e/references/design-examples/index.md)

## 差异与待核对

1. 新增承载阈值存在旧表与后续确认口径差异。弹窗指南第 2 节以最多 5 个简单字段作为对话框条件，第 4.1 节及确认记录包含 6–7 个简单字段可用对话框的补充。绘稿时定位现行交互指南，结合字段复杂度和任务结构选择，记录采用依据。
2. 视觉基础给出常规表面圆角 8 px，列表专项要求查询和结果容器采用平面样式。列表外壳需读取专项和真实组件后确定。
3. 表格 hover 与主题色 c1 的精确令牌映射、Message 的精确色值与内部间距、页签渐变 C6／C7 映射仍有待核对记录。使用设计变量时确认具体映射。
4. 仓库记载普通详情抽屉面板样例宽 680 px、复杂详情样例宽 880 px。外层画板还包含背景、蒙层及底层页面，读取尺寸时应选中实际面板。
5. 公共导入的 Excel 格式、5 MB、10,000 行等仓库配置需按任务需求核对。业务字段、权限、示例数据和接口约定需结合对应业务确定。
6. 仓库的 Demo 验收记录适用于其对应实现。当前 MasterGo 稿件完成后应重新检查可编辑性、布局、交互和同步状态。

[确认记录与待决项来源](https://github.com/Davidli9596/tc-gui-web-skills/blob/232f4b73d5b3aaeedde305afe1e676e424fe2c4e/references/pending-decisions-source.md)

[图层参数记录来源](https://github.com/Davidli9596/tc-gui-web-skills/blob/232f4b73d5b3aaeedde305afe1e676e424fe2c4e/references/design-examples/layer-verification.md)
