# f9z

订单、支付、财务、会员、商品、门店、供应链的模型。order、pay、product、scm、member 等 API 引用本模块。

金额字段的单位不一致：`PayPrice` 注释为取整后的元，支付流水 `PayAmount` 注释为分。见 [docs/optimization-2026-11-19.md](docs/optimization-2026-11-19.md)。

## 优化（2026-11-19）

问题和改造步骤见 [docs/optimization-2026-11-19.md](docs/optimization-2026-11-19.md)。总览在 [r2day/docs](https://github.com/r2day/docs/blob/main/architecture/2026-11-19-api-optimization.md)。
