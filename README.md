# Task 06: Deep Fake / AI Street Interview

## Author  
Nehal Pawar  
August 2025

## Project Description
This repository details how to use the insights gained from **Task 05** (sports statistics + LLM analysis) to create an AI-generated "street interview" film. Creating TTS audio, creating a waveform "audiogram" video, including a clear disclosure caption, and making sure the playback is macOS-friendly are all prioritized over polish.

## Objectives
1. Make up dialogue for the guest lines and the interviewer.  
2. Use the audio to create a waveform-style video. 
3. Put a simple disclosure caption on top for moral honesty. 
4. Make sure that the final MP4 plays on macOS with audio (AAC). 
5. Record attempts, solutions, and lessons learned in detail.

## Dataset / Input
- **Interview Scripts** (plain text):  
  - `interview/lines/interviewer_lines.txt`  
  - `interview/lines/guest_lines.txt`  
These lines highlight the main conclusions and coaching takeaways from Task 05.

## Methodology
1. **Environment**: Python 3.13 virtual environment; dependencies installed via `requirements.txt`.  
2. **Audio (TTS)**: Every text file is converted to MP3 by gTTS, which joins non-empty lines to prevent truncation. 
3. **ffmpeg (no Homebrew)**: Static binary downloaded, de‑quarantined, made executable, and exposed to MoviePy via `IMAGEIO_FFMPEG_EXE`.  
4. **Waveform Video**: MoviePy + Pillow script samples audio (via `get_frame()`) and draws a waveform; exports to MP4.  
5. **Caption Overlay**: The disclosure text is added by a pillow banner (no ImageMagick dependency).
6. **Audio Compatibility**: MP4 audio is encoded as **AAC** for QuickTime playback; legacy files can be remuxed to AAC using ffmpeg.  
7. **(Optional)** Combine interviewer and guest audio into a single dialogue track before creating a video.

## Project Structure
```
Task_06_Deep_Fake/
├── scripts/
│   ├── generate_audio_gtts.py          # gTTS: text -> mp3
│   ├── generate_waveform_video.py      # MoviePy+Pillow waveform (AAC out)
│   └── overlay_captions.py             # Pillow caption banner (AAC out)
├── interview/
│   └── lines/
│       ├── interviewer_lines.txt
│       └── guest_lines.txt
├── results/
│   ├── interviewer_lines.mp3
│   ├── guest_lines.mp3
│   ├── audiogram.mp4
│   ├── audiogram_captioned.mp4
│   ├── audiogram_aac.mp4
│   └── audiogram_captioned_aac.mp4     # Final deliverable (audible in QuickTime)
├── assets/
├── requirements.txt
├── ATTEMPTS_LOG.md
├── ETHICS_AND_DISCLOSURE.md
└── README.md
```

## Requirements
- Python 3.13 (recommended)  
- Packages: `gTTS`, `moviepy`, `numpy`, `Pillow`, `imageio-ffmpeg`  
- **ffmpeg** (static binary; no Homebrew required)

## Installation Instructions
```bash
# from the repo root
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```
**ffmpeg (macOS, no Homebrew)**  
- Download static `ffmpeg` (Apple Silicon) → save as `./ffmpeg`  
- Allow + make executable:
```bash
xattr -dr com.apple.quarantine ffmpeg
chmod +x ffmpeg
export IMAGEIO_FFMPEG_EXE="$PWD/ffmpeg"   # put in ~/.zshrc to persist
```

## How to Reproduce
1. **Provide text lines** in `interview/lines/*.txt`.  
2. **Generate audio**  
   ```bash
   python scripts/generate_audio_gtts.py
   ```
3. **Create waveform video** (AAC encoded)  
   ```bash
   python scripts/generate_waveform_video.py
   ```
4. **Add disclosure caption** (AAC encoded)  
   ```bash
   python scripts/overlay_captions.py "This interview was created with AI tools."
   ```
5. **(Optional) Merge both speakers first**  
   ```bash
   printf "file 'interviewer_lines.mp3'\nfile 'guest_lines.mp3'\n" > results/concat.txt
   ./ffmpeg -y -f concat -safe 0 -i results/concat.txt -c:a aac -b:a 192k results/dialogue_aac.m4a
   python scripts/generate_waveform_video.py results/dialogue_aac.m4a
   python scripts/overlay_captions.py "This interview was created with AI tools."
   ```
6. **If an older MP4 is silent in QuickTime**, remux to AAC:
   ```bash
   ./ffmpeg -y -i results/audiogram_captioned.mp4 -c:v copy -c:a aac -b:a 192k results/audiogram_captioned_aac.mp4
   ```

## Tools Used
- **Python 3.13** (venv)  
- **gTTS** (text‑to‑speech)  
- **MoviePy** (audio/video pipeline)  
- **Pillow** (waveform drawing + caption banner)  
- **ffmpeg** static binary (transcoding; AAC)

## Key Findings
- gTTS consistently produced clear speech.
- A custom MoviePy+Pillow waveform (sampling with `get_frame()`) avoided Python 3.13 `audioop`/pydub issues and NumPy stacking errors.  
- MP3 audio inside MP4 can be silent in macOS QuickTime; **AAC** fixes playback universally.  
- Ethical transparency requires maintaining an on-screen disclosure.

## Results / Artifacts
- **Audio**: `interviewer_lines.mp3`, `guest_lines.mp3`  
- **Video**: `audiogram_captioned_aac.mp4` (final)  
- **Documentation**: `ATTEMPTS_LOG.md`, `ETHICS_AND_DISCLOSURE.md`, this `README.md`

## Ethics & Disclosure
- The video displays: **“This interview was created with AI tools.”**  
- No imitation; voices are synthetic TTS; intended for demo or instructional purposes.
- See `ETHICS_AND_DISCLOSURE.md` for details.

## Challenges Encountered
- MoviePy ffmpeg discovery on macOS without Homebrew → solved via static binary + `IMAGEIO_FFMPEG_EXE`.  
- `to_soundarray`/NumPy TypeError on Python 3.13 → replaced with `get_frame()` sampler.  
- QuickTime silence with MP3‑in‑MP4 → standardized on AAC audio.

## Future Improvements
- Improved TTS voices and control over prosody.
- Auto-generated speaker labels and subtitles; Q-A alternation line-by-line.
- One-click packaging script (final MP4 + environment snapshot).  

## Overall Conclusion
In this task, an AI-generated interview video pipeline is demonstrated, with a focus on **reproducibility, ethics, and clear documentation**. The final item comes with thorough logs of all efforts and fixes to facilitate reuse and review.

## Contact
For inquiries about this analysis, please contact: nepawar@syr.edu

## Acknowledgments
Under Professor Jonathan's guidance, the project completed as part of Syracuse University's research requirements.