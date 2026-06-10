# 飞书命令参考

本文档提供各步骤的详细命令参考和常见问题排查。

## 消息格式关键提醒

**所有 `--markdown` 必须使用 `$'...'` ANSI-C 引号**，否则 `\n` 会显示为字面文本：

```bash
# 正确 - 使用 $'...'，\n 会被解析为换行
lark-cli im +messages-send --chat-id 'oc_xxx' --as user \
  --markdown $'**标题**\n\n正文内容\n- 列表1\n- 列表2'

# 错误 - 使用 '...'，\n 会显示为字面 \n
lark-cli im +messages-send --chat-id 'oc_xxx' --as user \
  --markdown '**标题**\n\n正文内容'
```

**交互卡片** 使用 `--msg-type interactive --content '{...}'`，JSON 内不需要 `$'...'`。

## 用户查找

```bash
# 多人批量查找
lark-cli contact +search-user --queries '张三,李四,王五' --as user --format json

# 排除外部用户
lark-cli contact +search-user --query '张三' --as user --exclude-external-users --format json
```

## 日程查询

```bash
# 智能推荐共同空闲时段
lark-cli calendar +suggestion \
  --attendee-ids 'ou_aaa,ou_bbb,ou_ccc' \
  --duration-minutes 45 \
  --start '2026-06-11T09:00:00+08:00' \
  --end '2026-06-17T18:00:00+08:00' \
  --timezone 'Asia/Shanghai' \
  --as user --format json
```

## 群聊管理

```bash
# 创建群聊（推荐 user 身份，避免 bot 不可见问题）
lark-cli im +chat-create \
  --name '晋升述职-技术部-张三' \
  --type private \
  --users 'ou_xxx,ou_yyy,ou_zzz' \
  --as user --format json

# 修改群名（需要 im:chat:update scope）
lark-cli im +chat-update \
  --chat-id 'oc_xxx' \
  --name '新群名' \
  --as user

# 追加群成员
lark-cli im chat.members create \
  --chat-id 'oc_xxx' \
  --user-ids 'ou_new1,ou_new2' \
  --as user

# 把 bot 拉入群（需要 im:chat.members:write_only scope）
# app_id 通过 lark-cli config show 获取
lark-cli im chat.members create \
  --params '{"chat_id":"oc_xxx","member_id_type":"app_id"}' \
  --data '{"id_list":["cli_xxxxx"]}' \
  --as user
```

## 交互卡片模板

### 展示卡片（不含按钮，引导文字回复）

> **注意：lark-cli 不支持 `card.action.trigger` 事件回调，卡片按钮点击会报 200671 错误。因此卡片仅用于展示，投票通过文字回复收集。卡片中不要使用 `"tag": "action"` 按钮元素。**

```bash
lark-cli im +messages-send \
  --chat-id 'oc_xxx' --as user \
  --msg-type interactive \
  --content '{
    "config": {"wide_screen_mode": true},
    "header": {
      "title": {"tag": "plain_text", "content": "晋升述职投票 - {姓名}（{部门}）"},
      "template": "blue"
    },
    "elements": [
      {"tag": "div", "text": {"tag": "lark_md", "content": "请为 **{姓名}** 的晋升述职选择合适的时间段："}},
      {"tag": "hr"},
      {"tag": "div", "text": {"tag": "lark_md", "content": "**候选时段**\n1️⃣ {日期1} {时间1}\n2️⃣ {日期2} {时间2}\n3️⃣ {日期3} {时间3}"}},
      {"tag": "hr"},
      {"tag": "div", "text": {"tag": "lark_md", "content": "**参与方式**\n📍 线下（推荐）| 💻 线上（飞书会议）\n\n线下城市可选：北京 / 上海 / 宜宾 / 杭州"}},
      {"tag": "hr"},
      {"tag": "div", "text": {"tag": "lark_md", "content": "**👆 请直接在群里回复您的选择，格式示例：**\n> 1 线下 北京\n\n表示选择第1个时段、线下参会、在北京。"}}
    ]
  }'
```

### 卡片 header template 颜色

`blue`（投票）、`green`（确认）、`orange`（提醒/跟进）、`red`（紧急）

## 事件监听

```bash
# 后台监听目标群消息（自动感知新回复）
lark-cli event consume im.message.receive_v1 --as bot \
  --timeout 10m \
  < <(tail -f /dev/null) \
  --jq 'select(.chat_id=="oc_xxx") | {sender: .sender_id, text: .content}'

# 监听所有群消息（不过滤）
lark-cli event consume im.message.receive_v1 --as bot \
  --timeout 5m < <(tail -f /dev/null)
```

> stdin EOF 会触发退出，必须 `< <(tail -f /dev/null)` 保持打开。
> `--jq` 中 `.chat_id` 直接可用（flat schema，非 V2 envelope）。

## 消息发送（文本类）

```bash
# markdown 消息（注意 $'...'），优先用 --as bot
lark-cli im +messages-send --chat-id 'oc_xxx' --as bot \
  --markdown $'**标题**\n\n正文\n- 列表1\n- 列表2'

# 纯文本消息
lark-cli im +messages-send --chat-id 'oc_xxx' --as user --text '纯文本消息'

# 查看群消息
lark-cli im +chat-messages-list --chat-id 'oc_xxx' --as user \
  --sort desc --page-size 50 --format json
```

## 会议室预定

```bash
lark-cli calendar +room-find \
  --city '北京' \
  --min-capacity 3 \
  --max-capacity 8 \
  --slot '2026-06-12T14:00:00+08:00~2026-06-12T14:45:00+08:00' \
  --as user --format json
```

## 日历事件

```bash
# 创建事件（含评委 + 会议室）
lark-cli calendar +create \
  --summary '晋升述职-技术部-张三' \
  --start '2026-06-12T14:00:00+08:00' \
  --end '2026-06-12T14:45:00+08:00' \
  --description $'述职人：张三（技术部）\n\n评委：李四、王五\n\n参与方式：\n- 线上：飞书会议\n- 线下：北京 XX 会议室' \
  --attendee-ids 'ou_xxx,ou_yyy,omm_room_id' \
  --as user --format json

# 更新事件
lark-cli calendar +update \
  --event-id 'xxx' \
  --summary '新标题' \
  --add-attendee-ids 'ou_zzz,omm_room2' \
  --as user --format json
```

## 常见问题

**Q: 消息中显示字面 `\n` 而非换行？**
使用 `$'...\n...'` ANSI-C 引号，不要用 `'...\n...'` 单引号。

**Q: `+search-user` 返回空？**
确认使用 `--as user` 身份。尝试更短的关键词或加 `--exclude-external-users`。

**Q: `+chat-update` 报权限不足？**
运行 `lark-cli auth login --scope "im:chat:update"` 补充权限。

**Q: `+chat-create` 报 bot 不可见？**
改用 `--as user` 身份建群。

**Q: `+suggestion` 无结果？**
扩大 `--start`/`--end` 范围，或减少 `--duration-minutes`。

**Q: 事件监听立即退出？**
确保加了 `< <(tail -f /dev/null)` 保持 stdin 打开。

**Q: 卡片按钮点击报错 200671？**
lark-cli 事件总线不支持 `card.action.trigger`（卡片回调事件），即使飞书后台配置了长连接和回调订阅也无法接收。解决方案：卡片仅用于展示，不包含 `"tag": "action"` 按钮元素，投票改为文字回复收集。
