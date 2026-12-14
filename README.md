# Awesome Trial Reels Skills

Choose a meaningful change to an existing Reel, publish it as a trial and decide what deserves a second cut. The links go directly to the people who wrote the skills.

**Start with your next step** · Make variants with [OpenGrowth Trial Reels](https://github.com/monid-ai/skills/blob/ee3bec4b759c063143aa7489343d62b2457fb9fb/opengrowth/skills/trial-reels/SKILL.md) · Publish through [Trial Post](https://github.com/jsath/claude-skills/blob/e84c14576a2a800bba44a3297edfff77727dfb60/skills/social/trial-post/SKILL.md) · Compare hooks with [Reel Scorecard](https://github.com/jsath/claude-skills/blob/e84c14576a2a800bba44a3297edfff77727dfb60/skills/social/reel-scorecard/SKILL.md).

[Trial-native skills](#trial-native-skills) · [Trial-aware skills](#trial-aware-skills) · [Supporting skills](#supporting-skills) · [Workflow](#workflow) · [Platform references](#platform-references)

**12 trial-native · 7 trial-aware · 8 supporting.** For profiles, Stories and carousels, see [Awesome Instagram Skills](https://github.com/AgentDance/awesome-instagram-skills).

## Trial-native skills

These sources implement a trial setting, create specifically designed trial variants, or make decisions from trial observations. Choose by the stage you need.

### Plan & design trials

- **[Trial Reels Studio](https://github.com/ritu-dadhwal4/instagram-video-skills/blob/e58f149e50659066fe3557544db70402fcf5f9af/skills/trial-reels-studio/SKILL.md)** — Compare two opening lines on phone mockups while keeping the rest of the Reel fixed. The board records the winner you report. Claude Whiteboard for the live board. Use the format table for private projects. The Python builders delete files in the output folder. Always supply a new empty directory.<br>
  Ritu Dadhwal · [Upstream setup](https://github.com/ritu-dadhwal4/instagram-video-skills/blob/e58f149e50659066fe3557544db70402fcf5f9af/README.md) · [MIT](https://github.com/ritu-dadhwal4/instagram-video-skills/blob/e58f149e50659066fe3557544db70402fcf5f9af/LICENSE)

### Prepare variants

- **[NextWork Trial Reels](https://github.com/nextwork-projects/ai-video-editor-cooked/blob/9ac7dafd5a273baf006e58a30b622636a247e923/plugins/ai-editor/skills/trial-reels/SKILL.md)** — Choose alternate takes or opening lines, inspect each cut on a review page and hand approved versions to the posting step. Python, FFmpeg, Node and the project renderer. Posting needs Zernio authorization.<br>
  NextWork · [Upstream setup](https://github.com/nextwork-projects/ai-video-editor-cooked/blob/9ac7dafd5a273baf006e58a30b622636a247e923/README.md) · [MIT](https://github.com/nextwork-projects/ai-video-editor-cooked/blob/9ac7dafd5a273baf006e58a30b622636a247e923/LICENSE)
- **[OpenGrowth Trial Reels](https://github.com/monid-ai/skills/blob/ee3bec4b759c063143aa7489343d62b2457fb9fb/opengrowth/skills/trial-reels/SKILL.md)** — Produce a baseline and one-change variants with an edit manifest and a CSV for later measurements. Local HyperFrames, FFmpeg and optional speech-model download. Posting is manual.<br>
  Monid · [Upstream setup](https://github.com/monid-ai/skills/blob/ee3bec4b759c063143aa7489343d62b2457fb9fb/README.md) · [MIT](https://github.com/monid-ai/skills/blob/ee3bec4b759c063143aa7489343d62b2457fb9fb/LICENSE)
- **[Talking-head Trial Reels](https://github.com/artemnovitckii/claude-editing-skills/blob/beff6b868a8c1bdfad8661bd8a298497e75568a3/skills/trial-reels/SKILL.md)** — Package the same take three ways, with a headline, a highlighted phrase or a visualized number. FFmpeg, Node and a Groq transcription key. Multiple visual changes make this a packaging comparison.<br>
  Artem Novitckii · [Upstream setup](https://github.com/artemnovitckii/claude-editing-skills/blob/beff6b868a8c1bdfad8661bd8a298497e75568a3/README.md) · [MIT for code, separate font and media terms](https://github.com/artemnovitckii/claude-editing-skills/blob/beff6b868a8c1bdfad8661bd8a298497e75568a3/LICENSE)

### Publish trials

- **[ContentStudio Agent](https://github.com/contentstudioio/contentstudio-agent/blob/e0a7fc0a3aa484dfdf3a77059d91730db8847f4e/SKILL.md)** — Prepare a trial Reel draft and catch incompatible collaborator options before publication. ContentStudio CLI, API key and a connected Instagram account. Check the account’s plan and permissions.<br>
  ContentStudio · [Upstream setup](https://github.com/contentstudioio/contentstudio-agent/blob/e0a7fc0a3aa484dfdf3a77059d91730db8847f4e/README.md) · [MIT](https://github.com/contentstudioio/contentstudio-agent/blob/e0a7fc0a3aa484dfdf3a77059d91730db8847f4e/LICENSE)
- **[Hermoso Instagram](https://github.com/hermoso-ai/hermoso/blob/c66c27be2fc1ddacb221ae44dd7580d11e3cb974/skills/hermoso-instagram/SKILL.md)** — Choose a graduation strategy when scheduling a Reel through Hermoso’s Instagram connector. Hermoso CLI and an authorized account. The connector also has messaging and other write capabilities.<br>
  Hermoso · [Upstream setup](https://github.com/hermoso-ai/hermoso/blob/c66c27be2fc1ddacb221ae44dd7580d11e3cb974/README.md) · [MIT for the CLI and skills (upstream README)](https://github.com/hermoso-ai/hermoso/blob/c66c27be2fc1ddacb221ae44dd7580d11e3cb974/README.md)
- **[IG Publish](https://github.com/postzen-dev/instagram-agent-skill/blob/b345e91bdf1c16d5f1c2d57c238d9cfbfb9d5786/skills/ig-publish/SKILL.md)** — Build an Instagram Reel publication with manual or performance-based graduation and check the returned post status. PostZen MCP and account authorization. A write-capable extension of Jake Schincariol’s suite.<br>
  PostZen, extending Jake Schincariol’s suite · [Upstream setup](https://github.com/postzen-dev/instagram-agent-skill/blob/b345e91bdf1c16d5f1c2d57c238d9cfbfb9d5786/README.md) · [MIT](https://github.com/postzen-dev/instagram-agent-skill/blob/b345e91bdf1c16d5f1c2d57c238d9cfbfb9d5786/LICENSE)
- **[Instagram Skill](https://github.com/social-media-skills/instagram-skill/blob/840fad350ba6ac948f6536e5e4130856f6e0065a/skills/instagram-skill/SKILL.md)** — Preview a planned Reel locally and pass the selected graduation setting to the scheduler. Python, Pillow and FFmpeg for media. Publishing requires WoopSocial and a connected account.<br>
  Frank Heijdenrijk · [Upstream setup](https://github.com/social-media-skills/instagram-skill/blob/840fad350ba6ac948f6536e5e4130856f6e0065a/README.md) · [MIT](https://github.com/social-media-skills/instagram-skill/blob/840fad350ba6ac948f6536e5e4130856f6e0065a/LICENSE)
- **[OmniSocials](https://github.com/OmniSocials/omnisocials-agent-skills/blob/8b98524da9cc794b87cb81ad88819a7d06c3aff9/skills/omnisocials/SKILL.md)** — Inspect a post’s trial setting and choose how Instagram should handle graduation when preparing a Reel. Authorized OmniSocials account and CLI. The stored setting alone cannot confirm graduation.<br>
  OmniSocials · [Upstream setup](https://github.com/OmniSocials/omnisocials-agent-skills/blob/8b98524da9cc794b87cb81ad88819a7d06c3aff9/README.md) · [MIT](https://github.com/OmniSocials/omnisocials-agent-skills/blob/8b98524da9cc794b87cb81ad88819a7d06c3aff9/LICENSE)
- **[Trial Post](https://github.com/jsath/claude-skills/blob/e84c14576a2a800bba44a3297edfff77727dfb60/skills/social/trial-post/SKILL.md)** — Choose a finished cut, request manual graduation and inspect the Instagram target in the provider response. Claude Code and an authorized Zernio account. This skill can also publish to TikTok.<br>
  Johann (@johannships) · [Upstream setup](https://github.com/jsath/claude-skills/blob/e84c14576a2a800bba44a3297edfff77727dfb60/README.md) · [MIT](https://github.com/jsath/claude-skills/blob/e84c14576a2a800bba44a3297edfff77727dfb60/LICENSE)

### Measure & iterate

- **[Reel Loop](https://github.com/bagelunit/bagelunit-reel-kit/blob/42cbf840aca03fed71c038872c14985b3ac710bb/template/.claude/skills/reel-loop/SKILL.md)** — Turn a batch of mature trial results into one proposed change to the next cut, with an owner review between cycles. BagelUnit kit, Node and either connected Instagram Insights or the kit’s metrics CSV.<br>
  BagelUnit · [Upstream setup](https://github.com/bagelunit/bagelunit-reel-kit/blob/42cbf840aca03fed71c038872c14985b3ac710bb/README.md) · [see upstream terms](https://github.com/bagelunit/bagelunit-reel-kit/blob/42cbf840aca03fed71c038872c14985b3ac710bb/LICENSE)
- **[Reel Scorecard](https://github.com/jsath/claude-skills/blob/e84c14576a2a800bba44a3297edfff77727dfb60/skills/social/reel-scorecard/SKILL.md)** — Join a posting ledger to an analytics export and see which hook led on skip rate and watch time at comparable ages. CSV or Zernio analytics and a ledger with idea and hook IDs. The thresholds are the author’s defaults.<br>
  Johann (@johannships) · [Upstream setup](https://github.com/jsath/claude-skills/blob/e84c14576a2a800bba44a3297edfff77727dfb60/README.md) · [MIT](https://github.com/jsath/claude-skills/blob/e84c14576a2a800bba44a3297edfff77727dfb60/LICENSE)

## Trial-aware skills

Broader skills with an explicit trial-testing step in their instructions.

- **[Instagram Growth](https://github.com/social-media-skills/skills/blob/f28cef2b7067ec64e79c9d85421c022c06659e03/skills/instagram-growth/SKILL.md)** — Recommends trials for testing a format with people outside the existing audience. Brand profile and native Insights. Strategy only.<br>
  Frank Heijdenrijk · [Upstream setup](https://github.com/social-media-skills/skills/blob/f28cef2b7067ec64e79c9d85421c022c06659e03/README.md) · [MIT](https://github.com/social-media-skills/skills/blob/f28cef2b7067ec64e79c9d85421c022c06659e03/LICENSE)
- **[Instagram Organic](https://github.com/vidual-labs/digital-marketing-skills/blob/dd2540512398693bd41e7f761b0fb3c8607290c2/skills/marketing/instagram-organic/SKILL.md)** — Uses two or three hooks on one idea to diagnose creative fatigue with non-followers. Needs profile and account Insights. Platform limits should be checked in the app.<br>
  vidual-labs · [Upstream setup](https://github.com/vidual-labs/digital-marketing-skills/blob/dd2540512398693bd41e7f761b0fb3c8607290c2/README.md) · [MIT](https://github.com/vidual-labs/digital-marketing-skills/blob/dd2540512398693bd41e7f761b0fb3c8607290c2/LICENSE)
- **[Shortform Strategy](https://github.com/ericrisco/rsc-harness/blob/deb7f0945dc44392899b6462193c69f8193d289b/skills/shortform-strategy/SKILL.md)** — Includes a trial pilot and a review of its signal before the main audience sees the series. Needs a series premise and publishing context. Check account eligibility in the app.<br>
  Eric Risco · [Upstream setup](https://github.com/ericrisco/rsc-harness/blob/deb7f0945dc44392899b6462193c69f8193d289b/README.md) · [MIT](https://github.com/ericrisco/rsc-harness/blob/deb7f0945dc44392899b6462193c69f8193d289b/LICENSE)
- **[Viral Instagram Reels](https://github.com/vyralcontent/content-skills/blob/349e495d97029a3e6303a7510e3f39c73f36d8fe/skills/viral-instagram-reels/SKILL.md)** — Routes unproven ideas to a trial-specific decision guide. Uses a draft and audience brief. Check eligibility in Instagram. Ranking thresholds are the author’s heuristics.<br>
  Vyral · [Upstream setup](https://github.com/vyralcontent/content-skills/blob/349e495d97029a3e6303a7510e3f39c73f36d8fe/README.md) · [MIT](https://github.com/vyralcontent/content-skills/blob/349e495d97029a3e6303a7510e3f39c73f36d8fe/LICENSE)
- **[Nuzky Edit](https://github.com/nuzkyapp/nuzky/blob/25a9435cc9d2ce594d1b48955a5d1bb7f7f0c4e9/skills/nuzky-edit/SKILL.md)** — Specifically maps separately recorded hooks to matched Trial Reels exports. Nuzky desktop and its MCP connection. Imported music and footage need usage rights.<br>
  Nuzky · [Upstream setup](https://github.com/nuzkyapp/nuzky/blob/25a9435cc9d2ce594d1b48955a5d1bb7f7f0c4e9/README.md) · [GPL-3.0](https://github.com/nuzkyapp/nuzky/blob/25a9435cc9d2ce594d1b48955a5d1bb7f7f0c4e9/LICENSE)
- **[Reels Script](https://github.com/social-media-skills/skills/blob/f28cef2b7067ec64e79c9d85421c022c06659e03/skills/reels-script/SKILL.md)** — The production plan includes a trial-test step before a wider release. Brand and voice notes. Optional video generation may use paid services.<br>
  Frank Heijdenrijk · [Upstream setup](https://github.com/social-media-skills/skills/blob/f28cef2b7067ec64e79c9d85421c022c06659e03/README.md) · [MIT](https://github.com/social-media-skills/skills/blob/f28cef2b7067ec64e79c9d85421c022c06659e03/LICENSE)
- **[Viral Hooks](https://github.com/fliqrlabs/instagram-creator-skills/blob/76610290298533e261ee38b8231c76b300f191a4/skills/viral-hooks/SKILL.md)** — The instructions explicitly offer a two-opening trial with the body held constant. Creator profile and the shared Instagram playbook. Hook scores are editorial judgments.<br>
  Fliqr AI · [Upstream setup](https://github.com/fliqrlabs/instagram-creator-skills/blob/76610290298533e261ee38b8231c76b300f191a4/README.md) · [MIT](https://github.com/fliqrlabs/instagram-creator-skills/blob/76610290298533e261ee38b8231c76b300f191a4/LICENSE)

## Supporting skills

Use these for one step. For a trial publication use a source in the trial-native section.

### Plan & design trials — supporting

- **[Experimentation and A/B Testing](https://github.com/social-media-skills/skills/blob/f28cef2b7067ec64e79c9d85421c022c06659e03/skills/experimentation-and-ab-testing/SKILL.md)** — Uses the suite’s Reel script workflow to design controlled creative comparisons. Needs a goal and measurements. Scheduling is a separate WoopSocial step.<br>
  Frank Heijdenrijk · [Upstream setup](https://github.com/social-media-skills/skills/blob/f28cef2b7067ec64e79c9d85421c022c06659e03/README.md) · [MIT](https://github.com/social-media-skills/skills/blob/f28cef2b7067ec64e79c9d85421c022c06659e03/LICENSE)

### Prepare variants — supporting

- **[Content Repurposer](https://github.com/rajbchoudhary79/instagram-agent-skills/blob/02fe0f0e56afb8243e5002633331df1ffdc9617c/skills/content-repurposer/SKILL.md)** — Supplies traceable source cuts for a controlled opening test. SRT, VTT or source text. The Python segmenter uses the adjacent creator-core library.<br>
  Rajendra Prasad · [Upstream setup](https://github.com/rajbchoudhary79/instagram-agent-skills/blob/02fe0f0e56afb8243e5002633331df1ffdc9617c/README.md) · [MIT](https://github.com/rajbchoudhary79/instagram-agent-skills/blob/02fe0f0e56afb8243e5002633331df1ffdc9617c/LICENSE)
- **[Edit Style](https://github.com/jsath/claude-skills/blob/e84c14576a2a800bba44a3297edfff77727dfb60/skills/video/edit-style/SKILL.md)** — Creates a reviewed baseline cut to use across openings. Claude Code with a shell, FFmpeg and the upstream editing toolkit.<br>
  Johann (@johannships) · [Upstream setup](https://github.com/jsath/claude-skills/blob/e84c14576a2a800bba44a3297edfff77727dfb60/README.md) · [MIT](https://github.com/jsath/claude-skills/blob/e84c14576a2a800bba44a3297edfff77727dfb60/LICENSE)
- **[IG Reel](https://github.com/Jakeschincariol/instagram-agent-skill/blob/d03c56bb598be770c60b201f94237e5d1a4268a6/skills/ig-reel/SKILL.md)** — Draft alternative openings before locking the common body. Voice notes and a premise. The included Python scores are writing heuristics.<br>
  Jake Schincariol · [Upstream setup](https://github.com/Jakeschincariol/instagram-agent-skill/blob/d03c56bb598be770c60b201f94237e5d1a4268a6/README.md) · [MIT](https://github.com/Jakeschincariol/instagram-agent-skill/blob/d03c56bb598be770c60b201f94237e5d1a4268a6/LICENSE)
- **[IG Repurpose](https://github.com/Jakeschincariol/instagram-agent-skill/blob/d03c56bb598be770c60b201f94237e5d1a4268a6/skills/ig-repurpose/SKILL.md)** — Turns a source passage into an edit brief before making variants. Supply material you own or can reuse and retain the surrounding context.<br>
  Jake Schincariol · [Upstream setup](https://github.com/Jakeschincariol/instagram-agent-skill/blob/d03c56bb598be770c60b201f94237e5d1a4268a6/README.md) · [MIT](https://github.com/Jakeschincariol/instagram-agent-skill/blob/d03c56bb598be770c60b201f94237e5d1a4268a6/LICENSE)
- **[Instagram Reels Publishing](https://github.com/social-media-skills/skills/blob/f28cef2b7067ec64e79c9d85421c022c06659e03/skills/instagram-reels-publishing/SKILL.md)** — Use the asset checklist before handing the file to a trial-capable publisher. WoopSocial can schedule ordinary Reels. Some audio and tagging steps stay in the app.<br>
  Frank Heijdenrijk · [Upstream setup](https://github.com/social-media-skills/skills/blob/f28cef2b7067ec64e79c9d85421c022c06659e03/README.md) · [MIT](https://github.com/social-media-skills/skills/blob/f28cef2b7067ec64e79c9d85421c022c06659e03/LICENSE)
- **[Reel Captions](https://github.com/jsath/claude-skills/blob/e84c14576a2a800bba44a3297edfff77727dfb60/skills/video/reel-captions/SKILL.md)** — Freezes Instagram post copy while a different element is tested. Supply the final script or video and the creator’s caption settings. These are post descriptions.<br>
  Johann (@johannships) · [Upstream setup](https://github.com/jsath/claude-skills/blob/e84c14576a2a800bba44a3297edfff77727dfb60/README.md) · [MIT](https://github.com/jsath/claude-skills/blob/e84c14576a2a800bba44a3297edfff77727dfb60/LICENSE)

### Measure & iterate — supporting

- **[IG Audit](https://github.com/Jakeschincariol/instagram-agent-skill/blob/d03c56bb598be770c60b201f94237e5d1a4268a6/skills/ig-audit/SKILL.md)** — Helps interpret the shapes of retention curves after equal-age observations are collected. Pasted metrics or screenshots. Comparisons depend on consistent metric definitions.<br>
  Jake Schincariol · [Upstream setup](https://github.com/Jakeschincariol/instagram-agent-skill/blob/d03c56bb598be770c60b201f94237e5d1a4268a6/README.md) · [MIT](https://github.com/Jakeschincariol/instagram-agent-skill/blob/d03c56bb598be770c60b201f94237e5d1a4268a6/LICENSE)

## Workflow

1. **Check eligibility.** Look for the Trial option on the intended account. Choose a question a cold audience can answer, such as whether the opening shot makes the action clear.
2. **Choose the source.** Use footage you own or have permission to edit. Keep a baseline export and note the source timecodes.
3. **Change one thing.** For a hook test, keep the body, duration, sound and caption fixed. Give each version an ID before exporting. Watch the transition into the shared body.
4. **Confirm trial mode.** Check the destination and choose manual or automatic sharing deliberately. Record the post ID, time and requested mode. A provider receipt alone cannot tell you that Instagram later shared it with followers.
5. **Compare like with like.** Take both measurements at the same elapsed age and from the same source. Record views, watch time and the metric you chose in advance. Leave missing values blank.
6. **Decide and repeat.** Check actual status in Instagram. If one opening merits a wider release, use the account’s sharing controls. Carry the winning idea into another owned clip and see whether the observation repeats.

### Practice with three opening lines

A coffee creator tries a question (A), a lighting payoff (B) and a camera direction (C). At 48 hours the illustrative counts are 1,200, 1,500 and 1,350 views. Ask your agent to calculate both lifts against A and flag any comparison it cannot make if C was measured at 24 hours.

Expected check: B leads A by 25%. C leads A by 12.5% only at equal age. If C is younger, wait for its 48-hour count. Repeat on another clip before changing your workflow.

[Watch the 21-second example](https://reeltrials.com/watch/three-reel-hooks) · [Download the blank CSV](https://reeltrials.com/guides/three-hooks.csv). Both resources are from ReelTrials, the directory maintainer.

## Platform references

[Meta’s introduction to Trial Reels](https://about.fb.com/news/2024/12/trial-reels-try-content-non-followers-first-see-what-perfoms-best/) explains non-follower distribution and sharing with everyone. [Zernio’s Instagram documentation](https://docs.zernio.com/platforms/instagram) covers account and connector prerequisites. Both are platform references.

## About this directory

Last source review **2026-12-12**. Entries link to the reviewed upstream revision and setup instructions. Review covered source and documentation. Installation, connector charges and live publishing were not tested. See the [catalog evidence](data/directory.json) and [selection and update process](CONTRIBUTING.md).

Maintained by [ReelTrials](https://reeltrials.com/), which develops Trial Reels automation.
