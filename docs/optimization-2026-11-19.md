# 2026-11-19 扫描：问题与优化步骤

只读扫描本仓库（不含 `vendor`）。总览见 [r2day/docs](https://github.com/r2day/docs/blob/main/architecture/2026-11-19-api-optimization.md)。

订单、支付、财务、会员、商品、供应链的模型库。order、pay、product、scm、member 等 API 都 require 本模块。

## 问题

### P1 同一笔订单的金额用了多种单位

`order/model.go` 的 `PriceInfo`：`OriginalPrice` 等是字符串，注释为单位元；`PayPrice` 是 `int64`，注释写明「单位：元，取整；非分」；`RealPrice` 是 `float64`，注释为单位元。`pay/model.go` 的 `PayAmount` 注释仍为单位分。`RefundInfo.TotalAmount` 注释为单位元。

取整后的 `PayPrice` 和带小数的 `RealPrice` 会差出分。pay-api 预下单用 `PayPrice`，回调应付优先 `RealPrice`（见 pay-api 的 `docs/optimization-2026-11-19.md`）。订单模型和支付流水的单位注释也不相同。

### P1 按订单号查询没有商户，也没有条数上限

`order/method.go`、`pay/method.go`、`categories/method.go` 的 `GetByOrderID` 只过滤 `identity.order_no`。`Find` 不会返回 `mongo.ErrNoDocuments`，这个分支不会走到。游标没有 `Close`，没有 `SetLimit`。订单号若不是全局唯一，会返回别的商户的单据。

### P2 `PendingApply` 的名字和返回值不一致

`order/model.go` 的 `PendingApply` 返回第一条 `RefundProcessed`（已审批），不返回 `RefundApplying`。`order/refund_test.go` 把这个行为固定下来了。order-api 和 pay-api 的退款在用它。不要改成返回「申请中」，除非那两个调用方一起改。

## 步骤

1. 定一种金额单位。建议入库存分（`int64`），展示时再换算。`PayPrice`、`RealPrice`、退款额用同一单位。改字段前先写清旧数据怎么迁移。pay-api 的金额比较用迁移后的字段。
2. `GetByOrderID` 增加商户条件，`SetLimit(2)`。0 条返回明确的未找到，2 条当数据错误。`defer cursor.Close`。删掉 `ErrNoDocuments` 分支，或改成 `FindOne`。
3. 给 `PendingApply` 改名，或在注释写明「返回已审批、尚未完成的申请」。保持现在的测试用例。
