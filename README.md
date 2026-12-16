# gimmeclip · 0.4.0

Turn public video links into files, watch links, captioned vertical clips and timestamped transcripts, or follow YouTube channels and clip their new videos. Works with YouTube, TikTok, Instagram, X, Reddit, Twitch, Kick and other sites with public videos. Private, paywalled and DRM-protected videos aren't supported.

**Upgrading to MCP 4.0.0:** `https://gimmeclip.com/mcp/account` now exposes only `search` and `execute`. Reconnect at the same URL to approve workflow execution, then refresh tool discovery (`tools/list`). Replace direct tool calls with Code Mode workflows, or move integrations that need named tools to `https://gimmeclip.com/mcp`. You do not need to change the public plugin connection.

## Example prompts

- Make a vertical captioned clip of the best moment in https://www.youtube.com/watch?v=VIDEO_ID
- Download seconds 5–12 of https://x.com/user/status/POST_ID as a GIF.
- Transcribe https://www.tiktok.com/@user/video/VIDEO_ID and give me the key points with timestamps.
- Follow https://www.youtube.com/@channel and suggest clips from its new videos.
- Find where the speaker says “a second chance” and show me just the quotes and timestamps.
- Prepare a workflow to rank three highlights from every new upload on a followed channel.

## Skills

| Skill | What it does |
| --- | --- |
| `gimmeclip-moment` | Search quotes or rank highlights, make captioned clips and prepare a guest kit. |
| `gimmeclip-download` | Export a video, excerpt, MP3 or GIF. |
| `gimmeclip-notes` | Transcribe speech and write timestamped notes. No captions required. |
| `gimmeclip-watch` | Follow channels and review new videos and proposed clips. |
| `gimmeclip-workflow` | Use Code Mode to run multi-step jobs and set up reusable workflows. |

## What it runs and sends

- The plugin adds one remote MCP server, `https://gimmeclip.com/mcp`, run by gimmeclip. It has no hooks and installs no packages.
- Calls send gimmeclip the relevant video links, search terms, clip IDs and options. Code Mode also sends the function and input you submit. Do not include secrets or unrelated conversation content.
- gimmeclip fetches the public video from its site and returns links on gimmeclip.com. Watch links, clips and transcripts are kept up to 30 days; download links stop working 15 minutes after their last request. Guest limits are counted per IP address, which is kept for two days. See the [privacy policy](https://gimmeclip.com/privacy/).
- Each skill also bundles `scripts/gimmeclip.mjs`, a dependency-free Node 18+ helper. `tools` lists the 17 named tools on `/mcp`; `tools --code` lists the two tools on `/mcp/account`. Calls to `search` and `execute` use `/mcp/account` even without `--code`. The helper sends `GIMMECLIP_API_KEY` as a bearer token when set (required for Code Mode), resumes media jobs by ID and retries only calls that are safe to repeat.

## Signed-in Code Mode

Add `https://gimmeclip.com/mcp/account` to Claude or ChatGPT, or pick the command for your client, then sign in:

```sh
claude mcp add --transport http gimmeclip-account https://gimmeclip.com/mcp/account
codex mcp add gimmeclip-account --url https://gimmeclip.com/mcp/account
gemini mcp add --transport http gimmeclip-account https://gimmeclip.com/mcp/account
```

Use `search({query: "find_moments"})` to discover supported methods and their signatures. Pass a deterministic async JavaScript arrow function as a string, optional JSON input and a new client-generated UUID to `execute({code, input, request_id})`. Keep that UUID for a retry of the identical submission. To check progress, call `execute({run_id})`. Await methods in sequence; jobs resume automatically. Use standard JavaScript built-ins and return compact JSON. No Web APIs, network access or credentials are available.

For multiple edits, search for `create_batch` and use its nested recipe schema. Check each item for errors before passing 1–5 distinct, approved `clipId` values to `gimmeclip.episode_package({clip_ids, lang: "en"})`. It prepares a guest link and drafts; it does not send them. Anyone with the link can download the clips.

Open the returned review link to approve renders, batches, sharing and paid searches in your browser. Paid AI edits are disabled in Code Mode. At [Workflows](https://gimmeclip.com/workflows/) you can save a function, schedule it for matching new uploads from a followed channel, and check recent runs and costs. See [the workflow skill](skills/gimmeclip-workflow/SKILL.md) for a working function.

OAuth defaults to `/mcp/account` when the client omits the resource. `https://gimmeclip.com/mcp/code` remains available as a separate URL for the same workflows. OAuth tokens are specific to one URL.

## Named tools and account access

The installed `/mcp` connector works without sign-in for public videos. Guests share daily [limits](https://gimmeclip.com/docs/#limits). For account quotas, `follow_channel`, `inbox`, library management and paid AI edits, keep using `/mcp`. Send an [account key](https://gimmeclip.com/account/) as `Authorization: Bearer gc_…` or request `https://gimmeclip.com/mcp` explicitly as the OAuth resource. Never paste a key in chat. A rejected key fails with HTTP 401 and is never retried anonymously.

## Other ways to install

Claude Code:

```
/plugin marketplace add lukax/gimmeclip-skills
/plugin install gimmeclip@gimmeclip
```

Codex:

```sh
codex plugin marketplace add lukax/gimmeclip-skills
codex plugin add gimmeclip@gimmeclip
```

Any agent (skills.sh):

```sh
npx skills add lukax/gimmeclip-skills
```

Gemini CLI:

```sh
gemini extensions install https://github.com/lukax/gimmeclip-skills
```

MCP only, no skills:

```sh
claude mcp add --transport http gimmeclip https://gimmeclip.com/mcp
```

Without a marketplace: `claude --plugin-dir /absolute/path/to/gimmeclip-skills`. For manual installs, copy each skill folder, including `scripts/gimmeclip.mjs`, to `.agents/skills/` (project) or `~/.agents/skills/` (personal), then start a new session.

The helper on its own:

```sh
node skills/gimmeclip-notes/scripts/gimmeclip.mjs tools
node skills/gimmeclip-notes/scripts/gimmeclip.mjs call get_transcript '{"url":"https://www.youtube.com/watch?v=jNQXAC9IVRw","query":"elephants","limit":3}'
node skills/gimmeclip-workflow/scripts/gimmeclip.mjs tools --code
node skills/gimmeclip-workflow/scripts/gimmeclip.mjs call search '{"query":"rank highlights"}' --code
```

## Support

Use the [contact page](https://gimmeclip.com/contact/) or open a [GitHub issue](https://github.com/lukax/gimmeclip-skills/issues). MIT license.
