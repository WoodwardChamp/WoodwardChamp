# WoodwardChamp 机场周期账本：包年、按量与月付的 49 个同号仓导航（2026-12-22）

结论：先把月付、包年和不限时方案换算到同一时间与流量口径，再比较价格；测速只作对应日期和网络的记录。本页核对 **49 projects**（49 个 WoodwardChamp 同号仓），核验日期 2026-12-22；未实时的套餐价、有效期、设备限制、节点状态和库存均为 `unknown`。

> 阅读方法：下表先给周期问题，再给复盘方法；不把不同口径放在一张排行榜里。

## 首屏周期入口表（8 个主仓）

| 入口 | 它处理的周期问题 | 怎样复核测速 | 什么时候先停 |
|---|---|---|---|
| [miaolianyun-jichang（秒连云）](https://github.com/WoodwardChamp/miaolianyun-jichang) | 月付方案与历史 AnyTLS 节点记录 | 记录日期、地区、客户端与节点范围后复测同档 | 只有历史记录而无法确认当前套餐时先停 |
| [46-mesl-jichang（MESL）](https://github.com/WoodwardChamp/46-mesl-jichang) | 套餐、线路与购买边界 | 把线路说明与对应套餐行逐项对照 | 线路与套餐无法对应时先停 |
| [sanmao-jichang（三毛）](https://github.com/WoodwardChamp/sanmao-jichang) | 包年、月付与不限时的周期差异 | 统一到 12 个月和同一流量单位，再看总支出 | 有效期或折扣条件 unknown 时先停 |
| [yifen-jichang（一分）](https://github.com/WoodwardChamp/yifen-jichang) | 月付与一次性流量包 | 区分按月过期和按流量耗尽两种口径 | 把一次性包直接除以月份时先停 |
| [liangxinyun-jichang（良心云）](https://github.com/WoodwardChamp/liangxinyun-jichang) | 月付、一次性流量与设备数 | 同时记录设备数、流量与截止时间 | 设备限制 unknown 时先停 |
| [peiqian-jichang（赔钱）](https://github.com/WoodwardChamp/peiqian-jichang) | 流量计划、低倍率节点与历史测速 | 先看倍率权限与测试条件，再复查节点 | 把低倍率当速度排名时先停 |
| [saiboyun-jichang（赛博）](https://github.com/WoodwardChamp/saiboyun-jichang) | 套餐、价位与历史节点测量 | 读取测试日期、客户端和节点范围，记录复测差异 | 只有结论截图时先停 |
| [jichang-tuijian-2026（总表）](https://github.com/WoodwardChamp/jichang-tuijian-2026) | 14 个评测的横向导航 | 先从总表找候选，再回单仓找原始测速与套餐 | 用总表摘要替代单仓明细时先停 |

## 计费周期账本：先统一三个分母

| 口径 | 统一到什么单位 | 容易混淆的项 | 可复算记录 |
|---|---|---|---|
| 月付 | 每个 30 天周期的总价与流量 | 首月优惠与续费价混用 | 月价 × 周期；手续费 unknown 另记 |
| 包年 | 12 个月总价、总流量、设备上限 | 把年付直接除 12 当真实优惠 | 年总价 / 12；续费条件未知则标注 |
| 不限时 / 一次性 | 流量上限、有效期、单设备可用总量 | 把按量包当永久月包 | 总流量 / 实际月消耗；用完时间未知不补 0 |

## 测速复盘 SOP（四步）

1. **登记：** 记录测速日期、入口地区、客户端、协议/节点名与带宽口径（MB/s 或 Mbps）。
2. **分层：** 分别看全部节点、常用地区与单节点；不用一条最快节点代表整体。
3. **复测：** 同一时段与错峰时段各测 1 次；记录丢包、超时和失败率，单次数据不直接算稳定。
4. **回仓：** 回到单仓的测速方法或套餐页；方法或日期缺失时，写 unknown。

## 继续查还是先停：两个判断

- **适合继续查：** 已有 2–3 个候选方案，想把月付、包年、按量统一口径，并愿意用同条件复测核对测速的读者。
- **不适合继续查：** 只看单张速度图、要求当前库存或长期 SLA，或者无法接受节点在不同网络下表现不同的读者。
- **先停条件：** 计费周期、有效期、设备限制、节点范围和测试日期中任意一项不明，先把该字段标为 unknown。

## 周期复核 FAQ

**包年价换成月均后就能直接排名吗？** 不能直接排名；月均只是统一分母后的一个数，还要核对续费条件、有效期、流量内容与设备数。

**不限时流量包的失效条件通常查哪几项？** 查流量上限、是否限时、是否限设备以及套餐变更规则；页面未写明时，结论保持 unknown。

**节点数量多和测速表现好是一回事吗？** 不是；节点多描述供给数量，测速表现还受入口、地区、客户端、时间段和节点范围影响。

**测速图里的 MB/s 和 Mbps 能直接对比吗？** 不能；先核对单位并换算，再比同一时间、同一客户端和同一地区的结果。

**为什么同一机场两次测速会不一样？** 时段、地区、客户端、节点选择和网络负载都会改变结果；用多次复测和失败率记录，不用单次快照替代。

## 其余 41 个公开仓：逐项台账

首屏 8 个主仓 + 下表 40 个单仓 + 末尾 1 个历史状态仓 = 49 个现场核对的同号公开仓。

### 非首屏单仓索引（40）

| 仓库入口 | 阅读动作 |
|---|---|
| [09-flyingbird-jichang](https://github.com/WoodwardChamp/09-flyingbird-jichang) | 先核套餐、有效期与设备限制，再回测速方法和日期 |
| [11-fastlink-jichang](https://github.com/WoodwardChamp/11-fastlink-jichang) | 先看更新日期，再核套餐档位与设备数 |
| [12-jichang](https://github.com/WoodwardChamp/12-jichang) | 按周期口径读套餐，记录测速条件与复测差异 |
| [14-jichang](https://github.com/WoodwardChamp/14-jichang) | 先确认套餐档位，再对同一节点做复测 |
| [15-jichang](https://github.com/WoodwardChamp/15-jichang) | 先核套餐、有效期与设备限制，再回测速方法和日期 |
| [18-jichang](https://github.com/WoodwardChamp/18-jichang) | 先看更新日期，再核套餐档位与设备数 |
| [21-kukuyun-jichang](https://github.com/WoodwardChamp/21-kukuyun-jichang) | 按周期口径读套餐，记录测速条件与复测差异 |
| [22-nerwo-jichang](https://github.com/WoodwardChamp/22-nerwo-jichang) | 先确认套餐档位，再对同一节点做复测 |
| [23-jichang](https://github.com/WoodwardChamp/23-jichang) | 先核套餐、有效期与设备限制，再回测速方法和日期 |
| [25-jichang](https://github.com/WoodwardChamp/25-jichang) | 先看更新日期，再核套餐档位与设备数 |
| [26-galaxycloud-jichang](https://github.com/WoodwardChamp/26-galaxycloud-jichang) | 按周期口径读套餐，记录测速条件与复测差异 |
| [28-jichang](https://github.com/WoodwardChamp/28-jichang) | 先确认套餐档位，再对同一节点做复测 |
| [30-jichang](https://github.com/WoodwardChamp/30-jichang) | 先核套餐、有效期与设备限制，再回测速方法和日期 |
| [32-aladdinaladdin-jichang](https://github.com/WoodwardChamp/32-aladdinaladdin-jichang) | 先看更新日期，再核套餐档位与设备数 |
| [33-jichang](https://github.com/WoodwardChamp/33-jichang) | 按周期口径读套餐，记录测速条件与复测差异 |
| [35-sslinks-jichang](https://github.com/WoodwardChamp/35-sslinks-jichang) | 先确认套餐档位，再对同一节点做复测 |
| [38-jichang](https://github.com/WoodwardChamp/38-jichang) | 先核套餐、有效期与设备限制，再回测速方法和日期 |
| [39-jichang](https://github.com/WoodwardChamp/39-jichang) | 先看更新日期，再核套餐档位与设备数 |
| [42-jichang](https://github.com/WoodwardChamp/42-jichang) | 按周期口径读套餐，记录测速条件与复测差异 |
| [50-jichang](https://github.com/WoodwardChamp/50-jichang) | 先确认套餐档位，再对同一节点做复测 |
| [54-jichang](https://github.com/WoodwardChamp/54-jichang) | 先核套餐、有效期与设备限制，再回测速方法和日期 |
| [55--miaona-jichang](https://github.com/WoodwardChamp/55--miaona-jichang) | 先看更新日期，再核套餐档位与设备数 |
| [56--666-jichang](https://github.com/WoodwardChamp/56--666-jichang) | 按周期口径读套餐，记录测速条件与复测差异 |
| [alice-eryuan-jichang](https://github.com/WoodwardChamp/alice-eryuan-jichang) | 先确认套餐档位，再对同一节点做复测 |
| [beibei-jichang](https://github.com/WoodwardChamp/beibei-jichang) | 先核套餐、有效期与设备限制，再回测速方法和日期 |
| [biubiu-jichang](https://github.com/WoodwardChamp/biubiu-jichang) | 先看更新日期，再核套餐档位与设备数 |
| [candy-jichang](https://github.com/WoodwardChamp/candy-jichang) | 按周期口径读套餐，记录测速条件与复测差异 |
| [doraemon-jichang](https://github.com/WoodwardChamp/doraemon-jichang) | 先确认套餐档位，再对同一节点做复测 |
| [feituyun-jichang](https://github.com/WoodwardChamp/feituyun-jichang) | 先核套餐、有效期与设备限制，再回测速方法和日期 |
| [hongxing-jichang](https://github.com/WoodwardChamp/hongxing-jichang) | 先看更新日期，再核套餐档位与设备数 |
| [jisu123-jichang](https://github.com/WoodwardChamp/jisu123-jichang) | 按周期口径读套餐，记录测速条件与复测差异 |
| [jisucloud-jichang](https://github.com/WoodwardChamp/jisucloud-jichang) | 先确认套餐档位，再对同一节点做复测 |
| [kuiben-jichang](https://github.com/WoodwardChamp/kuiben-jichang) | 先核套餐、有效期与设备限制，再回测速方法和日期 |
| [mnkcloud-jichang](https://github.com/WoodwardChamp/mnkcloud-jichang) | 先看更新日期，再核套餐档位与设备数 |
| [nvenix-jichang](https://github.com/WoodwardChamp/nvenix-jichang) | 按周期口径读套餐，记录测速条件与复测差异 |
| [sanyuandian-jichang](https://github.com/WoodwardChamp/sanyuandian-jichang) | 先确认套餐档位，再对同一节点做复测 |
| [shanhai-jichang](https://github.com/WoodwardChamp/shanhai-jichang) | 先核套餐、有效期与设备限制，再回测速方法和日期 |
| [tag-jichang](https://github.com/WoodwardChamp/tag-jichang) | 先看更新日期，再核套餐档位与设备数 |
| [wugui-jichang](https://github.com/WoodwardChamp/wugui-jichang) | 按周期口径读套餐，记录测速条件与复测差异 |
| [yunfan-jichang](https://github.com/WoodwardChamp/yunfan-jichang) | 先确认套餐档位，再对同一节点做复测 |

### 历史状态暂存（1）

- [xinwei-jichang（历史状态）](https://github.com/WoodwardChamp/xinwei-jichang)：只保留入口，不进入首屏推荐；当前状态与测速日期按仓内页面核对。
