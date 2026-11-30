# videotool — Mkvplex test videos

Short test clips used by **Mkvplex → Settings → Decoder → Test this phone**. The app downloads
them once (about 25 MB) and plays each one with every decoder (HW, HW+, SW), both mpv video
outputs (gpu, gpu-next), the debanding modes, Smart Enhance and upscaling, then suggests the best settings.

The clips are synthetic (FFmpeg `testsrc2` / `gradients` with noise); they contain no film or
third-party footage. They are in the [`clips`](clips) folder (checksums in `clips/SHA256SUMS`):

| File | Content |
|---|---|
| `h264_1080p.mp4` | 1080p H.264, 24 fps, 3 s, ~10 Mbps |
| `hevc10_4k_hdr10.mp4` | 4K HEVC Main10, HDR10 (PQ, BT.2020, mastering metadata), 3 s, ~20 Mbps |
| `vp9_4k.webm` | 4K VP9, 3 s, ~15 Mbps |
| `av1_4k.mp4` | 4K AV1 (SVT-AV1), 3 s, ~12 Mbps |
| `h264_480p.mp4` | 480p H.264, 3 s, ~2 Mbps — small video for the upscaling test |
| `banding_1080p.mp4` | 1080p slow 8-bit gradient, low bitrate, to show banding |

Dolby Vision is tested with a video the user picks on the phone.
