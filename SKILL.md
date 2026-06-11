---
name: promotion-review-scheduler
version: 4.0.0
description: 自动化安排晋升述职排期工作流。通过飞书创建评审群聊、查询评委日程、智能推荐最优时段、发送通知并征询异议、预定会议室并创建日程。当用户提到"述职排期"、"晋升述职"、"安排述职"、"述职评审"时触发。
description_zh: 自动化安排晋升述职排期工作流。通过飞书创建评审群聊、查询评委日程、智能推荐最优时段、发送通知并征询异议、预定会议室并创建日程。
---

# 晋升述职排期工作流

通过飞书 lark-cli 自动完成：建群 → 查日程 → 推荐最优时段 → 群内通知征询异议 → 预定会议室 → 创建日程。

**核心理念：** 系统智能选出一个最优时段直接推荐，评委如有异议则调整，已读未回复视为同意，高效完成排期。

## 前置条件

- lark-cli（或 Bohr Claw / 龙虾等兼容 CLI 工具）已安装且 bot/user 身份均已认证
- 所需权限 scope：`contact:user:search`、`im:chat:create`、`im:chat:update`、`im:chat.members:write_only`、`im:message.send`、`im:message:readonly`（查已读状态）、`calendar:calendar.free_busy:read`、`calendar:calendar.event:create`、`calendar:calendar.room:read`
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
评委名单：李四，王五，赵六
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
- 搜索天数：默认未来 5 个工作日
- 群名/日程名格式：`晋升述职-{部门}-{姓名}`
- 异议等待超时：默认 30 分钟（可配置）

## 消息格式规范

**关键：所有 `--markdown` 消息必须使用 `$'...'` ANSI-C 引号**，确保 `\n` 被正确解析为换行。禁止使用 `'...\n...'`（单引号会输出字面 \n）。

正确写法：
```bash
lark-cli im +messages-send --chat-id 'oc_xxx' --as bot \
  --markdown $'**第一行**\n\n**第二行**\n- 列表项1\n- 列表项2'
```

错误写法（会显示字面 \n）：
```bash
lark-cli im +messages-send --chat-id 'oc_xxx' --as bot \
  --markdown '**第一行**\n\n**第二行**'
```

## 消息身份选择

- **建群**：必须用 `--as user`（bot 无法看到用户）
- **所有消息发送**（通知、跟进、确认等）：用 `--as bot`，消息显示为机器人发出，更专业
- **群管理操作**（建群、改名等）：用 `--as user`
- **查消息已读状态**：用 `--as bot`（仅 bot 可查）
- bot 需要先被拉入群才能发消息和查已读（见 Step 3）

## 工作流步骤

复制以下清单跟踪进度：

```
述职排期进度：
- [ ] Step 1: 解析输入 & 查找评委 open_id
- [ ] Step 2: 查询评委空闲时段，选出最优 1 个时段
- [ ] Step 3: 创建评审群聊 & 拉入 bot
- [ ] Step 4: 群内发送述职通知（推荐时段 + 征询异议）
- [ ] Step 5: 监听回复 & 检查已读状态（异议处理 / 已读默认同意）
- [ ] Step 6: 预定会议室（如有线下参与）
- [ ] Step 7: 创建日历日程 & 群内最终通知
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

### Step 2: 查询空闲时段 & 推荐最优时段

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
- **从返回结果中选 1 个最优时段**（优先选最早的工作日时段）
- 同时保留 1-2 个备选时段，以备异议时替换

**记录以下信息：**
- 推荐时段：日期、开始时间、结束时间、星期几
- 备选时段列表（如评委对推荐时段有异议时使用）

### Step 3: 创建评审群聊 & 拉入 bot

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
- bot 进群后，后续所有消息发送和已读状态查询均可用 `--as bot`
- 如果缺少 scope，运行 `lark-cli auth login --scope "im:chat.members:write_only"` 授权

### Step 4: 群内发送述职通知

向群内发送一条通知消息，告知推荐时段并征询异议。**不再使用多选项投票卡片**，改为直接推荐一个最优时段。

```bash
lark-cli im +messages-send \
  --chat-id 'oc_xxx' \
  --as bot \
  --markdown $'各位评审好，诚邀各位作为 **{姓名}** 同学（{部门}）述职评审嘉宾，参与此次述职。\n\n看了大家的日程，本次述职会时间暂定：\n\n**{日期}（周X）{开始时间}-{结束时间}**\n\n如果大家时间有冲突请及时反馈，我们及时调整～'
```

**记录发送后返回的 `message_id`（om_ 开头）**，Step 5 查已读状态需要。

**同时发送一条补充信息，说明参与方式偏好：**

```bash
lark-cli im +messages-send \
  --chat-id 'oc_xxx' \
  --as bot \
  --markdown $'另外，请各位告知参会方式偏好：\n- 线下（推荐，可选城市：北京 / 上海 / 宜宾 / 杭州）\n- 线上（飞书会议）\n\n请直接在群里回复即可，如："线下 北京" 或 "线上"'
```

### Step 5: 监听回复 & 检查已读状态

发送通知后进入**等待与观察**阶段。核心逻辑：

1. **有人提出时间冲突** → 用备选时段重新推荐，或重新查询空闲时段
2. **所有评委已读且无异议回复** → 视为同意，直接进入 Step 6
3. **部分评委未读** → 等待或发送提醒

#### 5.1 启动事件监听（感知异议回复）

```bash
lark-cli event consume im.message.receive_v1 --as bot \
  --timeout 30m \
  < <(tail -f /dev/null) \
  --jq 'select(.chat_id=="oc_xxx") | {sender: .sender_id, text: .content}'
```

> `event consume` 的 stdin EOF 会触发退出，必须用 `< <(tail -f /dev/null)` 保持 stdin 打开。

#### 5.2 检查消息已读状态

定期轮询通知消息的已读情况：

```bash
lark-cli im messages read_users \
  --params '{"message_id":"<通知消息的message_id>","user_id_type":"open_id"}' \
  --as bot \
  --format json
```

**返回字段说明：**
- `items[]` 数组包含所有已读用户的 `user_id` 和 `timestamp`
- 将已读 open_id 与评委 open_id 列表比对，得出谁已读、谁未读

#### 5.3 异议处理

**如果评委回复了时间冲突（如"这个时间不行"、"有冲突"、"换个时间"等）：**

1. 从备选时段中选择下一个推荐
2. 在群内发送调整通知：

```bash
lark-cli im +messages-send \
  --chat-id 'oc_xxx' \
  --as bot \
  --markdown $'收到反馈，调整述职时间：\n\n**新时间：{新日期}（周X）{新开始时间}-{新结束时间}**\n\n如仍有冲突请告知～'
```

3. 记录新消息的 `message_id`，重新进入 Step 5 监听循环

**如果所有备选时段都有冲突：**

```bash
lark-cli calendar +suggestion \
  --attendee-ids 'ou_xxx,ou_yyy,ou_zzz' \
  --duration-minutes 45 \
  --start '{扩展搜索范围}' \
  --end '{扩展搜索范围}' \
  --timezone 'Asia/Shanghai' \
  --as user \
  --format json
```

重新推荐并通知。

#### 5.4 已读默认同意判定

**判定条件（满足以下任一即可进入 Step 6）：**

- **条件 A：** 所有评委都已读通知消息，且在合理等待时间（如 5-10 分钟）后无人提出异议
- **条件 B：** 超过设定超时时间（默认 30 分钟），即使部分评委未读，也不再等待，向用户（HR）汇报情况后继续推进
- **条件 C：** 评委回复了参与方式（如"线下 北京"）但未对时间提出异议，视为同意

**发送超时提醒（如需要）：**

```bash
lark-cli im +messages-send \
  --chat-id 'oc_xxx' \
  --as bot \
  --markdown $'友情提醒：{姓名} 的晋升述职时间暂定 **{日期}（周X）{时间}**，如时间有冲突请尽快反馈哦～'
```

**向用户（HR）汇报决策：**

在进入 Step 6 之前，简要告知用户当前状态，如：
- "所有评委已读且无异议，准备创建日程"
- "评委 A 和 B 已读并同意，评委 C 未读但已超时 30 分钟，是否继续？"

### Step 6: 预定会议室

当有评委选择线下参与（或默认推荐线下）时，需要预定会议室。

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

### Step 7: 创建日历日程 & 群内最终通知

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

**在群内发送最终通知：**

```bash
lark-cli im +messages-send \
  --chat-id 'oc_xxx' \
  --as bot \
  --markdown $'**述职评审安排已确认！**\n\n时间：{日期}（周X）{时间}\n地点：{会议室名称/线上}\n\n评委及参与方式：\n- {评委1}：线下 {城市}\n- {评委2}：线上\n- {评委3}：线下 {城市}\n\n日程邀请已发送，请各位查收日历。感谢大家的支持！'
```

## 异常处理

**评委查不到：** 提示用户确认姓名，建议提供工号或更精确的名字。

**无共同空闲时段：** 扩大搜索范围（更多天数），或建议用户指定特定日期。

**所有评委均提出异议：** 重新查询更大范围的空闲时段，或请用户（HR）协调。

**会议室全部被占：** 提示用户手动指定会议室，或建议换一个相近时段。

**权限不足：** 运行 `lark-cli auth login --scope "<缺失scope>"` 补充权限。

**消息已读查询失败：** `im messages read_users` 仅 bot 可查且仅支持 7 天内自己发的消息，确保使用 `--as bot` 且消息未超过 7 天。

## 批量处理

如果用户一次提供多个述职人，**逐个执行完整流程**（Step 1 ~ Step 7），每完成一个汇报进度，全部完成后输出汇总报告。

### 批量进度跟踪

```
批量排期进度：
- [x] 1/3 张三（技术部）— 已完成：6/17 15:00
- [x] 2/3 陈七（产品部）— 已完成：6/18 10:00
- [ ] 3/3 刘八（设计部）— 进行中：等待已读确认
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
