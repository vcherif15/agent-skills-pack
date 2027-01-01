---
name: ffmpeg-skill
description: Edit video or audio with ffmpeg and ffprobe: cut, join, crop and reframe to 9:16, subtitles, draw text, music mix and loudness normalization, GIF, thumbnails, speed ramps, screen capture cleanup.
---

# ffmpeg editing cookbook

Upstream: https://github.com/yunvarilabs/yunvari-agent-skills (ffmpeg-skill). Needs `ffmpeg` and `ffprobe` on PATH.

## Always first

```bash
ffprobe -v error -show_entries format=duration,size -show_entries stream=codec_type,codec_name,width,height,r_frame_rate -of default=nw=1 clip.mp4
```

## Recipes that cover most jobs

- **Cut without re-encoding**: `ffmpeg -ss 00:00:05 -to 00:00:12 -i in.mp4 -c copy out.mp4`
- **Join same-codec parts**: write `list.txt` (`file 'a.mp4'`) then `ffmpeg -f concat -safe 0 -i list.txt -c copy out.mp4`
- **Reframe 16:9 to 9:16**: `-vf "crop=ih*9/16:ih,scale=1080:1920"`
- **Burn subtitles**: `-vf "subtitles=subs.srt:force_style='FontName=Inter,Bold,Fontsize=28'"`
- **Draw text**: `-vf "drawtext=text='hello':fontfile=/path/font.ttf:fontsize=64:fontcolor=white:x=(w-text_w)/2:y=h-th-80"`
- **Replace audio / mix music**: `-i v.mp4 -i music.wav -map 0:v -map 1:a -c:v copy -shortest out.mp4`
- **Loudness -14 LUFS**: two-pass `-af loudnorm=I=-14:TP=-1.5:LRA=11`
- **GIF**: `-vf "fps=15,scale=640:-1:flags=lanczos" -loop 0`
- **Thumbnail**: `-ss 3 -frames:v 1 -q:v 2 thumb.jpg`
- **Extract audio**: `-vn -ac 2 -ar 48000 audio.wav`

## Rules

- Prefer `-c copy` when the goal is only cutting or joining.
- Re-encode with `-c:v libx264 -crf 18 -preset medium -pix_fmt yuv420p -movflags +faststart` for a clean deliverable.
- Check the output with ffprobe after every job, never assume.
- No ffprobe available? Say so and report only what the render logs confirm.
