# gimmeclip · 0.6.0

Turn public video links into files, watch links, captioned vertical clips and timestamped transcripts, or follow YouTube channels and clip their new videos. Works with YouTube, TikTok, Instagram, X, Reddit, Twitch, Kick and other sites with public videos. Private, paywalled and DRM-protected videos aren't supported.

**Start without an account or API key.** The plugins connect to `https://gimmeclip.com/mcp` (Streamable HTTP) with 17 named tools. Try `get_transcript` for quotes, `edit_video` for captions or `download_video` for a file. Sign in on the same connection for your clip library, follows and inbox. For programmable workflows, use [Code Mode](#running-a-workflow) at `https://gimmeclip.com/mcp/code`.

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
- Each skill also bundles `scripts/gimmeclip.mjs`, a dependency-free Node 18+ helper for agents without MCP. It sends `GIMMECLIP_API_KEY` as a bearer token only when set. Use a [personal key](https://gimmeclip.com/account/) for account access, never paste it in chat. HTTP 401 stops the call; the helper never retries a rejected key anonymously.

## Running a workflow

Connect to `https://gimmeclip.com/mcp/code` separately or use the helper with `--code`. This endpoint has just two tools, `search` and `execute`. Both work without a key.

1. Call `search({query: "get_transcript"})` to get the method signature. Guests can discover all methods. A guest can start **3 runs per IP per UTC day**, with up to **4 method calls per run**, tighter compute limits and the usual [media quotas](https://gimmeclip.com/docs/#limits).
2. Call `execute({code, input, request_id})`. Generate a fresh random UUIDv4 in the client for each start. Keep the UUID, code and input together and retry a lost receipt with exactly those values. Pass a deterministic async JavaScript arrow function as a string and data as a JSON object. For example, use `async ({url, query}) => (await gimmeclip.get_transcript({url, query, limit: 3})).matches` with the video URL and phrase in `input`. Await methods in sequence, return compact JSON and leave job polling to gimmeclip. No network, Web APIs or credentials inside the function.
3. Check progress with `execute({run_id})` only. Stay on the same connection and identity; guest polls must come from the same IP. Read `structuredContent.result` when done.
4. On `structuredContent.error.code === "account_required"`, the blocked step did **not** run. Show any proposed action. Use the `_meta["mcp/www_authenticate"]` challenge to sign in on `/mcp/code`, or configure a personal key outside chat. If the user wants to continue, resubmit the **same code, input and request_id**. This starts a **new signed-in run**; earlier reads may repeat. Sign-in never upgrades a guest run or resumes it automatically.
5. When a signed-in run reaches `approval`, open its `review_url` to approve or reject the proposed step in your browser. Then poll the signed-in `run_id`. Renders (including batches), sharing, credit ceilings, follow changes, inbox updates and clip deletion require review. Code Mode cannot request payment quotes, make payments or run paid AI edits.

Sign in to inspect plan and balance, manage your clip library, follow channels or use your inbox. At [Workflows](https://gimmeclip.com/workflows/) you can save a function, schedule it for matching uploads from a followed channel, and check runs and costs. Scheduling does not grant approval. See the [workflow skill](skills/gimmeclip-workflow/SKILL.md) for batches and guest kits.

## Upgrading to MCP 6.0.0

- **Named tools:** Set your server to `https://gimmeclip.com/mcp` and refresh `tools/list`. For OAuth, this is the default resource when omitted and uses scope `account`.
- **Code Mode:** Move `search` and `execute` to `https://gimmeclip.com/mcp/code` and refresh `tools/list`. Request this full OAuth resource explicitly with scope `workflows`. Do not switch to named tools to skip a review.
- **Reconnect** if you used a different URL or had a workflow grant for `/mcp`. Existing `/mcp/code` grants and personal API keys still work.
- The separate [Claude library plugin](https://github.com/lukax/gimmeclip-plugin) stays on `/mcp/claude` with its existing permissions.

## Installation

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

MCP only, no skills: use `https://gimmeclip.com/mcp` in your client, or pick one command:

```sh
claude mcp add --transport http gimmeclip https://gimmeclip.com/mcp
codex mcp add gimmeclip --url https://gimmeclip.com/mcp
gemini mcp add --transport http gimmeclip https://gimmeclip.com/mcp
```

Without a marketplace: `claude --plugin-dir /absolute/path/to/gimmeclip-skills`. For manual installs, copy each skill folder, including `scripts/gimmeclip.mjs`, to `.agents/skills/` (project) or `~/.agents/skills/` (personal), then start a new session.

## Using the helper without MCP

```sh
helper=skills/gimmeclip-notes/scripts/gimmeclip.mjs
node "$helper" tools
node "$helper" call get_transcript '{"url":"https://www.youtube.com/watch?v=jNQXAC9IVRw","query":"elephants","limit":3}'
```

`tools` lists the 17 named tools on `/mcp`. The helper waits for media jobs by ID unless you pass `--no-wait`. Add `--text` to a full transcript request to read the timestamped speech. The helper retries only safe calls after brief network failures.

For Code Mode, pass `--code` for discovery, starts and status checks:

```sh
node "$helper" tools --code
node "$helper" call search '{"query":"get_transcript"}' --code
node "$helper" call execute '{"code":"async args => (await gimmeclip.get_transcript(args)).matches","input":{"url":"https://www.youtube.com/watch?v=jNQXAC9IVRw","query":"elephants","limit":3}}' --code
```

The CLI generates a UUIDv4 for a start if you omit `request_id` and prints it to stderr **before** submitting. Save it and add it explicitly to the original JSON for a retry or sign-in. A workflow call returns one snapshot. To check it, replace `RUN_ID` with the returned `run_id`: `node "$helper" call execute '{"run_id":"RUN_ID"}' --code`.

## Support

Use the [contact page](https://gimmeclip.com/contact/) or open a [GitHub issue](https://github.com/lukax/gimmeclip-skills/issues). MIT license.
