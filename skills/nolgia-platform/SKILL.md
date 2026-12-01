---
name: nolgia-platform
description: "Generate images, video, audio, and 3D models on the NOLGIA platform with the `nolgia` CLI or the NOLGIA MCP server (https://mcp.nolgia.ai/mcp): auth, model choice from the live catalog, async jobs, reference images, outpainting, voices, credits, and failure recovery. Use when: the user asks for AI-generated media and NOLGIA is available, e.g. 'generate an image', 'make a video', 'animate this photo', 'extend this image to 9:16', 'make a voiceover', 'check my jobs', or 'assemble these clips into one video'. NOT for: directing craft and multi-shot planning (use nolgia-video-prompting), vertical UGC ad production (use nolgia-ugc-ads), or editing media locally without the platform."
version: 1.13.0
author: NOLGIA
license: MIT
metadata:
  tags: [nolgia, video-generation, image-generation, audio-generation, cli, mcp]
  related_skills: [nolgia-video-prompting, nolgia-ugc-ads]
---

# NOLGIA Platform

NOLGIA generates images, video (with native audio), audio/TTS, and 3D
models through one API. Two ways in from an agent:

- **CLI** (this skill's default): `nolgia`. Add `--json` for machine
  output. Install with `brew install nolgiainc/nolgia/nolgia` or
  `npm install -g @nolgia/cli`; other routes are in the
  [CLI install guide](https://github.com/nolgiainc/nolgia-cli#installation).
- **MCP**: `https://mcp.nolgia.ai/mcp` (Streamable HTTP; OAuth sign-in to
  NOLGIA). The Claude plugin connects it
  as `nolgia`; in claude.ai and Cowork, where there is no CLI, use these
  tools. Tools `nolgia_text_to_image`, `nolgia_image_to_image`,
  `nolgia_text_to_video`, `nolgia_image_to_video`, `nolgia_text_to_audio`,
  `nolgia_generate_3d`, `nolgia_list_models`, `nolgia_list_voices`,
  `nolgia_list_jobs`, `nolgia_cancel_job`, `nolgia_list_assets`,
  `nolgia_get_asset`, `nolgia_get_account`, plus characters, projects and
  presets. The same catalog and rules as the CLI flags below.

## Auth

```bash
nolgia auth login     # device-flow sign-in in the browser
nolgia auth status    # verify: prints "email (tier)"
```

CI and headless runs can sign in with a personal access token instead; the
user sets that up from the CLI docs. Never ask for a token or paste one into
chat or logs.

`NOLGIA_API_URL=https://api.stg.nolgia.ai` targets staging: use it for
experiments, production for deliverables.

## The catalog is the source of truth

Never guess a model id, a ratio, a tier or a price. Read them live (with the
MCP server, `nolgia_list_models` and `nolgia_list_voices`):

```bash
nolgia models list --modality video      # ids, durations, ratios, credits
nolgia models get seedance-2.5           # one model: tiers, references, ratios
nolgia voices list --model <tts model>   # voice ids for --voice
```

Quote credits from those reads or from `--cost-only`, never from memory: the
catalog moves every week. Older `fal-ai/...` spellings and some replaced
models still resolve to their current model, but write the canonical id the
catalog lists.

## Generate

```bash
# Image (prints the signed URL; --out saves it). Default model: auto, as on
# the website: NOLGIA picks the model for the request and the job names it.
nolgia gen image --prompt "isometric server room, dramatic lighting" --out img.png

# 3D (GLB): 1 to 4 photos; --draft for a cheap first pass. Price it with --cost-only.
nolgia gen 3d --input front.png --out model.glb

# Video (async job; waits by default, --no-wait returns the job id).
# Default model: seedance-2.5.
nolgia gen video --prompt "drone shot over a rocky coastline at dawn" \
  --duration-seconds 10 --aspect-ratio 16:9 --out clip.mp4

# Image-to-video (character/product consistency): --input uploads the file.
# Needs a model that takes a start image (`nolgia models get <model>`).
nolgia gen video --model seedance-2.5 \
  --input portrait.png --prompt "she turns to camera and smiles" --out talk.mp4

# Reference-to-video (remix existing footage; Seedance 2.0 Pro):
# --video-ref = video asset UUID (up to 3; MP4/MOV, 480p-720p, 2-15s and
# 50MB combined; this model REQUIRES at least one), --element = image
# asset UUID (up to 9). Address them in the prompt as @Video1.. / @Image1..
# seedance-2.5 takes references too (up to 10 clips and 30 images, plus
# --video-task edit or extend); read its limits with `nolgia models get`.
nolgia gen video --model seedance-2.0-pro-r2v \
  --video-ref <video asset uuid> --element <image asset uuid> \
  --prompt "@Video1 restaged in the style of @Image1" \
  --quality 1080p --bitrate high --out remix.mp4

# Outpaint: grow an image you already have to a new ratio (flux-expand).
# Keeps the source pixels and paints the added margins; --prompt is optional.
nolgia gen image --expand-to 9:16 --input still.png \
  --prompt "more of the sandy beach" --out vertical.png

# Speech: pick a voice, then generate. Music/SFX models take no voice.
nolgia voices list --model elevenlabs-tts-v3
nolgia gen audio --model elevenlabs-tts-v3 --voice <voice id> \
  --prompt "Welcome back. Here is what changed this week." --out vo.mp3
nolgia gen audio --prompt "warm lofi beat, vinyl crackle" --out bed.mp3
```

`--quality` selects a model-specific resolution tier (premium tiers cost
more; tiers and per-tier credits in `nolgia models get <model>`;
`--cost-only` prices the request without submitting it). `--end-frame
<image asset uuid|file>` pins the final frame next to `--input` on models
with end-frame support, and `nolgia assets frame <video asset id> [--at
SECONDS]` extracts a still (default: last frame) to chain clips.

## Video model selection (credits differ several times over)

| Model | Duration | Best for |
|---|---|---|
| `seedance-2.5` (default) | 4-30s | general cinematic video, and live action people in films, commercials and music videos at 720p with reference elements (`--element`, up to 30), dialogue included (one voice `--audio-ref` per speaker); NOLGIA's pick for a cinematic scene, and at 480p 9:16 for a creator holding a product |
| `minimax-h3` | 4-15s | a music video's sung close up at 768p, lip synced to the song slice (`--audio-ref`); its stream is bitrate starved at 768p and 2k, so never for dialogue or any other shot |
| `seedance-2.0-pro-t2v` | 4-15s | **multi-shot** (`--shot`), native audio |
| `omni-1.2-flash` | 3-15s | Google's video model, and NOLGIA's pick for animating a product photo: one short clip with native audio and lines written in the prompt (`The man in the blue sweater replies: "..."`); 720p (default), 360p drafts, 1080p or 4K with `--quality` (1080p and 4K are Google's upscale of a new 720p render); a start frame, a start and end frame, and up to 6 reference images (`--element`, `@Image1` to `@Image6`) for products, places and stylized or fictional characters; it cuts to several shots unless the prompt says "In a single continuous shot." |
| `omni-1.2-flash-edit` | follows the source | one clip (`--video-ref`, 3-15s, at most 32 MB) comes back with the change you describe, plus up to 2 reference images; not offered in the EEA, the UK or Switzerland |
| `runway-aleph-2` | follows the source | NOLGIA's pick for changing one thing in a clip (`--video-ref`, 2-30s); keeps the source's audio |
| `wan-3.0` | 5-30s | the low-cost lane: 1080p by default, 480p and 720p cheaper; a start frame, or references (up to 10 images and 5 clips, never beside a start frame); the Starter-plan pick for animating a product photo |
| `wan-3.0-prime` | 5-30s | NOLGIA's pick for swapping a person in a clip (`--video-task reference` with the clip and the new person's photo) |
| `kling-v4` | 3-30s | silent B roll, establishing shots and wides from a finished keyframe (start and end frame, up to 8 elements); audio is always on |
| `heygen-avatar-iv` | length of the voice track | lip sync: a portrait (`--input`) speaks an audio track (`--audio-ref`) |

Prices per tier, ratios and reference limits: `nolgia models get <model>`.
NOLGIA's picks above come from its blind tests in November 2026; the catalog
can move after that, so check it before you recommend one.

Veo is no longer offered, and `veo-3.1`, `veo-3.1-fast` and `veo-3.1-lite`
are left off the model list. A request naming one renders on `omni-1.2-flash`
at the matching tier and price, with "In a single continuous shot." appended
to the prompt, and the job (and its `--cost-only` quote) carries a warning.
Older jobs keep their Veo label. The older `omni-1.1-flash` and
`omni-1.1-flash-edit` stay selectable until Google moves them to 1.2 on
December 3, 2026.

## Image model selection

With no `--model`, `auto` picks for you. When you name one:

| Job | Model |
|---|---|
| a photo of people | `seedream-5.5` at `--quality 2k` with `--aura false` |
| words that must read, thumbnails, UI | `gpt-image-2.6-flare` |
| a product photo from the real product, or a `--mask` edit | `gpt-image-2.5-flare` |
| a menu, chalkboard or dense layout | `nano-banana-2.1` at `--quality 2k` |
| many references (up to 14), sheets and state edits | `nano-banana-pro` |
| grow a picture to a new ratio | `flux-expand` (via `--expand-to`) |

Always set `--aspect-ratio` explicitly for vertical content, and check the
model publishes it (`nolgia models get <model>`).

## Multi-shot (Seedance 2.0 Pro cuts between shots natively)

```bash
nolgia gen video --model seedance-2.0-pro-t2v \
  --prompt "Gritty 35mm film look." --generate-audio true \
  --shot "8:WIDE SHOT. Rural highway, one car heading south.|engine, wind" \
  --shot "4:MCU. The driver glances at the dead radio.|AM static cuts out"
```

Up to 8 shots; clip duration = sum; `--prompt` becomes overall
style/context; `|` separates an optional per-shot audio direction. A film take
does not use this flag: it writes its cuts inside one prompt on `seedance-2.5`
(see the `nolgia-video-prompting` skill for the directing craft and the film
standard).

## Jobs, assets, credits

```bash
nolgia gen video --prompt "..." --no-wait --json   # {"job_id": "..."}
nolgia wait <job_id> --timeout 600 --json          # blocks to terminal state
nolgia status <job_id>                             # snapshot of one job
nolgia jobs list --status running                  # every job in flight
nolgia jobs list --status failed --limit 10        # what went wrong lately
nolgia assets list --modality video --limit 5      # id, modality, signed URL
nolgia billing credits                             # both pools
```

Video jobs take minutes. A job the server accepted is never lost: if the
wait times out, the CLI names the job id and exits 75; follow it with
`nolgia wait <job_id>` instead of submitting again (a re-run bills again).
Asset signed URLs **expire in 15 minutes**: download promptly (`--out`
handles this). A video's `signed_url` (what `--out` saves) is the model's
original: for Seedance 2.5 and every Topaz restore that can be HEVC 10-bit or
a 4:4:4 QuickTime file. Edit, grade and upscale from it. A ready
`playback.signed_url` is the 8-bit H.264 copy for players;
`nolgia api GET "/assets/<id>?variant=playback&disposition=attachment"` gives
its download link for an app that refuses the original. PAT requests spend the `shared_topup` (API) pool only; `402`
means top up.

## Characters, projects, tags

```bash
nolgia characters create --name "Captain Nova" \
  --description "silver-haired astronaut, teal flight suit" \
  --reference-asset-id <uuid>                      # up to 4 reference images
nolgia characters list                             # id, name, ref count
nolgia projects create --name "Q3 launch"
nolgia projects add-assets <project_id> --asset-id <uuid> --asset-id <uuid>
nolgia gen image --prompt "..." --project-id <uuid>  # file the result at creation
nolgia assets upload ref.png --project-id <uuid>   # uploads file the same way
nolgia assets tag <asset_id> --tag hero --tag campaign   # REPLACES the set; --clear wipes
nolgia assets list --tag hero --project-id <uuid>  # filter by tag / project
```

Characters keep a recurring subject consistent: `gen image --character-id
<uuid>` and `gen video --character-id <uuid>` bind a character's reference
and description to the render. The description carries its canonical outfit
and accessories and overrides written wardrobe, so a story role in a film is
dressed into a role cast sheet and sent with `--element` instead. Projects group assets (an asset can be in
many); tags label and filter them. Prefer `--project-id` on
`gen`/`assets upload` over after-the-fact `projects add-assets` when the
destination project is known up front.

## Assemble clips into ONE finished video (timeline + render)

A project is a FOLDER of assets, not a video. To turn several clips into a
single finished cut, build a Studio **composition** (a timeline) and
**render** it.

```bash
# Build the timeline from clips IN ORDER, render it, wait for the finished file.
nolgia compositions create --name "launch-trailer" \
  --clip <shot1_uuid> --clip <shot2_uuid> --clip <shot3_uuid> \
  --project <project_uuid> \
  --render --wait --json        # -> {"asset_id","url",...} of the finished MP4

# Or in two steps / to re-check a slow render:
nolgia compositions render <composition_id> --wait
nolgia compositions status <render_id>
```

- Clips play back to back in the given order; each clip's own audio is mixed
  in (pass `--mute` for a silent cut). Canvas defaults to `1920x1080`; set
  `--width`/`--height` (e.g. `--width 1080 --height 1920` for vertical).
- Renders take a few minutes and are capped at 15.

**Never** report a "final video" or "final cut" until a render has
**succeeded** and you can name the produced asset id/URL. Clips dropped into
a project folder are not the video the customer asked for.

## Desktop apps (the NOLGIA plugins)

The NOLGIA plugins for Blender, After Effects, Premiere Pro, Illustrator,
Photoshop and DaVinci Resolve Studio (https://nolgia.ai/plugins) connect the
person's own app once it is signed in with **Connected** on. NOLGIA Agent at
nolgia.ai/agent works in those apps through the same plugins.

```bash
nolgia api GET /bridge/sessions                       # the connected apps on their computer
nolgia api GET /desktop-apps/<app>/rules              # the rules for working in that app
nolgia api POST /bridge/commands --body @command.json # e.g. {"app":"blender","kind":"info"}
nolgia api GET /bridge/commands/<id> --query wait=25  # repeat until it is not queued or running
```

With the MCP server the same commands are the `nolgia_app_*` tools. Every
command kind, its arguments, the code each app runs and the commands that
wait for the person's approval: https://docs.nolgia.ai/guides/desktop-apps.html

Reach an app only through its NOLGIA plugin. Never script it from outside:
no AppleScript or `osascript`, no COM, no Windows UI automation, no simulated
keystrokes or clicks. Those skip the person's Activity list, **Ask before
running code** and the plugin's error handling, and a bad call can crash the
app and lose unsaved work.

## Failure recovery

- `content_policy_violation` / `partner_validation_failed`: the upstream
  provider sometimes rejects benign prompts. Retry once verbatim; if it
  repeats, rephrase the flagged sentence rather than fighting the filter.
- `400` naming a capability (tier, ratio, reference count): the model does
  not publish it. Read `nolgia models get <model>` and adjust; the message
  lists what the model accepts.
- `409` on submit: an identical request is already a job; the CLI names it.
  Follow that job, or pass `--idempotency-key <new key>` to run the same
  request again on purpose.
- Estimate before big batches with `--cost-only`, and confirm with the user
  before anything over about 2,000 credits.
