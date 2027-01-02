# Bilibili API: search videos, export comments and danmaku, uploaders and their videos, transcripts

English | [简体中文](README.md)

The Bilibili API from DataXAPI searches Bilibili videos by keyword and reads video details, comments, danmaku, transcripts, uploaders and popular lists as JSON. There are 14 endpoints from $0.002 a call, and you need no Bilibili account, cookie or wbi signature. Errors are not charged.

[Get a key](https://dataxapi.com/signin/?button=gh-bilibili-api) ($0.10 of free trial credit, up to 50 calls here, no card) · [All endpoints](https://dataxapi.com/apis/?ref=gh-bilibili-api) · [Prices](https://dataxapi.com/pricing/?ref=gh-bilibili-api) · [Connect your AI in one command](#let-your-ai-use-it-one-command)

## What you can do

| Task | Endpoint | Price | Guide |
|---|---|---|---|
| Search videos by keyword | [`bilibili.videos.search`](https://dataxapi.com/apis/bilibili/videos/search/?ref=gh-bilibili-api) | $0.002 a call | [Read](https://dataxapi.com/guides/bilibili-api-python/) |
| Views, likes and coins of a video | [`bilibili.videos.get`](https://dataxapi.com/apis/bilibili/videos/get/?ref=gh-bilibili-api) | $0.002 a call | [Read](https://dataxapi.com/guides/bilibili-api-python/) |
| Export the comments under a video | [`bilibili.videos.comments.list`](https://dataxapi.com/apis/bilibili/videos/comments/list/?ref=gh-bilibili-api) | $0.002 a call | [Read](https://github.com/data-x-api/bilibili-comments-export) |
| Export danmaku | [`bilibili.videos.danmaku.list`](https://dataxapi.com/apis/bilibili/videos/danmaku/list/?ref=gh-bilibili-api) | $0.002 a call |  |
| Every video of an uploader | [`bilibili.users.videos.list`](https://dataxapi.com/apis/bilibili/users/videos/list/?ref=gh-bilibili-api) | $0.002 a call |  |
| What is said in a video | [`bilibili.videos.transcript.get`](https://dataxapi.com/apis/bilibili/videos/transcript/get/?ref=gh-bilibili-api) | $0.004 a call, plus $0.0038 a minute of video |  |

## Let your AI use it: one command

Works for Claude Code, Codex, Cursor and WorkBuddy. [Sign up](https://dataxapi.com/signin/?button=gh-bilibili-api) (free trial, no card), install Node.js 20 or later, open the client once and quit it, then run:

```bash
npx -y dataxapi@latest connect
```

Check the code in your browser and approve. There is no key to copy. It backs up your config and adds only the DataXAPI entry; add `--undo` to remove it. Open the client again and ask:

> Find popular Bilibili videos about mechanical keyboards and tell me what the comments ask for.

Looking up endpoints and prices is free, so you can have it quote first. For other clients, see [manual setup](#use-it-in-claude-cursor-or-chatgpt-mcp).

## No code: export free on the site

Open the page, paste a link and save the CSV. **No sign-up**, free, with a daily limit:

- [Bilibili comment export](https://dataxapi.com/tools/bilibili-comment-export/?ref=gh-bilibili-api): the first 100

To export while you browse, use the [browser extension](https://dataxapi.com/tools/browser-extension/?ref=gh-bilibili-api): one click saves comments, posts and search results to Excel, pay per use past the free part.

## Quick start

[Create a key](https://dataxapi.com/signin/?button=gh-bilibili-api), put it in `DATAXAPI_API_KEY`, then:

```bash
# Bilibili video search: $0.002 a call
curl -G "https://api.dataxapi.com/v1/bilibili/videos/search" \
  -H "Authorization: Bearer $DATAXAPI_API_KEY" \
  --data-urlencode 'query=机械键盘'
```

The same call in Python:

```python
# pip install dataxapi
from dataxapi import DataXAPI

dx = DataXAPI()  # DATAXAPI_API_KEY
result = dx.bilibili.videos.search(query="机械键盘")
for item in result["data"]["items"]:
    print(item)
print(result["meta"]["billing"]["amount"])
```

To watch creators, keywords and videos on Bilibili every day without code, use [social-media-monitor](https://github.com/data-x-api/social-media-monitor): it reports what is new and what is growing fast, and posts it to Slack or Discord.

## What you get

A real call of 2026-12-25, `bilibili.videos.search` with `query=机械键盘 评测`: 20 items for $0.002. Some of them:

| Content | Published | Views | Likes | Comments | Saves |
|---|---|---:|---:|---:|---:|
| 王者活动页惊现机械键盘？梦回宿舍五排！VGN V98 Pro V4 Ti… | 2026-12-23 | 12,493 | 310 | 13 | 57 |
| 【详评】三年后的迭代升级，屏幕+旋钮，双8K，SOCD。诚意满满。狼蛛F… | 2026-12-22 | 5658 | 81 | 39 | 23 |
| 谁懂啊！机械键盘也卷类磁轴手感了，狼途 T87Ultra 性能直接拉满 | 2026-12-24 | 803 | 3 | 10 | 67 |
| 目前为止用过最爽的青轴竟然出自这把键盘？ | 2022-01-24 | 84,529 | 366 | 211 | 270 |
| 别乱买磁轴键盘！迈从 / ATK / 狼蛛 / 达尔优，30 天深度体验… | 2026-05-18 | 347,501 | 6926 | 476 | 3953 |

Fields of each item: `id`, `url`, `type`, `title`, `text`, `published_at`, `author.id`, `author.name`, `metrics.likes`, `metrics.comments`, `metrics.favorites`, `metrics.views`, `hashtags`.

Every endpoint answers in one shape: a list in `data.items` or one object in `data.item`, the next page in `page.next_cursor`, what the call cost in `meta.billing.amount`. A field the platform does not give is `null` and named in `meta.unavailable`.

## All 14 endpoints

| Group | Endpoint | What you get | Price | ID |
|---|---|---|---|---|
| Videos | [Bilibili video search](https://dataxapi.com/apis/bilibili/videos/search/?ref=gh-bilibili-api) | Get a page of Bilibili videos for search terms, by relevance, newest or most played: title, uploader, views, likes, saves, comments, length. | $0.002 a call | `bilibili.videos.search` |
| Videos | [Bilibili video detail](https://dataxapi.com/apis/bilibili/videos/get/?ref=gh-bilibili-api) | Get one Bilibili video by BV number or link: title, description, uploader, views, likes, coins, saves, danmaku count, length, tags, section, IP location, and the cid that subtitles and danmaku are asked for by. | $0.002 a call | `bilibili.videos.get` |
| Videos | [Bilibili video comments](https://dataxapi.com/apis/bilibili/videos/comments/list/?ref=gh-bilibili-api) | Get a page of comments on a Bilibili video by BV number, top or newest first: text, commenter and their level, likes, reply count, time posted. | $0.002 a call | `bilibili.videos.comments.list` |
| Videos | [Bilibili video danmaku](https://dataxapi.com/apis/bilibili/videos/danmaku/list/?ref=gh-bilibili-api) | Get the danmaku (bullet comments) of a Bilibili video, one part by its cid, all at once in the order they appear: text, the second it appears at, when it was sent, how it is shown, colour. The video detail endpoint gives the cid. | $0.002 a call | `bilibili.videos.danmaku.list` |
| Videos | [Bilibili video transcript (video to text)](https://dataxapi.com/apis/bilibili/videos/transcript/get/?ref=gh-bilibili-api) | Give a Bilibili video's link or BV number and get what is said in it: the whole text, each sentence with its start and end time, and ready SRT subtitles, with the title, uploader and length; speakers can be told apart. A video in several parts is transcribed from its first. Charged a call, plus by the minute of video when its speech is recognised. A video of up to 5 minutes comes back as text; one over 5 minutes and up to 2 hours is answered at once with a job: call again with it a little later for the text, charged by its actual minutes and only when the text is delivered. | $0.004 a call, plus $0.0038 a minute of video | `bilibili.videos.transcript.get` |
| Videos | [Bilibili popular videos](https://dataxapi.com/apis/bilibili/videos/trending/?ref=gh-bilibili-api) | Get a page of Bilibili's popular videos: title, description, uploader, views, likes, coins, saves, danmaku count, length, section, IP location, why it is recommended. | $0.002 a call | `bilibili.videos.trending` |
| Videos | [Bilibili video downloader](https://dataxapi.com/apis/bilibili/videos/media/get/?ref=gh-bilibili-api) | Give a Bilibili video by BV number or link and get its picture in each quality and its sound in each quality, apart (with width, height, codec, bit rate, backup addresses and when each expires). Fetch every address with the header Referer: https://www.bilibili.com, join picture and sound with ffmpeg, and once they expire, call again. | $0.002 a call | `bilibili.videos.media.get` |
| Accounts | [Bilibili user videos](https://dataxapi.com/apis/bilibili/users/videos/list/?ref=gh-bilibili-api) | Get a page of the videos a Bilibili user uploaded, newest first: title, description, views, comments, danmaku count, length, time published. | $0.002 a call | `bilibili.users.videos.list` |
| Accounts | [Bilibili user profile](https://dataxapi.com/apis/bilibili/users/get/?ref=gh-bilibili-api) | Get a Bilibili user's profile by user number: name, bio, avatar, verification and what it says, follower and following counts, number of videos, likes received in all, account level, live room link. | $0.002 a call | `bilibili.users.get` |
| Accounts | [Bilibili user search](https://dataxapi.com/apis/bilibili/users/search/?ref=gh-bilibili-api) | Search Bilibili uploaders by terms, a page at a time: user number (mid), name, avatar, followers. With the mid, get the uploader's profile and videos. | $0.002 a call | `bilibili.users.search` |
| Accounts | [Bilibili user posts](https://dataxapi.com/apis/bilibili/users/posts/list/?ref=gh-bilibili-api) | Page through a Bilibili account's feed by UID: videos, image posts and reposts with text, date, likes, comments and pinned mark. | $0.002 a call | `bilibili.users.posts.list` |
| Comments | [Bilibili comment replies](https://dataxapi.com/apis/bilibili/comments/replies/list/?ref=gh-bilibili-api) | Get a page of replies to a Bilibili comment, by the comment's ID and its video's BV number: text, replier, likes, what it answers, time posted. | $0.002 a call | `bilibili.comments.replies.list` |
| Trends and hot lists | [Bilibili hot searches](https://dataxapi.com/apis/bilibili/trends/list/?ref=gh-bilibili-api) | Get Bilibili's current hot search terms, up to 50, with rank, heat and the words the list shows for each. | $0.002 a call | `bilibili.trends.list` |
| Backup versions of the endpoints above | [Bilibili user videos (backup)](https://dataxapi.com/apis/bilibili/backup/users/videos/list/?ref=gh-bilibili-api) | The backup of Bilibili user videos, to call when the original cannot serve: the same parameters and result (without the description and the comment count), at a higher price. | $0.03 a call | `bilibili.backup.users.videos.list` |

## Use it in Claude, Cursor or ChatGPT (MCP)

The one-command way is [above](#let-your-ai-use-it-one-command). To set it up by hand, get a key first. Claude Code:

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

## Questions

### Do I need a Bilibili account?

No. One DataXAPI key is all you need. You sign up with an email address or a Google account.

### How is this different from the Bilibili open platform?

The [open platform's scopes](https://member.bilibili.com/arcopen/user/config/scopetype) cover the authorising user's own profile, data, videos, articles and live room, and none of them is a search. DataXAPI reads public videos by keyword, any video's details and comments and any uploader's videos.

### How do I get Bilibili transcripts in bulk?

Paste a list of links, or an uploader's page, into [bulk-video-transcripts](https://github.com/data-x-api/bulk-video-transcripts): one command writes a Markdown file per video and a table, and shows the price first.

### Bilibili MCP server for Claude and Cursor

DataXAPI's MCP server has 10+ Bilibili endpoints: video search, video details, comments and replies, uploaders and their videos, the popular list and hot searches. In Claude, Cursor or ChatGPT you ask in a sentence at $0.002 a call, with no account or wbi signature of yours. The $0.1 trial credit is spent at each endpoint’s price. Failed calls are free.

The whole answer: https://dataxapi.com/answers/bilibili-mcp/?ref=gh-bilibili-api

### China social media data API: one key for Xiaohongshu, Douyin, WeChat

Four things decide an aggregated API: whether it covers the platforms, whether its responses share one shape, how it charges, and whether an AI can use it. DataXAPI puts Xiaohongshu, Douyin, WeChat Official Accounts, Channels and Search, Bilibili, Kuaishou, Weibo, Zhihu and global platforms on one key, 500+ endpoints in one response shape, paid per call, usable from Claude, Cursor and ChatGPT. The $0.1 trial credit is spent at each endpoint’s price. Failed calls are free.

The whole answer: https://dataxapi.com/answers/one-key-china-social-data-api/?ref=gh-bilibili-api

### Am I charged when a call fails?

No, errors are not charged. `meta.billing.amount` in each answer is what that call cost, in US dollars.

### How do I get the next page?

Where an answer has a `page.next_cursor`, send it back as `cursor` with the same parameters. Each page is a call of its own.

## Related repositories

- [social-media-export](https://github.com/data-x-api/social-media-export): export posts and comments from 15 platforms by keyword to CSV and JSON
- [bulk-video-transcripts](https://github.com/data-x-api/bulk-video-transcripts): transcripts of YouTube, TikTok and Chinese videos in bulk
- [social-media-monitor](https://github.com/data-x-api/social-media-monitor): watch accounts and keywords every day, reports to Slack or Discord
- [hot-search-archive](https://github.com/data-x-api/hot-search-archive): the hot search lists of Weibo, Douyin, Zhihu, Bilibili and Kuaishou, archived every day, free to download
- [youtube-transcript-fallback](https://github.com/data-x-api/youtube-transcript-fallback): keeps youtube-transcript-api code working when YouTube blocks the server
- [viral-video-finder](https://github.com/data-x-api/viral-video-finder): viral videos in any niche from creators with few followers, ranked by outlier score
- Other platforms: [Douyin](https://github.com/data-x-api/douyin-api), [Xiaohongshu (RedNote)](https://github.com/data-x-api/xiaohongshu-api), [WeChat](https://github.com/data-x-api/wechat-api), [WeChat Channels](https://github.com/data-x-api/wechat-channels-api), [Weibo](https://github.com/data-x-api/weibo-api), [Zhihu](https://github.com/data-x-api/zhihu-api), [Kuaishou](https://github.com/data-x-api/kuaishou-api), [AI answers](https://github.com/data-x-api/ai-answers-api), [E-commerce](https://github.com/data-x-api/ecommerce-data-api), [TikTok](https://github.com/data-x-api/tiktok-api), [X (Twitter)](https://github.com/data-x-api/x-twitter-api), [YouTube](https://github.com/data-x-api/youtube-api), [Reddit](https://github.com/data-x-api/reddit-api), [Instagram](https://github.com/data-x-api/instagram-api), [Ad libraries](https://github.com/data-x-api/ad-library-api)
- [Guides and every endpoint's page](https://github.com/data-x-api/dataxapi)

## License

MIT

<sub>Endpoints and prices from the DataXAPI catalog b69f90945cac4a0f, price book 202; [dataxapi.com/apis](https://dataxapi.com/apis/?ref=gh-bilibili-api) has the current ones.</sub>
