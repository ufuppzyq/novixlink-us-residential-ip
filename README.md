# NovixLink 怎么样：四条美国线里哪条是真家宽？月付多少钱、能不能退款？（附全套餐价格与线路实测整理）

NovixLink（诺联主机）是 2026 年 6 月前后上线的新商家，卖美国、德国、加拿大的 VPS，最受关注的是那批标着“双 ISP 住宅 IP”的美国套餐。四条美国线里，只有 COX 系列是跟 Cox Communications 直签的真家宽；NTT 和 GTT 由 NTT America、GTT 供货，本质是机房 IP，只是部分数据库会把它们识别成 ISP 或家宽；CG 走 Cogent 的 ISP 住宅 IP，完全不做中国大陆优化。

截至 2026 年 11 月的第三方收录，能随时下单的只有 NTT 和 GTT 的 Lite、Basic 两档，CG 与 COX 四档全部售罄，NTT 的 Pro、Ultra 库存极少。全部以加元结算，NTT Lite 7.99 加元/月，COX 入门 19.99 加元/月。退款政策也分成两套：常规 VPS 购买起 24 小时内可申请全额原路退款，COX 家宽不适用。

## 选购速览

> 多数人买 **NTT Lite**：7.99 加元/月，1 核 768MB、500GB 流量、100Mbps，回程走 9929 和 CMIN2，做 AI、流媒体和普通账号够用。
> 需要真家宽属性养号，看 **COX Lite**（19.99 加元/月），但当前四档售罄，而且买了不退。
> 只要海外大带宽、不在乎国内延迟，看 **CG Lite**（5.99 加元/月，1000GB，端口 1Gbps），同样售罄。
> 要欧洲节点，德国法兰克福 3.99 加元/月起。

👉 [查看 NTT 系列当前价格与库存](https://novixlink.com/aff.php?aff=787)

## 全套餐价格表

价格单位均为加元（CAD），综合官网当前页面与 2026 年 11 月的第三方收录；库存变动快，下单前以购物车显示为准。

**美国 NTT（LAX-CUPN）与 GTT（LAX-CUPG）**

两条线配置和价格完全一致，都由上游运营商供货并自带中国大陆优化带宽。GTT 官方在 9 月底的年付活动公告里提到当时没有新购库存，11 月的第三方收录仍列出四档，能不能开单建议先问客服。

| 套餐 | 配置 | 带宽 / 流量 | 价格（CAD/月） | 库存 | 购买 |
| --- | --- | --- | --- | --- | --- |
| NTT Lite | 1核 / 768MB / 10GB | 100Mbps / 500GB | $7.99 | 充足 | [ 购买](https://novixlink.com/aff.php?aff=787) |
| NTT Basic | 1核 / 1GB / 10GB | 125Mbps / 1000GB | $12.99 | 充足 | [ 购买](https://novixlink.com/aff.php?aff=787) |
| NTT Pro | 2核 / 2GB / 30GB | 150Mbps / 2000GB | $19.99 | 极少 | [ 购买](https://novixlink.com/aff.php?aff=787) |
| NTT Ultra | 4核 / 4GB / 40GB | 200Mbps / 4000GB | $38.99 | 极少 | [ 购买](https://novixlink.com/aff.php?aff=787) |

**美国 CG（LAX-BGP）与 COX（LAS-COX）**

CG 是 Cogent 供的 ISP 住宅 IP，端口上限最高 2Gbps，明确不做中国大陆优化；COX 是与 Cox Communications 直签的真家宽，带宽统一 100Mbps，但流量配额是全场最高。

| 线路 · 套餐 | 配置 | 带宽 / 流量 | 价格（CAD/月） | 库存 | 购买 |
| --- | --- | --- | --- | --- | --- |
| CG Lite | 1核 / 768MB / 10GB | 1Gbps / 1000GB | $5.99 | 售罄 | [ 查看](https://novixlink.com/aff.php?aff=787) |
| CG Basic | 1核 / 1GB / 10GB | 1.25Gbps / 2000GB | $9.99 | 售罄 | [ 查看](https://novixlink.com/aff.php?aff=787) |
| CG Pro | 2核 / 2GB / 30GB | 1.5Gbps / 4000GB | $18.99 | 售罄 | [ 查看](https://novixlink.com/aff.php?aff=787) |
| CG Ultra | 4核 / 4GB / 40GB | 2Gbps / 8000GB | $33.99 | 售罄 | [ 查看](https://novixlink.com/aff.php?aff=787) |
| COX Lite | 1核 / 768MB / 10GB | 100Mbps / 2000GB | $19.99 | 售罄 | [ 查看](https://novixlink.com/aff.php?aff=787) |
| COX Basic | 1核 / 1GB / 10GB | 100Mbps / 4000GB | $24.99 | 售罄 | [ 查看](https://novixlink.com/aff.php?aff=787) |
| COX Pro | 2核 / 4GB / 30GB | 100Mbps / 8000GB | $34.99 | 售罄 | [ 查看](https://novixlink.com/aff.php?aff=787) |
| COX Ultra | 4核 / 8GB / 40GB | 100Mbps / 16000GB | $59.99 | 售罄 | [ 查看](https://novixlink.com/aff.php?aff=787) |

**德国法兰克福（FRA-IDC）与加拿大多伦多（YYZ-BF）**

德国是纯 IDC 机房产品，三网回程 AS9929；加拿大是 Beanfield 供的双 ISP 家宽 IP，200Mbps 上下行，2026 年 11 月 27 日才上线，不含中国大陆优化。

| 地区 · 套餐 | 配置 | 带宽 / 流量 | 价格（CAD/月） | 库存 | 购买 |
| --- | --- | --- | --- | --- | --- |
| 德国 Lite | 1核 / 768MB / 10GB | 100Mbps / 500GB | $3.99 | 在售 | [ 购买](https://novixlink.com/aff.php?aff=787) |
| 德国 Basic | 1核 / 1GB / 10GB | 125Mbps / 1000GB | $6.99 | 在售 | [ 购买](https://novixlink.com/aff.php?aff=787) |
| 德国 Pro | 2核 / 4GB / 30GB | 150Mbps / 2000GB | $12.99 | 在售 | [ 购买](https://novixlink.com/aff.php?aff=787) |
| 德国 Ultra | 4核 / 8GB / 40GB | 200Mbps / 4000GB | $24.99 | 在售 | [ 购买](https://novixlink.com/aff.php?aff=787) |
| 加拿大 Lite | 1核 / 768MB / 10GB | 200Mbps / 1000GB | $24.99 | 新上线 | [ 购买](https://novixlink.com/aff.php?aff=787) |
| 加拿大 Basic | 1核 / 1GB / 10GB | 200Mbps / 2000GB | $29.99 | 新上线 | [ 购买](https://novixlink.com/aff.php?aff=787) |
| 加拿大 Pro | 2核 / 2GB / 30GB | 200Mbps / 4000GB | $45.99 | 新上线 | [ 购买](https://novixlink.com/aff.php?aff=787) |
| 加拿大 Ultra | 4核 / 4GB / 40GB | 200Mbps / 8000GB | $85.99 | 新上线 | [ 购买](https://novixlink.com/aff.php?aff=787) |

德国四档的价格来自 10 月的测评收录，官网 9 月底的活动页显示该系列最低档月付折后为 4.99 加元，两处口径不一致，下单页为准。加拿大四档在 11 月底的测评与 12 月初的报道里价格一致，但上线时间短，促销和库存都可能调整。

## “真家宽”和“伪家宽”差在哪

这四条美国线被宣传成同一类产品，实际来源完全不同。

NTT 和 GTT 是机房 IP。测评里那台 NTT Basic 的国际互联延迟低于 1ms，说明机器就在机房里，上游是 NTT America 和 GTT 的骨干网。它们被部分数据库标成 ISP 或家宽，是因为上游运营商本身在 IP 库里属于 ISP 段，而不是因为接了家庭宽带。

CG 用的是 Cogent 供的 ISP 住宅 IP，官网明确写着“无中国大陆优化”，并建议对延迟敏感的用户自己配跨境加速。它的定位是给亚马逊、TikTok、Instagram 这类电商和社媒账号用，优点是端口大、流量多、价格低。

COX 才是真家宽。有测评作者查到 IP 归属 AS22773 Cox Communications，定位拉斯维加斯，商家与 Cox 直接签的是商业套餐。Cox Communications 成立于 1962 年，是美国最大的私人宽带公司之一。这类 IP 在数据库里的“住宅”属性来自运营商本身，不是靠广播段伪装的。

加拿大线同理，走的是本土光纤运营商 Beanfield 的原生静态家宽 IPv4，双 ISP 属性，但同样没有中国大陆优化。

德国线是纯机房产品。商家自己也没把它包装成住宅 IP，数据库大多判为机房或商业带宽，只有个别库认为是从香港广播过去的家庭带宽。

一句话区分：想要 IP 库里的住宅标签去做账号，只有 COX 和加拿大线是真的；想要一个便宜的美国 IP 做落地，NTT/GTT 够用；想要海外大带宽，CG 最划算。

## 线路实测：9929/CMIN2 和普通 163 线路都出现过

NTT 那台 6 月的测评机走的是标准优化线路。去程电信 163、联通 4837、移动 CMI，回程电信 9929、联通 9929、移动 CMIN2。代价是延迟偏高：以上海为例，电信比常见的 9929/CMIN2 线路机高约 20ms，联通高约 120ms，移动高约 10ms。但延迟稳定，基本不丢包，三网全天包括晚高峰单线程能跑 40–60Mbps，端口是 70Mbps。

另有一台归属 AS174 Cogent 的样本，回程脚本在北京、上海、广州、成都四组都识别为电信 163、联通 4837、移动 CMI 的普通线路，不是 9929/CMIN2。这台机器 Bench.sh 多节点能到 95–103Mbps，香港节点只有 4Mbps 左右。由于没有订单和产品系列的对应关系，不能把它归进 NTT 或 GTT，也不能据此说商家宣传失实。但它提醒了一件事：同一个品牌下不同系列、不同批次的线路可能不一样，买完自己复测一次。

COX 的国内直连基本不能用，三网都绕，测评作者的建议是前置一台线路机中转。用洛杉矶的优化线路机对拉，iperf3 单线程能跑到 88–92Mbps，RTT 约 7.6ms，100Mbps 端口能跑满。

德国线的表现比官方描述还好。国内平均延迟约 165ms，普通欧洲机房常在 200ms 以上。实测电信回程 AS10099+AS9929、联通回程 AS9929、移动回程 AS9929、移动去程 CMIN2，晚高峰去程没有明显丢包。国内单线程下载约 40Mbps、上传约 80Mbps，海外节点约 90Mbps。

加拿大线走 Beanfield 普通国际带宽，三网都没有中国大陆优化，联通延迟最高、电信丢包最多，香港节点只有 3–4Mbps。

## IP 质量：干净的和被标风险的都出现过

COX 那台样本的数据很漂亮。ipinfo、ip-api、ipregistry、ipdata 都把使用类型标为 isp，ip2location 标商业；信任得分 100，VPN、代理、欺诈、滥用全部为 0，91 项黑名单里没有记录；Cloudflare 检测的真人流量占比 84%。流媒体方面 Netflix、Disney+、YouTube Premium、Amazon Prime、HBO Max、Hulu、ESPN+ 全部解锁，ChatGPT、Gemini、Claude、Reddit 也能用。

短板同样具体：Google 搜索可行性检测为 NO，Bing 识别为美国区但标了 Risky，Spotify 注册失败，DAZN 失败，Starz、Crackle、Popcornflix、Meta AI 报错。拿它做谷歌搜索或注册 Spotify 会碰壁。

同一篇测评的评论区里有人提到，用第三方 IP 检测工具查这台机器会显示不少欺诈标记。这个分歧在另一台样本上更明显：IPinfo、ipregistry、ipapi 标家宽，IP2Location 标商业/机房；IP2Location、Scamalytics、AbuseIPDB 风险值都是 0，但 IPQS 给了 75 分、标为可疑 IP，代理和 VPN 都勾了“是”；439 项黑名单聚合里有 20 项已标记、1 项进黑名单。

这说明“双 ISP 住宅 IP”不等于全平台无风控。不同数据库的判断标准不一样，注册某个具体平台前，最好先用月付最小档验证一遍。

德国线的 IP 纯净度不错，脚本判为德国原生，能解锁德国 Netflix 和部分德国流媒体，TikTok 判为美区。多数数据库认为它是机房 IP，ping0 也判为 IDC 广播，这跟产品定位一致。

## 买之前要知道的几件事

**COX 不退款。** 常规 VPS 的政策是购买起 24 小时内可申请全额原路退款，前提是 IP 没有被特定国家阻断、没有滥用行为、没有违反服务条款。COX 家宽明确不适用：官方说法是开通即占用稀缺 IP 和带宽资源，除非服务未正常开通、交付内容与订单描述明显不符，或经技术核查确认属于商家侧无法修复的问题，否则不退款。想试 COX，先买最小档月付，不要一上来年付。

👉 [下单前先看一眼 NTT 系列的实时价格](https://novixlink.com/aff.php?aff=787)

**COX 有过整段送中。** 产品上线不久，整个 IP 段被 Google 判定为中国大陆，商家后来把段拉了回来。商家说法是首次会整段送，之后只会因为自身使用不当导致单 IP 送中，不会被邻居连坐。这个说法没法靠一次测试验证，IP 标记会随使用情况和数据库更新变化。NTT 这类产品同样存在送中风险。

**邻居会折腾。** 价格低，用户杂，有用户反映配置一直被 steal，遇到这种情况开工单能解决，但需要时间。

**性能别高估。** NTT 机器是 EPYC 7452，IO 限制得比较死，测评作者的判断是“能用”的程度，内存也没开气球回收。COX 的 Lite 只有 768MB 内存，测评作者的建议是只当落地机，不要跑重要服务。德国最低配装完宝塔和默认 LNMP 后剩 293MB 内存、12GB 硬盘，轻量站可以，WordPress 大型站建议 1GB 以上。

**稳定性有一次记录。** 有测评作者写了自己两个月的使用情况：只遇到一次线缆故障导致宕机十多小时，商家给受影响用户补了 7 天时长，其余时间稳定。这是单个用户的记录，不是普遍结论。

## 按场景选档位

只需要一个美国 IP 做 AI 工具、流媒体解锁、一般账号注册：NTT Lite，7.99 加元/月，500GB 流量对这类用途绰绰有余，回程还有 9929 和 CMIN2。

要回国速度、能接受 150–200ms 的延迟：NTT 或 GTT 的 Lite/Basic。两条线配置价格一样，用 GTT 是为了把账号分散到不同 IP 来源，降低集中风险。

纯海外业务、要大带宽和大流量、不用管国内访问：CG。Lite 5.99 加元就给 1000GB 和 1Gbps 端口，四档里性价比最高，但目前售罄，只能等补货。

要住宅 IP 属性做电商或社媒账号：COX。19.99 加元/月的价格在真家宽里算低的，2000GB 流量也够，代价是不可退款、国内直连不可用、要配中转。

要欧洲节点建站或做欧洲业务：德国 Lite 3.99 加元/月。三网回程 AS9929，国内延迟 165ms 左右，比普通欧洲机房好一截，768MB 内存只适合轻量站。

要加拿大 IP：YYZ-BF 系列，24.99 加元/月起，200Mbps 带宽，但没有中国大陆优化，国内访问体验一般。

👉 [从 NTT Lite 月付开始验证线路和 IP](https://novixlink.com/aff.php?aff=787)

## 下单前最后确认

先确认系列名。NTT、GTT、CG、COX 四条线的定位差别很大，别只看价格，购物车里要看清是 LAX-CUPN、LAX-CUPG、LAX-BGP 还是 LAS-COX。

再确认库存和实时价。CG 和 COX 目前四档全售罄，NTT 的 Pro、Ultra 库存极少，页面上的价格和库存随时会变，加元结算，支持支付宝和微信。

最后确认退款条款。常规 VPS 的 24 小时窗口从购买时间算，IP 被特定国家阻断不在退款范围内；COX 基本不退。第一次买，月付最小档验证一轮，比年付赌一把稳。

👉 [打开 NovixLink 套餐页核对实时库存](https://novixlink.com/aff.php?aff=787)
