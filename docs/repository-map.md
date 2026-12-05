# 仓库结构

## 目录

```text
README.md
docs/
  evidence-model.md      证据等级、claim 状态和边界
  version-lock.md        客户端/社区对照版本
  server-boundary.md     客户端计算与服务端接口的分界
  claim-taxonomy.md      领域、ID 和多命题扩展规则
  repository-map.md      本文件

claims/
  README.md              全部 claim 的索引和状态
  index.json             机器可读索引
  C01-reel-drag/         一个主张一个目录；后续继续增加
  C02-gear-version/
  C03-break-report/
  C04-fish-force/

studies/                 可选的长报告，跨多个 claim
  README.md

fixtures/
  README.md              合成输入和期望输出的规则
  C01-reel-drag/         与 claim 对应的 fixture

templates/
  claim-template.md      新 claim 的模板

schemas/
  claim.schema.json      claim 元数据 schema

community/
  README.md              Issue 胶囊和引用方式

reviews/
  README.md              提交前的审核清单
```

## 为什么按 claim 组织

不按“源码目录”“分析日期”或“工具输出”组织，是因为读者真正要判断的是：

> 这句话能不能被一组输入检验？

一个 claim 目录包含它自己的问题、结论、对照、反例和边界。这样社区维护者可以从一个链接进入，不需要读完整研究日志。

## 新增 claim

1. 从 `templates/claim-template.md` 复制到 `claims/<ID>-<slug>/README.md`；
2. 填写 `claim.json`，选择 `domain`；
3. 把合成输入放在 `fixtures/<ID>-<slug>/`；
4. 在 `claims/README.md` 和 `claims/index.json` 同时登记；
5. 在 `reviews/` 记录谁审过、审到什么程度；
6. 只有 claim 完成审核后，才进入对外引用。

多个 claim 可以属于同一领域，不需要复制领域目录。领域只写入 `claim.json` 和索引，目录保持平铺，避免路径越来越深。

如果一个问题需要多个 claim 才能解释，建一个 `studies/<slug>/`，由 study 引用 claim，而不是把结论复制两份。

## 不进入仓库的内容

- 原始客户端文件；
- 完整 IL 和反汇编；
- 抓包原始字节；
- 玩家存档、账号、日志；
- 本机绝对路径和未脱敏的回执；
- 官方服务端代码。

这些内容只在本机保留。公开 claim 需要时，只写哈希、合成输入和复验方法。

## 命名

- claim ID：`C01`、`C02`，按稳定顺序，不按完成顺序重排。
- 目录：`C01-reel-drag`，短横线小写。
- fixture：`fixtures/C01-reel-drag/`，与 claim 同 ID。
- 社区链接：固定 commit 或 tag，不用 `main`。
