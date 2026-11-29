# 燃气合约的代购权、周内换量和计划外计费

本项目的资料台提供演练使用的合成记录。源记录按各提供方原样保留。

使用 Node.js 22，无 npm 第三方依赖。执行 `npm test` 检查记录结构和资料接口，执行 `npm start` 在本地启动资料台。
默认监听本机 8090 端口，可用环境变量 `PORT` 改端口。向根路径或 `/records` 发送 GET 可查可用资料名称，`/records/<名称>` 返回该类原始记录的 JSON 数组。

## 来源记录

- `data/mandates.json`。委托方对园区代购的范围，max 为立方米。字段为 `id`, `tenant`, `site`, `from`, `until`, `max`, `revision`。
- `data/nominations.json`。上游收到的定额，receipt 是供方给的关联键。字段为 `id`, `mandate`, `day`, `amount`, `receipt`, `state`。`mandate` 引用 `mandates` 的记录标识。
- `data/trades.json`。周内更换本来可交付的量，需要三方确认。字段为 `id`, `from`, `to`, `volume`, `seller`, `recipient`, `supplier`。`from` 引用 `nominations` 的记录标识。`to` 引用 `nominations` 的记录标识。
- `data/measurements.json`。计量方原始记录，total 无法从一笔合并读数推定各户的份量。字段为 `id`, `day`, `composite`, `sites`, `volume`, `type`。
- `data/tariffs.json`。站点报价按法定用户区分，金额均为每立方米的分。字段为 `id`, `site`, `contract`, `regular`, `overage`, `swap`, `day`。
- `data/supply-reports.json`。上游就实际供气出具修订回执，corrects 可指向同一原回执的旧版本。字段为 `id`, `nomination`, `trade`, `revision`, `kind`, `quantity`, `at`, `corrects`。`nomination` 引用 `nominations` 的记录标识。
- `data/billing-notes.json`。厂商会计发出的周期关账与收到分户报告的声明。字段为 `id`, `site`, `composite`, `measurement`, `kind`, `at`, `settledScope`, `settledCents`。`settledScope` 是该周期内已经完成分户和结算的其他时段，`settledCents` 是其已结金额，单位为分。`measurement` 引用 `measurements` 的记录标识。

`id` 是资料台记录标识。业务系统的编号和回执序号按各来源声明的范围解释。
