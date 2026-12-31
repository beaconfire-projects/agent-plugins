# marketing-system

连接 Beaconfireinc MCP 网关（服务名 `beaconfire`，`https://api-mcp-gateway.beaconfireinc.com/mcp`），并提供 `marketing` 和 `staffing` Skills，用来对 Staffing（Meta Data Center 招聘流程）的数据做受控修改。网关按原工具名同时提供 Marketing System 和 Data Warehouse（只读）的工具：`marketing` Skill 里人员、岗位、公司、on-call 排班等查询用 Data Warehouse 的只读工具（候选人、Submission、面试、Offer 用 `marketing_*`），另有 `interview-question-search`（检索面试题）和 `candidate-matching`（按 JD 推荐候选人）两个只读 Skills；所有修改仍走 `marketing_*` 等写工具。目前只有生产环境（没有 dev 环境），所以只提供正式版插件 `marketing-system`。

## 安装

```text
/plugin marketplace add https://github.com/beaconfire-projects/agent-plugins
/plugin install marketing-system@beaconfireinc
```

首次使用时按提示完成 Authsome 登录。每个工具需要一个权限码 `dw.<resource>::<action>`（由 Authsome 按角色授予），**看不到工具即无权限**；数据范围（AM 只看自己 Vendor 的数据，am-manager 看自己及下属）和字段可见性也由 Authsome 决定。权限改了需要重新登录、MCP 断开重连才生效。

## 工具名与版本

v0.64.2：重新改为只连接 MCP 网关 `beaconfire`。更新插件后需要重新登录。

v0.63.0：新增给 Candidate 分配、批量分配、去掉 Trainer 的流程,以及按 Trainer 筛选;培训后进度恢复为和 Candidate 同一套可见范围(DM 能看自己的学员,TA 只看基本信息 `basic_only`);DM 不能改营销状态。MCP 已在 prod,更新插件即可。

v0.62.0：MCP 连接改为单一网关 `beaconfire`(`https://api-mcp-gateway.beaconfireinc.com/mcp`),取代原来的 `marketing-system`、`data-warehouse` 两个服务,只需登录一次;工具名不变,网关不加前缀,`customer_*` 全部来自 Marketing。各 Skill 不再用 `dw:<名字>` 写法,直接写工具名。更新插件后需要重新登录。

v0.61.0：培训后进度改用单独的权限 `marketing.candidate_progress`;名单只含 Bench 且营销状态到 In Marketing;主 Trainer 或任务负责人看自己的学员(组长含组员),能看到的人列相同,取消 `basic_only`。需要先发 Marketing 后端,再更新插件。

v0.60.0：`candidate-progress` 的可见范围改为和候选人相同：负责 DM 和主 Trainer 在 In Marketing 之后也能看；TA 只能看指派给自己的学员的基本信息（`basic_only`），没有联系方式和简历。需要先发 Marketing 后端，再更新插件。

v0.59.0：Candidate 备注改为 Comment：`marketing_list/add/update/delete_candidate_comment(s)` 取代 `marketing_*_candidate_note(s)`,DW 的 `list_candidate_notes` 已删除。Comment 分 AM / DM / Trainer / Staffing Recruiter 四类,各自授权;只有作者能改能删;以前的备注是只读的 Legacy Notes。需要先发 Marketing 后端,再更新插件。

v0.58.0：投递、面试、Offer 的查询全部改走 Marketing(`marketing_list_submissions`、`marketing_list_interviews`、`marketing_list_offers` 和对应的详情、选项工具),不再用 DW 的同名旧工具;权限范围按新规则(AM 看自己 Vendor 的,DM 看分配给自己的学员的,Trainer 只看面试)。需要先发 Marketing 后端,再更新插件,在关闭 DW 旧入口之前完成。

v0.57.0：Candidate 的查询全部改走 Marketing(`marketing_search_candidates`、`marketing_get_candidate_detail`、`marketing_list_candidate_options`、`marketing_get_history`),不再用 DW 的 `search_candidates`、`get_candidate` 等旧工具;从 Bench 添加改用 `marketing_add_candidate_from_bench`;负责人改为 DM,工具名 `_am` 改为 `_dm`;按 `creatable_types` / `can_add_from_bench` 只提供用户能用的添加方式。备注、简历、附件、表单不变。需要先发 Marketing 后端(legacy 模式即可),再更新插件,在关闭 DW 旧入口之前完成。

v0.56.1：`candidate-progress` 指定 TA / 主 Trainer 只限 Trainer Manager 和 Admin;需要先发 Marketing 后端,再更新插件。

v0.56.0：去掉 `marketing_reopen_progress_task`,任务状态全部自动(轮次 → On going,最终结果 → Completed),已完成的任务直接改结果;需要先发 Marketing 后端,再更新插件。

v0.55.1：`candidate-progress` 已完成的任务也可以新增、修改、删除轮次(状态保持 Completed);需要先发 Marketing 后端,再更新插件。

v0.55.0：`candidate-progress` 的列表、批次下拉全部改走 Marketing 工具 `marketing_list_candidate_progress`、`marketing_list_progress_batches`,不再直接调 Data Warehouse;除"只有被分配的人才能改自己的任务"外暂不限制权限(需要先发 Marketing 后端,再更新插件)。

v0.54.0：`candidate-progress` 新增 `marketing_delete_progress_round`(删除误录的一轮,后面的轮次序号前移,一轮不剩的任务回到 Not yet;需要先发 Marketing 后端,再更新插件;删除前要预览并得到明确确认)。
v0.53.0：新增 `candidate-progress` Skill(培训后进度):读用 DW 的 `list_candidate_progress` 和 `marketing_get_candidate_progress`,写用 `marketing_add_progress_round`、`marketing_update_progress_round`、`marketing_set_progress_overall`、`marketing_reopen_progress_task`、`marketing_set_progress_assignee`(仅 Trainer Manager / Admin)、`marketing_replace_additional_stacks`(负责人名单读 DW 的 `list_assignable_ams(role_code=ta)` / `list_assignable_trainers`),权限码只用 `dw.candidate::read` / `::edit`。后端(DW、Marketing、drill)未发布前不要发布本版本。
v0.52.0：新增 Candidate「提供给 Trainer 的原始简历」链接(配套后端先发、再更新插件):`marketing_list_trainer_resume_links`、`marketing_add_trainer_resume_link`、`marketing_remove_trainer_resume_link`,只接受 drive.google.com / docs.google.com 的 https 链接,每人最多 10 条;读 `dw.candidate::read`,增删 `dw.candidate::edit`;`marketing` Skill 新增参考页 `candidate-trainer-resume-links.md`。

v0.51.0：Submission Resume 不再绑定 Position(配套后端先发、再更新插件):`marketing_create_candidate_resume_upload` 的 `kind="submission"` 改为填 `vendor_name`(必填)、`client_name`、`tech_stack`(各最多 40 字符),`position_code` 不再接受(422 `position_code_removed`),上传后文件自动改名为 `姓名_Vendor_Client_TechStack_Resume`;不再有“当前 Submission Resume”,全部保留;`marketing_check_submission` 返回 `submission_resumes` 列表,`marketing_create_submission` 必填 `submission_resume_id`(由 creator 选一份,同一份可用于多条 Submission,仍各自冻结副本);`marketing_get_candidate_resume_status` 去掉 `position_code`。工具数量不变。更新了 `consultant-form-resume.md`、`submission.md`、`create-orchestration.md`、`tool-boundary.md`。

v0.50.0：配套后端把简历分成 Base Resume 和 Submission Resume(先发后端、再更新插件;DW 迁移 0019 要先于后端上线)。`marketing_create_candidate_resume_upload` / `marketing_get_candidate_resume_status` 新增可选参数 `kind`(`base` 默认 / `submission`)和 `position_code`;`marketing_create_submission` 在该 Candidate 没有这个 Position 的 Submission Resume 时返回 `submission_resume_required`,所以创建顺序是:`marketing_check_submission` → 没有就上传 Submission Resume(创建上传、PUT 到 S3、完成上传)→ 创建 Submission;每条 Submission 冻结自己的 Submitted Resume,之后重新上传不会改变它。工具数量不变。更新了 `consultant-form-resume.md`、`submission.md`、`create-orchestration.md`、`tool-boundary.md`。

v0.49.0：配套后端的 Authsome 权限三层接入(先发后端、再更新插件;后端未发布前不要发布本版本)。**所有工具改为按权限码 `dw.<resource>::<action>` 门禁**,没有码的工具不在工具列表里(DW 的 Slot 工具改用 `dw.slot::read`,`read_all` 类权限码取消);**行级按 Authsome 数据范围**:AM 只能看和改自己 Vendor 名下的数据,am-manager 为自己及下属(Authsome 组织架构),范围 All 的人看全部,DW 的读工具也按同一范围过滤(原来 DW 看整张表);**字段级**由字段权限决定,看不到的字段不返回,写入受保护字段报 `denied_fields`(取代 HR / AA 的 Offer 字段白名单)。各 skill 参考文档里"Admin / Manager / Trainer 才能…"的说法全部改成"需要权限码 X,看不到工具即无权限",权限码清单见 `marketing/references/tool-boundary.md`、`customer/references/tool-boundary.md`;工具和标签都没有变化。
v0.48.0：版本升级,内容含 v0.47.0 的培训师日历查询和 v0.46.0(`data-warehouse` MCP 并入本插件)。
v0.48.1：培训师日历只开放给 Admin、Trainer、AM Manager,查询结果新增事件说明、地点和事件类型。

v0.46.0：**`data-warehouse` 并回本插件**:`.mcp.json` 增加 `data-warehouse` MCP 服务,`marketing` Skill 的查询(找编号、列表、搜索、值班)统一改用 DW 的只读工具(参考页在 `references/query/`),需要 `version` 的读和写之后的回读仍用 `marketing_*`;新增 `interview-question-search`、`candidate-matching` 两个只读 Skills(独立的 `data-warehouse` 插件已删除,不需要再单独安装)。

v0.44.0：**只读查询工具迁到 Data Warehouse MCP 服务（只读，工具名去掉 `marketing_` 前缀）**，本服务不再提供这 12 个工具：`marketing_search_candidates`、`marketing_list_people`、`marketing_list_positions`、`marketing_list_vendors`、`marketing_list_companies`、`marketing_list_offers`、`marketing_list_submissions`、`marketing_list_interviews`、`marketing_search_interview_questions`、`marketing_get_question_frequency`、`marketing_get_interview_document`、`marketing_match_candidates`；`candidate-matching` Skill 随之移到 `data-warehouse` 插件。所有写操作、以及要读 `version` / 历史 / 写入选项的读取（`marketing_get_candidate_detail`、`marketing_get_person`、`marketing_get_position`、`marketing_get_company`、`marketing_get_offer`、`marketing_get_interview`、`marketing_get_workspace_submission`、各 `*_options`、`marketing_list_vendor_ams`、`marketing_list_on_call_schedule`、`marketing_list_candidate_notes` 等）仍留在本服务。Skill 里写成 `dw:<名字>` 的是 `data-warehouse` 插件的工具：用它找编号、列表、搜索，数据是复制来的（可能落后一分钟左右）、没有按用户的可见范围限制，**不要用它读 `version`**。注意能力变化：`dw:search_candidates` 没有 `current_status`（按面试进度）和 `lead` 两个筛选，原来用它们找人的流程要改成 `marketing_get_candidate` 带 `position_code` 逐个读、统计走 `insights_*`、名单看网页。使用本插件的人需要同时安装 `data-warehouse` 插件，并在 Authsome 上拿到对应的 `::read` 权限。`customer` Skill 里查公司、岗位的提示也同步改用 `dw:list_companies`、`dw:list_positions`。

v0.43.4：配套后端新增两个提醒工具 `customer_reminder_list`（列出我的提醒，按时间先后、带时区和状态）和 `customer_reminder_cancel`（取消一条提醒，列表里保留为已取消，日历事件不会被删）；路由把“我有哪些提醒”“取消那个提醒”送到列表工具。同时 `customer_get`、`customer_query`、推荐和查重的卡片里每条任职都带公司的 `company_roles` / `companyRoles`（vendor、client，没有就是空），页面和回复里公司名旁可以显示 Vendor / Client 标记。skill 的工具清单从 30 个变成 32 个。请先发后端、再更新插件。

v0.43.3：提醒保存之后建 Google 日历事件这一步改成**不可跳过**的步骤：先搜索并加载（延迟加载的）日历工具再判断有没有，按返回的 `hostNotification.calendarEvent` 建一个 15 分钟的事件并查重，没有日历工具才退回宿主定时任务，回复里必须分别说明“提醒已保存”和“通知结果”。配套后端让 `customer_reminder_create` 返回具体的 `calendarEvent`（开始、结束、时区、10 分钟弹窗、标题、描述），请先发后端、再更新插件。

v0.43.2：配套后端的路由、查重改进(先发后端、再更新插件)。后端：`customer_message_route` 对中文的“有哪些客户”“在某公司工作的客户”“有谁可以见”“换了公司/新电话/喜欢什么”“给某人设提醒”判断更准，提醒不再被路由到“新建客户 + 提醒”的组合工具（只有“介绍新朋友 + 提醒”才是 `COMPOSITE`）；创建客户时创建者自动成为负责 AM（之前 Admin 和 AM Manager 创建的客户没有负责 AM）；“不用记录/别保存/不必保存”也算明确不记录；`customer_existence_check` 的候选客户带负责 AM，英文名按词首匹配（Raj 不会再命中 Siraj）。Skill：路由结果与明显意图冲突时以用户的话为准并带 `mode` 重新路由；选定客户后按 `operationHint` 走更新或合并；换公司的写法；可能的人选要点明但仍须确认；纯写作类请求不是客户任务；公司域名先查已有公司再问；“下周三”的换算和确认；`BANK` 是客户类型不是行业；推荐结果没有总数时的说法。

v0.43.1：`customer` Skill 的地址规则调整：**街道永远可选、不再追问街道**，用户只说到城市或区（如“在纽约工作”）就按城市级保存；地址预检之后要把解析出的地点（`geo_name`、`google_address.formatted_address`）告诉用户，解析到的州或国家和用户的语境不一致时（如“Brooklyn”解析成俄亥俄州）先确认，再把州写进 `raw` 重新预检，不带旧的 `google_address` 和签名；地址解析失败时只问城市和州或国家。无工具和后端变化，更新插件即可。

v0.43.0：新增 `customer` Skill，接管原 crm-copilot 插件的客户管理（人名、电话、公司、地址、亲属、兴趣、重要日期的录入、查询、推荐、合并、删除恢复、提醒、负责 AM）。工具是后端新增的 30 个 `customer_*`（标签 `customer`，只对角色代码 `am` / `admin` / `am-manager` 可见），**没有页面 UI**：预览、候选列表都在聊天里展示，保存必须用户说出明确的保存指令（单独的“确认”“yes”会被拒绝）。新客户的公司先查后建，不存在时不带 Vendor / Client 角色创建，**必须带公司 domain**。客户只按负责 AM 可见，Admin 和 AM Manager 看全部。提醒只保存记录，Skill 要求随后用宿主日历创建 15 分钟事件。同时 `marketing_update_company` 不再要求“至少保留一个类型”（公司可以没有任何类型，只有创建要求）。旧 crm-copilot 插件的 UI 工具（`*_preview`、`customer_confirm_pending_operation` 等）已不存在。请先发后端（迁移 0092、0093），再更新插件。

v0.42.0：配套后端新增值班 Trainer 周排班（网页 Settings → On-Call Schedule 维护，Marketing 日历标题行显示每周的 Primary 和 Secondary）：新增 3 个工具 `marketing_list_on_call_schedule`（所有登录用户可查）、`marketing_set_on_call_week`、`marketing_clear_on_call_week`（修改和清除需要 token 角色代码含 `admin` 或 `trainer`）。周按纽约时区周一到周日计，值班人用 trainer 的登录邮箱指定。新增 `references/on-call.md`，`SKILL.md` 路由和 `tool-boundary.md` 清单（75 个工具）同步。请先发后端、再更新插件。

v0.41.0：配套后端新增签证附件的 LLM 自动解析：签证类型的附件上传完成后，后端异步读取证件，把开始日期、到期日期、说明回写工作许可记录（`person_work_authorizations.source_attachment_id` 记录来源附件），`marketing_list_candidate_attachments` 与上传完成返回新增 `parse_status`、`parse_error`；没有新增或删除工具，`references/candidate-attachments.md` 已补充规则。请先发后端、再更新插件。

v0.40.0：配套后端新增 Candidate 附件（签证类文件按签证类型枚举分类，如 `OPT`、`STEM OPT`、`H1B`、`GC`、`GC-EAD`、`H4-EAD`、`Other EAD`，另有 `PASSPORT` 护照、`SSN` 社会安全卡、`DRIVER_LICENSE` 驾照）：新增 5 个工具 `marketing_create_candidate_attachment_upload`、`marketing_complete_candidate_attachment_upload`、`marketing_list_candidate_attachments`、`marketing_get_candidate_attachment_download_url`、`marketing_delete_candidate_attachment`。同一个人同一类型可以有多份，生效时间（Drive 同步取文件修改时间、手动上传取上传时间）最新的一份是 current；单个文件 ≤ 20 MB，PDF / JPG / PNG / HEIC。删除是永久删除。Drive 里的 EAD / 签证文件由后端脚本手动同步到 S3，没有 MCP 触发入口。新增 `references/candidate-attachments.md`，`SKILL.md` 路由和 `tool-boundary.md` 清单（72 个工具）同步。请先发后端、再更新插件。

v0.39.0：配套后端的 `marketing_get_candidate_detail` 补齐 Consultant Details 表的全部字段：`marketing_phone`（Freetone / Google Voice）、`personal_phone`、`marketing_email`、`personal_email`、`ssn_last4`、`home_address`（含 Unit）、`emergency_contact`（姓名、电话、邮箱）、`education`（Bachelor / Master：学校、专业、入学和毕业 MM/YYYY）。营销邮箱密码不存在于任何工具输出里，仍不返回。没有新增或删除工具；Staffing skill 的 Candidate 参考文档同步说明。

v0.38.0：配套后端把 Candidate 的入口权限全部改按令牌里的权限（不再按角色名准入），表单邮件和简历（`marketing_send_consultant_form_email`、`marketing_get_consultant_form_status`、`marketing_create_candidate_resume_upload`、`marketing_complete_candidate_resume_upload`、`marketing_get_candidate_resume_status`）和 `marketing_match_candidates` 也一并改成按这些权限，不再对 HR 角色码做特殊拒绝；没有对应权限的用户在工具列表里看不到相应工具，Skill 要求直接说明缺哪个权限并停止，不要换别的工具绕过。新增营销状态 `Pause Marketing`（Marketing 之前的阶段，营销暂停，全体 AM 可见，可手动设置）。Staffing Skill 的 Candidate 参考文档补齐了备注（`marketing_list/add/update/delete_candidate_note`）、负责 AM（`marketing_list_assignable_ams`、`marketing_assign_candidate_am`、`marketing_assign_candidates_am`、`marketing_unassign_candidate_am`）和评估 Trainer（`marketing_list_assignable_trainers`）的用法。后端已下线 Settings 里的业务角色页，People 导入结果不再有 `recruiter_roles_created` / `unresolved_recruiter_ids`；表格里新增 Vendor 不再可用（网页和 MCP 不变，仍要 token 里的 `am` / `admin` / `am-manager`）。发布前需要先在 Authsome 给相应角色配好这些权限。

v0.37.0：配套后端对 People 的签证类型做了统一和限制：`U.S. Citizen` 并入 `USC`、`Green Card` 并入 `GC`（历史数据已一次性改过）；`marketing_create_person`、`marketing_update_person`、`marketing_import_people` 的 `work_authorization_type` 只接受 `marketing_get_person_options` 的 `work_authorizations`（25 个，不区分大小写），集合外的值（含 `Unknown`）直接拒绝，清空用空值；`visa_types` 是库里实际出现过的类型，用于筛选。没有新增或删除工具。

v0.36.0：配套后端 People 列表新增结构化筛选：`marketing_list_people` 多了 `batch`（当前批次编号）、`visa_type`、`batch_stack`（当前批次的技术栈）、`employment_status`，几项之间是 AND、同一项多个值是 OR，都可以用 `Not set` 找没有这项信息的人；`marketing_get_person_options` 多返回 `batch_stacks` 和 `employment_statuses`。搜索本来就支持 WeCom ID。没有新增或删除工具。

v0.35.0：配套后端"加 Vendor AM 不再自动建人"。`marketing_assign_vendor_ams` 找不到 Vendor 或 AM（本系统里没有这个邮箱的人）时整次拒绝，并**一次列出全部**找不到的 Vendor 编号和 AM 邮箱，不再从 HR 主档自动创建，返回里也没有 `created_people`。要新增一个还不在系统里的 AM，由 skill 编排：用户明确同意、且工具列表里有 `marketing_create_person`（需要创建人员的权限）时，按 `create-person.md` 的手动创建先建人，再重新分配；没有该工具就提示让有创建人员权限的人（按目前 Authsome 的配置是 HR 和 Admin）先在 People 里创建。`vendor-am.md` 的 Assign 第 3、4 条已改。请先发后端、再更新插件。

同一个版本还包含 People 权限改按令牌里的权限判断（读、创建、编辑、删除、导入各有对应权限）；不再按 Admin / Manager 角色判断，没有对应权限的工具不在工具列表里。`SKILL.md`、`person.md`、`create-person.md`、`create-orchestration.md`、`create-candidate.md`、`vendor-am.md` 的相关说法已同步。权限由 Authsome 颁发，改了要重新登录并让 MCP 断开重连。

v0.34.0：配套后端把面试结果 `Passed` 统一改名 `Cleared`（表示面试通过，`Passed` 容易被读成被 pass 掉）：库里的值、Current Status 名（`L1 Cleared - Pending L2 Schedule`、`L2 Cleared`）、L2 通过后的 Offer 提示都用新词；旧写法 `Passed` 仍被接受（写入和 `marketing_list_interviews` 的 `result` 筛选都按 `Cleared` 处理），所以旧脚本不会报错；各 Skill 的说明和示例同步改用 `Cleared`。

v0.33.0：配套后端把 `marketing_list_options` 拆成三个不依赖“当前岗位”的选项工具，旧名直接删除、不留别名：`marketing_list_interview_options`（轮次、结果、面试时间、时区、Current Status，无参数）、`marketing_list_slot_options`（Slot 的时间、时区和 Recruiter，Recruiter 随岗位，传 `position_code` 才有，否则为空）、`marketing_list_candidate_options`（Candidate Type 分组、批次、Batch Stack、Assigned AM、签证、州）。Staffing skill 的 `SKILL.md`、`candidate.md`、`interview.md`、`slots.md` 同步改用新工具；岗位的 Level 在岗位上（`marketing_get_position`），不再出现在选项里。请先发后端、再更新插件。HR 角色可用 `marketing_list_candidate_options`。

v0.32.0：新增独立的 `candidate-matching` Skill：从营销池（In Marketing）按 JD、岗位或参考面试题推荐最多 5 人，只调用带 `marketing` 标签的 `marketing_match_candidates`（只读）。规则 candidate-fusion-v3：证据为相关面试题（权重 3）、`additional_tech_stacks`（4）、当前简历（3），各取正分前 50 名并集；达到 0.50 门槛的为 standard，其余正分者作为 fallback（`low_match`）补位，年限取 `person.years_of_experience`；岗位 JD 和技术栈的向量在保存后由事件异步生成，相似岗位自动发现。

v0.31.0：配套后端新增岗位类型：`marketing_create_position` 的 `position_type`（`normal` 默认 / `fake` 练习岗位，创建后不能改；fake 默认只有 Practice 轮次），`marketing_list_positions` 和 `marketing_search_submission_positions` 新增 `position_type` 筛选（创建 Submission 先选类型再选岗位），`marketing_list_interviews` 的 `round`、`result` 可传多个值。没有新增或删除工具。

v0.30.0：配套后端新增 Candidate 的 Marketability（High / Mid / Low / None，由技术分和沟通分现算、不存库，两项取较低的一档，缺分数是 `None`，不按候选人类型限制）：`marketing_search_candidates` 新增 `marketability` 筛选（可多选），搜索结果和 `marketing_get_candidate_detail` 都返回 `marketability`；Staffing skill 的候选人参考文档同步说明口径和用法。没有新增或删除工具。

v0.29.0：Marketing skill 新增 `references/consultant-form-resume.md`：给 Candidate 发 Consultant Details 表单邮件（一次性链接）、查看是否已提交、上传简历（预签名直传 S3，大文件分片，异步向量化）和查看处理状态；对应 5 个带 `marketing` 标签的 MCP 工具。

v0.28.1：Marketing skill 新增 `references/business-codes.md`，说明 PER-/COM-/REL-/POS-/SUB-/INT-/OFR- 等业务编号的含义和使用规则，`SKILL.md` 加入口。

v0.28.0：配套后端新增面试题目：`marketing_search_interview_questions`（关键词加条件过滤，传 `query_text` 时按向量相似度排序，OpenAI 不可用自动回退关键词并在 `notes` 说明）、`marketing_get_question_frequency`（按归一化文本精确合并计数）、`marketing_get_interview_document`、`marketing_refresh_interview_questions`（标签 `marketing`、`interview-questions`，范围沿用数据范围规则）；Marketing skill 新增 `references/interview-questions.md`，`tool-boundary.md` 工具数改为 62。题目由面试保存后的 Interview Questions Link 事件在后台抓取、拆题、向量化，需要后端打开 `INTERVIEW_QUESTIONS_ENABLED`。

v0.27.0：配套后端新增 Vendor 的 AM 分配：`marketing_list_vendor_ams`、`marketing_assign_vendor_ams`、`marketing_unassign_vendor_ams`（标签 `marketing`、`vendors`，只有角色代码 `admin` / `am-manager` 能看到；分配的邮箱必须是 Authsome 里的成员，一次可多个 Vendor × 多个邮箱，全部校验通过才写，可重复运行），Marketing skill 新增 `references/vendor-am.md`；`marketing_search_candidates` 新增筛选 `batch_stack`（按当前批次的 family，即技术栈，选项在 `marketing_list_options` 的 `batch_stacks`，`Not set` 表示没有当前批次或批次没有 family），Staffing skill 的候选人筛选说明同步补上 `batch`、`batch_stack`、`assigned_am`。

v0.26.0：配套后端清理旧的 Vendor / Client / Position 选项：`marketing_submission_options` 的返回里不再有 `vendors`、`clients`、`positions`，只剩 `statuses`；这三类选项一律用 `marketing_list_scope_options`。没有删除任何工具（`marketing_offer_options`、`marketing_list_options` 本来就不含这三类）；`marketing_list_vendors`、`marketing_list_position_clients`、`marketing_search_submission_positions` 保留，它们服务创建岗位 / 创建 Submission，不是筛选范围。请先发后端、再更新插件。

v0.21.0：Marketing skill 的创建 Candidate 流程改调 `marketing_add_candidate`（四个入口共用的完整版），并用同样带 `marketing` 标签的 `marketing_search_candidates`、`marketing_search_addable_people`、`marketing_get_candidate_detail` 搜索和读回；不再引用 `marketing_create_candidate`（后端稍后删除，不留旧名）。审计在 `module=staffing` 下，可用 `marketing_get_history` 读到。配套后端 0.1.0-169：这 15 个 Candidate 工具标签为 `staffing`、`marketing`、`candidates`。

v0.20.0：配套后端 Offer 接口整理：取消 Offer 的 MCP 工具统一叫 cancel——`marketing_withdraw_offer` 改为 `marketing_cancel_offer`，`marketing_undo_withdraw_offer` 改为 `marketing_undo_cancel_offer`，旧名已删除不留别名；Offer 选项里的 `withdraw_parties` 改叫 `cancel_parties`，Offer 返回里的撤回字段改叫 `cancel_party` / `cancel_reason` / `canceled_at`。取消的业务规则不变（候选人拒绝或公司撤回，任何阶段都可取消，可撤销，不动 Submission）。后端 Offer REST 同时改为 `/api/v1/offers`，skill 只调 MCP，不受路径影响。

v0.25.0：新增 `marketing_list_scope_options`（可见的 Vendor / Client / Position 选项），所有列表的 `vendor` / `client` / `position` 筛选和搜索规则统一（词顺序无关、多词忽略单字母、有搜索词按相关度排序），Offer、面试、Slot 列表新增这三个筛选；**破坏性变更**：不再有服务器注入的隐藏 `position` 参数，创建 / 占用 Slot 改用显式 `position_code`，`current_status` 必须带 `position` 筛选。旧选项工具本版仍保留，后续版本删除。

v0.24.0：旧工具 `marketing_update_candidate_submission` 已删除——人的资料（含其他邮箱、city / state、SSN 后四位、工作身份详情、Splicing Certification）全部用 `marketing_update_candidate`，Updated rate / Rate deduction 与 Level、Lead、拒绝一样用 Submission 工具（`marketing_update_workspace_submission`）；没有 Active 投递时邮件邀请和面试反馈进 review，不建面试。

v0.23.0：岗位特殊要求 + 投递回答——OSHA、Splicing 是岗位的要求（`marketing_create_position` / `marketing_update_position` 的 `requirements`），候选人的回答跟着 Submission 走（`marketing_create_submission` / `marketing_update_workspace_submission` 的 `answers`，`marketing_check_submission` 带出 `prefill_answers`）；`marketing_update_candidate_submission` 不再接受 `osha_certification` / `splicing_experience`。

v0.22.0：Submission 只有一套工具（与 Marketing skill 共用）——`marketing_get_workspace_submission`、`marketing_create_submission`（同一个人同一岗位可以有多条 Submission）、`marketing_update_workspace_submission`（Level、Lead、投递信息，用这条 Submission 自己的版本号）、`marketing_reject_submission`（必须带拒绝方 `Candidate` / `Company` 和原因）、`marketing_reopen_submission`（拒绝可撤销）；状态只存 `Active` / `Rejected`，Offered 只由这条 Submission 创建出的 Offer 推出；`marketing_get_submission`、`marketing_update_submission`、`marketing_submit_candidate_to_position`、`marketing_mark_submission_offered` 已删除，Staffing 的 Level / Lead / Status Override 不再用 `marketing_update_candidate_submission` 改。

v0.19.0：Offer 生命周期改版，配套后端 Offer lifecycle v2。Offer 状态 Offered / On Project / Off Project / Canceled **全部由日期和取消推导**（实际入职日到了才是 On Project，实际最后工作日的第二天起是 Off Project，实际日期可填未来、可改可清；预计日期不改状态）；创建 Offer 必填 PO Company，从 Submission 创建（`marketing_create_offer`），修改、确认入职 / 离职都用 `marketing_update_offer`，取消用 `marketing_cancel_offer` / `marketing_undo_cancel_offer`；人的营销状态随 Offer 自动变。**已删除**：`marketing_create_onboarding`、`marketing_update_onboarding`、`marketing_get_onboarding`、`marketing_list_onboardings`、`marketing_delete_onboarding`、`marketing_confirm_onboarding_start`、`marketing_cancel_onboarding`、`marketing_undo_cancel_onboarding`、`marketing_create_offboarding`、`marketing_update_offboarding`、`marketing_confirm_offboarding`、`marketing_cancel_offboarding`、`marketing_onboard_offer`、`marketing_offboard_offer`（不留旧名）；staffing 的四份 onboarding 参考文件合并为 `references/offer.md`，原 `staffing/references/offers.md` 并入其中；`marketing` Skill 的 `offer.md`、`offer-lifecycle.md`、`tool-boundary.md` 同步改为新规则。L2 通过后不再自动建，要先问 PO Company。

v0.14.1：`marketing_search_candidates` 和 Web / 表格菜单共用同一套筛选（`query`、`vendor`、`client`、`position`、`candidate_type`、`marketing_status`、`current_status`、`lead`、`yoe_min`、`yoe_max`）；原参数 `status` 改名 `current_status`（面试进度，必须有岗位范围，否则报错），`on_project` 已去掉（用 `marketing_status=On Project`）；不带筛选时返回看得到的全部范围，不再只看当前岗位。

v0.14.0：Candidate 能力收敛为四个入口共用的一组工具——`marketing_add_candidate`（已有 Person 传 `person_code`，或新建，同一个动作）、`marketing_search_addable_people`、`marketing_update_candidate`（个人资料含营销状态）；原 `marketing_create_candidate`、`marketing_convert_person_to_candidate`、`marketing_search_bench_pool`、`marketing_update_candidate_profile`、`marketing_delete_candidate` 已删除（删除 Candidate 只在 Admin 网页后台）；原 `marketing_update_candidate`（Level / Lead / Status Override 等）改名 `marketing_update_candidate_submission`。

v0.13.0 起 MCP 工具名从 `staffing_*` 改为 `marketing_*`（统计工具仍是 `insights_*`），旧名不再保留；候选人自己的资料更新叫 `marketing_update_candidate`（`marketing_update_person` 是 Admin / Manager 用的共用 Person / HR 资料管理工具，两者不同）。**插件和后端要配套**：先发后端，再更新到 v0.19.0；只更新插件而后端还是旧版时，Skill 找不到工具；后端已发新版而插件还是旧版时同理。

## `marketing` Skill：Person 与 Interview Management（v0.18.0）

共享 Person/HR 支持查询、手动创建、HR 导入、修改、选项及字段审计。 支持显式确认后的单条删除：Person 只在存在 Submission 时禁止删除；Interview 对应 Submission 存在任意状态的 Offer 时禁止删除。Interview 页面按钮显示 Cancel，实际删除当前记录，与保留记录的 Canceled 结果不同。删除和操作日志同事务，失败回滚；不支持批量或连带删除。创建 Person 的必填信息、联系方式替换、HR/签证/批次的字段含义见 `skills/marketing/references/person.md` 和 `create-person.md`。

Interview Management 支持用人名、PER ID、邮箱/电话、Submission ID、Position、Vendor/Client 搜索已有投递，选择后带出人、岗位与轮次，再创建/查看/修改面试及查询审计。场景限制、预约必填项、评分追问、确认与失败恢复见 `skills/marketing/references/interview.md`。内部 INT 与 Sheet HIST-IV 是两个编号。

这次只更新 marketing Skill，staffing 文件保持不变。共享 Person/HR 和 Submission 驱动的面试管理走 marketing；已有 Staffing Candidate/Slot 流程仍走 staffing（旧 ONB 工具已在 v0.19.0 删除，Offer 统一走 `marketing_*_offer`），不混用自动后续动作。Marketing 面试保存返回的 onboarding_suggestion 不会授权自动创建 ONB/OFR。运行时工具须符合 `skills/marketing/references/tool-boundary.md` 的能力清单（本次源码验证 Person/Interview 14 个工具，其余 35 项保留已有契约）；后端部署未提供新工具时报告版本缺口。

## `staffing` Skill

按姓名、Candidate ID（`PER-nnnnnn`）、Interview 编号（`INT-xxxx`）或 Offer 编号（`OFR-nnnnnn`）处理九类请求：

| 请求 | 说明 | 参考文件 |
| --- | --- | --- |
| 查询面试 | 只读：某人有几个面试、每场的轮次、时间、结果和评分（重名先问是哪一个；已取消、Need to Reschedule 的保留为历史并标出当前有效的一场）；按 Interview 编号直接读一场；按轮次和日期查日程 | `references/interview.md` |
| 修改面试时间或结果 | 改日期、时间、时区、结果（含 Need to Reschedule）、评分、会议链接、Vendor recruiter（对方公司的 Recruiter，手填名字）、面试官（客户方评估人，聊天反馈里的 Evaluator，手填名字）、备注；多个名字只能用英文逗号分隔（如 `Jai, Preethi`），`;`、`/`、`&`、`and` 等会被拒绝；已取消或标了 Need to Reschedule 的面试重约会新建一条面试 | `references/interview.md` |
| Offer | 从 Submission 创建 Offer（必填 PO Company，日期可空；创建前要看过全部面试）；查询 Offer（同一 Submission 可有多条）；设置、修改、清除预计或实际入职日 / 最后工作日（状态由日期推导，不能直接改；实际日期可填未来；实际离职需要实际入职且不早于它）；确认入职、确认离职（Remap / Quit / Fired，原因和下一步取自业务表单）；BGC、HR 清单、地址、费率等字段；取消 offer（候选人拒绝 `Candidate` 或公司撤回 `Company`，任何阶段都可，可撤销，不动 Submission）。L2 改成 Cleared 后返回 `onboarding_suggestion` 时要提示并询问 PO Company，不自动建 | `references/offer.md` |
| 创建、修改学员信息 | 创建 Candidate（必填类型、First、Last、Email，其余都可空：年限、签证类型和起止日期、电话、地址、出生日期、性别、LinkedIn、Facebook、手机和电脑偏好；Bench 不新建，从已有的人里添加（`marketing_search_addable_people`））；修改时个人资料用 `marketing_update_candidate`（姓名只能改 First / Middle / Last / Preferred，没有 `name`；邮箱和电话不能属于别人；类型必填；地址和出生日期审计只记 changed），SSN 后四位、其他邮箱、city / state 也用 `marketing_update_candidate`（Level、Lead、费率含 updated_rate / rate_deduction、拒绝和重开已归 Submission 统一的工具，见 `references/submission.md`）；确认时显示旧值 → 新值 | `references/candidate.md` |
| 创建、修改 Submission | 把候选人投递到自己 Vendor 的岗位（可同时给费率、可入职时间、出差、面试可约时间、同客户经历、C2C 雇主及联系人）；读取 Submission 详情；修改投递信息（只改给了的字段，改过的以后 Submission 邮件不再覆盖；投递里的 C2C 雇主和候选人自己的雇主互不影响；Level / Lead / 状态不在这里改） | `references/submission.md` |
| 面试 Slot | 按用户贴的时间表批量创建某天某轮次的 Slot（先用 `dry_run` 让服务端预览会建几个、跳过几个、为什么，同时核对已有 Slot；确认后用同样的参数只调用一次，成功后不要重复调用，否则会重复新建）、给候选人占 Slot（可以一次贴多人，如 `PER-010012 10AM, PER-010020 10AM`，同一时间有多个 Recruiter 会问；先用 `marketing_hold_slots` 的 `dry_run` 预览每一行会不会成功，整批一张确认表，确认后同样参数再执行；Slot 的 Recruiter 与面试上的 Vendor recruiter 不联动，L2 不要求沿用 L1 的 Recruiter）、释放、作废；占 Slot 后状态是 `L1/L2 Slot Held`，邀请邮件到了建出面试才是 Scheduled | `references/slots.md` |
| 删除记录 | 删除用错误数据建出来的面试（不可恢复；候选人只能由 Admin 在网页后台删除，Offer 不能删除、只能取消）；记录没发生过用改结果，或拒绝这条 Submission，不用删除 | `references/delete.md` |
| 统计分析 | 只读，只有数字没有姓名：各状态多少人、等 L1 / L2 排期多少人、每月 offer 数、面试通过率、按 Level / 工作授权 / 年限分布、两个口径的对比；数字来自指标服务（Cube），与 Staffing Dashboard 同一口径，**不要靠翻候选人列表自己数**；先 `insights_list_metrics` 取指标和维度，再 `insights_query`；也能按 Vendor（只算 Primary Vendor）/ Client 统计岗位数、Submission 数、Candidate 数、Offer 数和各阶段人数，Submission 按提交时间统计（这部分只有 Admin 能查，其他人目录里没有）；要看具体是谁时改用 `marketing_search_candidates` 等。服务不可用时直接告知，不用别的工具凑数 | `references/insights.md` |
| 立即处理邮件、读取客户群 | 用户要“现在就处理”时:先用只读的预览工具看会创建/更新多少、哪些要人看、会发哪些飞书告警，确认后再手动运行，再看运行结果 | `references/ingest.md` |

共同规则：先定位到唯一一条记录（重名或多条时必须询问）；写入前展示「字段：旧值 → 新值」并等待明确确认；更新必须带刚读取的 `version`；选项值只用各选项工具（`marketing_list_interview_options`、`marketing_list_slot_options`、`marketing_list_candidate_options`）返回的；入职资料（SSN 后四位、出生日期、地址等）和其他字段一样直接读写（变更记录里只显示 changed）；L2 改成 Cleared 后要提示可以建 Offer 并询问 PO Company。

## 依赖的 MCP 工具

`marketing_list_vendor_ams`、`marketing_assign_vendor_ams`、`marketing_unassign_vendor_ams`、`marketing_get_candidate`、`marketing_get_interview`、`marketing_update_interview`、`marketing_create_interview`、`marketing_get_offer`、`marketing_get_offer_history`、`marketing_search_offer_submissions`、`marketing_preview_offer_submission`、`marketing_create_offer`、`marketing_update_offer`、`marketing_cancel_offer`、`marketing_undo_cancel_offer`、`marketing_offer_options`、`marketing_search_offer_po_vendors`、`marketing_get_candidate_detail`、`marketing_add_candidate`、`marketing_search_addable_people`、`marketing_get_workspace_submission`、`marketing_update_workspace_submission`、`marketing_reject_submission`、`marketing_reopen_submission`、`marketing_list_candidate_options`、`marketing_list_interview_options`、`marketing_list_slot_options`、`marketing_get_history`、`marketing_list_slots`、`marketing_create_slots`、`marketing_hold_slot`、`marketing_release_slot`、`marketing_cancel_slots`、`marketing_delete_interview`、`marketing_hold_slots`、`marketing_preview_mail_ingest`、`marketing_run_mail_ingest`、`marketing_get_mail_ingest_status`、`marketing_preview_chat_ingest`、`marketing_run_chat_ingest`、`marketing_get_chat_ingest_status`、`insights_list_metrics`、`insights_query`。

## 说明

- 后端服务与工具定义在 `beaconfire-marketing-system` 仓库（`backend/app/modules/staffing/mcp/tools.py`）。
- Skill 里不含任何凭据；本地没有读写数据库或表格的能力，所有写入都经过 MCP 并记入变更记录。
