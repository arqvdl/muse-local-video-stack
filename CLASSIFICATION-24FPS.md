# MAZ/KAZ/DAZ Skills Classification v5 — the 24fps.dev sweep (2026-12-09)

Source: https://24fps.dev/skills — **all 222 packs read** (full page, 1,636 lines).
Method (DAZ): every pick verified live via GitHub API (stars / licence / last push, 2026-12-09).
Install law (MAZ §17 + v4 classification): Class A = SKILL.md docs copied manually into
`~/workspace/custom-skills/` — **no `npx skills add`, no repo installer ever run**;
executable scripts inside repos are NOT installed. Class B = shallow clone in
`~/workspace/maz/repos/` as reference. All 36 picks are ALSO registered as submodules in
Rez's GitHub repo `arqvdl/muse-local-video-stack` under 07-maz-core / 08-kaz-ads /
09-daz-money / 10-reference (total repo: 64 submodules).

Already covered before this sweep (not duplicated): hyperframes, GSAP skills,
remotion-dev/skills, LottieFiles motion-design-skill, vibe-motion skills,
video-shotcraft (KAZ core), OpenMontage (KAZ repos, AGPL — study only), lemo-opuscar
(NOASSERTION — reference only).

## CLASS A — installed as agent skills (21 skills, docs-only)

### MAZ lane
| Skill | Source | Why |
|---|---|---|
| persian-video | Mrmppro/persian-video-skill (16★, MIT) | **Farsi RTL editing**: joined letters, correct captions, RTL rules — our standing Persian-text wound |
| reanimate | kunguma-vishnu/reanimate (7★, MIT) | Reverse-engineering: MP4/link → HyperFrames rebuild + frame-by-frame compare |
| hyperstory ×8 (claim-audit, evidence-reel, hyperstory, publish-pack, reference-autopsy, retention-review, story-engine, voice-sync) | nikolas-sapa/hyperstory (1★, MIT) | Evidence-led vertical video; reference-autopsy = our RE workflow, claim-audit = KAZ claims law |
| motionmaxxing | Tejashmakwana/motionmaxxing (2,051★, Apache-2.0) | Anti-slop motion doctrine. NOTE: repo ships install.sh + scripts — **docs only installed, installer never run** |
| video-pacing-audit | getrich67/claude-skill-video-pacing-audit (0★, MIT) | Pacing QC: still frames, new pictures, first-20s, loudness |
| dynamic-captions | reedodev/dynamic-captions (9★, MIT) | Word-level captions, face-avoiding placement, beat pulse |
| copy-video-style | jasonc00person/claude-copy-style (174★, NOASSERTION → read-only) | Paste a video → style card + original render in that style |
| higgsfield-soul-id + higgsfield-generate | higgsfield-ai/skills (2,169★, MIT) | Soul ID = MAZ §20 rung 6 (series identity). Scripts in sibling folders NOT installed |

### KAZ lane
| Skill | Source | Why |
|---|---|---|
| kinetic-typography | iart-ai/kinetic-typography-skills (53★, MIT) | Beat-synced animated type — the marq.now case (De9F95tu1vT) lane. Repo scripts/ NOT installed |
| apple-motion | IskakovDamir/apple-motion (27★, MIT) | Apple-style kinetic recaps from frame-accurate measurements. Repo scripts/ NOT installed |
| paper-reel | haiderfarooq3/paper-reel (164★, MIT) | Cut-paper faceless 9:16, voice-timed, word-by-word captions (also DAZ lane) |
| 24fps-brief + 24fps-motion | misbahsy/24fps-skills (1★, MIT) | The catalog's own brief/motion skills |

## CLASS B — cloned reference (maz/repos + GitHub submodules)

### MAZ (core production)
- earshot (Leonxlnx, 6,784★, MIT) — agent hears its own film: sync checks, soundtrack scoring, CPU + MCP.
- ghost-editor (kurbaitaev, 1,234★, MIT) — talking-head editor, reverse-engineers reference edits.
- gbro-collage-broll (pyang5166, 2,130★, MIT) — halftone paper-collage B-roll, 3 approval gates (Qoves-style lane).
- open-edits (kevinbadi, 77★, MIT) — talking-head harness with a `reverse-engineer` subskill.
- motion-kit (hughminhphan, 56★, MIT) — motion-designer curves/timing for HyperFrames/GSAP.
- video-director (SallyRS, 37★, MIT) — directing rules measured from 59 films, 57 styles.

### KAZ (ads / launch)
- product-launch-motion (AbubakrChan, 598★, MIT) — Dribbble-level launch films, beat-synced SFX.
- cinetic (Leonxlnx, 1,746★, MIT) — launch teasers, logo stings, vertical.
- charlie947/motion-graphics-skills (962★, MIT) — 13 launch-grade skills, brand-intake + launch-video.
- saas-motion-kit (tugrawork-creator, 340★, NOASSERTION → read-only) — tone matrix, 24-transition atlas, 100 storyboard themes.
- product-launch-motion-skill (ouerf-man, 44★, MIT) — HyperFrames+GSAP, 11 video types, Chrome capture.
- 1weiho/skills (254★, MIT) — cinematic product launch film direction.

### DAZ (money machines)
- anything2explainer (Vincentwei1021, 3,997★, NOASSERTION → read-only) — topic → narrated explainer, Remotion.
- clipify (louisedesadeleer, 720★, MIT) — long → vertical clips, face-tracking reframe, opus captions.
- faceless-shorts-creator (hassancs91, 438★, MIT) — faceless Shorts factory, 12 example shorts.
- what-if-animation (kelano86, 466★, MIT) — What-If episodes in code (Pixel MAZ neighbour).
- paper2video (SunandBean, 63★, MIT) — arXiv paper → fact-checked explainer (vet/science lane).
- YouTube-AI-Motion-Graphics (sirioberati, 290★, MIT) — 74 explainer boards synced via Whisper.
- vox-ai-motion-graphics (Anil-matcha, 4★, NOASSERTION → read-only) — Vox-style paper-collage explainers.
- tiktok-video-skills (iart-ai, 48★, MIT) — short-form engineering: captions, countdowns, lower-thirds.
- erduo-broll-loop-engineering (261★, MIT) — SRT-driven B-roll, 152 shot-recipe cards, routes HyperFrames/Remotion.

### Reference shelf
- awesome-ai-motion (gongnyang, 408★, NOASSERTION → read-only) — 637 motion techniques field guide + 128 reference clips.
- elevenlabs/skills (614★, MIT, official) — dubbing / STT / TTS / voice-changer.
- blender-skills (kevinbadi, 463★, NOASSERTION → read-only) — Blender product/camera workflows (Kawaken lane).

## Rejected from the 222 (and why)
- Duplicates of installed stack: hyperframes/GSAP/Remotion/LottieFiles/vibe-motion official packs.
- Non-English single-market packs with no edge over picks (Bangla, Russian, Portuguese, Turkish variants) — reference value only.
- Music-video-only, GTA6 machine, audio-drama (guizang — AGPL trap author), terminal-session and Vue/VFX-desktop packs: outside MAZ/KAZ/DAZ lanes.
- appariciojunior/video-editor-skills: **CC BY-NC — no commercial use**, rejected for KAZ on licence.
- Anything requiring paid third-party APIs as the core (Clueso MCP, dLazy CLI lanes) — parked, not installed.

## Performance summary
- Site coverage: 222/222 packs read.
- Verified: 36/36 live on GitHub API.
- Cloned: 36/36 in maz/repos (117 repos total now) AND 36/36 as GitHub submodules (64 total in muse-local-video-stack).
- Class A installed: 21 skills (docs-only, zero installers run).
- Failures along the way (all recovered): gbro first clone, awesome-ai-motion GH clone, 24fps-skills ×2, elevenlabs empty checkout — each retried and verified on disk.
