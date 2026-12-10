# Trainer Calendar（Trainer 日历：查日程、查谁有空）

仅可使用实际声明 tags 含 `marketing` 的 MCP 工具；本页三个工具已核对 `marketing/mcp/trainer_calendar.py` 的 `{"marketing", "trainer-calendar"}` 声明。无法验证标签或工具不在目录里时停止并说明能力缺口，不得通过 REST、SQL 或脚本绕过，也不得改用 staffing-only 工具。

系统把 Trainer（Java、Data / DE、GenAI、SDET 四个分组）的 Google 日历每几分钟只读同步到 Marketing。本页的工具只**查询**，网页 Trainer Calendar 菜单展示的是同一份数据。

## 适用场景

1. **查人的日程**：某个 Trainer（或某个分组、全部 Trainer）在一段时间里有哪些日程。
2. **查谁有空**：某个时间段里，某个分组（或全部分组）哪些 Trainer 没有安排。例如"java 今天下午 5 点到 5 点半哪个 trainer 有时间"。
3. 看名单：有哪些 Trainer、各属于哪个分组。

不适用（没有对应工具，不要找别的办法）：
- 新增、修改、删除日程或发会议邀请。日历只在 Google 里改，改完几分钟内同步过来。
- 给面试安排 Trainer、占用面试 Slot：见 staffing skill 的 Slot 流程。
- 本周谁值班：见 [On-Call Schedule](on-call.md)。值班和有没有空是两回事，不要互相推断。

## 工具

| 工具 | 用途 |
| --- | --- |
| `marketing_list_trainer_calendar_members(group?)` | Trainer 名单、邮箱和分组 |
| `marketing_list_trainer_calendar(start, end, trainer?, group?, timezone?)` | 一个人、一个分组或全部人的日程 |
| `marketing_find_available_trainers(start, end, group?, timezone?)` | 时间段内谁有空、谁忙、谁无法判断 |

只读。**需要权限码 `dw.trainer_calendar::read`**：没有这个码的人工具列表里没有这三个工具，直接调用会被拒绝(看不到工具即无权限)。事件的标题、说明（`description`）、地点（`location`）、参会人和会议链接属于详情，另需 `dw.trainer_calendar::read_detail`；`event_type` 是 Google 的事件类型（`workingLocation` 是 Office / Home 这类工作地点标记，不是日程；`outOfOffice`、`focusTime` 等），早期同步的事件可能为空。

说明常常是很长的会议邀请正文，可能含会议密码：只在用户问到某个具体事件时才引用，且只摘要用户需要的部分，不要整段转发。

## 时间的写法

- `start`、`end` 用 ISO 8601，如 `2026-12-02T17:00`。**不带时区就按美东（America/New_York）理解**，结果也以美东返回；用户明确说了别的时区才传 `timezone`（IANA 名称，如 `Asia/Shanghai`）。
- 范围是**左闭右开**：`17:00`–`17:30` 的时间段里，一个 16:30–17:00 的会议不算冲突，17:30 开始的会议也不算。
- 一次最多 62 天；日程结果最多返回 2000 条，超出时 `truncated` 为 `true`，缩小范围或指定人再查。
- 用户说"今天""明天""下周二"时，先按美东换算成具体日期，**在回答里把换算出的日期说出来**（如"今天 12 月 2 日周三"）。这是只读查询，不需要再向用户确认日期；日期有歧义时（如"周五"指本周还是下周）才问。
- 没说结束时间的，向用户确认时长，不要自己猜。

## 查谁有空

1. 把用户的话拆成：分组（可空）、日期、开始和结束时间。分组名宽松识别：`java`、`de` / `data` / `Data / DE`、`genai` / `gen ai`、`sdet`，大小写不限。不确定是哪个分组时问用户，不要查全部再自己挑。
2. 调用 `marketing_find_available_trainers`，例如 Java 今天下午 5 点到 5 点半：`group="java"`、`start="<今天>T17:00"`、`end="<今天>T17:30"`。
3. 读结果的三个列表：
   - `available`：整段时间都没有占用事件的人，可以报告"有空"。
   - `busy`：每人带 `conflicts`（冲突事件的起止时间，有权限时还有标题）。
   - `unknown`：日历还没同步或太久没成功同步（超过 30 分钟）的人，附原因。**不要把 `unknown` 里的人说成有空**，单独告诉用户"这几位的日历暂时读不到，不能确定"。
4. 看 `data_as_of`（最旧的一次成功同步时间）：如果明显落后（超过约 30 分钟），提醒用户数据可能不是最新。

怎么算"占用"（服务端已判断，结果里每个事件有 `blocks_time`）：事件标为 Busy、没有取消、本人没有拒绝，才占用；待定（tentative）也占用。标成 Free 的、已取消的、本人已拒绝的不占用。**只有标为 Busy 的全天事件才占用**（Google 的全天事件默认是 Free）。不要用自己的规则重新判断。

回答示例（Java 5:00–5:30 PM，美东）：

> 12 月 2 日（周三）17:00–17:30 ET，Java 组：
> - 有空：Charlie Su
> - 忙：Aiden Gong（17:00–18:00）、Anh Nguyen（17:15–17:45，待定）……
> - 日历暂时读不到：Leo Zhu（还没同步）
>
> 数据截至 12 月 2 日 16:58 ET。

## 查日程

1. 指定一个人用 `trainer`：邮箱，或姓名（姓名的一部分也行，但必须只匹配一个人）。匹配到多个人时服务端会报错并列出候选，让用户选，不要替他选。
2. 不指定 `trainer` 就是 `group` 内（或全部）所有 Trainer。看全部人时范围尽量短（一天），否则容易超过条数上限。
3. 每个事件有 `start`、`end`、`all_day`、`busy`、`blocks_time`、`status`（confirmed / tentative）、`response`（这位 Trainer 自己的回复）、`recurring`。取消的事件不会返回。
4. 向用户汇报时按时间排序，全天事件单独说明，不占用的事件（Free、已拒绝）标注"不占用时间"。

## 边界和隐私

- 这些是内部同事的日历：只回答用户问的问题，不主动汇总某个人的行程、不推测他在做什么。
- 结果里 `details_visible` 为 `false` 时（正常情况下不会出现），只报告忙闲和时间，不要从时间长度、频率去猜会议性质。
- 不要把查到的日程当成面试 Slot 或值班安排，也不要据此替用户去创建任何记录。
- 日历是同步来的副本，不是实时的：刚在 Google 里加的会议可能还没出现，回答"有空"时可以说明"以同步数据为准"。

## 异常处理

- `Unknown group ...`：分组名不认识，改用 `java`、`de`、`genai`、`sdet`，或问用户。
- `No trainer matches ...`：没有这个人；先调 `marketing_list_trainer_calendar_members` 看名单，让用户确认是谁，不要换一个相近的名字重试。
- `More than one trainer matches ...`：把候选列给用户选。
- `end must be after start` / `The range is limited to 62 days` / `Unknown time zone ...`：按提示改参数。
- `trainer_calendar_query_failed`：读取失败，稍后重试一次；仍失败就如实告知，不要凭记忆回答谁有空。
- 工具不在目录里：可能是这个能力还没部署到当前环境，也可能是当前账号没有 `dw.trainer_calendar::read`；如实说明这两种可能，停止，不要改用别的办法读日历。
