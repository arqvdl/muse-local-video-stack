# muse-local-video-stack

The 28-repo open-source stack for **full local video production with Muse**, from the list by
[@SenorEmperor](https://x.com/SenorEmperor/status/2130584479031042240) (2026-12-09).
Every repo is registered here as a **git submodule** inside its category folder, so this repo
stays light and always points at the original upstream.

Full install report (Persian): [INSTALL-REPORT.md](INSTALL-REPORT.md)
24fps.dev sweep — sorting + classification for the MAZ/KAZ/DAZ workflow: [CLASSIFICATION-24FPS.md](CLASSIFICATION-24FPS.md)

## Folders

| Folder | What |
|---|---|
| `00-catalog` | awesome-muse-skills — the skill catalog |
| `01-voice-sound` | index-tts, MuseTalk, whisperX, DeepFilterNet, ACE-Step-1.5, stable-audio-3 |
| `02-cut-caption` | FunClip, auto-editor, ffmpeg-skill, PySceneDetect, VideoLingo, openshorts, pyCapCut |
| `03-pro-editors-mcp` | Editroom, davinci-resolve-mcp, Adobe_Premiere_Pro_MCP, fcp-mcp-server |
| `04-footage` | video2x, sam2, oil-cover |
| `05-motion` | Muse-animated-short-film, remotion-skills, motion-design-skill, vibe-motion-skills, hyperframes |
| `06-finish` | MuseLink, FFmpeg |
| `07-maz-core` | 24fps sweep, MAZ lane: persian-video, reanimate, hyperstory, motionmaxxing, earshot, ghost-editor, collage-broll, higgsfield… |
| `08-kaz-ads` | 24fps sweep, KAZ lane: kinetic-typography, apple-motion, product-launch-motion, cinetic, saas-motion-kit… |
| `09-daz-money` | 24fps sweep, DAZ lane: anything2explainer, clipify, faceless-shorts, what-if, paper-reel, paper2video… |
| `10-reference` | awesome-ai-motion (637 techniques), 24fps-skills, elevenlabs, blender-skills |

## Get everything

```bash
git clone --recurse-submodules https://github.com/arqvdl/muse-local-video-stack
# or, inside an existing clone:
git submodule update --init --recursive
```

## Local status (Nik's VM, 2026-12-09)

- All 28 verified live on GitHub (stars/licence/last push in the report).
- 27/28 also cloned locally under `~/workspace/maz/repos/`; FFmpeg is the system binary (8.1.2) by design.
- Verified running locally: auto-editor, PySceneDetect, pyCapCut, ffmpeg-skill.
- GPU-class tools (index-tts, MuseTalk, sam2, video2x, stable-audio-3…) run via the Colab route, not on the VM.
- Desktop MCP editors + MuseLink are parked until installed on Rez's own computer (his standing rule).
