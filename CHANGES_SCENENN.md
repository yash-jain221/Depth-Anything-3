# SceneNN fork changes — Depth-Anything-3

Fork of [ByteDance-Seed/Depth-Anything-3](https://github.com/ByteDance-Seed/Depth-Anything-3)
used as a feed-forward / streaming comparison arm in the gs-scenenn project. Split into
**genuine upstream-bug fixes** (good PR candidates) vs **SceneNN-specific** additions.

## 🟢 Genuine fixes / improvements (upstream-PR candidates)
| File | Change | Why |
|---|---|---|
| `src/depth_anything_3/utils/export/gs.py` | Use `ffmpeg_write_video(...)` with explicit `preset` instead of `clip.write_videofile`; drop the now-invalid `-preset` from `ffmpeg_params` | The old call passed `preset` in a way newer moviepy/ffmpeg rejects → video export failed. |
| `src/depth_anything_3/utils/export/gs.py` | Expose `prune_by_depth_percent` / `prune_border_gs` as params (were hardcoded) | Lets the exported PLY match the unpruned set rendered by `export_to_gs_video` for fair PLY-vs-video eval. |

## 🔵 SceneNN-specific (feature additions)
| File | Change |
|---|---|
| `da3_streaming/da3_streaming.py` | Added a full per-chunk **3DGS export pipeline** (`apply_sim3_to_chunk_ply`, `_save_chunk_gs_ply`, `save_gs_ply`) not present upstream, plus a depth-shape guard (`predictions.depth` is `(v,h,w)`, already batch-stripped). |
| `da3_streaming/configs/scenenn.yaml`, `src/run_da3_inference.py` | Our config + DA3 batched-inference driver (addition). Driven by `run_da3.sh` / `run_da3_streaming.sh` in the parent repo. |

> Note: the streaming GS *merge* is documented as not viable on long sequences (accumulated Sim3
> scale drift); see the parent repo `CLAUDE.md`. The export plumbing itself is the contribution.
