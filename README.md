# The Deceased Bard

Recovered Cafe Et Cetera / Film Desk 067 performance artifact.

## Contents

- `cafe.html` — recovered single-file runtime, preserved from the local Cafe artifact.
- `Scrooge-X-Marley-148.5.1-Command-Registry.html` — latest supplied artifact, preserved verbatim as the current candidate.
- `mvp.html` — reversible MVP entry point with the reduced Stage, Timeline, Inspector, and Export surface.
- `scene-maker.html` — functional MVP scene maker with white stage, character motion, intertitles, shared timeline, JSON scene save/reopen, and video recording.
- `BASELINE.md` — source lock, scope cut, and rollback notes.

## Recovery status

This is the source-lock baseline, not a redesign. The latest supplied build is **Scrooge X Marley — Build 148.4.16**, with `papyr-build` metadata `146.2a-cinematography-acceptance` and a command-registry layer identified as 148.5.1. It is branded **DECEASED BARD** and includes walking gaits, cinematic stroll, pose/FK/IK controls, camera/scene continuity, recording, cues, and cafe-specific runtime hooks. The next gate is to launch this unchanged file, document its controls and behavior, then make one bounded restoration change at a time under the frozen Bytruvus roadmap.

## Repository

GitHub: https://github.com/cafeetc/The-Deceased-Bard

## Verified MVP flow

The scene maker was verified locally over HTTP: create a full-frame intertitle, create an over-scene intertitle, confirm both timeline items, export `Untitled scene.json`, reopen it, and confirm both intertitles remain on the timeline. The preserved 148.5.1 runtime remains available separately as the full reference build.

## MVP smoke test

Launch with `python3 -m http.server 8766` from this directory, then open `/scene-maker.html` in a desktop browser. Click `New`, choose a character, choose `Walk` or `Stroll`, and use the gait strip or drag the actor on the white stage. Add a full-frame title from 0–3 seconds, add an over-scene title from 3–6 seconds, scrub through both, then press `Play`. Save the scene, reopen the exported JSON, and replay it. Press `Record video` and confirm the downloaded WebM includes the white stage, performance, and title sequence. The same scene JSON is the editable handoff format.
