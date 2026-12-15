# Hyperframes Composition Brief: SkillMirror

## Objective
Create a 22-second launch-style video for SkillMirror showing an actual product flow from CV and job description to an interview report and practice.

## Output
- Composition: `brag-output/composition/`
- Video: `brag-output/brag.mp4`
- Format: landscape, 1920x1080, 30fps
- Duration: 22 seconds

## Source material
- Root: `/Users/sarthaksharma/Developer/WebDev/ResumeMaker`
- Primary files: `Frontend/index.html`, `Frontend/src/features/interview/pages/Home.jsx`, `Frontend/src/features/interview/pages/interview.jsx`, `Frontend/src/features/about/pages/About.jsx`, `Frontend/src/styles/_tokens.scss`, `README.md`
- Product: SkillMirror
- Verbatim copy: “Interview prep grounded in your experience.”; “Prepare for your next interview”; “Create interview plan”; “Technical Questions”; “Preparation Road Map”; “Voice Mock Interview”; “Practice with SAVIK”; “Personalized practice for your next interview”
- Key UI: two-panel plan builder; interview report with question area, match-score ring, skill gaps, and roadmap
- Use fictional, visibly demo-only CV, question, role, gaps, and score. No real user records or team photos.

## Creative direction
- Tone: polished
- Direction: calm and precise product film
- Angle: follow one candidate from the role and CV through an actionable interview plan
- Hook: “Interview prep grounded in your experience.”
- Outro: SkillMirror and “Personalized practice for your next interview.”
- Avoid generic SaaS claims, abstract filler, and unrelated visual redesign.

## Visual identity
- Background: `#F2F1EC`
- Surface: `#F9F8F4`
- Border: `#DEDCD3`
- Text: `#1B1F3B`
- Secondary text: `#5B6472`
- Accent: `#6558E8`
- Accent soft: `#EFEDFF`
- Display and body font: Inter, with Segoe UI/sans-serif fallback
- Visual references: SkillMirror logo PNG, rounded cards, violet buttons, step numbers, report score ring
- LOOK: light warm canvas, crisp navy typography, violet and mint accents, generous space, restrained depth

## Storyboard
Follow `brag-plan.md` as the creative contract.
1. Premise — 3s — verbatim about-page hero line.
2. Build the plan — 5s — job description, CV upload, create-plan click.
3. Report — 5s — technical question, match score, skill gaps.
4. Practice — 5s — five-day roadmap and voice/SAVIK actions.
5. Brand close — 4s — logo and product tagline.

## Audio
- Role: sparse professional accents.
- Music: `happy-beats-business-moves-vol-12-by-ende-dot-app.mp3`, low-volume bed with a final fade.
- Cue source: `/Users/sarthaksharma/Developer/WebDev/ResumeMaker/.agents/skills/brag/assets/music/cues/happy-beats-business-moves-vol-12-by-ende-dot-app.music-cues.json`.
- Strong-cue candidates: 8.74s, 13.11s, 17.47s. Use only where natural.
- Audio-reactive: the `media-use` extraction helper is not installed locally, so this render uses the music cue grid for restrained timing and keeps the glow static.
- SFX: choose restrained click/card/reveal sounds that match visible actions; use `/Users/sarthaksharma/Developer/WebDev/ResumeMaker/.agents/skills/brag/assets/sfx/sfx-analysis.json` for guidance.
- Copy chosen audio into `composition/assets/` and use local paths.

## Hyperframes instructions
Use the current Hyperframes composition, motion, look, registry, media, and CLI conventions where available. The brag plan replaces generic storyline and review workflows. Build locally, run `npx hyperframes check` with real text coverage, then render locally. Keep text readable and claims grounded in the source project.
