# Projects and ideas for Trial Reels skills

[Directory](../README.md) · [Creator workflows](trial-workflows.md)

The directory lists existing agent instructions. The resources below are libraries, connectors, articles and workflows that could supply one step of a new skill. The briefs describe proposed behavior. Related skills may already cover part of each job.

## Projects to adapt

| Resource | Reusable capability | What a skill would add |
| --- | --- | --- |
| [Reelsmith](https://github.com/artillic/reelsmith/blob/03dc95fc8604f34aeb7515279189256438e3dcdc/README.md) | Preview hook overlays on a common clip and prepare Metricool drafts. | Accept exact creator text, show an opening contact sheet and flag any unconfirmed trial setting. The upstream describes draft support and a separate probe. |
| [PostWire’s n8n template](https://n8n.io/workflows/20396-test-instagram-trial-reel-hooks-with-gemini-veo-31-postwire-and-sheets/) | Send each variant with a stable request key, log results in Sheets and alert on failure. | Accept approved files instead of generating an entirely new scene per hook. Add a review stop before any paid generation or public write. |
| [Gramflow for n8n](https://github.com/0m4r/n8n-nodes-gramflow/blob/0adf3027528cf8770ff4abb88983d05d936979ee/README.md) | Set manual or performance-based graduation when creating a Reel container. | Preview the exact destination and sharing policy, require a supported selection and reconcile container and publication IDs. |
| [Meta Reels Direct](https://github.com/Korzgun/meta-reels-direct/blob/d521b77f7f1ec0c426a81141467558518877254d/README.md) | Preview a local MP4 upload and track a resumable transfer. | Show the file fingerprint and trial choice. On timeout, look up the existing container before permitting another attempt. |
| [Reel Lab](https://github.com/paulrlea/reel-lab/blob/07f7569d94039d7cab23af30cccdbd11dd3e86e1/README.md) | Stage local drafts and keep dry-run approvals separate from live approvals. | Give the creator a reviewable calendar and a list of unresolved jobs. The project documents mocked API tests. |
| [Instagram Account MCP](https://github.com/joinhackyard/instagram-account-mcp/blob/8fdd946ada82baadf66878edcc3c2780a90c152f/README.md) | Group several trial variants and compare a chosen metric. | Read back the account, elapsed ages and audience state, then hand the decision to the owner. Avoid automatic reposting. |
| [Ming’s retention chart guide](https://mingbuilds.com/guides/ig-retention) | Distinguish a retention curve from a cumulative views chart and export observations. | Accept a creator-supplied screenshot, mark uncertain readings and ask for a clearer image when labels are missing. |

Read the pinned source and terms before reuse. Gramflow, Meta Reels Direct and Instagram Account MCP include MIT licenses at these revisions. For Reelsmith and Reel Lab, no root license was confirmed. Use their documented behavior as a reference and check with the authors before copying code. Hosted services have their own access and pricing terms.

## Skill briefs

These examples describe tasks a creator could delegate. The linked requests and reports give individual examples of need. They do not measure market size.

| Proposed skill | Inputs and output | Acceptance check | Related resource |
| --- | --- | --- | --- |
| **Opening text batch** | One approved clip, verbatim text lines, timing and fixed style → labeled previews and an export manifest. | Five input lines yield five traceable files. Flag overflow or a changed body before scheduling. | [Overlay request](https://feedback.publer.com/2909) · [Edits QA](https://github.com/TaricaTarica/instagram-edits-agent-skills/blob/960af12b26a2d561239fb476858b0ee77656105c/plugin/skills/edits-qa/SKILL.md) |
| **Trial queue review** | Approved folder, destination and slots → draft calendar with a stable key per file and slot. | A resumed run skips confirmed sends and holds uncertain ones for reconciliation. Trial mode missing means no send. | [Scheduling request](https://github.com/supreme-gg-gg/instagram-cli/issues/261) · [Shorts Schedule](https://github.com/MarioRodrigues10/shorts/blob/4c582cab0d9791c9c0d608c3012e870df5c55b25/.claude/skills/shorts-schedule/SKILL.md) |
| **Trial history lookup** | Saved receipts, media links and account → searchable list of trials, last known state and missing evidence. | A missing menu or missing metric leaves status unknown. Never mark the post deleted from that alone. | [Creator report](https://www.reddit.com/r/Instagram/comments/1psjn3i/trial_reels_menu_gone/) · [Trial Post](https://github.com/jsath/claude-skills/blob/e84c14576a2a800bba44a3297edfff77727dfb60/skills/social/trial-post/SKILL.md) |
| **Insights comparison** | Trial, feed and Story observations → separate tables by placement, metric source and elapsed age. | Exclude unmatched snapshots and flag a change to wider distribution. Keep a missing observation distinct from a measured zero. | [Analytics request](https://www.reddit.com/r/ClaudeAI/comments/1y0ydwm/how_do_i_track_ig_reel_analytics/) · [Reel Scorecard](https://github.com/jsath/claude-skills/blob/e84c14576a2a800bba44a3297edfff77727dfb60/skills/social/reel-scorecard/SKILL.md) |
| **Release review** | Trial links, sharing settings and matched metrics → one decision card per trial with a suggested next step. | Show which trial the owner should open. Leave release pending until confirmed, and never substitute a new upload. | [Manual release request and provider response](https://feedback.publer.com/3172) · [Reels Hook Lab](https://github.com/Sarsher/reels-hook-lab/blob/a7764d85bd1a8017b9149d7d812686875737b1e7/SKILL.md) |
| **Retention repair** | A labeled retention graph, owned clip and transcript → a timestamped edit suggestion and one follow-up test. | Reject a views chart. When a drop spans multiple lines, show the range and avoid assigning a single cause. | [Retention chart guide](https://mingbuilds.com/guides/ig-retention) · [Post-Mortem](https://github.com/corbinsylk/post-mortem/blob/38d2c9c9b9c74086b9ad42e9c8c267fadae37366/.claude/skills/post-mortem/SKILL.md) |

For a first build without publishing access, start with **Insights comparison**. The [worked example](trial-workflows.md#compare-results) includes an early snapshot, a missing rate and an equal-age pair. For a first build with an editor, **Opening text batch** can be tested locally using only exports.

## Maintainer disclosure

[Trial Reels Testing](https://github.com/MrRoboTaxi/reeltrials-agent/blob/f70b9687c4d76a48f84e25879957ee267fc1015a/skills/trial-reels-testing/SKILL.md) is part of ReelTrials, which maintains this directory. It describes matched opening briefs and comparisons based on supplied measurements. It is excluded from the third-party count.
