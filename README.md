# Trade News to LinkedIn and X (Telegram controlled)

## About

An n8n workflow that turns trade news, your own topics or your own writing into LinkedIn and X posts. Gemini writes the drafts, you review and edit them in Telegram, and Buffer schedules them. Google Sheets stores drafts, settings and news topics. Nothing is posted without `/approve` or `/now`.

**File:** `trade_news_v5.json`

## Setup

**1. Import** the file into n8n.

**2. Add credentials** and select them on every matching node.

| Credential | Used by | Notes |
|---|---|---|
| Telegram | Telegram trigger and nodes | Bot token |
| Google Sheets | Sheet nodes | Account with access to the sheet |
| Header Auth (Gemini) | List models (both), Test model, Gemini/Refine key A | Name `x-goog-api-key`, value: API key |
| Header Auth (Gemini 2, optional) | Gemini/Refine key B | Key from a different Google project |
| Header Auth (Buffer) | Buffer API, Upload to Buffer | Name `Authorization`, value `Bearer KEY` |

**3. Fill the `Config` node.**

| Field | Meaning |
|---|---|
| `SHEET_ID` | Part of the sheet URL between `/d/` and `/edit` |
| `CHAT_ID` | Your Telegram chat ID |
| `BUFFER_ORG_ID` | Buffer organization ID |
| `BUFFER_CHANNEL_ID` | LinkedIn channel ID |
| `X_CHANNEL_ID` | X channel ID, or empty |
| `SECOND_KEY_ENABLED` | `true` only if key B is set up |
| `SEARCH_ENABLED` | Google Search for Gemini (`false` by default) |
| `BLOG_WORDS` | Blog length |
| `GEMINI_MODEL`, `GEMINI_BACKUP_MODEL` | Not used; leave empty |

**4. Create sheet tabs.** Row 1 holds the column names.

- `Posts` and `Archive`: `id, date, status, country, topic, lang, title, icon, post, post_x, hashtags, blog, sources, news_links, media_id, media_type, media_name, platforms, buffer_ids, due_utc, scheduled_at, replaces, note`
- `Settings`: `key, value`
- `Topics`: `Country, Keywords, Active`

**5. Activate** the workflow. Keep any older version off.

Buffer IDs can be found in the [Buffer API Explorer](https://developers.buffer.com/explorer.html):

```graphql
query { account { organizations { id name } } }
query { channels(input: { organizationId: "ORG_ID" }) { id name service } }
```

## Telegram commands

Only messages starting with `/` work. Photos, GIFs, videos and PDFs can be sent directly. `D12345` is the draft code on the card. `[ ]` means optional.

**Create**

| Command | Action |
|---|---|
| `/news`, `/renew`, `/new`, `/khabar`, `/khabrein` | Get fresh news choices |
| `/1` `/2` `/3` | Pick a news item |
| `/post likho: topic` (also `/likho:`, `/write post:`, `/post:`) | Draft from your topic |
| `/blog banao <topic>` (also `write`, `create`, `make`, `generate`) | AI blog |
| `/blog: your text` | Your own text, as is |

**Review and edit**

| Command | Action |
|---|---|
| `/edit [D12345]` | Preview and edit mode |
| `/edit <change>` | Change text, e.g. `/edit blog chhota karo` |
| `/media hatao` (also `remove`, `delete`) | Remove media |
| `/source lagao [D12345]` (also `add`) | Add the news source link |
| `/source <url> [D12345]` | Add your own link |
| `/source hatao [D12345]` (also `remove`) | Remove the link |

**Publish**

| Command | Action |
|---|---|
| `/approve D12345 [linkedin, x, dono]` (also `/schedule`) | Schedule |
| `/linkedin` `/x` `/dono` | Answer when asked for a platform |
| `/now D12345` (also `/post now`, `/publish now`) | Post immediately |
| `/time kal 4pm D12345` (also `/reschedule`) | Set the time |
| `/time auto D12345` | Use the best time |
| `/cancel D12345` (also `/unschedule`) | Remove from Buffer |
| `/reject D12345` | Discard draft |

**Information**

| Command | Action |
|---|---|
| `/help`, `/start`, `/menu` | Help |
| `/status` | Draft status |
| `/queue` | Scheduled posts |
| `/sources` | Source links |
| `/sync` | Sync with Buffer |
| `/report` | Report |

**Settings**

| Command | Action |
|---|---|
| `/lang hindi`, `/lang english` | Language |
| `/platforms linkedin,x` | Default platforms |
| `/posttime 16:00`, `/posttime auto` | Posting time |
| `/weekend yes`, `/weekend no` | Weekend posting |
| `/company` | Show company details |
| `/company name, line, link or tags <value>` | Change one company detail |
| `/keywords` | Show news topics |
| `/keyword add Canada \| India Canada trade` | Add a topic |
| `/keyword on <topic>`, `/keyword off <topic>` | Turn a topic on or off |

## Automatic jobs

| When (IST) | Job |
|---|---|
| Daily 12 PM | Sync post status with Buffer |
| Daily 2 PM | Send news choices |
| Monday 9 AM | Weekly report |
| Sunday 3 PM | Test and save available Gemini models |
| 1st of month, 3 PM | Archive closed posts older than 30 days |
| On error | Error alert |

## Gemini models and limits

- Order: new Flash-Lite, new Flash, older Flash-Lite, older Flash.
- A model that hits a limit is skipped for a while, and the next key or model is tried (up to 4 tries).

## Common errors

| Error | Fix |
|---|---|
| Gemini 401 | Gemini credential missing or header name wrong |
| Gemini 429 | Check limits in AI Studio; keep search off |
| Buffer 401 | Check `Bearer KEY` |
| `organizationId` not valid | Fix `BUFFER_ORG_ID` |
| `Document` is required | Set it to `{{ $('Config').first().json.SHEET_ID }}` |
| `file_id` undefined | Normal until a file is sent in Telegram |
