# Video QC & Defect Repair Skill

**Author: Haitham Hashim Abdulrhman (هيثم هاشم عبد الرحمن)**

## Purpose
Catch every visible and audible defect in an AI-generated video before publishing, grade it honestly, and repair it by the cheapest method that actually works — cut, patch, cover, or regenerate — instead of shipping flaws or re-rendering whole scenes.

## Core truth
Generation is probabilistic; publishing must not be. A defect the creator stops noticing after ten viewings is the first thing a new viewer sees. QC is a separate pass with fresh eyes, a fixed checklist, and a written verdict — never a glance while editing.

## 1. The QC gate (non-negotiable)
1. No clip enters the final timeline without a recorded verdict: **pass / repair / reject**.
2. No video is published without one full watch-through of the exported file, start to finish, at full screen, with sound on.
3. The person who generated a clip does not grade it alone when a second pair of eyes exists.
4. A known defect is either fixed, cut around, or explicitly accepted in writing with a reason. Silent acceptance is not allowed.

## 2. Inspection protocol
Inspect every clip three ways, in this order:
1. **Frame sampling**: extract or step through frames every 0.5 seconds. Check first frame, middle, and last frame at minimum.
2. **Zoom pass**: enlarge faces, hands, and any text-bearing area to 200%. Defects hide at timeline size.
3. **Motion pass**: play at full speed once, then at 50% speed. Morphing, flicker, and sliding feet appear only in motion.
4. **Audio pass**: listen to the clip alone, then across both joins (previous clip → this clip → next clip).

Record each defect with a timestamp. "Somewhere in the middle" is not a QC note.

## 3. Defect taxonomy — check every category, every clip

### 3.1 Hands and fingers
- Count fingers on every visible hand: exactly five, separate, correctly jointed.
- Hands must actually grip what they hold; objects must not float, merge into palms, or pass through fingers.
- Two characters' hands must not fuse where they touch.
- Watch hands entering and leaving frame — extra limbs are born at frame edges.

### 3.2 Faces and mouths
- Mouth present where the style forbids it, or mouth moving without speech, is a defect.
- Eyes: count, alignment, blink sanity; no melting or drifting features during head turns.
- Identity must match the reference set in every sampled frame, not only the first.

### 3.3 Text, signage, and numbers
- Any readable generated text, logo, license plate, gauge, or sign is a defect unless it was deliberately added in editing.
- Gibberish lettering counts as a defect even if unreadable — viewers zoom.
- Official text is added in post-production only, never trusted to the model, especially Arabic and other scripts models render poorly.

### 3.4 Watermarks and platform marks
- Check all four corners and edges at 200% zoom; watermarks hide in bright and dark areas differently.
- A watermark is removed by cropping, covering with a designed overlay, or regenerating — never published as-is.
- Confirm the platform's terms allow the removal method used; a paid clean export beats a clever cover.

### 3.5 Wardrobe and continuity
- Outfit, colors, hair, and props match the state ledger for that scene: same clothes, same hand holding the prop, same wet/dry/injured state.
- Wardrobe must stay modest and consistent with the channel's rules across every frame, not only the first.
- Background layout, lighting direction, and time of day must not jump between adjacent clips.
- A state that changed in an earlier clip must not silently revert.

### 3.6 Physics and motion
- Feet planted, no floating or skating; jumps and falls follow a gravity arc with bent knees on landing.
- Nothing passes through walls, doors, bodies, or barriers.
- Objects keep shape, size, and count; nothing appears or vanishes mid-shot.
- Cause precedes effect: handle turns before the door opens, splash follows entry.

### 3.7 Audio and joins
- Narration words complete at every join: no clipped first or last syllable, no word cut between scenes.
- Generated clip audio is removed; only the approved master narration (and designed sound) is heard.
- Levels consistent across clips; no sudden loudness jumps, hiss, or echo changes at cuts.
- Pronunciation checked for ambiguous words; diacritics or re-recording fix what spelling cannot.
- Music and effects duck under narration and never mask a word.

### 3.8 Technical delivery
- Resolution, aspect ratio, and frame rate match the delivery spec on every clip; upscaled clips are noted, not hidden.
- No black frames, frozen frames, or duplicated frames at joins.
- End card, captions, and chapter markers present and correct; captions proofread, not auto-trusted.

## 4. Severity grading
Grade every defect before choosing a repair:
- **S1 — Blocker**: breaks story, identity, decency, or trust (wrong character, immodest wardrobe drift, readable fake text, clipped narration word, watermark). Must fix or cut. Never publish.
- **S2 — Visible flaw**: a viewer will notice (extra finger in a wide shot, small mouth, glassy tears, location jump). Fix if any repair path exists; accept only with written reason.
- **S3 — Minor**: visible only on zoom or freeze-frame. Note it, fix only if free.

Grade by the viewer's screen, not the editor's timeline: check the worst defect on a phone-sized preview too.

## 5. Repair ladder — cheapest working fix first
Try repairs in this order; stop at the first that fully removes the defect:
1. **Cut around it**: trim the defective seconds; most clips have clean heads and tails. Re-check the new join for audio completeness.
2. **Patch from other takes**: splice clean seconds of the same action from failed attempts or alternate generations. Match framing, lighting, and state; keep narration on its own timeline so the patch never cuts a word.
3. **Cover or crop**: designed overlay, counter, caption bar, or a slight crop hides corner watermarks and edge defects. The cover must look intentional, not like a bandage.
4. **Slow, freeze, or reframe**: a brief slow-motion or push-in can carry a weak section; a reframe can exclude a broken hand or sign.
5. **Audio repair**: re-cut narration from the master at sentence boundaries, add a breath of room tone, or re-record the single broken line in the same voice.
6. **Regenerate the smallest unit**: one clip, one variable changed, references re-attached, defect named in the prompt's negative list. Regenerate a whole scene only when several layers break together.
7. **Rewrite the shot**: if the same defect survives three regenerations, the shot design is the problem — change angle, distance, or action instead of paying for a fourth identical failure.

## 6. Prevention feedback loop
QC that only catches defects is half a skill; the other half stops them recurring:
1. Log every S1/S2 defect: clip, timestamp, category, cause, repair used, result.
2. After each episode, count defects by category. The top category becomes next episode's prompt and shot-design priority.
3. Feed recurring defects back into generation: negative-prompt terms, safer angles, shorter clips, smaller motion, cleaner references.
4. Keep a "known model weaknesses" list per platform/model and design shots around it instead of fighting it every time.

## 7. QC log template
One row per clip, filled before the clip is accepted:

| Clip | Frames checked | Defects (timestamp + category + severity) | Repair | Verdict |
|---|---|---|---|---|
| 18/1 | 0s, 7s, 15s + zoom | 0:03 wardrobe S1; 0:09 mouth S2 | Patch from take 4 | Repair → Pass |

## 8. Final pre-publish pass
1. Watch the exported file once, uninterrupted, as a viewer — no pausing to fix; note timestamps only.
2. Check the first 10 seconds hardest: hook promise delivered, no defect, audio clean.
3. Check every join once more for clipped words and visual jumps.
4. Confirm title, thumbnail, description, captions, and end card match what the video actually shows.
5. Only then publish. Any S1 found here sends the video back, however close the deadline.

## 9. Hard rules
- No clip without a verdict; no publish without a full watch of the export.
- S1 defects are never published, deadline or not.
- Repair the smallest broken layer; regenerate last, not first.
- Narration is never cut to fit a picture repair; picture patches move, the master voice stays whole.
- Every accepted flaw is written down with its reason, so the decision is a choice, not an oversight.

## Honest limits
QC cannot make a model render what it cannot render: perfect hands in close-up, readable text, and flawless lip sync remain hard everywhere. This skill guarantees defects are found, graded, and either repaired or consciously accepted — it does not guarantee a defect-free generation.
