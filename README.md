# 晋升述职排期 Skill

自动化安排飞书晋升述职排期的 QoderWork Skill。

## 功能

- 按姓名查找评委 open_id
- 查询所有评委共同空闲时段，智能推荐最优时段
- 自动创建评审群聊，发送通知征询异议（已读未回复视为同意）
- 有异议时自动调整时间并重新通知
- 共识达成后自动预定会议室、创建日程
- 支持批量安排多个述职人，完成后输出汇总报告

## 安装

### 方式 1：Clone 到 QoderWork skills 目录

```bash
git clone https://github.com/<你的用户名>/promotion-review-scheduler.git ~/.qoderwork/skills/promotion-review-scheduler
```

### 方式 2：.skill 文件

如果有 `.skill` 文件，在 QoderWork 里点击「Save skill」即可安装。

## 前置配置

### 1. 安装 lark-cli

```bash
npx @larksuite/cli@latest install
```

### 2. 配置飞书应用

```bash
lark-cli config init
```

按提示完成应用配置（需要飞书应用的 App ID 和 App Secret）。

### 3. 授权所需权限

运行以下命令，按提示扫码授权：

```bash
lark-cli auth login --scope "contact:user:search,im:chat:create,im:chat:update,im:chat.members:write_only,im:message.send,im:message:readonly,calendar:calendar.free_busy:read,calendar:calendar.event:create,calendar:calendar.room:read"
```

### 4. 飞书开发者后台配置

确保飞书应用已开启：

- **长连接模式**：应用设置 → 事件订阅 → 选择「长连接」
- **所需权限**：在飞书开放平台为应用添加上述 scope

### 5. Bohr Claw（龙虾）用户

本 Skill 兼容 Bohr Claw 等基于飞书 OpenAPI 的 CLI 工具。将命令中的 `lark-cli` 替换为 Bohr Claw 对应的命令前缀即可，其余参数和逻辑不变。

## 使用

安装完成后，在 QoderWork 里直接对话即可：

```
帮我安排张三的晋升述职，部门是技术部，评委是李四、王五、赵六
```

### 批量安排

```
评委：李四、王五、赵六
述职人：张三（技术部）、陈七（产品部）、刘八（设计部）
```

## 工作流程

```
Step 1  查找评委 open_id
Step 2  查询共同空闲时段，推荐最优 1 个时段
Step 3  创建评审群聊 + 拉 bot 入群
Step 4  群内发送述职通知（推荐时段 + 征询异议）
Step 5  监听回复 & 检查已读状态（异议处理 / 已读默认同意）
Step 6  预定会议室（线下参与者）
Step 7  创建日历日程 & 群内最终通知
```

## 已知限制

- **已读状态仅限 bot 消息**：`im messages read_users` 仅 bot 可查且仅支持最近 7 天内 bot 自己发的消息。
- **建群需用 user 身份**：bot 无法看到用户，建群必须用 `--as user`，建群后再把 bot 拉入群。
- **卡片按钮不可用**：lark-cli 事件总线不支持 `card.action.trigger`，本 Skill 使用 markdown 文本通知，不使用交互卡片。

## 更新

```bash
cd ~/.qoderwork/skills/promotion-review-scheduler
git pull
```

## License

Internal use only.
