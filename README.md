# Social Media AI Amplifier

An n8n workflow that automatically curates trending GitHub projects from Hacker News and generates engaging posts for X (Twitter) and LinkedIn using AI.

![n8n](https://img.shields.io/badge/n8n-workflow-orange)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4-green)
![Airtable](https://img.shields.io/badge/Airtable-database-blue)

## What It Does

- **Scrapes Hacker News**: Crawls the HN homepage every 6 hours for trending GitHub projects
- **Extracts Project Details**: Visits each GitHub repo to pull README content
- **Generates AI Content**: Creates platform-optimized posts for X and LinkedIn using GPT-4
- **Prevents Duplicates**: Tracks posted content in Airtable to avoid reposting
- **Notifies Before Posting**: Sends a Telegram preview with a 5-minute delay before publishing
- **Auto-Posts**: Publishes to X and LinkedIn automatically

## How It Works

```
Schedule (6hr) → Crawl HN → Extract GitHub Links → Filter Unposted
                                                        ↓
                                               Fetch GitHub README
                                                        ↓
                                               Convert to Markdown
                                                        ↓
                                             GPT-4 Generate Content
                                                        ↓
                                              Save to Airtable
                                                        ↓
                                             Telegram Notification
                                                        ↓
                                               Wait 5 Minutes
                                                        ↓
                                          Post to X + LinkedIn
                                                        ↓
                                            Update Post Status
```

<img width="1731" height="800" alt="image" src="https://github.com/user-attachments/assets/342dadea-9294-4c1e-a574-d898d143d99e" />


## Tech Stack

| Component | Technology | Purpose |
|-----------|------------|---------|
| Automation | n8n | Workflow orchestration |
| AI Model | OpenAI GPT-4o-mini | Content generation |
| Database | Airtable | Track posted content |
| Notifications | Telegram | Preview before posting |
| Platforms | X (Twitter), LinkedIn | Content distribution |

## Content Generation

The AI generates two distinct posts:

**X (Twitter):**
- Under 280 characters including URL
- Concise, engaging hook
- Single call-to-action

**LinkedIn:**
- Longer, narrative-driven format
- Explains key features and use cases
- Professional yet approachable tone

**AI Guidelines:**
- No emojis or marketing buzzwords
- Neutral tone (no implied ownership)
- Focus on real-world problem-solving
- Natural, conversational language

## Setup

### Prerequisites

- n8n instance (self-hosted or cloud)
- OpenAI API key
- Airtable account
- Telegram bot token
- X (Twitter) developer account
- LinkedIn developer account

### Airtable Schema

Create a table with these fields:

| Field | Type | Description |
|-------|------|-------------|
| Post | Text | Hacker News post ID |
| Title | Text | Project title |
| Url | URL | GitHub repository link |
| Tweet | Long text | Generated X post |
| LinkedIn | Long text | Generated LinkedIn post |
| Date | Created time | Auto-generated |
| TDone | Checkbox | X post completed |
| LDone | Checkbox | LinkedIn post completed |

### Environment Variables

Set these in your n8n environment:

```
AIRTABLE_BASE_ID=appXXXXXXXXXXXX
AIRTABLE_TABLE_ID=tblXXXXXXXXXXXX
TELEGRAM_CHAT_ID=your_chat_id
LINKEDIN_PERSON_ID=your_person_urn
```

### Credentials Needed

| Service | Credential Type | Where to Get |
|---------|----------------|--------------|
| OpenAI | API Key | platform.openai.com |
| Airtable | Personal Access Token | airtable.com/create/tokens |
| Telegram | Bot Token | @BotFather on Telegram |
| X (Twitter) | OAuth 2.0 | developer.twitter.com |
| LinkedIn | OAuth 2.0 | linkedin.com/developers |

## Customization

### Change Content Sources

Replace the Hacker News crawler with:
- Reddit API for specific subreddits
- Product Hunt API for new launches
- RSS feeds from tech blogs

### Modify AI Prompts

Edit the "Generate Social Content" node to:
- Change tone (more casual, more professional)
- Add industry-specific language
- Include hashtags
- Adjust post length

### Add More Platforms

Extend the workflow to post to:
- Threads
- Mastodon
- Discord
- Slack

### Adjust Timing

- Change schedule frequency in "Schedule Trigger"
- Modify the 5-minute wait before posting
- Add time-of-day restrictions for optimal engagement

## Limitations

- Hacker News rate limiting may apply
- Twitter API has posting limits
- LinkedIn API requires approved app for posting
- GitHub pages with no README will be skipped

## Credits

Built by [Benjamin Adedoyin Owolabi](https://linkedin.com/in/benjamin-owolabi)

## Need This Built For Your Business?

I build custom social media automation systems for agencies, startups, and SMBs.

📧 Email: [owolabenjade@gmail.com]
