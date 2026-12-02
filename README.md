# ClipBangla AI — Prototype v1

This is a mobile-friendly front-end prototype.

## Run
Open `index.html` in a browser, or upload the folder to a static host such as GitHub Pages.

## What works now
- Responsive Bengali interface
- Local video file selection and preview
- Video URL field
- Clip/dubbing/subtitle task selection
- Bengali voice and aspect-ratio choices
- Clear prototype status message

## What is not connected yet
Real AI highlight detection, speech recognition, Bengali translation, voice generation, video rendering, cloud storage, and YouTube URL ingestion require backend services and appropriate platform permissions. This prototype does not pretend those operations are already running.

## Suggested next build
1. Backend API for secure uploads and job status.
2. Speech-to-text + Bengali translation pipeline.
3. Bengali text-to-speech provider.
4. Video processing worker (FFmpeg) for vertical clips and subtitles.
5. Rights-compliant import flow for videos the user owns or is authorized to process.
6. Authentication, quotas, storage cleanup, and abuse protection.
