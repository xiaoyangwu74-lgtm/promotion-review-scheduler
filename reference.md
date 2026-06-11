# 飞书命令参考

本文档提供各步骤的详细命令参考和常见问题排查。

## 消息格式关键提醒

**所有 `--markdown` 必须使用 `$'...'` ANSI-C 引号**，否则 `\n` 会显示为字面文本：

```bash
# 正确 - 使用 $'...'，\n 会被解析为换行
lark-cli im +messages-send --chat-id 'oc_xxx' --as bot \
  --markdown $'**标题**\n\n正文内容\n- 列表1\n- 列表2'

# 错误 - 使用 '...'，\n 会显示为字面 \n
lark-cli im +messages-send --chat-id 'oc_xxx' --as bot \
  --markdown '**标题**\n\n正文内容'
```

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

**注意：** 从返回结果中选 1 个最优时段直接推荐，同时保留 1-2 个备选时段以备异议替换。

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

## 述职通知消息模板

**发送述职通知（推荐时段 + 征询异议）：**

```bash
lark-cli im +messages-send \
  --chat-id 'oc_xxx' --as bot \
  --markdown $'各位评审好，诚邀各位作为 **{姓名}** 同学（{部门}）述职评审嘉宾，参与此次述职。\n\n看了大家的日程，本次述职会时间暂定：\n\n**{日期}（周X）{开始时间}-{结束时间}**\n\n如果大家时间有冲突请及时反馈，我们及时调整～'
```

**发送参与方式征询：**

```bash
lark-cli im +messages-send \
  --chat-id 'oc_xxx' --as bot \
  --markdown $'另外，请各位告知参会方式偏好：\n- 线下（推荐，可选城市：北京 / 上海 / 宜宾 / 杭州）\n- 线上（飞书会议）\n\n请直接在群里回复即可，如："线下 北京" 或 "线上"'
```

**时间调整通知：**

```bash
lark-cli im +messages-send \
  --chat-id 'oc_xxx' --as bot \
  --markdown $'收到反馈，调整述职时间：\n\n**新时间：{新日期}（周X）{新开始时间}-{新结束时间}**\n\n如仍有冲突请告知～'
```

**超时提醒：**

```bash
lark-cli im +messages-send \
  --chat-id 'oc_xxx' --as bot \
  --markdown $'友情提醒：{姓名} 的晋升述职时间暂定 **{日期}（周X）{时间}**，如时间有冲突请尽快反馈哦～'
```

**最终确认通知：**

```bash
lark-cli im +messages-send \
  --chat-id 'oc_xxx' --as bot \
  --markdown $'**述职评审安排已确认！**\n\n时间：{日期}（周X）{时间}\n地点：{会议室名称/线上}\n\n评委及参与方式：\n- {评委1}：线下 {城市}\n- {评委2}：线上\n\n日程邀请已发送，请各位查收日历。感谢大家的支持！'
```

## 消息已读状态查询

```bash
# 查询 bot 发送的消息的已读用户（仅 bot 身份可用）
lark-cli im messages read_users \
  --params '{"message_id":"om_xxx","user_id_type":"open_id"}' \
  --as bot --format json
```

**限制：**
- 仅 bot 身份可查（`--as bot`）
- 仅能查 bot 自己发送的消息
- 仅支持最近 7 天内的消息
- 需要 `im:message:readonly` 或 `im:message` scope

**返回字段：**
- `items[]`：已读用户列表，每项含 `user_id`（open_id）和 `timestamp`（毫秒时间戳）
- `has_more`：是否有更多分页
- `page_token`：下一页标记

## 事件监听

```bash
# 后台监听目标群消息（感知异议回复 / 参与方式回复）
lark-cli event consume im.message.receive_v1 --as bot \
  --timeout 30m \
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
# markdown 消息（注意 $'...'），用 --as bot
lark-cli im +messages-send --chat-id 'oc_xxx' --as bot \
  --markdown $'**标题**\n\n正文\n- 列表1\n- 列表2'

# 纯文本消息
lark-cli im +messages-send --chat-id 'oc_xxx' --as bot --text '纯文本消息'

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

**Q: `+chat-create` 报 bot 不可见？**
改用 `--as user` 身份建群。

**Q: `+suggestion` 无结果？**
扩大 `--start`/`--end` 范围，或减少 `--duration-minutes`。

**Q: 事件监听立即退出？**
确保加了 `< <(tail -f /dev/null)` 保持 stdin 打开。

**Q: `read_users` 返回空或报错？**
确认使用 `--as bot` 身份，且查询的消息是 bot 自己发送的、不超过 7 天。需要 `im:message:readonly` scope。

**Q: bot 发消息报错 230002？**
bot 不在群内，需先通过 `im chat.members create` 将 bot 加入群（需 `im:chat.members:write_only` scope）。

**Q: 卡片按钮点击报错 200671？**
lark-cli 事件总线不支持 `card.action.trigger`（卡片回调事件）。本工作流已改为 markdown 文本消息通知，不再使用交互卡片按钮。
