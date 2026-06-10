---
name: promotion-review-scheduler
version: 3.1.0
description: 自动化安排晋升述职排期工作流。通过飞书创建评审群聊、查询评委日程、发送展示卡片+文字回复投票、多轮协调、预定会议室并创建日程。当用户提到"述职排期"、"晋升述职"、"安排述职"、"述职评审"时触发。
description_zh: 自动化安排晋升述职排期工作流。通过飞书创建评审群聊、查询评委日程、发送展示卡片+文字回复投票、多轮协调、预定会议室并创建日程。
---

# 晋升述职排期工作流

通过飞书 lark-cli 自动完成：建群 → 查日程 → 发卡片投票 → 协调时间 → 预定会议室 → 创建日程。

## 前置条件

- lark-cli（或 Bohr Claw / 龙虾等兼容 CLI 工具）已安装且 bot/user 身份均已认证
- 所需权限 scope：`contact:user:search`、`im:chat:create`、`im:chat:update`、`im:chat.members:write_only`、`im:message.send`、`calendar:calendar.free_busy:read`、`calendar:calendar.event:create`、`calendar:calendar.room:read`
- 如缺权限，提示用户运行 `lark-cli auth login --scope "<缺失的scope>"` 补充

### 工具兼容说明

本 Skill 的命令以 `lark-cli` 为示例。如果使用 **Bohr Claw（龙虾）** 等兼容工具：

- 所有 `lark-cli` 命令替换为 Bohr Claw 对应的命令前缀（如 `bohr` 或 `lobster`，以实际安装为准）
- 命令结构、参数格式、返回 JSON 结构保持一致（均基于飞书 OpenAPI）
- 事件监听命令可能略有差异，请参考 Bohr Claw 的文档确认 `event consume` 的等价用法
- 如 Bohr Claw 不支持某些 Shortcut（如 `+suggestion`、`+room-find`），改用对应的原生 API 调用（见 reference.md 中的 API Resources 部分）

## 输入格式

### 单人模式

用户至少提供三项信息（缺失时主动询问）：

```
述职人姓名：张三
述职人部门：技术部
评委名单：李四、王五、赵六
```

### 批量模式

用户一次提供多个述职人：

```
1. 张三，技术部，评委：李四、王五
2. 李四，产品部，评委：张三、赵六
3. 王五，设计部，评委：张三、陈七
```

或者用简洁格式（评委相同时）：

```
评委：李四、王五、赵六
述职人：张三（技术部）、陈七（产品部）、刘八（设计部）
```

可选参数（有默认值）：
- 述职时长：默认 45 分钟
- 候选时段数量：默认 2-3 个
- 搜索天数：默认未来 5 个工作日
- 群名/日程名格式：`晋升述职-{部门}-{姓名}`
- 参与方式选项：线上 / 线下（建议线下），线下城市：北京、上海、宜宾、杭州

## 消息格式规范

**关键：所有 `--markdown` 消息必须使用 `$'...'` ANSI-C 引号**，确保 `\n` 被正确解析为换行。禁止使用 `'...\n...'`（单引号会输出字面 \n）。

正确写法：
```bash
lark-cli im +messages-send --chat-id 'oc_xxx' --as user \
  --markdown $'**第一行**\n\n**第二行**\n- 列表项1\n- 列表项2'
```

错误写法（会显示字面 \n）：
```bash
lark-cli im +messages-send --chat-id 'oc_xxx' --as user \
  --markdown '**第一行**\n\n**第二行**'
```

## 消息身份选择

- **建群**：必须用 `--as user`（bot 无法看到用户）
- **所有消息发送**（卡片、markdown、确认通知等）：优先用 `--as bot`，消息显示为机器人发出，更专业
- **群管理操作**（改名等）：用 `--as user`
- bot 需要先被拉入群才能发消息（见 Step 3）

## 工作流步骤

复制以下清单跟踪进度：

```
述职排期进度：
- [ ] Step 1: 解析输入 & 查找评委 open_id
- [ ] Step 2: 查询评委空闲时段，选出 2-3 个候选
- [ ] Step 3: 创建评审群聊
- [ ] Step 4: 发送邀请卡片（含候选时段按钮）
- [ ] Step 5: 监听回复 & 多轮协调
- [ ] Step 5.5: 群内确认最终方案
- [ ] Step 6: 预定会议室（如有线下参与）
- [ ] Step 7: 创建日历日程 & 通知
```

---

### Step 1: 查找评委 open_id

使用 `contact +search-user` 批量查找所有评委和述职人的 open_id：

```bash
lark-cli contact +search-user --queries '李四,王五,赵六,张三' --as user --format json
```

**注意事项：**
- 如果同名多人，让用户确认是哪位（展示部门信息辅助判断）
- 记录每位评委的 open_id（ou_ 开头），后续步骤均需
- 将述职人也一并查找，后续创建日程需要

### Step 2: 查询空闲时段

使用 `calendar +suggestion` 查找所有评委共同空闲的时段：

```bash
lark-cli calendar +suggestion \
  --attendee-ids 'ou_xxx,ou_yyy,ou_zzz' \
  --duration-minutes 45 \
  --start '2026-06-11T09:00:00+08:00' \
  --end '2026-06-17T18:00:00+08:00' \
  --timezone 'Asia/Shanghai' \
  --as user \
  --format json
```

**时段筛选规则：**
- 仅在 09:00-12:00、14:00-18:00 工作时段内选择
- 避开午休（12:00-14:00）
- 优先选择下午时段（14:00-17:00）
- 从返回结果中选 2-3 个最优时段
- 时段按日期+时间排序展示

### Step 3: 创建评审群聊

使用 `im +chat-create` 创建群聊（`--as user`，因为 bot 无法看到用户）：

```bash
lark-cli im +chat-create \
  --name '晋升述职-技术部-张三' \
  --type private \
  --users 'ou_xxx,ou_yyy,ou_zzz' \
  --as user \
  --format json
```

- 群名格式：`晋升述职-{部门}-{姓名}`
- 记录返回的 `chat_id`（oc_ 开头），后续发消息需要
- 将述职人本人也拉入群中

**建群后把 bot 拉入群里（需要 `im:chat.members:write_only` scope）：**

```bash
lark-cli im chat.members create \
  --params '{"chat_id":"<chat_id>","member_id_type":"app_id"}' \
  --data '{"id_list":["<app_id>"]}' \
  --as user
```

- app_id 通过 `lark-cli config show` 获取
- bot 进群后，后续所有消息（Step 4/5/5.5/7）均可用 `--as bot` 发送
- 如果缺少 scope，运行 `lark-cli auth login --scope "im:chat.members:write_only"` 授权

### Step 4: 发送邀请卡片（展示用）+ 引导文字回复

**重要限制：lark-cli 事件总线不支持 `card.action.trigger`（飞书卡片按钮回调），卡片按钮点击会报 200671 错误。因此，卡片仅用于美观展示，投票通过评委在群内文字回复收集。**

发送展示卡片（`--msg-type interactive --content`），**不包含 action 按钮**，改为文字引导：

```bash
lark-cli im +messages-send \
  --chat-id 'oc_xxx' \
  --as bot \
  --msg-type interactive \
  --content '{
    "config": {"wide_screen_mode": true},
    "header": {
      "title": {"tag": "plain_text", "content": "晋升述职投票 - {姓名}（{部门}）"},
      "template": "blue"
    },
    "elements": [
      {"tag": "div", "text": {"tag": "lark_md", "content": "请为 **{姓名}** 的晋升述职选择合适的时间段，以下为经协调后的候选时段（45分钟/场）："}},
      {"tag": "hr"},
      {"tag": "div", "text": {"tag": "lark_md", "content": "**候选时段**\n1️⃣ {日期1} {时间1}\n2️⃣ {日期2} {时间2}\n3️⃣ {日期3} {时间3}"}},
      {"tag": "hr"},
      {"tag": "div", "text": {"tag": "lark_md", "content": "**参与方式**\n📍 线下（推荐）| 💻 线上（飞书会议）\n\n线下城市可选：北京 / 上海 / 宜宾 / 杭州"}},
      {"tag": "hr"},
      {"tag": "div", "text": {"tag": "lark_md", "content": "**👆 请直接在群里回复您的选择，格式示例：**\n> 1 线下 北京\n\n表示选择第1个时段、线下参会、在北京。"}}
    ]
  }'
```

**投票回复解析规则：**
- 评委回复格式：`{时段编号} {线上|线下} {城市（可选）}`
- 示例："1 线下 北京"、"2 线上"、"3 线下 上海"
- 如果评委只回复了时段没回复方式，发追问消息

发送后立即启动**事件监听**自动跟踪回复（见 Step 5）。

### Step 5: 监听回复 & 多轮协调

**启动后台事件监听（自动感知新消息，无需用户手动触发检查）：**

```bash
lark-cli event consume im.message.receive_v1 --as bot \
  --timeout 10m \
  < <(tail -f /dev/null) \
  --jq 'select(.chat_id=="oc_xxx") | {sender: .sender_id, text: .content}'
```

> `event consume` 的 stdin EOF 会触发退出，必须用 `< <(tail -f /dev/null)` 保持 stdin 打开。
> 用 `--timeout` 限定最大监听时长。用 `--jq` 过滤目标群的消息。

**备选：轮询群消息：**

```bash
lark-cli im +chat-messages-list \
  --chat-id 'oc_xxx' \
  --as user \
  --sort desc \
  --page-size 50 \
  --format json
```

**解析回复逻辑：**
- 从消息内容中提取：评委姓名、选择的时段编号、参与方式（线上/线下）、城市
- 统计每个时段的选择人数
- 判断是否所有评委都已回复

**如果全部回复且有时段被多人选择：**
- 选择人数最多的时段
- 如有并列，优先选最早的时间

**如果未全部回复或时间冲突，发送跟进消息（展示卡片 + 文字引导）：**

```bash
lark-cli im +messages-send \
  --chat-id 'oc_xxx' \
  --as bot \
  --msg-type interactive \
  --content '{
    "config": {"wide_screen_mode": true},
    "header": {"title": {"tag": "plain_text", "content": "投票跟进"}, "template": "orange"},
    "elements": [
      {"tag": "div", "text": {"tag": "lark_md", "content": "感谢已回复的评委！还有 **{N}** 位尚未回复。\n\n当前各时段选择情况：\n- 时段1：{N1} 人\n- 时段2：{N2} 人\n- 时段3：{N3} 人\n\n请尽快在群内回复您的选择，如：1 线下北京"}}
    ]
  }'
```

**如果需要缩小范围（第二轮），发送新卡片：**

```bash
lark-cli im +messages-send \
  --chat-id 'oc_xxx' \
  --as bot \
  --msg-type interactive \
  --content '{
    "config": {"wide_screen_mode": true},
    "header": {"title": {"tag": "plain_text", "content": "最终选择 - 晋升述职"}, "template": "green"},
    "elements": [
      {"tag": "div", "text": {"tag": "lark_md", "content": "根据大家的反馈，以下两个时段可行度最高，请做最终选择：\n\n**A.** {日期1} {时间1}\n**B.** {日期2} {时间2}\n\n请回复 A 或 B，并附上参与方式（如：A 线上）"}}
    ]
  }'
```

重复此步骤直到达成共识。每轮都告知用户当前进展。

### Step 5.5: 群内确认最终方案

在投票达成共识后、预定会议室和创建日程之前，**必须**在群内发送确认消息：

```bash
lark-cli im +messages-send \
  --chat-id 'oc_xxx' \
  --as bot \
  --markdown $'根据大家的投票，最终确定如下，请各位确认：\n\n**时间：** {日期}（周X）{时间}\n\n**参与方式：**\n- {评委1}：线下 {城市}\n- {评委2}：线上\n- {评委3}：线下 {城市}\n\n如无异议，我将预定会议室并发送日程邀请。请回复"确认"或提出调整意见，谢谢！'
```

**确认规则：**
- 等待所有评委回复"确认"后，再进入 Step 6 和 Step 7
- 如果有人提出调整，重新协调并再次确认
- 使用事件监听或 `+chat-messages-list` 检查确认状态

### Step 6: 预定会议室

当有评委选择线下参与时，需要预定会议室。

**查找可用会议室：**

对每个有参与者的城市调用：

```bash
lark-cli calendar +room-find \
  --city '北京' \
  --min-capacity {参会人数} \
  --max-capacity {参会人数 + 5} \
  --slot '2026-06-12T14:00:00+08:00~2026-06-12T14:45:00+08:00' \
  --as user \
  --format json
```

**会议室匹配规则：**
- `min-capacity` = 线下参会人数
- `max-capacity` = 线下参会人数 + 5（留余量）
- 按城市分别查找（北京、上海、宜宾、杭州）
- 从返回结果中选择第一个可用的会议室
- 记录会议室 ID（omm_ 开头）

### Step 7: 创建日历日程

```bash
lark-cli calendar +create \
  --summary '晋升述职-技术部-张三' \
  --start '2026-06-12T14:00:00+08:00' \
  --end '2026-06-12T14:45:00+08:00' \
  --description $'述职人：张三（技术部）\n\n评委：李四、王五、赵六\n\n参与方式：\n- 线上：飞书会议\n- 线下：北京 XX 会议室' \
  --attendee-ids 'ou_xxx,ou_yyy,ou_zzz,omm_room_id' \
  --as user \
  --format json
```

**attendee-ids 组成：**
- 所有评委的 open_id（ou_）
- 述职人的 open_id
- 会议室 ID（omm_），如有线下参与者
- 如果多城市都有线下参与者，每个城市各预定一个会议室

**在群内发送最终确认：**

```bash
lark-cli im +messages-send \
  --chat-id 'oc_xxx' \
  --as bot \
  --markdown $'**述职评审已确认！**\n\n时间：{日期}（周X）{时间}\n地点：{会议室名称/线上}\n\n评委及参与方式：\n- {评委1}：线下 {城市}\n- {评委2}：线上\n- {评委3}：线下 {城市}\n\n日程邀请已发送，请各位查收日历。感谢大家的支持！'
```

## 异常处理

**评委查不到：** 提示用户确认姓名，建议提供工号或更精确的名字。

**无共同空闲时段：** 扩大搜索范围（更多天数），或建议用户指定特定日期。

**会议室全部被占：** 提示用户手动指定会议室，或建议换一个相近时段。

**权限不足：** 运行 `lark-cli auth login --scope "<缺失scope>"` 补充权限。

## 批量处理

如果用户一次提供多个述职人，**逐个执行完整流程**（Step 1 ~ Step 7），每完成一个汇报进度，全部完成后输出汇总报告。

### 批量进度跟踪

```
批量排期进度：
- [x] 1/3 张三（技术部）— 已完成：6/17 15:00
- [x] 2/3 陈七（产品部）— 已完成：6/18 10:00
- [ ] 3/3 刘八（设计部）— 进行中：等待投票
```

每完成一个述职人，向用户简要汇报：
- 最终时间
- 参与方式
- 群名和日程名

### 批量完成汇总

全部完成后，发送一份汇总报告（markdown 消息）：

```bash
lark-cli im +messages-send --as bot \
  --markdown $'**批量晋升述职排期完成！**\n\n共安排 {N} 场述职评审：\n\n| 述职人 | 部门 | 时间 | 会议室 | 参与方式 |\n|--------|------|------|--------|----------|\n| 张三 | 技术部 | 6/17 15:00 | 鼎好-12F-阿尔德 | 线上+线下 |\n| 陈七 | 产品部 | 6/18 10:00 | 鼎好-12F-欧姆 | 线上 |\n| 刘八 | 设计部 | 6/18 14:00 | 鼎好-15F-牛顿 | 线上+线下 |\n\n所有日程邀请已发送，各群聊已建立。'
```

### 批量优化建议

- **评委重叠时**：如果多个述职人共享相同评委，查询空闲时段时可以复用 `+suggestion` 结果，减少重复调用
- **会议室冲突**：多个述职排到相近时间时，注意避开同一会议室
- **并行建群**：可以一次性查找所有评委 open_id（Step 1），再逐个走后续流程，提升效率
