# Progress Log

Running log of milestones, decisions, and blockers. Newest entries at the top.

---

### 2026-07-05
- Repo scaffolded: software / hardware / docs / costs / media structure in place.
- Software: voice pipeline wired up — Whisper (speech-to-text) → LLM assistant → ElevenLabs (cloned voice) with local Piper fallback for offline/no-wifi cases.
- Decision: vision/grasp pipeline will target **generalized grasp-point detection** (grasp position, approach angle, gripper width) instead of fixed object-class recognition, so the arm isn't limited to a pre-defined object list.
- Decision: voice cloning will start on ElevenLabs (fast iteration) with a plan to migrate to a locally-trained model (e.g. XTTS) for a permanent, subscription-free voice once the voice/personality direction is finalized.
- Blocker: arm/gripper mechanism not finalized yet — grasp-guidance math depends on gripper type (parallel-jaw vs soft/compliant vs suction hybrid).
- Airframe kit (HolyBro X500 V2, 500mm ARF) ordered — arrival window Aug 7–27, 2026.

---

### Template for future entries
```
### YYYY-MM-DD
- What changed
- Decisions made
- Blockers / open questions
```
