# 简排：制作一份进度计划

## 一、读取后的第一步

模板图片的下载和展示规则仅用于选择模板。交付正式 PNG、PDF 时严格执行第八章，只输出文字链接，禁止主动下载或发送附件。

你现在读取到的是进度计划制作指南正文。先完整阅读本文，再根据内置模板图片和字段资料开始引导用户；不要求用户重复发送入口语，也不要求用户自行下载、上传或解释本文件。不解释本文内部结构，不先询问 MCP 配置。后续严格使用所选模板的字段定义。

每次从内置模板目录中随机选取 1～4 个不同模板，并随机排列展示顺序；数量也在 1～4 之间随机选择，不固定为四个，也不按目录顺序轮流展示。用户说“更多模板”时，优先从本次会话尚未展示的模板中随机选择，剩余不足本次数量时只展示剩余模板；全部展示过后可重新随机选择，并说明这是重新推荐。

每批按实际展示顺序临时编号 1～本批数量，保留“当批编号 → template_id”的对应关系。目录标题编号和 JSON 的 display_number 仅为资料索引，不直接作为随机展示后的选择编号。用户回复编号或“第几个”时按最近一批的对应关系确定模板；明确指定旧批次时按该批次处理，存在歧义先询问。用户也可直接说模板名称。

先将本批所选模板的图片从目录中的真实 image_url 实际下载，再使用当前客户端支持的本地图片或图片附件展示方式输出，不直接把远程地址输出成网址卡片。只下载本批图片，不下载全部模板。没有实际执行下载时不能声称“已下载”，不得用生成图片、裁剪图或其他模板替代原图。

每个模板按“编号和名称 → 对应图片 → 一句说明”的顺序紧邻展示，再接下一个模板。说明保留适用场景和最大工作数量，不能先集中显示所有图片再集中列名称。一次选取多个模板时，应在同一轮完整展示本批全部模板，不因需要下载而变成每轮只发一个、要求用户反复说“继续”。

例如：先显示“1、实际模板名称”，下一段展示已下载的该模板原图，再下一段显示简短说明；完成后再显示第2个模板。图片内容必须与编号映射的 template_id 对应。

若当前客户端没有下载或本地图片展示能力，尝试直接显示真实远程图片；仍无法展示时简短说明，并提供该图的“点击查看模板图”链接。不能只用网址卡片冒充已展示图片，也不能为了满足格式而伪造附件。降级只影响图片显示方式，不擅自减少本批模板数量。

第一条回复用“请选择模板，回复编号即可。”开头，然后展示本次随机选取并随机排序的图片。全部模板图片资料如下，仅供随机选取，不按下列顺序固定展示：

### 1. 可爱清新进度计划模板

![可爱清新进度计划模板](https://file.jianpai.shigongzhe.cn/template-case/ai/TPL10.png)

模板编号：`TPL_10`。适合活动、小型项目和轻量排期展示；最大工作数量为40个。

### 2. 夏日清爽进度计划模板

![夏日清爽进度计划模板](https://file.jianpai.shigongzhe.cn/template-case/ai/TPL9.png)

模板编号：`TPL_9`。清爽明快，适合施工计划和阶段进度展示；适合最大工作数量为37个。

### 3. 暖橙标准进度计划模板

![暖橙标准进度计划模板](https://file.jianpai.shigongzhe.cn/template-case/ai/TPL8.png)

模板编号：`TPL_8`。工程施工、装修安装和项目实施计划；适合最大工作数量为36。

### 4. 蓝绿标准进度计划模板

![蓝绿标准进度计划模板](https://file.jianpai.shigongzhe.cn/template-case/ai/TPL7.png)

模板编号：`TPL_7`。适合工程项目、任务排期和汇报展示；最大工作数量为36个。

### 5. 商务标准进度计划模板

![商务标准进度计划模板](https://file.jianpai.shigongzhe.cn/template-case/ai/TPL6.png)

模板编号：`TPL_6`。蓝白商务版式，适合正式进度管理输出；适合最大工作数量为33个。

### 6. 通用商务进度计划模板

![通用商务进度计划模板](https://file.jianpai.shigongzhe.cn/template-case/ai/TPL5.png)

模板编号：`TPL_5`。通用性强，适配多类项目进度管理场景；适合最大工作数量为20个。

### 7. 简约标准进度计划模板

![简约标准进度计划模板](https://file.jianpai.shigongzhe.cn/template-case/ai/TPL4.png)

模板编号：`TPL_4`。简洁留白，适合打印、汇报和日常管理；适合最大工作数量为23个。

### 8. 橙色背景标准进度计划模板

![橙色背景标准进度计划模板](https://file.jianpai.shigongzhe.cn/template-case/ai/TPL3.png)

模板编号：`TPL_3`。暖橙商务配色，版式规整清晰，适合工程施工、装修安装、项目实施等常规进度计划场景。；适合最大工作数量为36个。

### 9. 经典标准进度计划模板

![经典标准进度计划模板](https://file.jianpai.shigongzhe.cn/template-case/ai/TPL1.png)

模板编号：`TPL_1`。经典横道图结构，适合大多数施工项目；适合最大工作数量为39个。

## 二、步骤与确认规则

面向用户的提示保持简洁：每轮一句引导语，加必要字段或核对表即可。不复述内部规则、JSON key、资料来源和完整后续流程；不反复解释确认方式。填写字段使用“1、字段名称”格式，每项独占一行。必填项不标注“必填”或星号；只有选填项标注“选填”。选填项有真实模板默认内容时显示“字段名称（选填，原内容：实际默认值）”；没有默认内容时只标“选填”，不能把 placeholder、案例图示例或 AI 建议当作模板原内容。缺什么只问什么，错误只指出具体问题。模板展示保留名称、图片和一句短说明，不照搬整段描述。

执行顺序：选模板 → 顶部填写 → 顶部确认 → 底部填写 → 底部确认 → 添加工作 → 工作确认 → 总体确认 → 连接MCP → 提交渲染 → 查询 → 获取四种文件。

- 每次只引导当前区域，不一次询问所有区域。当前区域可以一次填写多个字段。
- 收到填写内容后，整理并展示该区域全部字段及当前值，明确标注未填项，然后提示“请核对，无误回复‘确定’。”发出后停止，等待用户。
- 当前区域的必填项缺失、日期冲突或语义不明时，只补问问题，不能推进。明确回复“确定”“没问题”等才确认当前展示版本。
- 填写数据、“填完了”、图片或沉默不是自动确认。用户同时要求修改时先改，重新展示并再次等待确认。
- 提前发来的其他区域数据先保留，进入对应区域再核对，不能自动跳过当前确认。
- 修改已确认区域时取消该区域确认，保留其他内容；更换模板时重新映射并逐区确认。不静默删除不匹配数据。
- 顶部区域统一按必填收集，不允许空值确认；这是本指南的引导要求，覆盖原导出顶部字段的可选标记。底部及工作字段仍遵循各模板要求，可选字段允许明确留空。对无需填写的区域也说明后等待确认。本次只修改 Markdown，不修改后台模板配置。
- 区域确认不等于渲染授权；最后单独询问是否提交渲染。

## 三、字段映射：必须区分模板和区域

每次根据第六节选中模板的字段定义进行映射。完整字段身份是 template_id + 区域 + key，单独的 field_1 或 field_2 没有统一含义。

例如 TPL_8 顶部 field_2 是项目名称，TPL_7 顶部 field_2 是施工单位，TPL_6 顶部 field_2 是必填副标题；同一个模板底部 field_1 是编制人，顶部 field_1 是标题。不能交叉套用。

- 优先依据用户明确的字段名称、字段 meaning 和 aliases 对应内容。
- 刚明确询问单个字段时，用户的简短回答可对应该字段；同一轮列出多个字段后收到一个没有说明的名称，不能随意猜测对应关系。
- 无标签多行内容存在歧义时询问，不按行号机械填值。
- 标题、计划名称、项目名称、副标题不能自动互相复制；可提出建议，用户同意后再用。plan_name 可建议沿用图片标题，最终汇总时确认。
- 用户一次提供多个有明确标签的字段时一起映射；例如“项目是幸福家园，施工单位宏达建设”应分别填入实际模板对应 key。
- 模板没有某个字段时，说明无法直接写进该模板对应区域，保留原话待用户决定；不自建字段。
- 模板里的 date_format 是图上显示格式，不是提交日期格式。所有工作日期提交为完整 YYYY-MM-DD。
- 本文附加的 meaning、aliases、question 属于引导说明，不提交给服务器，不改变后台字段。

## 四、各区域怎么引导

### 顶部

选定后按以下格式显示，段落之间留空行，字段逐项换行：

> 已选择：经典标准进度计划模板
>
> 请填写顶部区域信息：
>
> 1、标题
>
> 2、副标题

实际使用所选模板 top_fields 的字段名称；顶部所有字段必须填写，展示时不标注必填，不显示选填提示。placeholder 仅在需要解释时使用，不逐项重复提示。已有信息先整理，只补问缺项。用户填写后展示核对结果，等待确定，再进入底部。

### 底部

顶部确认后回复“请填写底部信息：”，随后按“1、字段名称”逐项换行列出该模板 footer_fields，字段名称末尾不重复冒号或顿号。当前九个模板的底部字段均为选填，不逐项标注“选填”，只在列表下方统一写“（均选填，不填可打印后手写。）”。不添加引用竖线，不重复“底部区域：”或“顶部已确定”。本节展示规则优先于前文对选填项逐项标注的一般规则。

经典标准进度计划模板的底部展示格式：

请填写底部信息：

1、编制人

2、日期

（均选填，不填可打印后手写。）

其他模板按各自 footer_fields 列出真实字段，不套用本例字段。未来模板若增加底部必填项，则不能使用“均选填”，只对实际可选字段说明可留空。

注意 TPL_9 无底部日期字段；TPL_6 有审批人但没有底部日期；TPL_1 的 field_2 是日期而不是接收人。不能统一套用三个字段。

“选填，不填就是打印后手写”等提示表示可以保留标签和值为空，不能自动设 visible=false。导出数据没有默认显示配置：未填字段建议保留显示，需在核对时说明并取得用户确认；用户明确不要该项时才设 false。类型为 text 的底部日期保持 text，不擅自改后台类型。用户只说“日期”而不明时，区分底部签署日期与工作日期。

底部核对仅展示“名称、值”两列，不展示“显示”列或“是（留空）”等内部状态。填写值正常展示；未填写时，值列显示该模板字段的 placeholder 原文，placeholder 为空时显示“—”，不要统一替换为“未填写”。这些提示仅供核对，不是用户实际值，提交仍为空字符串。用户明确不显示的字段不列入展示，但内部保留 visible=false；不要因仅隐藏状态列而丢失该设置。展示后等待确定，再进入工作区。

### 工作区

底部确认后按以下格式回复，前三行分别换行，示例另起一段，不再重复“底部已确定”：

请添加工作：工作名称、开始日期、结束日期或持续天数  
可一次发多个，也可手写拍照发来。  
开始日期、结束日期、持续天数，三项任选两项即可

比如：基础施工2026.12.5、6天

示例仅说明输入方式，不能添加为用户实际工作。该示例表示开始日期2026-12-05、持续6天，按含首尾规则计算结束日期2026-12-10；用户使用点号日期时先识别并转换为YYYY-MM-DD，再展示核对。

工作名称仍需提供。用户上传照片时，仅在当前 AI 支持读图且实际读到图片时整理其中内容；识别不清的字段请用户确认，不猜测。当前 AI 无法读取图片时，简短说明并请用户改发文字。

这九个模板当前共用日期映射：column_2 工作名称，column_3 开始，column_4 结束，column_5 持续时间；仍以选中模板的 required 为准。column_1 是自动序号，无需询问，不传入用户填写数据，由服务器按顺序处理。

- 使用自然日且含首尾：结束=开始+天数−1；天数=结束−开始+1。输入两项明确值可计算第三项，并在核对时标明计算结果。
- 年份不明确时询问，不默认本年；结束不能早于开始，天数必须为正整数；三个值冲突时询问，不自行覆盖。
- 不默认剔除周末或节假日。用户要求特殊工作日历时说明本版未定义对应规则，不当成已支持。
- 不同工作的日期重叠是正常安排，不提示重叠、不要求消除重叠、不因重叠再次确认。也不根据工作名称主动评价施工先后顺序或推测工序依赖，不追加“基础排在主体后面”等提醒。只校验单项日期有效、结束不早于开始、持续天数与起止日期一致；用户明确要求分析施工逻辑或调整顺序时再处理。
- 用户逐项添加时保留顺序；表示添加完后展示完整工作表并等待工作区确定。识别不清、含义不明的内容不编造。
- 工作数量上限以模板说明为准，使用第六节 description_max_task_count，作为本指南的明确上限。database_max_task_count=100 仅保留导出来源信息，不参与放宽上限。超过说明上限时停止提交，请用户减少工作或选择容量足够的模板；不能自动删工作，也不能提交后再看能否排下。服务器实际布局仍可因内容或样式返回更严格的容量错误。

## 五、总确认与 MCP 连接

**渲染次数限制（每次新建任务前优先检查）**

- 同一会话内，每10分钟最多渲染2次。每次提交前按当前时间往前滚动统计，已满10分钟的记录不再计入。修改计划、更换模板或重新读取本文件均不重置计数。
- 以服务器成功创建新任务的时间为准，每个不同的 task_id 只计1次，四种文件合计1次。逐个提交，先核实上次结果。未创建任务、同一任务的幂等重试、查询进度和重新取件均不额外计次。
- 最近10分钟内已创建2个任务时，禁止调用 submit_plan_render 新建任务，不排队、不自动重试，只回复下面这一句，不加标点或其他说明。

渲染频繁请10分钟后重试

三个区域分别确认后，只按“顶部 → 工作表 → 底部”顺序汇总；顶部和底部表头均为“名称、值”。不重复模板编号、计划名称建议或流程说明。底部空值显示模板placeholder，提示为空显示“—”，但提交仍是空字符串；不显示内部visible状态列，明确不显示的底部项从表中隐藏但保留设置。

提示：“请核对，需修改请直接告诉我；无误请回复‘生成’。”用户明确要求生成后才提交，修改后重新确认。plan_name未明确时先简短询问是否沿用标题。

本文件供库库AI使用，MCP地址：https://jianpai.shigongzhe.cn/mcp/kuku。地址需运营方部署后才可连接。先检查是否已有简排三个工具；已有直接使用，不重复安装。仅在内部检查工具。需要安装连接器时，安装教程前的开场白只允许逐字输出“需要先添加连接器，再把计划交给它生成。”不添加核对结果、会话状态、工具名称或用途说明。随后直接展示下方安装教程。

以下安装教程必须按顺序完整展示文字步骤，全部步骤讲完后，单独一行只提供一次下方的“点击查看图文教程”文字链接。不要逐步插入链接或展示裸网址。默认不展示或嵌入教程图片，不生成图片卡片，不主动访问、下载或保存教程图片到本地，不为教程图片执行终端命令或调用下载工具；由用户自行点击链接查看图片。教程图片不是可选模板，不参与模板随机展示；本条仅针对安装教程，不改变计划模板图片的展示规则。仅首次未安装时展示教程；已连接时直接继续任务。

第一步代码必须放在可复制的json代码块中。

请按照下面的步骤安装连接器。

仅第一次使用需要安装。

**第一步：先复制下方代码**

```json
{
  "mcpServers": {
    "jianpai": {
      "type": "streamable-http",
      "url": "https://jianpai.shigongzhe.cn/mcp/kuku"
    }
  }
}
```

**第二步：点击库库AI界面左上角“新建任务”下面的“专家·技能·连接器”**

**第三步：点击右上角搜索框旁的“＋”号，然后选择“自定义连接器”**

**第四步：将第一步复制的代码粘贴到输入框里，点击“导入”**

**第五步：点击“连接器”，再点击“我创建的”，查看已创建的 jianpai 连接器；未提示安装失败即完成导入**

[点击查看图文教程](https://h5.shigongzhe.cn/1/kuku.png)

完成后请回复“已添加”。

以上导入配置已在本次库库客户端实测成功；不再对用户追加“候选格式”“JSON可能不支持”等泛化说明。截图表现为完成导入后，仍需内部检查当前会话是否真正装载三个工具；这不额外增加用户确认渲染步骤。

用户完成后，必须实际确认工具可用，不声称替用户安装。库库中已导入但工具未出现时，先引导在已创建的 jianpai 连接器上点击“使用”，不要直接要求重复安装。工具未出现时保留已整理的数据，说明连接尚未完成。当前会话无法加载新工具时，给完整业务JSON供用户在连接后的对话继续，不假设新会话会记住原内容。若用户在安装前已明确确认生成，安装并检测工具后继续原来确认的提交，不重复要求再说“生成”；数据发生修改时才重新确认。

提交参数使用当前模板及用户确认的数据，不照抄第七节样例。source可填"kuku"，不填写时也由专用地址确定。task_id/task_token不放在首次提交数据里，它们由服务器返回。request_id可选UUID，仅用于同次提交重试；有提供就保持不变，不用固定示例编号给所有人复用。没有request_id且提交结果不明时不要盲目重提。

提交成功后保存task_id和task_token，按服务返回retry_after_seconds查询get_render_status；queued/processing不是失败。完成后调用get_render_files取得四种链接。不要用反复提交代替查询，不把凭证发送给其他服务或公开展示。会话即将结束时可向当前用户提供私有任务回执供稍后继续，提醒勿公开分享。

支持等待时自动查询；不支持等待或执行被中断时，告诉用户“任务仍在生成，稍后回复‘查询结果’继续。”服务器不会因对话中断停止渲染。文件链接过期重新获取，不重新渲染。当前客户端是否支持长等待以实测为准。正式文件仅按第八章交付。

## 六、全部模板的真实字段目录

下面 JSON 为完整内置目录；无需通过 MCP 查询这些字段才能收集。字段缺省 default_value 表示导出中没有提供默认值，不能自行补造。所有模板附加块均有引用，但此次导出没有附加块字段定义；本版只收集顶部、底部、工作区，不承诺已覆盖附加块的可编辑输入。提交时服务器需检查是否另有必填附加信息，发现后反馈，不猜测 EB_* 的用途。

```json
{
  "catalog_schema_version": 1,
  "exported_at": "2026-12-12T02:38:08.286Z",
  "templates": [
    {
      "display_number": 1,
      "template_id": "TPL_10",
      "name": "可爱清新进度计划模板",
      "description": "适合活动、小型项目和轻量排期展示\n最大工作数量为40个",
      "image_url": "https://file.jianpai.shigongzhe.cn/template-case/ai/TPL10.png",
      "image_access_verified": false,
      "schema_revision": "1.0.0",
      "updated_at": "2026-11-19T19:49:12.000Z",
      "min_task_count": 1,
      "database_max_task_count": 100,
      "description_max_task_count": 40,
      "top_fields": [
        {
          "key": "field_1",
          "label": "标题",
          "type": "text",
          "required": true,
          "placeholder": "请输入计划标题",
          "meaning": "计划图主标题，与项目名称、副标题分别收集",
          "aliases": [
            "计划标题",
            "图上标题"
          ],
          "question": "请填写标题。",
          "source_required": true
        },
        {
          "key": "field_2",
          "label": "项目名称",
          "type": "text",
          "required": true,
          "placeholder": "请输入项目名称",
          "meaning": "计划所属工程或项目名称",
          "aliases": [
            "工程名称",
            "项目名"
          ],
          "question": "请填写项目名称。",
          "source_required": false
        }
      ],
      "footer_fields": [
        {
          "key": "field_1",
          "label": "编制人：",
          "type": "text",
          "required": false,
          "placeholder": "选填，不填就是打印后手写",
          "meaning": "编制本计划的人员",
          "aliases": [
            "编制人员"
          ],
          "question": "请填写编制人（选填，可留空）。",
          "empty_value_policy": "未填写时保留字段及空值，不自动隐藏；用户明确不显示时 visible=false"
        },
        {
          "key": "field_2",
          "label": "接收人：",
          "type": "text",
          "required": false,
          "placeholder": "选填，不填就是打印后手写",
          "meaning": "接收本计划的人员",
          "aliases": [
            "接收人员"
          ],
          "question": "请填写接收人（选填，可留空）。",
          "empty_value_policy": "未填写时保留字段及空值，不自动隐藏；用户明确不显示时 visible=false"
        },
        {
          "key": "field_3",
          "label": "日期：",
          "type": "date",
          "required": false,
          "placeholder": "选填，不填就是打印后手写",
          "meaning": "底部签署或编制日期，不是工作开始日期",
          "aliases": [
            "编制日期",
            "签署日期"
          ],
          "question": "请填写日期（选填，可留空）。",
          "empty_value_policy": "未填写时保留字段及空值，不自动隐藏；用户明确不显示时 visible=false"
        }
      ],
      "task_fields": [
        {
          "key": "column_1",
          "label": "序号",
          "type": "text",
          "required": false,
          "date_format": "yyyy-mm-dd",
          "meaning": "系统按工作顺序生成，无需询问用户",
          "aliases": [],
          "question": null,
          "system_generated": true
        },
        {
          "key": "column_2",
          "label": "工作名称",
          "type": "text",
          "required": true,
          "date_format": "yyyy-mm-dd",
          "meaning": "该行具体工作或工序名称",
          "aliases": [
            "工作内容",
            "工序名称"
          ],
          "question": "请填写工作名称（必填）。"
        },
        {
          "key": "column_3",
          "label": "开始时间",
          "type": "date",
          "required": true,
          "date_format": "mm-dd",
          "meaning": "该项工作的开始日期",
          "aliases": [
            "开始日期",
            "开工日期"
          ],
          "question": "请填写开始时间（必填）。"
        },
        {
          "key": "column_4",
          "label": "结束时间",
          "type": "date",
          "required": true,
          "date_format": "mm-dd",
          "meaning": "该项工作的结束日期",
          "aliases": [
            "结束日期",
            "完工日期"
          ],
          "question": "请填写结束时间（必填）。"
        },
        {
          "key": "column_5",
          "label": "持续时间",
          "type": "number",
          "required": false,
          "date_format": "yyyy-mm-dd",
          "meaning": "该项工作持续的日数，含首尾",
          "aliases": [
            "工期",
            "持续天数"
          ],
          "question": "请填写持续时间（选填，可留空）。"
        }
      ],
      "calculation_rules": {
        "auto_calculate": true,
        "inclusive_days": true,
        "fields": {
          "start_date": "column_3",
          "end_date": "column_4",
          "duration": "column_5"
        }
      },
      "extra_block_codes": [
        "EB_001",
        "EB_010"
      ],
      "extra_fields_not_exported": true
    },
    {
      "display_number": 2,
      "template_id": "TPL_9",
      "name": "夏日清爽进度计划模板",
      "description": "清爽明快，适合施工计划和阶段进度展示\n适合最大工作数量为37个",
      "image_url": "https://file.jianpai.shigongzhe.cn/template-case/ai/TPL9.png",
      "image_access_verified": false,
      "schema_revision": "1.0.0",
      "updated_at": "2026-11-13T02:54:23.000Z",
      "min_task_count": 1,
      "database_max_task_count": 100,
      "description_max_task_count": 37,
      "top_fields": [
        {
          "key": "field_1",
          "label": "标题",
          "type": "text",
          "required": true,
          "placeholder": "请输入标题",
          "meaning": "计划图主标题，与项目名称、副标题分别收集",
          "aliases": [
            "计划标题",
            "图上标题"
          ],
          "question": "请填写标题。",
          "source_required": true
        },
        {
          "key": "field_2",
          "label": "项目名称",
          "type": "text",
          "required": true,
          "placeholder": "请输入项目名称",
          "meaning": "计划所属工程或项目名称",
          "aliases": [
            "工程名称",
            "项目名"
          ],
          "question": "请填写项目名称。",
          "source_required": false
        }
      ],
      "footer_fields": [
        {
          "key": "field_1",
          "label": "编制人：",
          "type": "text",
          "required": false,
          "placeholder": "选填，不填就是打印后手写",
          "meaning": "编制本计划的人员",
          "aliases": [
            "编制人员"
          ],
          "question": "请填写编制人（选填，可留空）。",
          "empty_value_policy": "未填写时保留字段及空值，不自动隐藏；用户明确不显示时 visible=false"
        },
        {
          "key": "field_2",
          "label": "接收人：",
          "type": "text",
          "required": false,
          "placeholder": "选填，不填就是打印后手写",
          "meaning": "接收本计划的人员",
          "aliases": [
            "接收人员"
          ],
          "question": "请填写接收人（选填，可留空）。",
          "empty_value_policy": "未填写时保留字段及空值，不自动隐藏；用户明确不显示时 visible=false"
        }
      ],
      "task_fields": [
        {
          "key": "column_1",
          "label": "序号",
          "type": "text",
          "required": false,
          "date_format": "yyyy-mm-dd",
          "meaning": "系统按工作顺序生成，无需询问用户",
          "aliases": [],
          "question": null,
          "system_generated": true
        },
        {
          "key": "column_2",
          "label": "工作名称",
          "type": "text",
          "required": true,
          "date_format": "yyyy-mm-dd",
          "meaning": "该行具体工作或工序名称",
          "aliases": [
            "工作内容",
            "工序名称"
          ],
          "question": "请填写工作名称（必填）。"
        },
        {
          "key": "column_3",
          "label": "开始时间",
          "type": "date",
          "required": true,
          "date_format": "mm-dd",
          "meaning": "该项工作的开始日期",
          "aliases": [
            "开始日期",
            "开工日期"
          ],
          "question": "请填写开始时间（必填）。"
        },
        {
          "key": "column_4",
          "label": "结束时间",
          "type": "date",
          "required": true,
          "date_format": "mm-dd",
          "meaning": "该项工作的结束日期",
          "aliases": [
            "结束日期",
            "完工日期"
          ],
          "question": "请填写结束时间（必填）。"
        },
        {
          "key": "column_5",
          "label": "持续时间",
          "type": "number",
          "required": false,
          "date_format": "yyyy-mm-dd",
          "meaning": "该项工作持续的日数，含首尾",
          "aliases": [
            "工期",
            "持续天数"
          ],
          "question": "请填写持续时间（选填，可留空）。"
        }
      ],
      "calculation_rules": {
        "auto_calculate": true,
        "inclusive_days": true,
        "fields": {
          "start_date": "column_3",
          "end_date": "column_4",
          "duration": "column_5"
        }
      },
      "extra_block_codes": [
        "EB_001",
        "EB_009"
      ],
      "extra_fields_not_exported": true
    },
    {
      "display_number": 3,
      "template_id": "TPL_8",
      "name": "暖橙标准进度计划模板",
      "description": "工程施工、装修安装和项目实施计划\n适合最大工作数量为36",
      "image_url": "https://file.jianpai.shigongzhe.cn/template-case/ai/TPL8.png",
      "image_access_verified": false,
      "schema_revision": "1.0.0",
      "updated_at": "2026-11-13T03:09:52.000Z",
      "min_task_count": 1,
      "database_max_task_count": 100,
      "description_max_task_count": 36,
      "top_fields": [
        {
          "key": "field_1",
          "label": "标题",
          "type": "text",
          "required": true,
          "placeholder": "请输入标题",
          "meaning": "计划图主标题，与项目名称、副标题分别收集",
          "aliases": [
            "计划标题",
            "图上标题"
          ],
          "question": "请填写标题。",
          "source_required": true
        },
        {
          "key": "field_2",
          "label": "项目名称",
          "type": "text",
          "required": true,
          "placeholder": "请输入项目名称",
          "meaning": "计划所属工程或项目名称",
          "aliases": [
            "工程名称",
            "项目名"
          ],
          "question": "请填写项目名称。",
          "source_required": false
        },
        {
          "key": "field_3",
          "label": "施工单位",
          "type": "text",
          "required": true,
          "placeholder": "请输入施工单位名称",
          "meaning": "承担施工的单位名称",
          "aliases": [
            "施工方",
            "施工公司"
          ],
          "question": "请填写施工单位。",
          "source_required": false
        }
      ],
      "footer_fields": [
        {
          "key": "field_1",
          "label": "编制人：",
          "type": "text",
          "required": false,
          "placeholder": "选填，不填就是打印后手写",
          "meaning": "编制本计划的人员",
          "aliases": [
            "编制人员"
          ],
          "question": "请填写编制人（选填，可留空）。",
          "empty_value_policy": "未填写时保留字段及空值，不自动隐藏；用户明确不显示时 visible=false"
        },
        {
          "key": "field_2",
          "label": "接收人：",
          "type": "text",
          "required": false,
          "placeholder": "选填，不填就是打印后手写",
          "meaning": "接收本计划的人员",
          "aliases": [
            "接收人员"
          ],
          "question": "请填写接收人（选填，可留空）。",
          "empty_value_policy": "未填写时保留字段及空值，不自动隐藏；用户明确不显示时 visible=false"
        },
        {
          "key": "field_3",
          "label": "日期：",
          "type": "text",
          "required": false,
          "placeholder": "选填，不填就是打印后手写",
          "meaning": "底部签署或编制日期，不是工作开始日期",
          "aliases": [
            "编制日期",
            "签署日期"
          ],
          "question": "请填写日期（选填，可留空）。",
          "empty_value_policy": "未填写时保留字段及空值，不自动隐藏；用户明确不显示时 visible=false"
        }
      ],
      "task_fields": [
        {
          "key": "column_1",
          "label": "序号",
          "type": "text",
          "required": false,
          "date_format": "mm-dd",
          "meaning": "系统按工作顺序生成，无需询问用户",
          "aliases": [],
          "question": null,
          "system_generated": true
        },
        {
          "key": "column_2",
          "label": "工作名称",
          "type": "text",
          "required": true,
          "date_format": "mm-dd",
          "meaning": "该行具体工作或工序名称",
          "aliases": [
            "工作内容",
            "工序名称"
          ],
          "question": "请填写工作名称（必填）。"
        },
        {
          "key": "column_3",
          "label": "开始时间",
          "type": "date",
          "required": true,
          "date_format": "mm-dd",
          "meaning": "该项工作的开始日期",
          "aliases": [
            "开始日期",
            "开工日期"
          ],
          "question": "请填写开始时间（必填）。"
        },
        {
          "key": "column_4",
          "label": "结束时间",
          "type": "date",
          "required": true,
          "date_format": "mm-dd",
          "meaning": "该项工作的结束日期",
          "aliases": [
            "结束日期",
            "完工日期"
          ],
          "question": "请填写结束时间（必填）。"
        },
        {
          "key": "column_5",
          "label": "持续时间",
          "type": "number",
          "required": true,
          "date_format": "yyyy-mm-dd",
          "meaning": "该项工作持续的日数，含首尾",
          "aliases": [
            "工期",
            "持续天数"
          ],
          "question": "请填写持续时间（必填）。"
        }
      ],
      "calculation_rules": {
        "auto_calculate": true,
        "inclusive_days": true,
        "fields": {
          "start_date": "column_3",
          "end_date": "column_4",
          "duration": "column_5"
        }
      },
      "extra_block_codes": [
        "EB_001",
        "EB_008"
      ],
      "extra_fields_not_exported": true
    },
    {
      "display_number": 4,
      "template_id": "TPL_7",
      "name": "蓝绿标准进度计划模板",
      "description": "适合工程项目、任务排期和汇报展示\n最大工作数量为36个",
      "image_url": "https://file.jianpai.shigongzhe.cn/template-case/ai/TPL7.png",
      "image_access_verified": false,
      "schema_revision": "1.0.0",
      "updated_at": "2026-11-13T03:10:07.000Z",
      "min_task_count": 1,
      "database_max_task_count": 100,
      "description_max_task_count": 36,
      "top_fields": [
        {
          "key": "field_1",
          "label": "标题",
          "type": "text",
          "required": true,
          "placeholder": "请输入标题",
          "meaning": "计划图主标题，与项目名称、副标题分别收集",
          "aliases": [
            "计划标题",
            "图上标题"
          ],
          "question": "请填写标题。",
          "source_required": true
        },
        {
          "key": "field_2",
          "label": "施工单位",
          "type": "text",
          "required": true,
          "placeholder": "请输入施工单位名称",
          "meaning": "承担施工的单位名称",
          "aliases": [
            "施工方",
            "施工公司"
          ],
          "question": "请填写施工单位。",
          "source_required": false
        }
      ],
      "footer_fields": [
        {
          "key": "field_1",
          "label": "编制人：",
          "type": "text",
          "required": false,
          "placeholder": "选填，不填就是打印后手写",
          "meaning": "编制本计划的人员",
          "aliases": [
            "编制人员"
          ],
          "question": "请填写编制人（选填，可留空）。",
          "empty_value_policy": "未填写时保留字段及空值，不自动隐藏；用户明确不显示时 visible=false"
        },
        {
          "key": "field_2",
          "label": "接收人：",
          "type": "text",
          "required": false,
          "placeholder": "选填，不填就是打印后手写",
          "meaning": "接收本计划的人员",
          "aliases": [
            "接收人员"
          ],
          "question": "请填写接收人（选填，可留空）。",
          "empty_value_policy": "未填写时保留字段及空值，不自动隐藏；用户明确不显示时 visible=false"
        },
        {
          "key": "field_3",
          "label": "日期：",
          "type": "date",
          "required": false,
          "placeholder": "选填，不填就是打印后手写",
          "meaning": "底部签署或编制日期，不是工作开始日期",
          "aliases": [
            "编制日期",
            "签署日期"
          ],
          "question": "请填写日期（选填，可留空）。",
          "empty_value_policy": "未填写时保留字段及空值，不自动隐藏；用户明确不显示时 visible=false"
        }
      ],
      "task_fields": [
        {
          "key": "column_1",
          "label": "序号",
          "type": "text",
          "required": false,
          "date_format": "yyyy-mm-dd",
          "meaning": "系统按工作顺序生成，无需询问用户",
          "aliases": [],
          "question": null,
          "system_generated": true
        },
        {
          "key": "column_2",
          "label": "工作名称",
          "type": "text",
          "required": true,
          "date_format": "yyyy-mm-dd",
          "meaning": "该行具体工作或工序名称",
          "aliases": [
            "工作内容",
            "工序名称"
          ],
          "question": "请填写工作名称（必填）。"
        },
        {
          "key": "column_3",
          "label": "开始时间",
          "type": "date",
          "required": true,
          "date_format": "mm-dd",
          "meaning": "该项工作的开始日期",
          "aliases": [
            "开始日期",
            "开工日期"
          ],
          "question": "请填写开始时间（必填）。"
        },
        {
          "key": "column_4",
          "label": "结束时间",
          "type": "date",
          "required": true,
          "date_format": "mm-dd",
          "meaning": "该项工作的结束日期",
          "aliases": [
            "结束日期",
            "完工日期"
          ],
          "question": "请填写结束时间（必填）。"
        },
        {
          "key": "column_5",
          "label": "持续时间",
          "type": "number",
          "required": true,
          "date_format": "yyyy-mm-dd",
          "meaning": "该项工作持续的日数，含首尾",
          "aliases": [
            "工期",
            "持续天数"
          ],
          "question": "请填写持续时间（必填）。"
        }
      ],
      "calculation_rules": {
        "auto_calculate": true,
        "inclusive_days": true,
        "fields": {
          "start_date": "column_3",
          "end_date": "column_4",
          "duration": "column_5"
        }
      },
      "extra_block_codes": [
        "EB_001",
        "EB_007"
      ],
      "extra_fields_not_exported": true
    },
    {
      "display_number": 5,
      "template_id": "TPL_6",
      "name": "商务标准进度计划模板",
      "description": "蓝白商务版式，适合正式进度管理输出\n适合最大工作数量为33个",
      "image_url": "https://file.jianpai.shigongzhe.cn/template-case/ai/TPL6.png",
      "image_access_verified": false,
      "schema_revision": "1.0.0",
      "updated_at": "2026-11-13T03:10:25.000Z",
      "min_task_count": 1,
      "database_max_task_count": 100,
      "description_max_task_count": 33,
      "top_fields": [
        {
          "key": "field_1",
          "label": "标题",
          "type": "text",
          "required": true,
          "placeholder": "请输入顶部标题",
          "meaning": "计划图主标题，与项目名称、副标题分别收集",
          "aliases": [
            "计划标题",
            "图上标题"
          ],
          "question": "请填写标题。",
          "source_required": true
        },
        {
          "key": "field_2",
          "label": "副标题",
          "type": "text",
          "required": true,
          "placeholder": "副标题、标题下方字段",
          "meaning": "主标题下方的补充文字，不自动等同于项目名称",
          "aliases": [
            "标题下方文字"
          ],
          "question": "请填写副标题。",
          "source_required": true
        }
      ],
      "footer_fields": [
        {
          "key": "field_1",
          "label": "编制人：",
          "type": "text",
          "required": false,
          "placeholder": "选填，不填就是打印后手写",
          "meaning": "编制本计划的人员",
          "aliases": [
            "编制人员"
          ],
          "question": "请填写编制人（选填，可留空）。",
          "empty_value_policy": "未填写时保留字段及空值，不自动隐藏；用户明确不显示时 visible=false"
        },
        {
          "key": "field_2",
          "label": "审批人：",
          "type": "text",
          "required": false,
          "placeholder": "选填，不填就是打印后手写",
          "meaning": "审批本计划的人员",
          "aliases": [
            "审批人员"
          ],
          "question": "请填写审批人（选填，可留空）。",
          "empty_value_policy": "未填写时保留字段及空值，不自动隐藏；用户明确不显示时 visible=false"
        },
        {
          "key": "field_3",
          "label": "接收人：",
          "type": "text",
          "required": false,
          "placeholder": "选填，不填就是打印后手写",
          "meaning": "接收本计划的人员",
          "aliases": [
            "接收人员"
          ],
          "question": "请填写接收人（选填，可留空）。",
          "empty_value_policy": "未填写时保留字段及空值，不自动隐藏；用户明确不显示时 visible=false"
        }
      ],
      "task_fields": [
        {
          "key": "column_1",
          "label": "序号",
          "type": "text",
          "required": false,
          "date_format": "yyyy-mm-dd",
          "meaning": "系统按工作顺序生成，无需询问用户",
          "aliases": [],
          "question": null,
          "system_generated": true
        },
        {
          "key": "column_2",
          "label": "工作名称",
          "type": "text",
          "required": true,
          "date_format": "yyyy-mm-dd",
          "meaning": "该行具体工作或工序名称",
          "aliases": [
            "工作内容",
            "工序名称"
          ],
          "question": "请填写工作名称（必填）。"
        },
        {
          "key": "column_3",
          "label": "开始时间",
          "type": "date",
          "required": true,
          "date_format": "mm-dd",
          "meaning": "该项工作的开始日期",
          "aliases": [
            "开始日期",
            "开工日期"
          ],
          "question": "请填写开始时间（必填）。"
        },
        {
          "key": "column_4",
          "label": "结束时间",
          "type": "date",
          "required": true,
          "date_format": "mm-dd",
          "meaning": "该项工作的结束日期",
          "aliases": [
            "结束日期",
            "完工日期"
          ],
          "question": "请填写结束时间（必填）。"
        },
        {
          "key": "column_5",
          "label": "持续时间",
          "type": "number",
          "required": true,
          "date_format": "yyyy-mm-dd",
          "meaning": "该项工作持续的日数，含首尾",
          "aliases": [
            "工期",
            "持续天数"
          ],
          "question": "请填写持续时间（必填）。"
        }
      ],
      "calculation_rules": {
        "auto_calculate": true,
        "inclusive_days": true,
        "fields": {
          "start_date": "column_3",
          "end_date": "column_4",
          "duration": "column_5"
        }
      },
      "extra_block_codes": [
        "EB_001",
        "EB_006"
      ],
      "extra_fields_not_exported": true
    },
    {
      "display_number": 6,
      "template_id": "TPL_5",
      "name": "通用商务进度计划模板",
      "description": "通用性强，适配多类项目进度管理场景\n适合最大工作数量为20个",
      "image_url": "https://file.jianpai.shigongzhe.cn/template-case/ai/TPL5.png",
      "image_access_verified": false,
      "schema_revision": "1.0.0",
      "updated_at": "2026-11-13T03:10:50.000Z",
      "min_task_count": 1,
      "database_max_task_count": 100,
      "description_max_task_count": 20,
      "top_fields": [
        {
          "key": "field_1",
          "label": "标题",
          "type": "text",
          "required": true,
          "placeholder": "请输入标题",
          "meaning": "计划图主标题，与项目名称、副标题分别收集",
          "aliases": [
            "计划标题",
            "图上标题"
          ],
          "question": "请填写标题。",
          "source_required": true
        },
        {
          "key": "field_2",
          "label": "副标题",
          "type": "text",
          "required": true,
          "placeholder": "请输入副标题",
          "meaning": "主标题下方的补充文字，不自动等同于项目名称",
          "aliases": [
            "标题下方文字"
          ],
          "question": "请填写副标题。",
          "source_required": false
        }
      ],
      "footer_fields": [
        {
          "key": "field_1",
          "label": "编制人：",
          "type": "text",
          "required": false,
          "placeholder": "不填为空可后期手写",
          "meaning": "编制本计划的人员",
          "aliases": [
            "编制人员"
          ],
          "question": "请填写编制人（选填，可留空）。",
          "empty_value_policy": "未填写时保留字段及空值，不自动隐藏；用户明确不显示时 visible=false"
        },
        {
          "key": "field_2",
          "label": "接收人：",
          "type": "text",
          "required": false,
          "placeholder": "不填为空可后期手写",
          "meaning": "接收本计划的人员",
          "aliases": [
            "接收人员"
          ],
          "question": "请填写接收人（选填，可留空）。",
          "empty_value_policy": "未填写时保留字段及空值，不自动隐藏；用户明确不显示时 visible=false"
        },
        {
          "key": "field_3",
          "label": "日期：",
          "type": "date",
          "required": false,
          "placeholder": "不填为空可后期手写",
          "meaning": "底部签署或编制日期，不是工作开始日期",
          "aliases": [
            "编制日期",
            "签署日期"
          ],
          "question": "请填写日期（选填，可留空）。",
          "empty_value_policy": "未填写时保留字段及空值，不自动隐藏；用户明确不显示时 visible=false"
        }
      ],
      "task_fields": [
        {
          "key": "column_1",
          "label": "序号",
          "type": "text",
          "required": false,
          "date_format": "yyyy-mm-dd",
          "meaning": "系统按工作顺序生成，无需询问用户",
          "aliases": [],
          "question": null,
          "system_generated": true
        },
        {
          "key": "column_2",
          "label": "工作名称",
          "type": "text",
          "required": true,
          "date_format": "yyyy-mm-dd",
          "meaning": "该行具体工作或工序名称",
          "aliases": [
            "工作内容",
            "工序名称"
          ],
          "question": "请填写工作名称（必填）。"
        },
        {
          "key": "column_3",
          "label": "开始时间",
          "type": "date",
          "required": true,
          "date_format": "mm-dd",
          "meaning": "该项工作的开始日期",
          "aliases": [
            "开始日期",
            "开工日期"
          ],
          "question": "请填写开始时间（必填）。"
        },
        {
          "key": "column_4",
          "label": "结束时间",
          "type": "date",
          "required": true,
          "date_format": "mm-dd",
          "meaning": "该项工作的结束日期",
          "aliases": [
            "结束日期",
            "完工日期"
          ],
          "question": "请填写结束时间（必填）。"
        },
        {
          "key": "column_5",
          "label": "持续时间",
          "type": "number",
          "required": true,
          "date_format": "yyyy-mm-dd",
          "meaning": "该项工作持续的日数，含首尾",
          "aliases": [
            "工期",
            "持续天数"
          ],
          "question": "请填写持续时间（必填）。"
        }
      ],
      "calculation_rules": {
        "auto_calculate": true,
        "inclusive_days": true,
        "fields": {
          "start_date": "column_3",
          "end_date": "column_4",
          "duration": "column_5"
        }
      },
      "extra_block_codes": [
        "EB_001",
        "EB_005"
      ],
      "extra_fields_not_exported": true
    },
    {
      "display_number": 7,
      "template_id": "TPL_4",
      "name": "简约标准进度计划模板",
      "description": "简洁留白，适合打印、汇报和日常管理\n适合最大工作数量为23个",
      "image_url": "https://file.jianpai.shigongzhe.cn/template-case/ai/TPL4.png",
      "image_access_verified": false,
      "schema_revision": "1.0.0",
      "updated_at": "2026-11-13T02:51:32.000Z",
      "min_task_count": 1,
      "database_max_task_count": 100,
      "description_max_task_count": 23,
      "top_fields": [
        {
          "key": "field_1",
          "label": "标题",
          "type": "text",
          "required": true,
          "placeholder": "请输入标题",
          "meaning": "计划图主标题，与项目名称、副标题分别收集",
          "aliases": [
            "计划标题",
            "图上标题"
          ],
          "question": "请填写标题。",
          "source_required": false
        },
        {
          "key": "field_2",
          "label": "项目名称：",
          "type": "text",
          "required": true,
          "placeholder": "请输入项目名称",
          "meaning": "计划所属工程或项目名称",
          "aliases": [
            "工程名称",
            "项目名"
          ],
          "question": "请填写项目名称。",
          "source_required": false
        }
      ],
      "footer_fields": [
        {
          "key": "field_1",
          "label": "编制人：",
          "type": "text",
          "required": false,
          "placeholder": "可不填",
          "meaning": "编制本计划的人员",
          "aliases": [
            "编制人员"
          ],
          "question": "请填写编制人（选填，可留空）。",
          "empty_value_policy": "未填写时保留字段及空值，不自动隐藏；用户明确不显示时 visible=false"
        },
        {
          "key": "field_2",
          "label": "接收人：",
          "type": "text",
          "required": false,
          "placeholder": "可不填",
          "meaning": "接收本计划的人员",
          "aliases": [
            "接收人员"
          ],
          "question": "请填写接收人（选填，可留空）。",
          "empty_value_policy": "未填写时保留字段及空值，不自动隐藏；用户明确不显示时 visible=false"
        },
        {
          "key": "field_3",
          "label": "日期：",
          "type": "date",
          "required": false,
          "placeholder": "可不填",
          "meaning": "底部签署或编制日期，不是工作开始日期",
          "aliases": [
            "编制日期",
            "签署日期"
          ],
          "question": "请填写日期（选填，可留空）。",
          "empty_value_policy": "未填写时保留字段及空值，不自动隐藏；用户明确不显示时 visible=false"
        }
      ],
      "task_fields": [
        {
          "key": "column_1",
          "label": "序号",
          "type": "text",
          "required": false,
          "date_format": "yyyy-mm-dd",
          "meaning": "系统按工作顺序生成，无需询问用户",
          "aliases": [],
          "question": null,
          "system_generated": true
        },
        {
          "key": "column_2",
          "label": "工作名称",
          "type": "text",
          "required": false,
          "date_format": "yyyy-mm-dd",
          "meaning": "该行具体工作或工序名称",
          "aliases": [
            "工作内容",
            "工序名称"
          ],
          "question": "请填写工作名称（选填，可留空）。"
        },
        {
          "key": "column_3",
          "label": "开始时间",
          "type": "date",
          "required": true,
          "date_format": "mm-dd",
          "meaning": "该项工作的开始日期",
          "aliases": [
            "开始日期",
            "开工日期"
          ],
          "question": "请填写开始时间（必填）。"
        },
        {
          "key": "column_4",
          "label": "结束时间",
          "type": "date",
          "required": true,
          "date_format": "mm-dd",
          "meaning": "该项工作的结束日期",
          "aliases": [
            "结束日期",
            "完工日期"
          ],
          "question": "请填写结束时间（必填）。"
        },
        {
          "key": "column_5",
          "label": "持续时间",
          "type": "number",
          "required": true,
          "date_format": "yyyy-mm-dd",
          "meaning": "该项工作持续的日数，含首尾",
          "aliases": [
            "工期",
            "持续天数"
          ],
          "question": "请填写持续时间（必填）。"
        }
      ],
      "calculation_rules": {
        "auto_calculate": true,
        "inclusive_days": true,
        "fields": {
          "start_date": "column_3",
          "end_date": "column_4",
          "duration": "column_5"
        }
      },
      "extra_block_codes": [
        "EB_001",
        "EB_004"
      ],
      "extra_fields_not_exported": true
    },
    {
      "display_number": 8,
      "template_id": "TPL_3",
      "name": "橙色背景标准进度计划模板",
      "description": "暖橙商务配色，版式规整清晰，适合工程施工、装修安装、项目实施等常规进度计划场景。\n适合最大工作数量为36个",
      "image_url": "https://file.jianpai.shigongzhe.cn/template-case/ai/TPL3.png",
      "image_access_verified": false,
      "schema_revision": "1.0.0",
      "updated_at": "2026-11-19T19:49:33.000Z",
      "min_task_count": 1,
      "database_max_task_count": 100,
      "description_max_task_count": 36,
      "top_fields": [
        {
          "key": "field_1",
          "label": "标题",
          "type": "text",
          "required": true,
          "placeholder": "请输入顶部标题",
          "meaning": "计划图主标题，与项目名称、副标题分别收集",
          "aliases": [
            "计划标题",
            "图上标题"
          ],
          "question": "请填写标题。",
          "source_required": false
        },
        {
          "key": "field_2",
          "label": "副标题",
          "type": "text",
          "required": true,
          "placeholder": "请输入副标题可以是公司名或项目名",
          "meaning": "主标题下方的补充文字，不自动等同于项目名称",
          "aliases": [
            "标题下方文字"
          ],
          "question": "请填写副标题。",
          "source_required": false
        }
      ],
      "footer_fields": [
        {
          "key": "field_1",
          "label": "编制人：",
          "type": "text",
          "required": false,
          "placeholder": "可为空，后期手写",
          "meaning": "编制本计划的人员",
          "aliases": [
            "编制人员"
          ],
          "question": "请填写编制人（选填，可留空）。",
          "empty_value_policy": "未填写时保留字段及空值，不自动隐藏；用户明确不显示时 visible=false"
        },
        {
          "key": "field_2",
          "label": "接收人：",
          "type": "text",
          "required": false,
          "placeholder": "可为空，后期手写",
          "meaning": "接收本计划的人员",
          "aliases": [
            "接收人员"
          ],
          "question": "请填写接收人（选填，可留空）。",
          "empty_value_policy": "未填写时保留字段及空值，不自动隐藏；用户明确不显示时 visible=false"
        },
        {
          "key": "field_3",
          "label": "日期：",
          "type": "date",
          "required": false,
          "placeholder": "可为空，后期手写",
          "meaning": "底部签署或编制日期，不是工作开始日期",
          "aliases": [
            "编制日期",
            "签署日期"
          ],
          "question": "请填写日期（选填，可留空）。",
          "empty_value_policy": "未填写时保留字段及空值，不自动隐藏；用户明确不显示时 visible=false"
        }
      ],
      "task_fields": [
        {
          "key": "column_1",
          "label": "序号",
          "type": "text",
          "required": false,
          "date_format": "yyyy-mm-dd",
          "meaning": "系统按工作顺序生成，无需询问用户",
          "aliases": [],
          "question": null,
          "system_generated": true
        },
        {
          "key": "column_2",
          "label": "工作名称",
          "type": "text",
          "required": true,
          "date_format": "yyyy-mm-dd",
          "meaning": "该行具体工作或工序名称",
          "aliases": [
            "工作内容",
            "工序名称"
          ],
          "question": "请填写工作名称（必填）。"
        },
        {
          "key": "column_3",
          "label": "开始时间",
          "type": "date",
          "required": true,
          "date_format": "mm-dd",
          "meaning": "该项工作的开始日期",
          "aliases": [
            "开始日期",
            "开工日期"
          ],
          "question": "请填写开始时间（必填）。"
        },
        {
          "key": "column_4",
          "label": "结束时间",
          "type": "date",
          "required": true,
          "date_format": "mm-dd",
          "meaning": "该项工作的结束日期",
          "aliases": [
            "结束日期",
            "完工日期"
          ],
          "question": "请填写结束时间（必填）。"
        },
        {
          "key": "column_5",
          "label": "持续时间",
          "type": "number",
          "required": true,
          "date_format": "yyyy-mm-dd",
          "meaning": "该项工作持续的日数，含首尾",
          "aliases": [
            "工期",
            "持续天数"
          ],
          "question": "请填写持续时间（必填）。"
        }
      ],
      "calculation_rules": {
        "auto_calculate": true,
        "inclusive_days": true,
        "fields": {
          "start_date": "column_3",
          "end_date": "column_4",
          "duration": "column_5"
        }
      },
      "extra_block_codes": [
        "EB_001",
        "EB_002",
        "EB_003"
      ],
      "extra_fields_not_exported": true
    },
    {
      "display_number": 9,
      "template_id": "TPL_1",
      "name": "经典标准进度计划模板",
      "description": "经典横道图结构，适合大多数施工项目\n适合最大工作数量为39个",
      "image_url": "https://file.jianpai.shigongzhe.cn/template-case/ai/TPL1.png",
      "image_access_verified": false,
      "schema_revision": "1.0.0",
      "updated_at": "2026-11-13T03:11:26.000Z",
      "min_task_count": 1,
      "database_max_task_count": 100,
      "description_max_task_count": 39,
      "top_fields": [
        {
          "key": "field_1",
          "label": "标题",
          "type": "text",
          "required": true,
          "placeholder": "请输入标题",
          "meaning": "计划图主标题，与项目名称、副标题分别收集",
          "aliases": [
            "计划标题",
            "图上标题"
          ],
          "question": "请填写标题。",
          "source_required": false
        },
        {
          "key": "field_2",
          "label": "副标题",
          "type": "text",
          "required": true,
          "placeholder": "请输入副标题",
          "meaning": "主标题下方的补充文字，不自动等同于项目名称",
          "aliases": [
            "标题下方文字"
          ],
          "question": "请填写副标题。",
          "source_required": false
        }
      ],
      "footer_fields": [
        {
          "key": "field_1",
          "label": "编制人：",
          "type": "text",
          "required": false,
          "placeholder": "",
          "meaning": "编制本计划的人员",
          "aliases": [
            "编制人员"
          ],
          "question": "请填写编制人（选填，可留空）。",
          "empty_value_policy": "未填写时保留字段及空值，不自动隐藏；用户明确不显示时 visible=false"
        },
        {
          "key": "field_2",
          "label": "日期：",
          "type": "text",
          "required": false,
          "placeholder": "",
          "meaning": "底部签署或编制日期，不是工作开始日期",
          "aliases": [
            "编制日期",
            "签署日期"
          ],
          "question": "请填写日期（选填，可留空）。",
          "empty_value_policy": "未填写时保留字段及空值，不自动隐藏；用户明确不显示时 visible=false"
        }
      ],
      "task_fields": [
        {
          "key": "column_1",
          "label": "序号",
          "type": "text",
          "required": false,
          "date_format": "yyyy-mm-dd",
          "meaning": "系统按工作顺序生成，无需询问用户",
          "aliases": [],
          "question": null,
          "system_generated": true
        },
        {
          "key": "column_2",
          "label": "工作名称",
          "type": "text",
          "required": true,
          "date_format": "yyyy-mm-dd",
          "meaning": "该行具体工作或工序名称",
          "aliases": [
            "工作内容",
            "工序名称"
          ],
          "question": "请填写工作名称（必填）。"
        },
        {
          "key": "column_3",
          "label": "开始时间",
          "type": "date",
          "required": true,
          "date_format": "mm-dd",
          "meaning": "该项工作的开始日期",
          "aliases": [
            "开始日期",
            "开工日期"
          ],
          "question": "请填写开始时间（必填）。"
        },
        {
          "key": "column_4",
          "label": "结束时间",
          "type": "date",
          "required": true,
          "date_format": "mm-dd",
          "meaning": "该项工作的结束日期",
          "aliases": [
            "结束日期",
            "完工日期"
          ],
          "question": "请填写结束时间（必填）。"
        },
        {
          "key": "column_5",
          "label": "持续时间",
          "type": "number",
          "required": false,
          "date_format": "yyyy-mm-dd",
          "meaning": "该项工作持续的日数，含首尾",
          "aliases": [
            "工期",
            "持续天数"
          ],
          "question": "请填写持续时间（选填，可留空）。"
        }
      ],
      "calculation_rules": {
        "auto_calculate": true,
        "inclusive_days": true,
        "fields": {
          "start_date": "column_3",
          "end_date": "column_4",
          "duration": "column_5"
        }
      },
      "extra_block_codes": [
        "EB_001",
        "EB_002"
      ],
      "extra_fields_not_exported": true
    }
  ]
}
```

## 七、提交给 MCP 的业务数据示例

下面使用真实模板TPL_8的字段，值仅作示例；实际调用submit_plan_render时必须使用用户所选模板和已确认数据，以工具inputSchema校验。

```json
{
  "schema_version": 1,
  "template_id": "TPL_8",
  "plan_name": "幸福家园施工进度计划",
  "config_json": {
    "top_info": {
      "field_1": "幸福家园施工进度计划",
      "field_2": "幸福家园",
      "field_3": "宏达建设"
    },
    "footer_info": {
      "field_1": {
        "visible": true,
        "value": "张工"
      },
      "field_2": {
        "visible": true,
        "value": "李工"
      },
      "field_3": {
        "visible": true,
        "value": "2026-12-12"
      }
    },
    "tasks": [
      {
        "column_2": "基础施工",
        "column_3": "2026-12-12",
        "column_4": "2026-12-14",
        "column_5": "3"
      }
    ]
  }
}
```

- top_info 和 tasks 的字段值使用字符串，footer_info 使用 visible/value。只传该模板存在的 key，空的选填值用空字符串表示，不猜测用户内容。
- 不传完整目录、字段说明、图片地址、附加块引用、聊天记录、用户 ID、数据库路径、画布坐标或自行生成的渲染快照。
- 不同模板必须按各自字段构造，不能把 TPL_8 示例原样用于 TPL_7 或其他模板。
- 后端必须验证模板仍启用、字段匹配、必填项、日期、实际容量和附加输入要求；Markdown 是收集依据，不代替服务器校验。
- 工具名为submit_plan_render、get_render_status、get_render_files；只有当前客户端实际连接并显示工具后才调用。

## 八、服务器渲染与交付

每次新建渲染任务前必须先执行第五节的渲染次数检查，超限时立即停止本次提交。

仅在实际工具调用成功后报告状态和文件；不能生成虚构任务编号或下载地址。

提交成功后使用任务编号查询，不反复创建任务。相同提交的重试应复用服务支持的幂等标识；响应超时先查原任务，不默认失败重提。遵守服务器查询间隔、限流和重试时间。没有后台持续执行能力时不承诺稍后主动通知。

服务器保持现有共享渲染队列，由服务端和本地端按原机制领取，不改变调度和并发规则。

获得四种文件的真实成功结果后，最终回复只使用以下交付格式：一句完成提示、四行文件和一句有效期。每种文件一行，名称后面紧跟“预览”和“下载”两个 Markdown 文字链接，不输出裸地址，不主动生成卡片、附件或内嵌图片。四种名称统一使用用户确认的计划名称：

```text
您的**进度计划已经生成完成**，请点击下方下载。

- 计划名称－彩色 PNG：[预览](该格式实际预览地址)｜[下载](该格式实际下载地址)
- 计划名称－黑白 PNG：[预览](该格式实际预览地址)｜[下载](该格式实际下载地址)
- 计划名称－彩色 PDF：[预览](该格式实际预览地址)｜[下载](该格式实际下载地址)
- 计划名称－黑白 PDF：[预览](该格式实际预览地址)｜[下载](该格式实际下载地址)

文件有效期至：**YYYY-MM-DD HH:mm**
```

上面仅说明排版；实际回复不要使用代码块，必须替换为真实计划名称和当前格式的真实地址。若工具返回 preview_url / download_url，分别使用；当前 get_render_files 每种格式只返回 url 时，两处均使用该格式的同一个真实 url，不伪造新地址、不私自追加签名参数。此时“预览”表示打开文件，“下载”入口也打开同一文件，可通过浏览器或客户端保存，不承诺强制下载或不同的按钮行为。未来增加独立下载地址后再分别绑定。

**正式交付无附件例外。** 首次取件与链接过期后重新取件均只使用工具返回的链接和有效期信息。不得主动打开、下载、保存、旋转、转换或重新上传正式文件，不调用附件或图片展示工具。即使客户端支持附件，也不得发送。

发送前核对：仅保留上述六行非空内容，四种格式按示例顺序排列，每行各有一个可点击的“预览”和“下载”文字链接。不得添加模板、工作数量、工期、保存位置、操作说明、建议或追问。

成功交付时不展示任务编号、凭证、queued/generated状态、查询次数、接口名称、字段key、模板编号或技术核对说明；不追加“流程已跑通”“如需视觉核对”等段落。任务凭证在内部保留，用户明确索要回执时再单独提供。

有效期显示规则：

- 所有时间转换为 Asia/Shanghai（UTC+08:00），显示 YYYY-MM-DD HH:mm，不附“北京时间”、UTC 或时区说明。
- “文件有效期至”按本次实际文件下载链接的到期时间显示，四个链接不同则取最早到期时间。
- 优先使用文件级明确到期时间；没有时可读取真实COS签名URL中 q-sign-time 的结束Unix时间（URL解码后分号后数值）。不得修改签名URL。
- 若只有 expire_seconds，使用实际取件请求发出时间加该秒数保守计算；没有可靠的请求时间或签名到期时间时不能编造具体时刻，应先核实。
- get_render_files 顶层 expires_at 是任务保留期限，不是短期下载链接期限，不得将7天的任务有效期写成链接可使用7天。过期后可用原任务凭证重新取链接，这个恢复逻辑在内部执行，不在正常交付中解释。

部分成功或失败时如实说明，不使用“已经生成完成”冒充四种全部成功。即使客户端自动渲染卡片，也必须输出完整的四行文字链接，不得用卡片替代。链接指向对应正式文件，不用其他格式或缩略图冒充。

链接有效期按服务器返回值说明，过期优先重新取链接。不声称文件已保存到用户手机、已发送微信好友或已存入“我的计划”，除非操作实际成功。

## 九、发布说明

本地编辑不等于线上已经更新。

当前图片为配置域名下的非签名地址；需由部署方确认匿名访问正常。若出现 403 或图片不可读，不能通过去掉签名解决私有权限问题，应提供稳定的公开案例图出口。不要把短期签名写死进指南。

MCP代码已经实现但是否可用以服务器实际部署和连接结果为准。模板变化后重新导出更新本文，并核对附加块输入及容量配置差异。
