# Services and Areas Catalog

This page is the canonical list of services and their areas (triggers/reactions).
Source of truth: `backend/resources/database_scheme.sql`.

---

## Legend
- Trigger = Action (starts a workflow)
- Reaction = Action executed after the trigger

---

## Services Overview

| Service | Triggers | Reactions |
| --- | --- | --- |
| Core | Manual, Interval, Reddit new post, YouTube new video | HTTP POST |
| Google | Gmail inbound | Gmail send, Calendar event |
| GitHub | Commit, PR change, Issue change | Create issue, Create PR |
| Discord | - | Message, Embed, Edit, Delete, React |
| Slack | - | Message, Blocks, Update, Delete, React |
| Notion | - | Create page, Append blocks, Create DB row, Update page |
| Weather | Temp threshold, Weather report | - |
| Steam | Player online, Game on sale, Price change | - |
| Crypto | Price threshold, Percent change | - |
| NASA | APOD, Mars photo, NEO close approach | - |
| Air Quality | AQI threshold, PM2.5 threshold | - |
| Trello | - | Create card, Move card, Create list |

---

## Service Details

### Core
**Triggers**
- Manual trigger
- Timer (interval)
- Reddit new post
- YouTube new video

**Reactions**
- HTTP POST

### Google
**Triggers**
- When a Gmail is received

**Reactions**
- Send Gmail
- Create Calendar event

### GitHub
**Triggers**
- When a GitHub commit is pushed
- When a GitHub pull request changes
- When a GitHub issue changes

**Reactions**
- Create issue
- Create pull request

### Discord
**Reactions**
- Send message
- Send embed
- Edit message
- Delete message
- Add reaction

### Slack
**Reactions**
- Send message
- Send blocks message
- Update message
- Delete message
- Add reaction

### Notion
**Reactions**
- Create page
- Append blocks
- Create database row
- Update page

### Weather
**Triggers**
- When temperature crosses a threshold
- Weather report (interval)

### Steam
**Triggers**
- Steam player online
- Steam game on sale
- Steam price change

### Crypto
**Triggers**
- Crypto price threshold
- Crypto percent change

### NASA
**Triggers**
- NASA APOD
- NASA Mars rover photo
- NASA NEO close approach

### Air Quality
**Triggers**
- Air Quality AQI threshold
- Air Quality PM2.5 threshold

### Trello
**Reactions**
- Create card
- Move card
- Create list

---

## Documentation Sources
- NASA: https://api.nasa.gov/
- Open-Meteo Weather: https://open-meteo.com/
- Open-Meteo Air Quality: https://open-meteo.com/en/docs/air-quality-api
- CoinGecko: https://www.coingecko.com/en/api
- Steam Web API: https://developer.valvesoftware.com/wiki/Steam_Web_API
- Steam Store API (unofficial): https://partner.steamgames.com/doc/store/storefront
- GitHub REST API: https://docs.github.com/en/rest
- Google APIs (Gmail/Calendar): https://developers.google.com/apis-explorer
- Discord API: https://discord.com/developers/docs/intro
- Slack API: https://api.slack.com/
- Notion API: https://developers.notion.com/
- Trello REST API: https://developer.atlassian.com/cloud/trello/rest/
- YouTube RSS: https://developers.google.com/youtube/v3/guides/implementation/rss
- Reddit API: https://www.reddit.com/dev/api/
