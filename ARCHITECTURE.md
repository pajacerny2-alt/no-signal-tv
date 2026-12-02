# NO SIGNAL TV — Autonomous Network Architecture

Status: architecture baseline, December 2026  
Target: iPhone-first operation, 0 CZK/month, English-language original interdimensional comedy.

## Product definition

NO SIGNAL TV is an original fictional broadcast network. Each short video is presented as a transmission from a different reality. The creative reference is absurd interdimensional television, but all characters, names, jokes, products, scripts, visuals and recurring lore must be original. Do not copy protected characters, catchphrases, logos, music or recognizable show assets.

Initial channels:
- BREAKING NEWS — deadpan reports from impossible realities.
- GALACTIC SHOPPING — absurd interdimensional infomercials.
- FORBIDDEN CHANNELS — strange transmissions and recurring mystery.
- DIMENSIONAL WEATHER — forecasts for impossible locations.

## Existing project baseline (main)

The repository already contains a working single-page web studio:
- `index.html`: current main application and Puter.js integration.
- `studio-v05.html` / `studio-v06.html`: earlier studio snapshots.
- Current application stores episode state in browser `localStorage`.
- Existing features include AI script drafting through Puter.js, optional editorial pass, script quality/timing checks, browser speech preview, Puter text-to-speech, browser canvas/MediaRecorder video export, optional Puter text-to-video, episode workflow statuses, and JSON backup/import.

Do not replace the current app or change the existing loader/workflow blindly. Extend the existing application in small, reversible steps. Keep GitHub Actions out of the design.

## Architecture: practical zero-cost tiers

### Tier A — works now in the browser
- GitHub Pages: static control panel, no server-side rendering.
- Puter.js: AI requests initiated by the signed-in user in the browser; subject to account allowances, quotas and provider availability.
- Browser APIs: speech preview, canvas composition and MediaRecorder export where supported by the iPhone browser.
- localStorage: local episode queue and settings; export/import JSON backups regularly.

Important: a page using localStorage and browser AI is not an unattended cloud worker. The browser must be opened, signed in and kept active for interactive generation/rendering. iOS may suspend background tabs. Do not promise overnight or 24/7 AI production from this tier.

### Tier B — cloud orchestration (only after the browser workflow is stable)
- Cloudflare Workers Free: lightweight API endpoints and orchestration.
- Cloudflare Cron Triggers: scheduled queue checks.
- Cloudflare D1: episode metadata, job state, publishing records and analytics summaries.
- Cloudflare R2 is not assumed free at the required scale; do not store large video files there until pricing/allowances are checked.
- Workers coordinate jobs; they are not an FFmpeg video-rendering server. Keep video rendering in a supported browser or another explicitly available compute environment.

### Tier C — publishing and analytics
- Start with exported, reviewed MP4 files and the platform's native creator publishing/scheduling tools.
- Investigate TikTok's official Content Posting API only if the intended app and use case qualify. Direct Post requires approved scopes and creator authorization; unaudited clients are restricted to private visibility. TikTok's developer guidelines also reject apps that are merely private utilities for uploading to accounts managed by the developer. Do not build browser automation, scraping or unofficial bots to bypass this.
- Keep an explicit publish state and retain the creator's final control over publication.
- Analytics should use creator-authorized, permitted data sources; do not scrape TikTok.

## Episode data model

Each episode should have:
- id, channel, title, hook, synopsis
- script, timed_shots, visual_prompt, voice_direction, sound_design, captions
- duration_seconds, language (en), originality_notes
- status: idea | script_draft | script_approved | render_queued | rendered | publish_ready | scheduled | published | rejected
- asset references, created_at, updated_at
- publish_platform, publish_id, published_at (only when available)
- metrics: views, average_watch_time, completion_rate, shares, comments, saves (only when sourced)

Never mark an episode as published merely because it was exported or added to a queue.

## Production pipeline

1. Idea engine creates multiple premises and checks recent episode titles/synopses to reduce repetition.
2. Script engine creates a 45–75 second English episode with a strong opening, escalation and payoff.
3. Editorial QA checks originality, clarity, timing, language, safety, and whether visuals are feasible to produce.
4. Shot planner creates a small set of coherent visual shots with character continuity.
5. Asset generation creates visuals and narration using available, permitted tools and explicit quota checks.
6. Renderer creates vertical 9:16 MP4 with readable captions, balanced audio and no third-party watermark.
7. QA checks file playback, dimensions, duration, sound, captions and accidental duplicates.
8. Publishing queue prepares caption, hashtags and preferred publishing window; creator/platform-authorized flow handles final publication.
9. Analytics records permitted performance data and informs future topic selection.

## Zero-cost operating rules

- No paid API keys, paid subscriptions, paid CI or GitHub Actions.
- Do not assume free AI or video generation is unlimited or suitable for unattended jobs.
- Keep a hard daily generation cap and stop when quotas are exhausted.
- Prefer original scripts and original/licensed visuals, music and sound.
- Do not use copyrighted TV characters, show clips, music or copied viral videos.
- Do not include an NO SIGNAL watermark in content submitted through TikTok's Content Posting API unless current TikTok rules explicitly permit it; check the current sharing guidelines before implementation.
- Keep secrets out of the repository and browser JavaScript. Any server credentials belong in the platform's secret store.

## Delivery milestones

1. Audit and stabilize the existing browser studio; preserve existing episode data and add export/import safeguards.
2. Improve the episode model and AI prompt system for the four launch channels.
3. Build a repeatable vertical-video renderer and reliable MP4 export on supported iPhone browsers.
4. Add a persistent cloud queue and scheduler only after free-tier limits are validated.
5. Add permitted publishing workflow and analytics.
6. Enable the highest safe level of autonomy supported by the available free services; clearly label any step that still requires the creator's device, login, approval or action.

## First acceptance test

From an iPhone Safari session, create one original English episode, save it as a draft, preview narration, render/export a vertical video, reopen the studio, and confirm the episode is still present or can be restored from JSON backup. No paid service and no GitHub Actions should be required.
