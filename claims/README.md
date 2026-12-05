# Claim 索引

这个索引会继续增长。当前只有四个 claim，不代表仓库只服务这四个命题。

## 按领域

### mechanics

| ID | 主张 | 状态 | 关联 |
|---|---|---|---|
| [C01](C01-reel-drag/README.md) | 普通泄力是 1.5 次方曲线，末档与超载阈值分开 | verified | #402 |

### data

| ID | 主张 | 状态 | 关联 |
|---|---|---|---|
| [C02](C02-gear-version/README.md) | 客户端按装备版本决定是否使用新强度 | verified | #153 |

### protocol

| ID | 主张 | 状态 | 关联 |
|---|---|---|---|
| [C03](C03-break-report/README.md) | 断件由客户端选件并上报，服务端按上报事件处理 | verified | #3 / #573 / #493 |

### boundary

| ID | 主张 | 状态 | 关联 |
|---|---|---|---|
| [C04](C04-fish-force/README.md) | 鱼力、线载、泄力、部件阈值是四个不同的量 | verified | #139 / #146 |

### 尚未使用的领域

`state`、`verification` 已登记，但还没有 claim。它们不是空的占位 claim，只表示后续可以往这两个方向发展。

## 机器可读索引

[claims/index.json](index.json)

新增、移动或废弃 claim 时，同时更新本页和 JSON。

## 还没形成 claim 的问题

见 [开放问题](../docs/open-questions.md)。`draft` 或研究笔记不能直接当结论引用。

## 扩展规则

- 新 claim 用下一个未占用的 ID，不按主题重编号；
- 一个 claim 一个目录；
- 领域写在 `claim.json` 和本页对应分组；
- 长分析放 [studies](../studies/README.md)，claim 页面只保留结论和决定性对照；
- 已关闭的问题可以进入 `verification` 领域，不重新当成开放缺口。
