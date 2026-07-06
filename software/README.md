# Software

## Planned Components

- **Conversational AI assistant** — voice loop: microphone → speech-to-text (Whisper) → LLM (search-augmented) → text-to-speech (cloned voice via ElevenLabs, with a local Piper fallback for offline use)
- **Vision / grasp detection** — dual camera setup:
  - Forward-facing camera for navigation/flight
  - Downward-facing camera for arm/gripper guidance during pickup
  - Grasp detection outputs a *grasp pose* (position, approach angle, gripper width) rather than a fixed object-class label, so the system generalizes to unseen objects
- **Flight control integration** — autonomous flight and object-retrieval maneuvers, built once the airframe and arm are physically available

## Status

Voice assistant pipeline is furthest along; vision/grasp and flight integration are blocked on the mechanical arm/gripper design being finalized (see [../PROGRESS.md](../PROGRESS.md)).

_Code, requirements, and setup instructions will be added here as modules stabilize._
