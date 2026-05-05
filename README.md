# Tektite Video Combiner

ComfyUI custom node to collect many `VHS_FILENAMES` outputs, order them by shot number, and either:

1. output the ordered file list as a string, or
2. stitch everything into one video via FFmpeg.

## Node Name
- `Tektite Video Combiner`

## Inputs
- dynamic: `clip1..clipN` (`VHS_FILENAMES`) from `VHS Video Combine`
- `mode`: `string_list` or `ffmpeg_stitch`
- `output_path`: output file path or output directory (for stitch mode)
- `output_format`: `mp4`, `mov`, `mkv`
- `shot_regex`: regex used for ordering by shot number
- `reencode_fallback`: if concat-copy fails, fallback to re-encode

## Outputs
- `result` (STRING): ordered list string or stitched file path
- `ordered_videos` (STRING): ordered list as text
- `filenames` (VHS_FILENAMES): list payload for VHS-compatible follow-up nodes

## Install
Copy this folder into your ComfyUI custom nodes directory, then restart ComfyUI.
