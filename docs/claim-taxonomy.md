# Claim 分类

证据按 claim 组织。一个 claim 对应一个可检验的行为问题，不按研究时间或某次调查归档。

## 领域

每个 claim 有一个领域。领域只用于导航和审核，不改变 claim 的证据等级。

| 领域 | 回答什么 | 例子 |
|---|---|---|
| `mechanics` | 客户端本地机制和计算 | 泄力曲线、鱼力、咬钩状态、装备磨损 |
| `protocol` | 客户端和服务端交换什么，事件顺序是什么 | 断件上报、收竿与结算顺序、字段形状 |
| `data` | 静态数据的身份、字段、单位和版本 | 装备属性、鱼种表、生成规则 |
| `state` | 客户端本地状态和持久化边界 | 钓组状态、缓存刷新、离场状态 |
| `boundary` | 哪些结论只属于客户端，哪些需要服务端证据 | 客户端物理与服务端裁决 |
| `verification` | 已修问题的正对照和回归证据 | 已关闭 Issue 的复验 |

领域是开放的，但新增领域要先在本文登记，不能临时造一个目录。

## Claim ID

- 格式：`C` + 两位数字，例如 `C01`；
- ID 一旦分配就不复用，不按完成顺序重排；
- 一个 claim 只回答一个行为问题；
- 一个 claim 可以关联多个 Issue，但 Issue 不是 claim 的主键；
- 跨领域的 claim 只选一个主领域，其余写在“关联”。

不预留空 ID。当前只有 C01–C04，后续按需要递增。

## 一个 claim 的最小结构

```text
claims/C05-short-name/
  README.md       公开 claim 页面
  claim.json      机器可读元数据
  technical.md    可选，入口和更细的技术记录
  fixtures/       可选的合成输入
```

不是每个 claim 都必须有 `technical.md`。公开页面必须能独立解释结论；技术细节不能成为唯一证据。

## 多命题时怎么扩展

- 新增 claim：复制 `templates/claim-template.md`，分配新 ID；
- 新增领域：先在本文登记，再在 `claims/index.json` 使用；
- 同一领域多个 claim：继续平铺在 `claims/` 下，靠 `domain` 和索引分组，不另建嵌套目录；
- 长报告：放 `studies/`，claim 页面只放结论、决定性对照和链接；
- 已关闭问题：可以做成 `verification` 领域的正对照，不要重新当成开放缺口。

## 索引

- 人读：[claims/README.md](../claims/README.md)
- 机器读：[claims/index.json](../claims/index.json)

新增、移动、废弃 claim 时，两处同时更新。
