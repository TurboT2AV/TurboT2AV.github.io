# TurboT2AV Project Page

Static project page for TurboT2AV, modeled after paper demo pages such as AudioLCM while preserving the evaluation table interactions from `evaluation_Turbot2av_0528`.

## Local Preview

```bash
cd /home/jovyan/codes/turbodiff/new_Turbo/turbot2av.github.io
python3 -m http.server 3003 --bind 0.0.0.0
```

Open `http://127.0.0.1:3003/`.

The `evaluation/` directory contains the subset of evaluation videos used by the public page.

## Deploy Notes

For GitHub Pages, create a repository named `turbot2av.github.io` and push this directory.

The full internal evaluation media contains 792 mp4 files and is about 651 MB. This page publishes only the selected prompts and model variants used in `index.html`.
