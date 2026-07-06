# Autonomous Retrieval Drone

![Status](https://img.shields.io/badge/status-active--development-yellow)
![Platform](https://img.shields.io/badge/platform-HolyBro%20X500%20V2-blue)
![License](https://img.shields.io/badge/license-MIT-green)

An autonomous quadcopter built to fly itself, find objects, and pick them up — designed to generalize from "police-style scene response" to "smart-home object retrieval," without being hard-coded to a fixed list of objects.

> Status: **Pre-hardware / active R&D** — base airframe kit (HolyBro X500 V2, 500mm ARF) arrives Aug 7–27, 2026. Software and mechanical design are being developed in parallel now.

## Vision

Most "grab an object" robots are trained on a fixed list of known items. This project aims for **generalized grasping** — detecting *graspable regions* on arbitrary small objects (phone, bottle, remote, shirt, etc.) rather than recognizing specific object classes, so the drone can adapt to objects it's never seen before.

Two long-term use cases drive the design:
- **Rapid-response scene capture** — get eyes on a scene fast (e.g. security/first-responder support)
- **Autonomous object retrieval** — a "smart home" that can physically fetch small items on request

## System Overview

| Subsystem | Approach | Status |
|---|---|---|
| Airframe | HolyBro X500 V2 Kit (500mm ARF) | Arriving Aug 2026 |
| Flight control | Autonomous flight, waypoint + vision-guided approach | Planned |
| Vision | Dual camera: forward (navigation) + downward (arm/gripper guidance) | Design phase |
| Grasping | Generalized grasp-point detection (position, approach angle, gripper width) instead of fixed object classes | In development |
| Retrieval arm | Custom-designed mechanical arm + gripper | In development |
| Conversational AI | Voice assistant with search-augmented answers and a cloned custom voice | In development |

## Repository Structure

```
├── software/          # Flight AI, vision/grasp detection, conversational assistant
├── hardware/
│   ├── arm-gripper/   # Retrieval arm + gripper design (CAD, notes, iterations)
│   └── electrical/    # Wiring, power, camera mounting
├── docs/              # Design docs, research notes, architecture diagrams
├── costs/             # Bill of materials and budget tracking
├── media/             # Build photos and videos
└── PROGRESS.md        # Running build log / milestone tracker
```

## Roadmap

- [x] Select base airframe (HolyBro X500 V2)
- [ ] Finish retrieval arm CAD + gripper mechanism
- [ ] Conversational AI voice loop (STT → LLM → cloned TTS)
- [ ] Swap vision pipeline to generalized grasp-point detection
- [ ] Assemble airframe (kit arrives Aug 2026)
- [ ] Integrate arm + cameras onto airframe
- [ ] Autonomous flight + grasp pipeline end-to-end test

See [PROGRESS.md](PROGRESS.md) for the detailed running log.

## Disclaimer

This is a personal hobbyist R&D project. Autonomous flight and any camera-based capture are subject to local drone regulations (e.g. FAA rules on BVLOS/autonomous flight in the US) and privacy laws around filming people. Nothing in this repo is intended for deployment without appropriate legal review.

## License

See [LICENSE](LICENSE).
