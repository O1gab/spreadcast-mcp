<img src="assets/logo.png" alt="Spreadcast logo" width="72">

# Spreadcast MCP Server

Write, design and schedule social media posts from Claude, ChatGPT, Cursor and other AI assistants.

[Spreadcast](https://spreadcast.app) is a social media scheduler and marketing automation tool. Its MCP server lets your assistant make posts in your brand, write a caption for each network, and put them on your Spreadcast calendar.

This is a hosted server, so there is nothing to run yourself. This repository holds the setup guide and a Claude Code plugin. The Spreadcast app itself is not open source.

```
https://spreadcast.app/api/mcp
```

Transport: Streamable HTTP. Sign in: OAuth 2.1, or an API key. Official MCP Registry name: `app.spreadcast/mcp`.

## What You Can Ask

- "Make a post about my app's latest update for Instagram and LinkedIn."
- "Design a 5 slide carousel with three tips from this article."
- "Plan a week of posts and save them as drafts."
- "Which of my posts did best in the last 30 days?"

## Connect

You need a Spreadcast account. [Start free](https://spreadcast.app/start).

### Claude

1. Open **Customize**, then **Connectors**, click **+** and choose **Add custom connector**.
2. Name it Spreadcast and paste `https://spreadcast.app/api/mcp`.
3. Sign in with Spreadcast and choose **Make Drafts** or **Make and Publish**.

### Claude Code

Add the server, then run `/mcp` and sign in:

```bash
claude mcp add --transport http spreadcast https://spreadcast.app/api/mcp
```

Or install the plugin, which adds the server and a skill for planning posts:

```
/plugin marketplace add O1gab/spreadcast-mcp
/plugin install spreadcast@spreadcast
```

### ChatGPT

1. In ChatGPT on the web, add a custom MCP server and paste the address.
2. Choose OAuth as the sign in, then sign in with Spreadcast.

ChatGPT lets custom servers save drafts and schedule on Business, Enterprise and Edu workspaces.

### Cursor and Other Apps

Make a key in Spreadcast under **Settings**, **AI Assistants**, then add this to your `mcp.json`:

```json
{
  "mcpServers": {
    "spreadcast": {
      "url": "https://spreadcast.app/api/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_SPREADCAST_KEY"
      }
    }
  }
}
```

Keep your key private. Do not commit it.

## Tools

| Tool | What it does |
|---|---|
| `spreadcast_get_account` | Plan, connected networks, brands, and whether this connection may publish |
| `spreadcast_get_brand` | Brand kit: colors, fonts, logo, who it is for |
| `spreadcast_get_posting_rules` | What each network accepts |
| `spreadcast_list_moments` | A new app version or rating worth a post (App Store and Google Play apps) |
| `spreadcast_skip_moment` | Stops offering a moment |
| `spreadcast_write_post` | One post in your brand's voice |
| `spreadcast_write_captions` | A caption for each network |
| `spreadcast_design_post` | One designed picture in your brand |
| `spreadcast_design_carousel` | A designed carousel, 3 to 8 slides |
| `spreadcast_design_moment_post` | The picture for an app update or a rating |
| `spreadcast_upload_media` | Adds your own picture or video |
| `spreadcast_check_post` | Checks a post against each network's limits, saves nothing |
| `spreadcast_create_post` | Saves a draft, schedules or publishes |
| `spreadcast_list_posts` | Posts on your calendar |
| `spreadcast_get_post` | One post with its state and results |
| `spreadcast_update_post` | Changes a post that has not gone out |
| `spreadcast_reschedule_post` | Moves a post to another time |
| `spreadcast_approve_post` | Schedules or publishes a draft |
| `spreadcast_retry_post` | Sends a failed post again |
| `spreadcast_delete_post` | Deletes what has not gone out |
| `spreadcast_get_analytics` | Totals, top posts, best times and followers |

Networks: Instagram, Facebook, LinkedIn, TikTok, YouTube, Pinterest, Threads, Bluesky, Mastodon, Telegram and Discord.

## What the Tools Can Send, Publish and Delete

- **Publish:** `spreadcast_create_post`, `spreadcast_approve_post` and `spreadcast_retry_post` can schedule posts or publish them in public on your connected accounts. This only works if you choose **Make and Publish** when you connect.
- **Delete:** `spreadcast_delete_post` permanently deletes drafts, scheduled posts and failed posts. It cannot be undone. Posts already published stay on the network.
- **Change:** the update, reschedule and upload tools change your calendar and media library.
- The tools do not make payments, and they do not change who has access to your account.

## Another AI Model Writes Some of the Text

The write and design tools send your request, your brand details and any pictures or video attached to the post to **Google Gemini**, an AI model run by Google. Gemini writes the captions and the words on the pictures. It does not create the pictures: those are layouts of your own colors, fonts, logo and screenshots. See the [privacy policy](https://spreadcast.app/privacy).

## You Stay in Control

- **Make Drafts** saves drafts only. You approve each one in Spreadcast.
- **Make and Publish** also lets the assistant schedule and publish.
- Your assistant never sees your social media passwords.
- Remove a connection any time under **Settings**, **AI Assistants**. It stops working at once.

## Plans

Every plan can design posts and save drafts. The first 3 published posts are free. After that, scheduling and publishing need a paid plan or a post pack. See [pricing](https://spreadcast.app/pricing).

## Help

- [Connect an assistant](https://spreadcast.app/docs/connect-ai-assistant)
- [Tools reference](https://spreadcast.app/docs/mcp-tools)
- [API keys](https://spreadcast.app/docs/api-keys)
- Email: contact@spreadcast.app

[Privacy](https://spreadcast.app/privacy) · [Terms](https://spreadcast.app/terms)

The files in this repository are under the [MIT License](LICENSE). The Spreadcast service has its own [terms](https://spreadcast.app/terms).
