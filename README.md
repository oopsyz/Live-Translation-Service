# Live Translation Service (LTS)

A proposed carrier-native, real-time voice translation service for qualified 4G LTE and 5G voice paths. It adds bidirectional translation to an existing call without a handset app.

## Project Overview

- **Lab activation** uses the reserved in-call `*87*` RTP keypad sequence on a qualified subscriber leg. Known IVRs and other excluded calls keep ordinary keypad and call behavior.
- **Pre-processing policy** sends a notice or requires other-party consent before speech enters translation. Refusal, timeout and unresolved policy leave original voice in place.
- **Voice continuity** keeps original audio at the carrier media anchor. Designated exclusions, including applicable 911/988 calls, take the ordinary route from setup. Both legs return to original voice if the translation path fails.
- **Proposed translated-onset targets** are p95 ≤750 ms on 5G + MEC and ≤1,250 ms on 4G + regional cloud. Measure from speech onset at the sending handset to the first intelligible translated unit at the receiving handset using the lab corpus. The original service objectives are p95 <500 ms on the edge path and <1,000 ms on the regional path. The following engineering targets are for the initial lab trial. A change to the service objectives requires product-owner approval.
- **Mobility** follows carrier procedures. The MVP keeps a healthy translation worker through handover while the call binding remains valid. Active worker relocation is a later option.
- **Privacy** uses in-memory handling for the standard translation path, with separate lawful and explicit QA workflows.
- **Rollout goals** include 50+ languages, 100,000+ concurrent calls and 99.99% availability. The lab qualifies a smaller set of handsets, paths and language pairs.

## Documentation

[Implementation Blueprint v4.0](live-translation-service-implementation-blueprint-v4.0-final.md) covers the lab call path, 5G-Advanced options, TM Forum ODA integration and a 30-month phased roadmap with MVP acceptance criteria.

## Technical Stack

- Carrier IMS call control, SBC media anchoring and leg-specific IVR.
- Streaming automatic speech recognition, machine translation and text-to-speech on MEC or regional cloud.
- Carrier-managed original voice, including the selected AMR/AMR-WB/EVS codec handling at the base media anchor.

## Classification & Compliance

Confidential — Internal Use. Carrier and legal owners validate the applicable disclosure and consent rules, emergency/crisis classifications, and lawful-intercept design before rollout.

---
© 2026 OpenArchitect / Live-Translation-Service Contributors
