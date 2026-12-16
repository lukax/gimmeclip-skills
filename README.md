# gimmeclip · 0.3.0

Turn public video links into files, watch links, captioned vertical clips and timestamped transcripts, or follow YouTube channels and clip their new videos. Works with YouTube, TikTok, Instagram, X, Reddit, Twitch, Kick and other sites with public videos. Private, paywalled and DRM-protected videos aren't supported.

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
- Each skill also bundles `scripts/gimmeclip.mjs`, a dependency-free Node 18+ helper for agents without MCP. It uses `/mcp` by default and `/mcp/code` with `--code`, sends `GIMMECLIP_API_KEY` as a bearer token when set, resumes media jobs by ID and retries only calls that are safe to repeat.

## Account (optional)

Guests share daily [limits](https://gimmeclip.com/docs/#limits). Following channels and the inbox need a free account. In Claude Code, add the account connector, then sign in from `/mcp`:

```sh
claude mcp add --transport http gimmeclip-account https://gimmeclip.com/mcp/account
```

Other clients can send an [account key](https://gimmeclip.com/account/) as `Authorization: Bearer gc_…`. A rejected key fails with HTTP 401 and is never retried anonymously.

## Code Mode (optional)

Add `https://gimmeclip.com/mcp/code` separately using OAuth or your account key. Pick the command for your client, then sign in:

```sh
claude mcp add --transport http gimmeclip-code https://gimmeclip.com/mcp/code
codex mcp add gimmeclip-code --url https://gimmeclip.com/mcp/code
gemini mcp add --transport http gimmeclip-code https://gimmeclip.com/mcp/code
```

This connector has only `search` and `execute`. Use `search({query: "find_moments"})` to discover supported methods. Pass a JavaScript function as a string, optional input and a new client-generated UUID to `execute({code, input, request_id})`. Keep that UUID for a retry of the same submission. To check progress, call `execute({run_id})`. The sandbox has no network access or credentials.

Open the returned review link to approve renders, batches, sharing and paid searches in your browser. Paid AI edits are disabled in Code Mode. At [Workflows](https://gimmeclip.com/workflows/) you can save a function, schedule it for matching new uploads from a followed channel, and check recent runs and costs. See [the workflow skill](skills/gimmeclip-workflow/SKILL.md) for a working function.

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
node skills/gimmeclip-workflow/scripts/gimmeclip.mjs call search '{"query":"rank highlights"}' --code
```

## Support

Use the [contact page](https://gimmeclip.com/contact/) or open a [GitHub issue](https://github.com/lukax/gimmeclip-skills/issues). MIT license.
