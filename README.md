# B站数据 API · B站数据采集接口（Bilibili API）：视频搜索、评论、弹幕、UP 主作品、视频转文字

简体中文 | [English](README.en.md)

用代码或 AI 取 B 站的公开数据：按关键词搜视频，取播放、点赞、投币、收藏数，导出评论和弹幕，取 UP 主资料和全部投稿，把视频转成文字。14 个接口，一把 [DataXAPI](https://dataxapi.com/zh/?ref=gh-bilibili-api) Key 都能调，按次付费，$0.002 起，**出错不收费**。不用登录平台账号，不用 Cookie，不开浏览器。

[免费拿 Key：注册送 $0.10 试用，在这里最多 50 次，不用绑卡](https://dataxapi.com/zh/signin/?button=gh-bilibili-api) · [全部接口文档](https://dataxapi.com/zh/apis/?ref=gh-bilibili-api) · [一条命令接进 AI](#让-ai-直接用一条命令接好)。最低充 $10，余额不过期；支持支付宝、微信支付和银行卡。

## 能用来做什么

| 想做的事 | 用哪个接口 | 价格 | 教程 |
|---|---|---|---|
| 按关键词搜 B 站视频 | [`bilibili.videos.search`](https://dataxapi.com/zh/apis/bilibili/videos/search/?ref=gh-bilibili-api) | $0.002 一次 | [看教程](https://github.com/data-x-api/dataxapi/blob/main/docs/zh/guides/bilibili-api-python.md) |
| 给 BV 号，查播放、点赞、投币、收藏 | [`bilibili.videos.get`](https://dataxapi.com/zh/apis/bilibili/videos/get/?ref=gh-bilibili-api) | $0.002 一次 | [看教程](https://github.com/data-x-api/dataxapi/blob/main/docs/zh/guides/bilibili-api-python.md) |
| 批量导出视频评论 | [`bilibili.videos.comments.list`](https://dataxapi.com/zh/apis/bilibili/videos/comments/list/?ref=gh-bilibili-api) | $0.002 一次 | [看教程](https://github.com/data-x-api/bilibili-comments-export) |
| 导出弹幕 | [`bilibili.videos.danmaku.list`](https://dataxapi.com/zh/apis/bilibili/videos/danmaku/list/?ref=gh-bilibili-api) | $0.002 一次 | [看教程](https://github.com/data-x-api/dataxapi/blob/main/docs/zh/guides/export-bilibili-danmaku.md) |
| 取一个 UP 主的全部投稿 | [`bilibili.users.videos.list`](https://dataxapi.com/zh/apis/bilibili/users/videos/list/?ref=gh-bilibili-api) | $0.002 一次 |  |
| B 站视频转文字 | [`bilibili.videos.transcript.get`](https://dataxapi.com/zh/apis/bilibili/videos/transcript/get/?ref=gh-bilibili-api) | $0.004 一次，另按视频每分钟 $0.0038 | [看教程](https://github.com/data-x-api/dataxapi/blob/main/docs/zh/guides/video-to-text-xiaohongshu-bilibili-douyin.md) |
| 取热搜榜 | [`bilibili.trends.list`](https://dataxapi.com/zh/apis/bilibili/trends/list/?ref=gh-bilibili-api) | $0.002 一次 | [看教程](https://github.com/data-x-api/dataxapi/blob/main/docs/zh/guides/hot-lists-to-one-table.md) |

## 让 AI 直接用：一条命令接好

WorkBuddy、Claude Code、Codex、Cursor 都能这样接。[先注册](https://dataxapi.com/zh/signin/?button=gh-bilibili-api)（免费试用，不用绑卡），电脑装好 Node.js 20 以上，把要接的客户端打开过一次再退出，然后在终端运行：

```bash
npx -y dataxapi@latest connect
```

核对浏览器里的验证码，点同意就接好了，不用复制 Key。它先备份原来的配置，只加 DataXAPI 这一项；想撤销，末尾加 `--undo`。重开客户端，直接说：

> 搜 B 站上评测机械键盘的视频，挑播放最高的 5 条，看评论里大家最想要什么

查接口和价格免费，可以让它先报价再取。别的客户端看[手动配置](#接进-aimcp)。

## 不写代码：网页上先免费导出

打开网页，贴一条链接就能导出，存成 CSV。**不用注册**，免费，每天次数有限：

- [B 站评论导出](https://dataxapi.com/zh/tools/bilibili-comment-export/?ref=gh-bilibili-api)：前 100 条

边看边导，装[浏览器插件](https://dataxapi.com/zh/tools/browser-extension/?ref=gh-bilibili-api)：在网页上点一下，评论、作品和搜索结果存成 Excel，超出免费的部分按次付费。

## 快速开始

1. [注册拿 Key](https://dataxapi.com/zh/signin/?button=gh-bilibili-api)（`dx_` 开头），放进环境变量：`export DATAXAPI_API_KEY=dx_...`
2. 调一次接口：

```bash
# B站视频搜索：$0.002 一次
curl -G "https://api.dataxapi.com/v1/bilibili/videos/search" \
  -H "Authorization: Bearer $DATAXAPI_API_KEY" \
  --data-urlencode 'query=机械键盘'
```

用 Python 是这样：

```python
# pip install dataxapi
from dataxapi import DataXAPI

dx = DataXAPI()  # DATAXAPI_API_KEY
result = dx.bilibili.videos.search(query="机械键盘")
for item in result["data"]["items"]:
    print(item)
print(result["meta"]["billing"]["amount"])
```

3. 或者跑 `examples/` 里的脚本。只用 Python 标准库（3.9 以上）；不加 `--yes` 只报价、不调用，加了才真跑，跑完告诉你实际花了多少：

| 脚本 | 做什么 | 先看要花多少 |
|---|---|---|
| [quickstart.py](examples/quickstart.py) | 取几页结果，存成 CSV | `cd examples && python3 quickstart.py 机械键盘` |

## 真实返回长什么样

2026-12-25 真跑的一次 B站视频搜索（`bilibili.videos.search`，`query=机械键盘 评测`），返回 20 条，花了 $0.002。其中几条：

| 内容 | 发布 | 播放 | 点赞 | 评论 | 收藏 |
|---|---|---:|---:|---:|---:|
| 王者活动页惊现机械键盘？梦回宿舍五排！VGN V98 Pro V4 Ti… | 2026-12-23 | 12,493 | 310 | 13 | 57 |
| 【详评】三年后的迭代升级，屏幕+旋钮，双8K，SOCD。诚意满满。狼蛛F… | 2026-12-22 | 5658 | 81 | 39 | 23 |
| 谁懂啊！机械键盘也卷类磁轴手感了，狼途 T87Ultra 性能直接拉满 | 2026-12-24 | 803 | 3 | 10 | 67 |
| 目前为止用过最爽的青轴竟然出自这把键盘？ | 2022-01-24 | 84,529 | 366 | 211 | 270 |
| 别乱买磁轴键盘！迈从 / ATK / 狼蛛 / 达尔优，30 天深度体验… | 2026-05-18 | 347,501 | 6926 | 476 | 3953 |

每条带的字段：`id`、`url`、`type`、`title`、`text`、`published_at`、`author.id`、`author.name`、`metrics.likes`、`metrics.comments`、`metrics.favorites`、`metrics.views`、`hashtags`。

每个接口都是同一种结构：列表在 `data.items`，单个在 `data.item`，下一页用 `page.next_cursor`，这次扣了多少在 `meta.billing.amount`，平台不给的字段为 `null` 并在 `meta.unavailable` 里写明。

## 全部 14 个接口

| 类别 | 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|---|
| 视频 | [B站视频搜索](https://dataxapi.com/zh/apis/bilibili/videos/search/?ref=gh-bilibili-api) | 按搜索词取一页 B 站视频，可按相关度、最新或播放最多排：标题、UP 主、播放、点赞、收藏、评论数、时长。 | $0.002 一次 | `bilibili.videos.search` |
| 视频 | [B站视频详情](https://dataxapi.com/zh/apis/bilibili/videos/get/?ref=gh-bilibili-api) | 按 BV 号或链接取一个 B 站视频：标题、简介、UP 主、播放、点赞、投币、收藏、弹幕数、时长、标签、分区、IP 属地，以及取字幕和弹幕要用的 cid。 | $0.002 一次 | `bilibili.videos.get` |
| 视频 | [B站视频评论](https://dataxapi.com/zh/apis/bilibili/videos/comments/list/?ref=gh-bilibili-api) | 按 BV 号取一页 B 站视频评论，可按热门或最新排：正文、评论者和他的等级、点赞数、回复数、发布时间。 | $0.002 一次 | `bilibili.videos.comments.list` |
| 视频 | [B站视频弹幕](https://dataxapi.com/zh/apis/bilibili/videos/danmaku/list/?ref=gh-bilibili-api) | 按 cid 一次取回 B 站视频（一个分 P）的弹幕，按在视频里出现的时间排：弹幕文字、出现在第几秒、发送时间、显示方式、颜色。cid 用视频详情接口取。 | $0.002 一次 | `bilibili.videos.danmaku.list` |
| 视频 | [B站视频转文字（文案提取、逐字稿）](https://dataxapi.com/zh/apis/bilibili/videos/transcript/get/?ref=gh-bilibili-api) | 给一个 B 站视频的链接或 BV 号，返回视频里说的话：全文、每一句的起止时间和现成的 SRT 字幕，连同标题、UP 主和时长；可以区分说话人。多 P 视频转第一 P。每次收费，识别语音的另按视频分钟数收。5 分钟以内的视频直接返回文字；超过 5 分钟、2 小时以内的先回一个凭证（job），过一会儿带着它再调这个接口取文字，按实际分钟数收，只在取到文字时收。 | $0.004 一次，另按视频每分钟 $0.0038 | `bilibili.videos.transcript.get` |
| 视频 | [B站综合热门](https://dataxapi.com/zh/apis/bilibili/videos/trending/?ref=gh-bilibili-api) | 取一页 B 站综合热门视频：标题、简介、UP 主、播放、点赞、投币、收藏、弹幕数、时长、分区、IP 属地、推荐理由。 | $0.002 一次 | `bilibili.videos.trending` |
| 视频 | [B 站视频和音频下载地址](https://dataxapi.com/zh/apis/bilibili/videos/media/get/?ref=gh-bilibili-api) | 给一个 B 站视频的 BV 号或链接，返回视频的各档清晰度和音频的各档音质，分开给（带宽高、编码、码率、备用地址和过期时间）；每个地址都要带请求头 Referer: https://www.bilibili.com 去取，音视频用 ffmpeg 合成一个文件，过期了再调一次即可。 | $0.002 一次 | `bilibili.videos.media.get` |
| 账号 | [B站用户投稿](https://dataxapi.com/zh/apis/bilibili/users/videos/list/?ref=gh-bilibili-api) | 按用户编号取一页 B 站用户投稿的视频，新的在前：标题、简介、播放数、评论数、弹幕数、时长、发布时间。 | $0.002 一次 | `bilibili.users.videos.list` |
| 账号 | [B站用户资料](https://dataxapi.com/zh/apis/bilibili/users/get/?ref=gh-bilibili-api) | 按用户编号取 B 站用户资料：昵称、签名、头像、是否认证和认证说明、粉丝数、关注数、投稿视频数、累计获赞、账号等级、直播间链接。 | $0.002 一次 | `bilibili.users.get` |
| 账号 | [B站UP主搜索](https://dataxapi.com/zh/apis/bilibili/users/search/?ref=gh-bilibili-api) | 按搜索词取一页 B 站 UP 主：用户编号（mid）、名字、头像、粉丝数。拿到 mid 后可以取 UP 主资料和投稿视频。 | $0.002 一次 | `bilibili.users.search` |
| 账号 | [B站用户动态](https://dataxapi.com/zh/apis/bilibili/users/posts/list/?ref=gh-bilibili-api) | 用 UID 翻页取一个 B 站账号的动态：视频、图文和转发，含正文、发布时间、点赞、评论、转发和是否置顶。 | $0.002 一次 | `bilibili.users.posts.list` |
| 热榜和趋势 | [B站热搜榜](https://dataxapi.com/zh/apis/bilibili/trends/list/?ref=gh-bilibili-api) | 取 B 站当前的热搜词榜，最多 50 个词，带名次、热度和榜单上显示的那句话。 | $0.002 一次 | `bilibili.trends.list` |
| 评论 | [B站评论回复](https://dataxapi.com/zh/apis/bilibili/comments/replies/list/?ref=gh-bilibili-api) | 按评论编号和它所在视频的 BV 号取一页回复：正文、回复者、点赞数、回复的是哪一条、发布时间。 | $0.002 一次 | `bilibili.comments.replies.list` |
| 备用版：原接口取不到时改调 | [B站用户投稿（备用版）](https://dataxapi.com/zh/apis/bilibili/backup/users/videos/list/?ref=gh-bilibili-api) | B站用户投稿的备用版，原接口取不到时改调：参数和返回相同（不含简介和评论数），价格更高。 | $0.03 一次 | `bilibili.backup.users.videos.list` |

## 接进 AI（MCP）

一条命令接好的办法在[上面](#让-ai-直接用一条命令接好)。要自己配，先拿 Key。Claude Code：

```bash
claude mcp add --transport http --scope user dataxapi https://api.dataxapi.com/mcp --header "Authorization: Bearer $DATAXAPI_API_KEY"
```

Cursor、Cherry Studio、WorkBuddy 等支持远程 MCP 的客户端：

```json
{
  "mcpServers": {
    "dataxapi": {
      "url": "https://api.dataxapi.com/mcp",
      "headers": {
        "Authorization": "Bearer dx_..."
      }
    }
  }
}
```

接上以后直接用中文问，比如：搜 B 站上评测机械键盘的视频，挑播放最高的 5 条，看评论里大家最想要什么。AI 花钱前可以先免费查接口和价格。也可以装成技能：`npx skills add data-x-api/skills`。

## 常见问题

### B站 API 有哪些？视频、评论、UP 主数据怎么取

B 站开放平台给 UP 主管理自己频道用，权限里没有搜索；要按关键词找视频、读任一视频的详情和评论、任一 UP 主的投稿和热门榜，用第三方数据接口。DataXAPI 有十几个 B 站接口，每次 $0.002 起，不用你的账号和 Cookie，也不用处理 wbi 签名。试用金 $0.1，按所选接口单价扣费，失败不收费。

完整说明：https://dataxapi.com/zh/answers/bilibili-data-apis/?ref=gh-bilibili-api

### B 站评论怎么批量导出

1,000 条评论约 $0.1：按 BV 号一页页调 bilibili.videos.comments.list，每页 20 条、$0.002，写成表格。回复要另调一个接口。弹幕数也能取。DataXAPI 有十几个B站接口，一次 $0.002 起，失败不收费。试用金 $0.1，能调几次取决于接口单价。

完整说明：https://dataxapi.com/zh/answers/export-bilibili-comments/?ref=gh-bilibili-api

### B 站 412 和 wbi 是什么

这是两件事。412 是一个 HTTP 状态码，开源工具反馈是 B 站风控拦了请求。wbi 是 B 站部分网页请求上的签名，地址里能看到，比如 /x/space/wbi/arc/search。用数据接口两个都不用处理：搜索一页 $0.002，你只带 Key 和关键词。DataXAPI 有十几个B站接口，一次 $0.002 起，失败不收费。试用金 $0.1，能调几次取决于接口单价。

完整说明：https://dataxapi.com/zh/answers/bilibili-412-wbi/?ref=gh-bilibili-api

### B 站 -352 风控校验失败是什么意思

-352 是 B 站网页接口返回的代码，提示语是“风控校验失败”。我们没有查到 B 站的公开说明，开源工具反馈是取账号投稿时遇到，和出口 IP、会话有关。用数据接口不用处理它：账号投稿一页 $0.002，你只带 Key 和用户编号。DataXAPI 有十几个B站接口，一次 $0.002 起，失败不收费。试用金 $0.1，能调几次取决于接口单价。

完整说明：https://dataxapi.com/zh/answers/bilibili-352-risk-control/?ref=gh-bilibili-api

### B 站视频评论怎么按最新时间取？

1 个参数：bilibili.videos.comments.list 传 BV 号和 sort=latest，从最新的评论往前翻，每页 $0.002；默认 popular 是按热门排。两种排法每页都约 20 条。DataXAPI 有十几个B站接口，一次 $0.002 起，失败不收费。试用金 $0.1，能调几次取决于接口单价。

完整说明：https://dataxapi.com/zh/answers/bilibili-comments-newest-first/?ref=gh-bilibili-api

### B站 MCP：在 Claude、Cursor 里查 B站视频和评论

DataXAPI 的 MCP 服务里有十几个 B 站接口：视频搜索、视频详情、评论和回复、UP 主和投稿、综合热门和热搜。接进 Claude、Cursor 或 ChatGPT 后用一句话查，每次 $0.002，不用你的账号，也不用处理 wbi 签名。试用金 $0.1，按所选接口单价扣费，失败不收费。

完整说明：https://dataxapi.com/zh/answers/bilibili-mcp/?ref=gh-bilibili-api

### 要不要平台账号、Cookie 或扫码？

不要。只要一把 DataXAPI Key，不碰你的账号，也就不存在账号被风控的问题。

### 调用出错扣钱吗？

不扣。每次返回里的 `meta.billing.amount` 写明这次扣了多少（美元）。

### 数据有多新？

默认在你调用时从平台实时读取，返回里的 `meta.fetched_at` 写明读取时间。

### 怎么翻页？

列表接口一次返回一页，把返回里的 `page.next_cursor` 作为 `cursor` 传回去取下一页，每一页单独计费。

## 相关仓库

- [social-media-monitor](https://github.com/data-x-api/social-media-monitor)：每天自动盯B站 UP 主、关键词和视频，有新的、涨得快的推到飞书、企业微信、钉钉、Slack、Discord
- [bulk-video-transcripts](https://github.com/data-x-api/bulk-video-transcripts)：批量把B站视频转成文字：贴一批链接或给一个博主，每条一份逐字稿，另有总表
- [social-media-export](https://github.com/data-x-api/social-media-export)：按关键词批量导出 15 个平台的帖子和评论，存成 CSV、JSON，断了接着取
- [hot-search-archive](https://github.com/data-x-api/hot-search-archive)：微博热搜历史，连同抖音、知乎、B 站、快手的热榜：每天存档，可以直接下载
- [youtube-transcript-fallback](https://github.com/data-x-api/youtube-transcript-fallback)：youtube-transcript-api 在服务器上被拦时自动换一条路取字幕
- [viral-video-finder](https://github.com/data-x-api/viral-video-finder)：给一个关键词找低粉爆款：粉丝不多却火了的内容，按赞是粉丝的几倍排
- 其他平台的接口：[抖音](https://github.com/data-x-api/douyin-api)、[小红书](https://github.com/data-x-api/xiaohongshu-api)、[公众号和微信](https://github.com/data-x-api/wechat-api)、[视频号](https://github.com/data-x-api/wechat-channels-api)、[微博](https://github.com/data-x-api/weibo-api)、[知乎](https://github.com/data-x-api/zhihu-api)、[快手](https://github.com/data-x-api/kuaishou-api)、[AI 回答](https://github.com/data-x-api/ai-answers-api)、[电商](https://github.com/data-x-api/ecommerce-data-api)、[TikTok](https://github.com/data-x-api/tiktok-api)、[X（推特）](https://github.com/data-x-api/x-twitter-api)、[YouTube](https://github.com/data-x-api/youtube-api)、[Reddit](https://github.com/data-x-api/reddit-api)、[Instagram](https://github.com/data-x-api/instagram-api)、[广告库](https://github.com/data-x-api/ad-library-api)
- [全部教程和问答](https://github.com/data-x-api/dataxapi/tree/main/docs/zh)

## License

MIT

<sub>接口和价格取自 DataXAPI 的目录 b69f90945cac4a0f、价格版本 202；以 [dataxapi.com/zh/apis](https://dataxapi.com/zh/apis/?ref=gh-bilibili-api) 为准。</sub>
