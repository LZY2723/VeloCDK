# VeloCDK 使用说明

面向服主的完整使用文档。

---

## 安装

1. 把 `VeloCDK-1.0.0.jar` 放入服务端 `plugins/` 目录
2. 重启服务器（或 `/reload confirm`）
3. 控制台显示 `Welcome!` 即安装完成

**环境要求**：Paper / Spigot / Purpur / Leaf 1.21 – 1.21.11，**Java 21+**。

首次启动会自动创建 `plugins/VeloCDK/codes.yml`。

---

## 命令总览

所有命令以 `/cdk` 开头，别名 `/vcdk`。

| 命令 | 说明 | 权限 |
|---|---|---|
| `/cdk help` | 显示帮助 | `velocdk.use` |
| `/cdk list` | 列出所有兑换码及状态 | `velocdk.use` |
| `/cdk info <兑换码>` | 详细信息（含命令列表与使用记录） | `velocdk.use` |
| `/cdk use <兑换码>` | 自行兑换 | `velocdk.use` |
| `/cdk add <兑换码> <命令> <次数>` | 创建兑换码 | `velocdk.admin` |
| `/cdk set count <兑换码> <数字\|inf>` | 设置可兑换次数 | `velocdk.admin` |
| `/cdk set time <兑换码> <数字> <min\|hour\|day>` | 设置有效期 | `velocdk.admin` |
| `/cdk remove <兑换码>` | 删除兑换码 | `velocdk.admin` |

---

## 创建兑换码

```
/cdk add <兑换码> <命令...> <次数>
```

- **命令**：直接书写，**不需要引号**，可以包含空格
- 多条命令用英文分号 `;` 分隔
- 命令中的 `%player%` 会替换为兑换玩家名
- **命令以控制台身份执行**
- **次数**：最后一个参数，正整数或 `inf`（无限制）

### 示例

```
/cdk add HelloWorld give %player% diamond 3 5
```
可使用 5 次，每次给 3 颗钻石。

```
/cdk add VIP give %player% diamond 1;say 欢迎 %player% 10
```
两条命令，可使用 10 次。

```
/cdk add Unlimited give %player% emerald 64 inf
```
无限制次数。

> 如果你习惯给命令加引号，插件也会自动剥离，两种写法等价：
> `/cdk add VIP "give %player% diamond 1;say 欢迎 %player%" 10`

### 兑换码命名规则

只允许**字母、数字、短横线**：`[A-Za-z0-9-]+`

| 兑换码 | 是否合法 |
|---|---|
| `HelloWorld` | 合法 |
| `SPRING-2025` | 合法 |
| `Hello_World` | 非法（下划线） |
| `中文兑换码` | 非法 |

查询不区分大小写（`/cdk use helloworld` 可用），但显示时保留你创建时的原始大小写。

---

## 设置次数与有效期

### 次数

```
/cdk set count <兑换码> <数字|inf>
```

```
/cdk set count HelloWorld 20
/cdk set count HelloWorld inf
```

### 有效期

```
/cdk set time <兑换码> <数字> <min|hour|day>
```

```
/cdk set time HelloWorld 5 min      # 五分钟后过期
/cdk set time HelloWorld 2 hour     # 两小时后过期
/cdk set time HelloWorld 1 day      # 一天后过期
```

过期后无法兑换。重新执行 `set time` 会以当前时间重新计算。

---

## 查看

### 列表

```
/cdk list
```

```
──────── 兑换码列表 (共2个) ────────
● HelloWorld 剩余 5 次 · 1小时59分钟59秒 后过期
● Infinite   剩余 ∞ 次 · 永不过期
────────
```

圆点颜色：绿色 = 可兑换，红色 = 已过期或已用尽。

### 详情

```
/cdk info <兑换码>
```

```
──────── 详细信息 ────────
兑换码  HelloWorld
状态    可兑换
剩余    4 / 5 次
过期    1小时59分钟59秒后
──────── 命令列表 ────────
 1. give %player% diamond 3
 2. say 欢迎 %player%
──────── 使用记录 ────────
总计 1 人 · 剩余 4 次
 1. Steve (2025-11-07 21:46:40)
────────
```

---

## 玩家如何兑换

两种方式，均需 `velocdk.use` 权限（默认所有玩家都有）：

### 1. 命令

```
/cdk use HelloWorld
```

### 2. 聊天框直接输入

玩家在聊天框发送 `HelloWorld`。插件识别后会：

- **取消这条消息**，其他玩家看不到（兑换码不会泄露）
- 在主线程执行奖励命令

> 只有**内容完全等于**某个兑换码的消息才会被拦截。
> 普通聊天，以及句中包含兑换码的消息（如"我想用 HelloWorld 兑换"），都不受影响。

---

## 兑换规则

兑换成功需同时满足：

1. 兑换码存在
2. 未过期
3. **该玩家此前未兑换过**（按 UUID 判定）
4. 剩余次数不为 0（`inf` 除外）
5. 至少绑定了一条可执行命令

失败时的提示：

| 情况 | 提示 |
|---|---|
| 兑换码不存在 | 兑换码不存在 |
| 已过期 | 兑换码已过期 |
| 该玩家已兑换过 | 你已经兑换过该兑换码了 |
| 次数用尽 | 兑换码使用次数已用尽 |
| 未绑定命令 | 兑换码配置有误 |

**兑换失败不消耗次数，也不发放任何物品。**

> `inf` 表示*全局*次数无限制，但"一人一次"限制依然生效。

---

## 权限

| 权限节点 | 默认 | 说明 |
|---|---|---|
| `velocdk.use` | 所有玩家 | 查看与兑换 |
| `velocdk.admin` | 仅管理员 | 创建、修改、删除 |

`/cdk` 命令本身**不设权限**，因此 `/cdk list`、`/cdk info`、`/cdk help` 对所有玩家可用；
管理类子命令在各自逻辑内单独校验权限。

---

## 数据文件

`plugins/VeloCDK/codes.yml`

```yaml
codes:
  HelloWorld:
    commands:
      - give %player% diamond 3
      - say 欢迎 %player%
    max-uses: 5
    used: 1
    expires-at: 1762500000000
usage:
  HelloWorld:
    - player: Steve
      uuid: 069a79f4-44e9-4726-a5be-fca90e38aaf5
      at: 1762480000000
```

| 字段 | 说明 |
|---|---|
| `commands` | 兑换后执行的命令，按顺序 |
| `max-uses` | 总次数，`-1` 表示无限制 |
| `used` | 已成功兑换次数 |
| `expires-at` | 过期时间戳（毫秒），`0` 表示永不过期 |
| `usage` | 使用记录（玩家名、UUID、时间） |

**写入采用原子替换**（临时文件 + 移动），中途崩溃不会损坏数据。
文件损坏时只记录警告，不会崩溃，也不会清空已有兑换码。

---

## 常见问题

**Q：兑换码会不会被其他玩家看到？**
不会。聊天兑换时消息会被立即取消，不广播。

**Q：玩家改名后，"一人一次"还生效吗？**
生效。判定基于 UUID，与名字无关。

**Q：多人同时兑换同一个码会不会超发？**
不会。实测 6 名玩家抢一个 3 次的兑换码，结果恰好 3 人成功。

**Q：某条奖励命令报错会影响其他命令吗？**
不会。单条命令失败只记录日志，其余命令继续执行。

**Q：能用于 Folia 吗？**
不能。插件在主线程执行命令派发，未适配 Folia 的区域化线程模型。

**Q：支持 1.20 吗？**
不支持。本插件基于 `api-version: 1.21`，已在 1.21 – 1.21.11 全部实测通过。
