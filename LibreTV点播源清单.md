# LibreTV 点播源清单（实测可用）

实测时间：2026-12-09；探测方式：对每个源请求苹果CMS V10 搜索接口 `?ac=videolist&wd=关键词&pg=1`，用「三体 / 庆余年 / 沙丘」三个关键词各测一次，并检查返回条目是否带 `vod_play_url`。

**共探测 33 个候选地址，16 个稳定可用。**

## 可直接导入（推荐 16 个）

| # | 名称 | 接口地址 | 命中 | 延迟 | 评级 | 说明 |
|---|---|---|---|---|---|---|
| 1 | 金鹰资源 | `http://jyzyapi.com/provide/vod/from/jinyingm3u8` | 3/3 | 517ms | A | 响应最快，剧集新，接口走 /from/ 路径 |
| 2 | 猫眼资源 | `https://api.maoyanapi.top/api.php/provide/vod` | 3/3 | 808ms | A | 含网飞版等海外片源，条目质量高 |
| 3 | 非凡影视 | `http://ffzy5.tv/api.php/provide/vod` | 3/3 | 902ms | A | 老牌大站，院线更新快 |
| 4 | 金鹰点播 | `https://jyzyapi.com/provide/vod/from/jinyingyun/at/json` | 3/3 | 904ms | A | 与金鹰资源同后端，作为备用域名 |
| 5 | U酷影视 | `https://api.ukuapi88.com/api.php/provide/vod` | 3/3 | 938ms | A | 综合片库，动漫/短剧较多 |
| 6 | 魔都资源 | `https://www.mdzyapi.com/api.php/provide/vod` | 3/3 | 1128ms | A | 综合影视，与魔都动漫同后端 |
| 7 | 红牛资源 | `https://www.hongniuzy2.com/api.php/provide/vod` | 3/3 | 1185ms | A | 老牌采集站，与金鹰同源可互为备份 |
| 8 | 虎牙资源 | `https://www.huyaapi.com/api.php/provide/vod` | 3/3 | 1186ms | A | 同上，同源备用 |
| 9 | 豪华资源 | `https://hhzyapi.com/api.php/provide/vod` | 3/3 | 1194ms | A | 同上，同源备用 |
| 10 | 淘片资源 | `https://taopianapi.com/cjapi/mc10/vod/json.html` | 3/3 | 1243ms | A | 非标准路径，靠 detail 补全 |
| 11 | 无尽资源 | `https://api.wujinapi.com/api.php/provide/vod` | 3/3 | 1277ms | A | 综合影视+体育 |
| 12 | 光速资源 | `https://api.guangsuapi.com/api.php/provide/vod` | 3/3 | 1415ms | A | 与金鹰同源，体育赛事收录多 |
| 13 | 暴风资源 | `https://bfzy2.tv/api.php/provide/vod` | 3/3 | 1591ms | A | 单关键词命中 20 条，片库最全 |
| 14 | 百度云资源 | `https://api.apibdzy.com/api.php/provide/vod` | 3/3 | 1659ms | A | 综艺、热播剧条目完整 |
| 15 | 360资源 | `https://360zyzz.com/api.php/provide/vod` | 3/3 | 1683ms | A | 综合补充源，注意用 zz 域名 |
| 16 | 艾旦影视 | `https://lovedan.net/api.php/provide/vod` | 3/3 | 4705ms | B | 命中率高但延迟大，放最后 |

## 补充 / 慎用

| 名称 | 接口地址 | 命中 | 延迟 | 评级 | 问题 |
|---|---|---|---|---|---|
| 麒麟资源 | `https://www.qlys.cc/api.php/provide/vod` | 1/3 | 1145ms | C | 3 个关键词仅 1 个有结果 |
| 爱奇艺资源 | `https://iqiyizyapi.com/api.php/provide/vod` | 1/3 | 2700ms | C | 首轮正常，复测命中率下降 |
| 非凡资源(api) | `https://api.ffzyapi.com/api.php/provide/vod` | 2/3 | 8104ms | C | 与非凡影视同源，延迟高 |
| 最大资源 | `http://zuidazy.me/api.php/provide/vod` | 3/3 | 779ms | D | 接口正常但忽略关键词，全返回体育列表 |
| 茅台资源 | `https://caiji.maotaizy.cc/api.php/provide/vod` | 0/3 | 1700ms | D | 接口通，但搜索恒返回空 |

## 本轮探测失败（可能只是网络原因，可自行再试）

| 名称 | 接口地址 | 失败原因 |
|---|---|---|
| 量子资源 | `https://cj.lziapi.com/api.php/provide/vod` | 连接超时 / 代理 502 |
| 豆瓣资源 | `https://caiji.dbzy5.com/api.php/provide/vod` | 代理隧道 502 |
| 极速资源 | `https://jszyapi.com/api.php/provide/vod` | 被 Cloudflare 人机校验拦截 |
| 如意资源 | `https://cj.rycjapi.com/api.php/provide/vod` | SSL 握手中断 |
| 卧龙资源 | `https://wolongzyw.com/api.php/provide/vod` | 返回站点首页 HTML，接口已改 |
| 黑木耳资源 | `https://www.heimuer.tv/api.php/provide/vod` | 证书校验失败 / 接口迁移 |
| 樱花资源 | `https://m3u8.apiyhzy.com/api.php/provide/vod` | 连接超时 |
| 新浪资源 | `https://api.xinlangapi.com/xinlangapi.php/provide/vod` | 连接超时 |
| 电影天堂 | `http://caiji.dyttzyapi.com/api.php/provide/vod` | 连接超时 |
| 索尼资源 | `https://suoniapi.com/api.php/provide/vod` | 连接超时 |
| 天涯资源 | `https://tyyszy.com/api.php/provide/vod` | 返回「暂不支持搜索」 |
| 飘零资源 | `https://p2100.net/api.php/provide/vod` | 返回 closed，接口关闭 |

## 使用方式

**方式一：订阅导入（推荐）**

1. 打开 LibreTV → 右上角齿轮「设置」→「源管理」→「数据源订阅」
2. 把 `libretv-sources-verified.json` 传到任意可公开访问的地址（Gist、对象存储、Nginx 静态目录都行），填入该 URL 后点「订阅」
3. 回到首页搜索片名，结果卡片上会显示来源数量

**方式二：手动逐条添加**

设置 → 源管理 → 点播源 → 添加 API，Name 填站点名，URL 填上表接口地址。带 `detail` 的源（淘片、猫眼等）建议一并填入详情页地址，否则可能拿不到播放地址。

## 几点实测经验

- **同源域名不要全加**：金鹰 / 红牛 / 虎牙 / 豪华 / 光速 / 金鹰点播 返回的是同一套数据，全加上只会让搜索变慢。建议主力留 1 个，其余留 1–2 个作域名备份即可。
- **源控制在 10–15 个**：LibreTV 是并行请求所有勾选源，超过 20 个后首屏搜索结果明显变慢。
- **延迟看趋势不看绝对值**：本次探测走的是云端出口，你家宽带 / NAS 的实际延迟会不同，导入后先点「批量测活」，把连续失败的源关掉。
- **接口会漂移**：这批站点平均两三个月换一次域名或路径（如 360 现在要用 `360zyzz.com`，量子的 `lziapi.com` 已经不通）。源失效是常态，建议每隔一两个月按本文方法重测一次。
- **搜索为空 ≠ 源坏了**：像茅台资源接口返回 200 但任何关键词都是空列表，这种属于「通但不可用」，测活时注意区别。

## 合规提示

这些接口均为第三方公开采集站，LibreTV 本身不存储任何视频。片源可用性与版权归属由各站点自行负责，请仅用于个人测试，正式观看请支持正版平台。
> （注：部分内容由豆包 AI 生成）