# RF4 Client Behavior Evidence

RF4 4.0.25034 客户端行为的可复验证据。

每条证据围绕一个明确问题：客户端在这个机制里怎么运行，哪组输入能区分不同解释，结论在什么范围内成立，哪些部分还只是推断。

## 范围

当前覆盖：

- 鱼轮普通泄力、末档和超载阈值；
- 装备强度更新与版本刷新；
- 断件选件、上报和收竿顺序；
- 鱼力、线载、泄力门槛和部件阈值的区分；
- 客户端本地计算与服务端接口的边界。

后续可以继续加入搏鱼、咬钩、状态机、协议契约、静态数据和回归验证等命题。每个命题单独成 claim，不按研究时间堆在一起。

## 证据形式

每条 claim 至少包含：

- 一个可以被检验的行为结论；
- 一组能区分不同解释的输入和期望输出；
- 一个负例，或明确说明什么结果会推翻结论；
- 对服务端实现的含义；
- 未证明的部分。

证据等级分 `[事实]`、`[推断]`、`[假设]`。客户端行为、客户端上报、官方服务端裁决是三件不同的事，不能混写。

## 阅读入口

- [Claim 索引](claims/README.md)：按领域列出全部结论。
- [证据模型](docs/evidence-model.md)：claim 怎么组织、怎么判定。
- [版本锁定](docs/version-lock.md)：这批证据对应的客户端和社区提交。
- [客户端/服务端边界](docs/server-boundary.md)：哪些结论只属于客户端。
- [开放问题](docs/open-questions.md)：研究过但还没达到 claim 标准的问题。

## 内容

| 问题 | 证据 |
|---|---|
| 鱼轮普通档、末档和超载分别是什么 | [C01 鱼轮泄力](claims/C01-reel-drag/README.md) |
| 装备强度更新为什么不一定生效 | [C02 装备版本](claims/C02-gear-version/README.md) |
| 断件、脱钩、收竿的上报怎样进入服务端 | [C03 断件上报](claims/C03-break-report/README.md) |
| 鱼的动作和线载是不是服务端该复刻的 | [C04 鱼力与线载](claims/C04-fish-force/README.md) |

机器可读索引：[claims/index.json](claims/index.json)。

## 边界

这里保存的是客户端 4.0.25034 的可复验行为，不是官方服务端规范。

客户端这样算，不等于官方服务端也这样裁决。每条 claim 单独写“未证明”，并尽量把以下三层分开：

```text
客户端显示或本地计算
客户端向服务端上报什么
官方服务端收到后怎么裁决
```

仓库不保存：

- `GameAssembly.dll`、`global-metadata.dat`；
- 完整 IL、反编译正文、补丁版工具；
- 抓包原始字节、玩家存档、账号和本机路径；
- 官方服务端代码或未公开的服务端规则。

公开材料只保留行为结论、合成输入、期望输出和复验方法。

## 目录

```text
claims/        按主张组织，不按文件类型组织
  index.json   机器可读 claim 索引
  C01...       一个 claim 一个目录
fixtures/      合成输入、期望输出和复验说明
docs/          证据模型、版本、分类、边界和导航
studies/       跨多个 claim 的长报告，可选
templates/     claim 模板
schemas/       claim 元数据 schema
community/     对外引用和 Issue 证据胶囊
reviews/       提交前的审核清单和状态
```

## License

本仓库文档采用 [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/)（CC BY 4.0）。复验脚本如后续加入，另按 MIT 发布。原始客户端材料不随仓库分发。
