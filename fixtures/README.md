# Fixtures

这里放合成输入、期望输出和复验说明，不放客户端文件。

每个 fixture 至少说明：

- 对应 claim；
- 输入是合成还是实机；
- 单位；
- 期望输出；
- 哪种输出会推翻 claim；
- 哪些条件是测试注入。

fixture 不是“官方数据样本”。它只用于区分解释和检查实现。

当前：

- [C01-reel-drag](C01-reel-drag/README.md)：普通档曲线、末档和超载边界。
- [C02-gear-version](C02-gear-version/README.md)：装备版本、整轮与单独零件。
- [C03-break-report](C03-break-report/README.md)：断件、收竿和回执失败顺序。
