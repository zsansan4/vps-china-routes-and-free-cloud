# 中文 VPS 回国线路与免费云资源速查目录

面向中文用户的 VPS 速查目录：回国线路怎么选、BBR 怎么开、免费云 / CDN / VPS 有哪些坑、免费 AI 额度怎么分辨。内容根据 [VPS录](https://vpslu.com) 已发布的指南和汇总页整理，属于资料整理，不是单机实测；线路表现因地区和机房而异，免费档规则也可能调整，请以官网和自己机器的实际结果为准。

## 目录

- [一、回国线路选型](#一回国线路选型)
- [二、BBR 开启速查](#二bbr-开启速查)
- [三、下单前测试](#三下单前测试)
- [四、免费云、CDN 与 VPS 避坑](#四免费云cdn-与-vps-避坑)
- [五、便宜年付 VPS 避坑](#五便宜年付-vps-避坑)
- [六、免费 AI 额度速查](#六免费-ai-额度速查)
- [七、免费云托管与 PaaS 额度（2026-12-24 更新）](#七免费云托管与-paas-额度2026-12-24-更新)
- [八、静态站免费托管对比（2026-12-25 更新）](#八静态站免费托管对比2026-12-25-更新)

## 一、回国线路选型

原则：线路是为某个运营商优化的，你家宽带是哪家，就优先看哪家的线路。

| 线路 | 归属 | 定位 | 优先适合 |
|---|---|---|---|
| CN2 GIA | 中国电信 CN2（AS4809） | 电信精品线路，商家标注多指去回程尽量走 CN2 | 电信宽带 |
| 9929 | 中国联通 AS9929 | 联通精品承载网 | 联通宽带 |
| 4837 | 中国联通 AS4837（169 骨干） | 联通普通骨干 | 联通宽带，预算优先 |
| CMIN2 | 中国移动国际 AS58807 | 移动精品线路，区别于普通 CMI（AS58453） | 移动宽带 |

看标注时注意：

- 去程是你家到 VPS 的方向，回程是 VPS 回到你家的方向，两边可以走不同的网。
- 只写“CN2”不写方向的，要问清是去程、回程还是双程。
- “三网优化”要落到每家分别走什么。
- 标注 9929 时应能在路由里看到 AS9929；标注 CMIN2 时应能看到 AS58807。
- 只做海外业务或只挂探针，普通线路就够。

延伸阅读：

- [回国线路怎么选：CN2 GIA、9929、4837、CMIN2 分别适合电信、联通、移动哪家](https://vpslu.com/reviews/china-return-route-cn2-9929-4837-cmin2-guide.html)
- [2026 VPS 回国线路怎么选：CN2 GIA、9929、CMIN2 和普通线路的区别](https://vpslu.com/reviews/cn2-gia-9929-cmin2-line-guide.html)

如果想看一台标注了双向三网精品的美西机器，可以对照 2026-12-26 核对的现货整理：[PanStar 洛杉矶 LAX Premium 现货整理：双向 CN2 GIA / 9929 / CMIN2](https://vpslu.com/reviews/panstar-la-lax-premium-cn2-9929-cmin2-2026-12.html)。该文是资料整理，不是真机实测。「双向 CN2 GIA / 9929 / CMIN2」和「美国原生 IP」都是商家官网标注。当时 6 档都显示有货，入门档 LAXPre Nano 为 1 vCPU / 1 GB / 10 GB、500 Mbps、月付 $6.99，官网另标注年付 17% 折扣。库存会变，晚高峰表现仍要以自己宽带下的测试为准。建议先月付试，再决定要不要续更长周期。

## 二、BBR 开启速查

前提：内核 ≥ 4.9，且是 KVM 等独立内核虚拟化。LXC / OpenVZ 与宿主机共享内核，容器内通常无法自行开启。

```bash
# 检查
uname -r
sysctl net.core.default_qdisc net.ipv4.tcp_congestion_control

# 写入配置并生效
cat <<'EOF' | sudo tee /etc/sysctl.d/99-bbr.conf
net.core.default_qdisc = fq
net.ipv4.tcp_congestion_control = bbr
EOF
sudo sysctl --system

# 验证（应分别返回 fq 和 bbr）
sysctl net.core.default_qdisc
sysctl net.ipv4.tcp_congestion_control
```

- 主流发行版官方内核已内置 BBR，不必跑第三方换内核脚本。
- BBR 优化的是拥塞控制，改不了物理线路。

延伸阅读：[VPS 怎么开启 BBR：原生内核 3 步启用与验证](https://vpslu.com/reviews/vps-bbr-tcp-congestion-control-guide-2026-12.html)

## 三、下单前测试

- 用商家给的测试 IP，在自己宽带下、晚高峰时段 ping，并跑路由追踪看回程。
- 商家写的线路名只是标注，买前问清方向和三网分别走什么。

延伸阅读：[VPS 测试 IP 和 Looking Glass 怎么用](https://vpslu.com/reviews/vps-test-ip-looking-glass-guide-2026-12.html)
- [VPS 测速脚本速查：NextTrace 回程、YABS 参数、融合怪与 IPQuality 怎么选](https://vpslu.com/reviews/vps-speedtest-route-ip-quality-scripts-2026-12.html)

## 四、免费云、CDN 与 VPS 避坑

### 免费 CDN

- 回源流量：很多免费档只免访客到边缘节点的流量，回源那段仍可能按源站流量计费。
- HTTPS 证书：注意自定义域名能不能用免费证书、续期是否自动，以及边缘到源站是否加密。
- 超额处理：停服、限速还是自动按量扣费，绑了支付方式的账号尤其要看清。
- 国内访问：只有海外节点的免费 CDN，国内访问要绕境外；带国内节点的通常要求域名备案。

### 免费 VPS

- 免绑卡通常是限时试用，到期不升级就删机。
- 绑卡验证后账户可能进入按量计费状态，赠金用完或过期后可能继续扣款；关机不等于停费。
- 免费档流量超额可能收费、限速或停机，没写清的按“可能收费”处理。
- 免费机器不适合放唯一一份重要数据。

### 免费资源举例

| 服务 | 免费内容 | 主要条件 |
|---|---|---|
| 阿里云 ESA 入门版 | 永久免费，流量和请求不计费 | 每账号 1 个免费站点；默认不含中国内地加速 |
| 腾讯 EdgeOne 免费版 | 安全加速流量和请求不限量，长期有效 | 备案域名可开含中国内地的全球加速 |
| Oracle Cloud Always Free | Arm 实例折合 2 核 12G | 注册要绑卡验证；闲置实例可能被回收 |
| Render 免费版 | Web 服务 512MB，每月 750 实例小时 | 15 分钟无访问休眠 |

延伸阅读：

- [免费云 CDN 避坑：回源流量、HTTPS 证书、超额收费和国内访问怎么看](https://vpslu.com/yangmao/free-cloud-cdn-pitfalls-guide.html)
- [免费 VPS 避坑：免绑卡、绑卡验证、流量超额和实例回收规则怎么看](https://vpslu.com/yangmao/free-vps-pitfalls-guide.html)
- [免费云、CDN、边缘额度汇总](https://vpslu.com/yangmao/free-cloud-cdn-edge-roundup.html)
- [2026 云厂商免费额度汇总](https://vpslu.com/yangmao/cloud-free-tier-guide-2026.html)

## 五、便宜年付 VPS 避坑

年付前清单：

1. 续费价是否与首购价一致，已截图。
2. 退款规则读完，能接受最坏情况。
3. IP 免费更换次数和收费已确认。
4. 商家信息、条款、客服渠道齐全。
5. 已月付试用，或金额在可承受范围内。

延伸阅读：

- [VPS 年付避坑：续费同价、不退款、IP 更换次数和商家跑路风险清单](https://vpslu.com/reviews/vps-annual-plan-pitfalls-guide.html)
- [按预算选 VPS：年付 10 美元、30 美元、60 美元各能买到什么](https://vpslu.com/reviews/vps-budget-guide-2026.html)
- [2026 年底低价年付 VPS 分场景选机对比：建站、稳定回国线路与跑 Docker 怎么挑](https://vpslu.com/reviews/budget-annual-vps-buying-guide-2026-12.html)
- [腾讯云国际站轻量新客价：2核2G 年付 $10.08，香港 2核4G 年付 $72](https://vpslu.com/yangmao/tencent-intl-lighthouse-newcomer.html)

按用途分开看，比只比年付数字更稳：海外建站、国内直连、跑 Docker，看重的分别是续费、线路和内存。上面这篇分场景对比整理了 RackNerd、RakSmart、搬瓦工和 DMIT 在 2026 年 11–12 月已核实的常驻或年末套餐。

腾讯云国际站轻量是另一类海外轻量机。按该文 2026-12-16 核对，新客价当时有三档：入门档 2核2G / 40G / 20Mbps，年付 $10.08（月付 $1.68），地域为新加坡、硅谷、东京、首尔、法兰克福等；香港档 2核4G / 70G / 30Mbps / 2TB，年付 $72；大内存档 4核8G / 180G / 30Mbps / 5TB，年付 $86.4。仅国际站轻量新客、限购 1 台，续费价活动页未明示，应按刊例价预算。这是资料整理，不是下单实测。

## 六、免费 AI 额度速查

- ChatGPT Free、Claude Free 是网页聊天免费档，不等于可调用的 API 额度。
- Google AI Studio / Gemini API Free：部分模型输入输出免费，按项目限速。
- GitHub Copilot Free：每月 2,000 次代码补全，免绑卡。
- Claude API 无公开 Free tier；GitHub Models 已于 2026-07-30 起全面退役。

延伸阅读：[免费 AI 额度汇总](https://vpslu.com/yangmao/free-ai-credits-roundup.html)

## 七、免费云托管与 PaaS 额度（2026-12-24 更新）

2026-12-24 按各家官方文档和定价页核对的免费档对照（资料整理，非注册实测）：

| 平台 | 免费档主要额度 | 超限 / 暂停规则 | 最需要注意 |
|---|---|---|---|
| Cloudflare Workers Free | 每天 100,000 次请求（UTC 零点重置）；每次请求 10 ms CPU；128 MB 内存 | 超限返回 Error 1027，等到 UTC 零点恢复，不自动扣费 | 10 ms CPU 是硬门槛 |
| Vercel Hobby | 每月 100 GB 流量、100 万次 CDN 请求、100 万次函数调用 | 多数功能超限后要等 30 天才能再用 | 条款限个人或非商业用途；默认同意内容用于 AI 训练，可退出 |
| Supabase Free | 500 MB 数据库；5 GB 出站流量；1 GB 文件存储；最多 2 个活跃项目 | 7 天内数据库活动太少会自动暂停，1 年内可恢复 | 有真实用户时暂停就是故障 |
| Netlify Free | 每月 300 积分，部署、计算、流量、请求共用；部署预览不限 | 积分用完暂停到下个周期；一个项目超限会连带暂停账号下所有项目 | 旧教程的流量 / 构建分钟口径已过期 |
| Railway Free | 每月 5 美元用量额度；1 个项目最多 3 个服务；每服务 0.5 GB 内存 | 容器服务 5–10 分钟无出站流量会休眠；静态网站不休眠 | 官方明示不需要信用卡 |

延伸阅读：

- [Cloudflare Workers 免费档：每天10万次请求，10ms CPU是硬门槛](https://vpslu.com/yangmao/cloudflare-workers-free-tier.html)
- [Vercel Hobby 免费档：100GB流量，但只限个人非商用](https://vpslu.com/yangmao/vercel-hobby-free-tier.html)
- [Supabase 免费档：500MB数据库，1周不活跃自动暂停](https://vpslu.com/yangmao/supabase-free-tier.html)
- [Netlify 免费档改积分制：每月300积分，旧教程口径全过期](https://vpslu.com/yangmao/netlify-free-tier-credits.html)
- [Railway 免费档：每月5美元额度免绑卡，闲时休眠](https://vpslu.com/yangmao/railway-free-tier.html)
- [2026 免费虚拟主机合集](https://vpslu.com/yangmao/free-web-hosting-collection-2026.html)
- [2026年12月免费VPS大全](https://vpslu.com/yangmao/free-vps-roundup-2026-12.html)

## 八、静态站免费托管对比（2026-12-25 更新）

静态站不一定要买 VPS。下面按 2026-12-25 核对的官方页面整理，属于资料整理，额度以后可能调整。

| 平台 | 免费档里和静态站最相关的一点 | 需要留意 |
|---|---|---|
| Cloudflare Pages | 静态资源请求免费且不限量，每月 500 次构建 | 构建次数有上限 |
| Vercel Hobby | 每月 100 GB 流量 | 服务条款限定个人或非商业用途 |
| Netlify Free | 每月 300 积分，部署、流量和请求共用 | 积分用完后项目暂停 |
| GitHub Pages | 适合直接从仓库发布静态页 | 和 Cloudflare Pages 的容量、流量口径不同，对比时不要混用旧数字 |

延伸阅读：

- [Cloudflare Pages vs Vercel vs Netlify 免费档对比 2026](https://vpslu.com/yangmao/cloudflare-pages-vs-vercel-vs-netlify-free-2026.html)
- [GitHub Pages vs Cloudflare Pages 免费建站对比 2026](https://vpslu.com/yangmao/github-pages-vs-cloudflare-pages-free-2026.html)

服务器上的防火墙、数据库、备份和迁移命令，见另一份目录 [linux-vps-ops-cheatsheet-cn](https://github.com/zsansan4/linux-vps-ops-cheatsheet-cn)。

---

更多 VPS 测评、教程和免费资源整理：[VPS录](https://vpslu.com)
