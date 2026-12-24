# B站数据接口（Bilibili API）：视频搜索、详情、评论、UP 主、热门

**B站数据 API · B站视频搜索 · B站评论采集 · UP主主页和投稿 · B站热门**

这个仓库是 [DataXAPI](https://dataxapi.com/zh/?ref=gh-bilibili-api) 的B站接口说明和能直接跑的脚本：14 个接口，一把 Key，按次付费，$0.002 起，**出错不收费**。不用登录平台账号，不用 Cookie，不开浏览器。

[免费拿 Key：试用最多 333 次，不用绑卡](https://dataxapi.com/zh/signin/?button=gh-bilibili-api) · [全部接口文档](https://dataxapi.com/zh/apis/?ref=gh-bilibili-api) · [接进 AI（MCP）](#接进-aimcp) · [English](#english)

最低充 $10，余额不过期；支持支付宝、微信支付和银行卡。

## 全部 14 个接口

### 视频

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [B站视频搜索](https://dataxapi.com/zh/apis/bilibili/videos/search/?ref=gh-bilibili-api) | 按搜索词取一页 B 站视频，可按相关度、最新或播放最多排：标题、UP 主、播放、点赞、收藏、评论数、时长。 | $0.002 一次 | `bilibili.videos.search` |
| [B站视频评论](https://dataxapi.com/zh/apis/bilibili/videos/comments/list/?ref=gh-bilibili-api) | 按 BV 号取一页 B 站视频评论，可按热门或最新排：正文、评论者和他的等级、点赞数、回复数、发布时间。 | $0.002 一次 | `bilibili.videos.comments.list` |
| [B站视频详情](https://dataxapi.com/zh/apis/bilibili/videos/get/?ref=gh-bilibili-api) | 按 BV 号或链接取一个 B 站视频：标题、简介、UP 主、播放、点赞、投币、收藏、弹幕数、时长、标签、分区、IP 属地，以及取字幕和弹幕要用的 cid。 | $0.002 一次 | `bilibili.videos.get` |
| [B站视频转文字（文案提取、逐字稿）](https://dataxapi.com/zh/apis/bilibili/videos/transcript/get/?ref=gh-bilibili-api) | 给一个 B 站视频的链接或 BV 号，返回视频里说的话：全文、每一句的起止时间和现成的 SRT 字幕，连同标题、UP 主和时长；可以区分说话人。多 P 视频转第一 P。每次收费，识别语音的另按视频分钟数收，没人说话不收。5 分钟以内的视频直接返回文字；超过 5 分钟、2 小时以内的先回一个凭证（job），过一会儿带着它再调这个接口取文字，按实际分钟数收，只在取到文字时收。 | $0.004 一次，另按视频每分钟 $0.0038 | `bilibili.videos.transcript.get` |
| [B站综合热门](https://dataxapi.com/zh/apis/bilibili/videos/trending/?ref=gh-bilibili-api) | 取一页 B 站综合热门视频：标题、简介、UP 主、播放、点赞、投币、收藏、弹幕数、时长、分区、IP 属地、推荐理由。 | $0.002 一次 | `bilibili.videos.trending` |
| [B站视频弹幕](https://dataxapi.com/zh/apis/bilibili/videos/danmaku/list/?ref=gh-bilibili-api) | 按 cid 一次取回 B 站视频（一个分 P）的弹幕，按在视频里出现的时间排：弹幕文字、出现在第几秒、发送时间、显示方式、颜色。cid 用视频详情接口取。 | $0.002 一次 | `bilibili.videos.danmaku.list` |
| [B 站视频和音频下载地址](https://dataxapi.com/zh/apis/bilibili/videos/media/get/?ref=gh-bilibili-api) | 给一个 B 站视频的 BV 号或链接，返回视频的各档清晰度和音频的各档音质，分开给（带宽高、编码、码率、备用地址和过期时间）；每个地址都要带请求头 Referer: https://www.bilibili.com 去取，音视频用 ffmpeg 合成一个文件，过期了再调一次即可。 | $0.002 一次 | `bilibili.videos.media.get` |

### 评论

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [B站评论回复](https://dataxapi.com/zh/apis/bilibili/comments/replies/list/?ref=gh-bilibili-api) | 按评论编号和它所在视频的 BV 号取一页回复：正文、回复者、点赞数、回复的是哪一条、发布时间。 | $0.002 一次 | `bilibili.comments.replies.list` |

### 热榜和趋势

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [B站热搜榜](https://dataxapi.com/zh/apis/bilibili/trends/list/?ref=gh-bilibili-api) | 取 B 站当前的热搜词榜，最多 50 个词，带名次、热度和榜单上显示的那句话。 | $0.002 一次 | `bilibili.trends.list` |

### 账号

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [B站用户资料](https://dataxapi.com/zh/apis/bilibili/users/get/?ref=gh-bilibili-api) | 按用户编号取 B 站用户资料：昵称、签名、头像、是否认证和认证说明、粉丝数、关注数、投稿视频数、累计获赞、账号等级、直播间链接。 | $0.002 一次 | `bilibili.users.get` |
| [B站用户投稿](https://dataxapi.com/zh/apis/bilibili/users/videos/list/?ref=gh-bilibili-api) | 按用户编号取一页 B 站用户投稿的视频，新的在前：标题、简介、播放数、评论数、弹幕数、时长、发布时间。 | $0.002 一次 | `bilibili.users.videos.list` |
| [B站UP主搜索](https://dataxapi.com/zh/apis/bilibili/users/search/?ref=gh-bilibili-api) | 按搜索词取一页 B 站 UP 主：用户编号（mid）、名字、头像、粉丝数。拿到 mid 后可以取 UP 主资料和投稿视频。 | $0.002 一次 | `bilibili.users.search` |
| [B站用户动态](https://dataxapi.com/zh/apis/bilibili/users/posts/list/?ref=gh-bilibili-api) | 用 UID 翻页取一个 B 站账号的动态：视频、图文和转发，含正文、发布时间、点赞、评论、转发和是否置顶。 | $0.002 一次 | `bilibili.users.posts.list` |

### 备用版：原接口取不到时改调

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [B站用户投稿（备用版）](https://dataxapi.com/zh/apis/bilibili/backup/users/videos/list/?ref=gh-bilibili-api) | B站用户投稿的备用版，原接口取不到时改调：参数和返回相同（不含简介和评论数），价格更高。 | $0.03 一次 | `bilibili.backup.users.videos.list` |

## 真实返回长什么样

**B站视频搜索**（`bilibili.videos.search`，参数 `{"query":"机械键盘"}`），录下的真实返回，个人信息换成了 …：

```json
{
  "data": {
    "items": [
      {
        "id": "…",
        "url": "https://example.com/…",
        "type": "video",
        "title": "…",
        "text": null,
        "published_at": "2026-09-30T08:55:00.000Z",
        "author": {
          "id": "…",
          "name": "…",
          "avatar_url": "https://example.com/…"
        },
        "metrics": {
          "likes": 237,
          "comments": 64,
          "favorites": 169,
          "views": 35706
        },
        "hashtags": [
          "…",
          "…"
        ]
      }
    ]
  },
  "page": {
    "next_cursor": "example-cursor-1",
    "cursor_expires_at": "2026-10-12T19:47:48.000Z",
    "has_more": true,
    "returned": 20
  }
}
```

每个接口都是同一种结构：列表在 `data.items`，单个在 `data.item`，下一页用 `page.next_cursor`，这次扣了多少在 `meta.billing.amount`，平台不给的字段为 `null` 并在 `meta.unavailable` 里写明。

## 快速开始

1. [拿一把 Key](https://dataxapi.com/zh/signin/?button=gh-bilibili-api)（`dx_` 开头），放进环境变量：`export DATAXAPI_API_KEY=dx_...`
2. 调一次接口：

```bash
curl -G "https://api.dataxapi.com/v1/bilibili/videos/search" \
  -H "Authorization: Bearer $DATAXAPI_API_KEY" \
  --data-urlencode 'query=机械键盘'
```

3. 或者跑 `examples/` 里的脚本。只用 Python 标准库（3.9 以上）；不加 `--yes` 只报价、不调用，加了才真跑，跑完告诉你实际花了多少：

| 脚本 | 做什么 | 先看要花多少 |
|---|---|---|
| [quickstart.py](examples/quickstart.py) | 取几页结果，存成 CSV | `cd examples && python3 quickstart.py 机械键盘` |

更完整的小工具：

- [data-x-api/social-media-monitor](https://github.com/data-x-api/social-media-monitor)：每天自动盯B站 UP 主、关键词和视频，有新的、涨得快的推到飞书、企业微信、钉钉、Slack、Discord
- [data-x-api/bulk-video-transcripts](https://github.com/data-x-api/bulk-video-transcripts)：批量把B站视频转成文字：贴一批链接或给一个博主，每条一份逐字稿，另有总表

## 接进 AI（MCP）

Claude Code：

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

接上以后直接用中文问，比如“帮我看看这个关键词最近一个月在抖音上的热度”。AI 花钱前可以先免费查接口和价格。也可以装成技能：`npx skills add data-x-api/skills`。

## 常见问题

**要不要平台账号、Cookie 或扫码？**

不要。只要一把 DataXAPI Key，不碰你的账号，也就不存在账号被风控的问题。

**调用出错扣钱吗？**

不扣。每次返回里的 `meta.billing.amount` 写明这次扣了多少（美元）。

**数据有多新？**

默认在你调用时从平台实时读取，返回里的 `meta.fetched_at` 写明读取时间。

**怎么翻页？**

列表接口一次返回一页，把返回里的 `page.next_cursor` 作为 `cursor` 传回去取下一页，每一页单独计费。

## English

The Bilibili API from DataXAPI searches Bilibili videos by keyword and reads video details, comments, danmaku, transcripts, uploaders and popular lists as JSON. There are 14 endpoints from $0.002 a call, and you need no Bilibili account, cookie or wbi signature. Errors are not charged.

[Get a key](https://dataxapi.com/signin/?button=gh-bilibili-api) (free trial of up to 333 calls, no card) · [All endpoints](https://dataxapi.com/apis/?ref=gh-bilibili-api) · [Prices](https://dataxapi.com/prices.json?ref=gh-bilibili-api)

### All 14 endpoints

#### Videos

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [Bilibili video search](https://dataxapi.com/apis/bilibili/videos/search/?ref=gh-bilibili-api) | Get a page of Bilibili videos for search terms, by relevance, newest or most played: title, uploader, views, likes, saves, comments, length. | $0.002 a call | `bilibili.videos.search` |
| [Bilibili video comments](https://dataxapi.com/apis/bilibili/videos/comments/list/?ref=gh-bilibili-api) | Get a page of comments on a Bilibili video by BV number, top or newest first: text, commenter and their level, likes, reply count, time posted. | $0.002 a call | `bilibili.videos.comments.list` |
| [Bilibili video detail](https://dataxapi.com/apis/bilibili/videos/get/?ref=gh-bilibili-api) | Get one Bilibili video by BV number or link: title, description, uploader, views, likes, coins, saves, danmaku count, length, tags, section, IP location, and the cid that subtitles and danmaku are asked for by. | $0.002 a call | `bilibili.videos.get` |
| [Bilibili video transcript (video to text)](https://dataxapi.com/apis/bilibili/videos/transcript/get/?ref=gh-bilibili-api) | Give a Bilibili video's link or BV number and get what is said in it: the whole text, each sentence with its start and end time, and ready SRT subtitles, with the title, uploader and length; speakers can be told apart. A video in several parts is transcribed from its first. Charged a call, plus by the minute of video when its speech is recognised. A video of up to 5 minutes comes back as text; one over 5 minutes and up to 2 hours is answered at once with a job: call again with it a little later for the text, charged by its actual minutes and only when the text is delivered. | $0.004 a call, plus $0.0038 a minute of video | `bilibili.videos.transcript.get` |
| [Bilibili popular videos](https://dataxapi.com/apis/bilibili/videos/trending/?ref=gh-bilibili-api) | Get a page of Bilibili's popular videos: title, description, uploader, views, likes, coins, saves, danmaku count, length, section, IP location, why it is recommended. | $0.002 a call | `bilibili.videos.trending` |
| [Bilibili video danmaku](https://dataxapi.com/apis/bilibili/videos/danmaku/list/?ref=gh-bilibili-api) | Get the danmaku (bullet comments) of a Bilibili video, one part by its cid, all at once in the order they appear: text, the second it appears at, when it was sent, how it is shown, colour. The video detail endpoint gives the cid. | $0.002 a call | `bilibili.videos.danmaku.list` |
| [Bilibili video downloader](https://dataxapi.com/apis/bilibili/videos/media/get/?ref=gh-bilibili-api) | Give a Bilibili video by BV number or link and get its picture in each quality and its sound in each quality, apart (with width, height, codec, bit rate, backup addresses and when each expires). Fetch every address with the header Referer: https://www.bilibili.com, join picture and sound with ffmpeg, and once they expire, call again. | $0.002 a call | `bilibili.videos.media.get` |

#### Accounts

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [Bilibili user profile](https://dataxapi.com/apis/bilibili/users/get/?ref=gh-bilibili-api) | Get a Bilibili user's profile by user number: name, bio, avatar, verification and what it says, follower and following counts, number of videos, likes received in all, account level, live room link. | $0.002 a call | `bilibili.users.get` |
| [Bilibili user videos](https://dataxapi.com/apis/bilibili/users/videos/list/?ref=gh-bilibili-api) | Get a page of the videos a Bilibili user uploaded, newest first: title, description, views, comments, danmaku count, length, time published. | $0.002 a call | `bilibili.users.videos.list` |
| [Bilibili user search](https://dataxapi.com/apis/bilibili/users/search/?ref=gh-bilibili-api) | Search Bilibili uploaders by terms, a page at a time: user number (mid), name, avatar, followers. With the mid, get the uploader's profile and videos. | $0.002 a call | `bilibili.users.search` |
| [Bilibili user posts](https://dataxapi.com/apis/bilibili/users/posts/list/?ref=gh-bilibili-api) | Page through a Bilibili account's feed by UID: videos, image posts and reposts with text, date, likes, comments and pinned mark. | $0.002 a call | `bilibili.users.posts.list` |

#### Comments

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [Bilibili comment replies](https://dataxapi.com/apis/bilibili/comments/replies/list/?ref=gh-bilibili-api) | Get a page of replies to a Bilibili comment, by the comment's ID and its video's BV number: text, replier, likes, what it answers, time posted. | $0.002 a call | `bilibili.comments.replies.list` |

#### Trends and hot lists

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [Bilibili hot searches](https://dataxapi.com/apis/bilibili/trends/list/?ref=gh-bilibili-api) | Get Bilibili's current hot search terms, up to 50, with rank, heat and the words the list shows for each. | $0.002 a call | `bilibili.trends.list` |

#### Backup versions of the endpoints above

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [Bilibili user videos (backup)](https://dataxapi.com/apis/bilibili/backup/users/videos/list/?ref=gh-bilibili-api) | The backup of Bilibili user videos, to call when the original cannot serve: the same parameters and result (without the description and the comment count), at a higher price. | $0.03 a call | `bilibili.backup.users.videos.list` |

### Quick start

[Create a key](https://dataxapi.com/signin/?button=gh-bilibili-api), then:

```bash
export DATAXAPI_API_KEY=dx_...
curl -G "https://api.dataxapi.com/v1/bilibili/videos/search" \
  -H "Authorization: Bearer $DATAXAPI_API_KEY" \
  --data-urlencode 'query=机械键盘'
```

The same call in Python:

```python
# pip install dataxapi
from dataxapi import DataXAPI

dx = DataXAPI()  # reads DATAXAPI_API_KEY
result = dx.bilibili.videos.search(query="机械键盘")
print(result["data"])
```

Every endpoint answers in one shape: a list in `data.items` or one object in `data.item`, the next page in `page.next_cursor`, what the call cost in `meta.billing.amount`. A field the platform does not give is `null` and named in `meta.unavailable`.

To watch creators, keywords and videos on Bilibili every day without code, use [social-media-monitor](https://github.com/data-x-api/social-media-monitor): it reports what is new and what is growing fast, and posts it to Slack or Discord.

### Use it in Claude, Cursor or ChatGPT (MCP)

Claude Code:

```bash
claude mcp add --transport http --scope user dataxapi https://api.dataxapi.com/mcp --header "Authorization: Bearer $DATAXAPI_API_KEY"
```

Cursor, in `~/.cursor/mcp.json`:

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

ChatGPT and Claude on the web or desktop: add a custom connector with the address `https://api.dataxapi.com/mcp` and sign in to DataXAPI when asked. No key to paste.

Then ask in plain words, for example: "Find popular Bilibili videos about mechanical keyboards and tell me what the comments ask for." Your AI can look up endpoints and prices free before it spends anything.

### Questions

**Do I need a Bilibili account?**

No. One DataXAPI key is all you need. You sign up with an email address or a Google account.

**Am I charged when a call fails?**

No, errors are not charged. `meta.billing.amount` in each answer is what that call cost, in US dollars.

**How do I get the next page?**

Where an answer has a `page.next_cursor`, send it back as `cursor` with the same parameters. Each page is a call of its own.

**How is this different from the Bilibili open platform?**

The [open platform's scopes](https://member.bilibili.com/arcopen/user/config/scopetype) cover the authorising user's own profile, data, videos, articles and live room, and none of them is a search. DataXAPI reads public videos by keyword, any video's details and comments and any uploader's videos.

**How do I get Bilibili transcripts in bulk?**

Paste a list of links, or an uploader's page, into [bulk-video-transcripts](https://github.com/data-x-api/bulk-video-transcripts): one command writes a Markdown file per video and a table, and shows the price first.

## License

MIT

<sub>接口和价格取自 DataXAPI 的目录 6fe256b9abc5a2c7、价格版本 147；以 [dataxapi.com/zh/apis](https://dataxapi.com/zh/apis/?ref=gh-bilibili-api) 为准。</sub>
