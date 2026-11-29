# Live Translation Service: Implementation Blueprint (v4.0 Final)

**Document Version:** 4.0 Final  
**Date:** April 12, 2026  
**Classification:** Confidential - Internal Use

**Lineage:** This master blueprint merges the v3.1 baseline document with the v3.1-Enhanced technical add-on. The full v3.1 baseline is preserved, including business, functional, regulatory, roadmap, risk, architecture, and BSS/OSS analysis. The enhanced document is folded into Sections 4 and 5 as additive 5G-Advanced and TMF ODA content.

**Validation posture:** This v4 review amendment proposes carrier-lab behavior against the reviewed baseline `4e2bcac`. The validation snapshot in Appendix C distinguishes design assumptions from implementation evidence. Validate the selected carrier configuration, policy, and applicable 3GPP/TMF clauses before using these as implementation or rollout commitments.

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Service Overview](#2-service-overview)
3. [Requirements Analysis](#3-requirements-analysis)
   - 3.1 Functional Requirements
   - 3.2 Non-Functional Requirements
   - 3.3 Technical Requirements
   - 3.4 Business Requirements
   - 3.5 Regulatory & Compliance Requirements
   - 3.6 Language Detection Recovery
4. [System Architecture and 5G-Advanced Technical Core](#4-system-architecture-and-5g-advanced-technical-core)
   - 4.1 Overall System Architecture
   - 4.2 Call Flow: Translation Activation
   - 4.3 Media Processing Architecture
   - 4.4 Data Privacy Flow (with CALEA)
   - 4.5 Graceful Degradation Architecture
   - 4.6 5G-Advanced Technical Core
5. [BSS/OSS Integration and TMF ODA](#5-bssoss-integration-and-tmf-oda)
   - 5.1 TM Forum Traceability Matrix
   - 5.2 BSS/OSS Overview
   - 5.3 Business Support Systems (BSS)
   - 5.4 Operational Support Systems (OSS)
   - 5.5 BSS/OSS Integration Architecture
   - 5.6 TMF ODA and Autonomous Operations Enhancements
6. [Implementation Roadmap](#6-implementation-roadmap)
7. [Cost Considerations](#7-cost-considerations-technical)
8. [Risk Assessment](#8-risk-assessment)
9. [Key Success Factors](#9-key-success-factors)
10. [Conclusion](#10-conclusion)
11. [Appendix](#appendix)

---

## 1. Executive Summary

The proposed carrier-native service adds bidirectional voice translation to an established 4G LTE or 5G call on qualified handsets, including feature phones. In the carrier lab, the subscriber requests translation with a reserved in-call keypad sequence. Carrier policy governs disclosure and any required other-party consent before speech is sent for inference. The carrier keeps the original voice path available and excludes designated calls at setup.

Multi-access Edge Computing (MEC) and regional cloud are separate translation paths with distinct, proposed latency targets. Radio handover follows the carrier network procedures. The translation service can keep using a reachable worker after handover and evaluates application relocation separately. The design retains default in-memory processing and a separately governed lawful-intercept path.

---

## 2. Service Overview

### 2.1 Service Features

| Feature | Description |
|---------|-------------|
| **Real-time Translation** | Bidirectional voice-to-voice translation during active calls |
| **Language Support** | 50+ languages with automatic detection |
| **Activation Method** | Reserved in-call `*87*` RTP telephone-event sequence on qualified carrier-lab subscriber legs |
| **Device Compatibility** | Qualified VoLTE and VoNR handsets, including selected feature phones |
| **Privacy Model** | No call recordings or transcripts stored post-call (with CALEA-compliant intercept) |
| **Network Coverage** | Domestic 4G LTE/5G with MEC where available; regional cloud processing for coverage/overflow; eligible roaming markets by policy |

### 2.2 Target Market Segments

```mermaid
pie title Target Market Segments
 "Personal Users" : 60
 "SMB Business" : 25
 "Enterprise" : 10
 "Government" : 5
```

---

## 3. Requirements Analysis

### 3.1 Functional Requirements

| ID | Requirement |
|----|------------|
| FR-001 | Real-time bidirectional voice-to-voice translation during active calls |
| FR-002 | Support 50+ languages with auto-detection (with manual override) |
| FR-003 | Reserve `*87*` on eligible subscriber ingress for in-call activation or deactivation. Preserve ordinary keypad behavior on all other calls and for non-matching events. |
| FR-004 | No-app operation and feature phone compatibility |
| FR-005 | Work for subscriber to non-subscriber calls |
| FR-006 | Provide translation confidence and quality signals (metadata) |
| FR-007 | Optional: SMS/text translation (post-MVP unless required) |
| FR-008 | Language preference overrides (per subscriber, per call) |
| FR-009 | Usage analytics dashboard (aggregated, no content retention by default) |
| FR-010 | Enterprise branding and customization (post-MVP) |
| FR-011 | Apply the carrier's other-party disclosure and consent policy before translation receives call speech |
| FR-012 | Route emergency, crisis and other designated exclusions without the translation service from call setup |
| FR-013 | Restore original voice in both directions from the carrier anchor when translation fails |

#### FR-001: Real-Time Bidirectional Voice-to-Voice Translation

| Attribute | Specification |
|-----------|---------------|
| **Description** | Translate both directions of a conversation in real-time during an active call |
| **Latency Budget** | Apply the handset-to-handset onset targets and measurement cohorts in Section 3.2 |
| **Supported Audio** | 8kHz to 48kHz (narrowband to fullband) |
| **Speaker Count** | 2-way calls in MVP; 3-way conference in Phase 2+ |

#### FR-004: Feature Phone Compatibility

| Requirement | Rationale |
|-------------|-----------|
| No app installation required | Feature phones lack app store access |
| In-call keypad activation (`*87*`) | Carrier SBC detection on qualified lab dialogs with negotiated RTP telephone events |
| No smartphone OS dependency | Qualify handset and network support for telephone events and consent prompts |
| No data requirement beyond voice call | Uses voice channel |

#### FR-011: Other-Party Disclosure and Consent

| Policy outcome | Behavior before translation |
|----------------|-----------------------------|
| **Explicit consent required** | The carrier IVR discloses AI speech processing to the other party and asks for an affirmative response on that party's leg. Only a valid affirmative response opens the consent gate. |
| **Disclosure sufficient** | The IVR completes the pre-processing notice under a positively selected, versioned policy. This records disclosure completion as its own outcome. |
| **Denied, refused, timed out or unresolved** | Translation stays off. Keep original voice in both directions after the prompt, if any. Apply this outcome for missing policy, failed prompt delivery or invalid binding. |

Subscriber entitlement and opt-in are separate prerequisites. The gate applies to the other party regardless of subscription status. Section 4.2 binds the decision to the current participants and call.

#### FR-012: Designated Call Bypass

Classify emergency and crisis calls (including 911 and 988 where applicable) and other operator-designated exclusions in normal IMS call routing. Use trusted routing and service classification. Excluded or unclassifiable calls receive normal original-voice handling with no LTS code detection, prompts, gateway route, or translation media. A new eligible call starts with translation off.

#### FR-013: Graceful Degradation

| Requirement | Description |
|-------------|-------------|
| **Original-voice restoration** | The carrier media anchor restores both legs without depending on the translation gateway or workers |
| **Qualified alternate path** | A regional path can be chosen at activation. After an active failure the MVP restores original voice and requires a fresh activation request. |
| **User notification** | Audio or visual notification when translation unavailable |

### 3.2 Non-Functional Requirements

```mermaid
graph TB
 subgraph NFR["Non-Functional Requirements"]
 subgraph Performance
 NFR1[Proposed handset onset p95 by path]
 NFR2[Availability 99.99%]
 NFR3[Scalability 100K+ concurrent]
 NFR4[Quality benchmark met]
 end
 subgraph Privacy_Security
 NFR5[Zero data retention]
 NFR6[GDPR/CCPA compliance]
 NFR7[CALEA compliance]
 NFR8[End-to-end encryption]
 NFR9[Other-party disclosure and consent gate]
 end
 subgraph Quality
 NFR10[Audio MOS >4.0]
 NFR11[Measured access and playout contribution]
 NFR12[Codec support AMR-WB/EVS]
 end
 subgraph Resilience
 NFR13[Graceful degradation]
 NFR14[Designated bypass at call setup]
 NFR15[4G fallback support]
 end
 end
```

#### Performance Requirements

The original service objectives are p95 <500 ms on 5G + MEC and <1,000 ms on 4G + regional cloud. The proposed 750 ms and 1,250 ms lab budgets below allow the team to characterize handset-to-handset performance. Report results against both sets of thresholds. The product owner decides whether to revise a service objective after reviewing the measurements.

| Metric | Proposed target | Measurement |
|--------|-----------------|-------------|
| **Translated speech onset** | p95 ≤750 ms on 5G + MEC and ≤1,250 ms on 4G + regional cloud | Measure each direction separately from speech onset at the sending handset to the start of the first intelligible translated unit at the receiving handset. Use the fixed short-phrase corpus below. |
| **Activation control** | p95 ≤3 s from accepted code to disclosure or consent prompt start. Separately, p95 ≤3 s from successful policy gate to translated media selection. | Time-stamp both spans independently. Record time waiting for a person to respond and policy outcomes separately. |
| **Availability** | 99.99% | Monthly uptime objective, subject to service qualification |
| **Scalability** | 100,000+ concurrent calls | Peak hour capacity objective |
| **Translation quality** | ≥0.82 COMET and ≥4.2/5 human adequacy on opt-in samples | Defined language-pair benchmark |
| **Audio MOS** | >4.0 (EVS/AMR-WB), >3.5 (AMR-NB) | Mean Opinion Score by codec |

Use synchronized or common-clock acoustic capture at the two instrumented handsets. Inject a known speech sample at the talker's microphone and capture the remote earpiece or speaker output, including capture, codec, access, transport, and playout. Annotate the start of the first translated unit that conveys the expected meaning. Comfort noise, prompts and filler do not qualify. Use an agreed corpus of short, controlled conversational phrases with an early translatable unit, at qualified language pairs, codecs and concurrency. Report source unit end to translated onset and phrase start to translated completion as additional measures. Longer turns, silence, language detection, cold starts and relocation get separate labeled trials.

The following are illustrative critical-path allocations in milliseconds for warmed streaming with preselected languages. Use the residual for variability and headroom. Treat these as design allocations across the measured critical path, allowing streaming overlap. The handset-to-handset target is evaluated from observed end-to-end samples.

| Contribution | 5G + MEC | 4G + regional cloud |
|--------------|----------|---------------------|
| Both handset, access and transport legs, including media anchor, codecs and playout | 85 | 170 |
| Speech context and streaming ASR to usable partial | 350 | 500 |
| Incremental MT to first usable unit | 75 | 145 |
| Streaming TTS to first intelligible audio | 115 | 205 |
| Queueing, jitter variation and headroom | 125 | 230 |
| **Total path envelope** | **750** | **1,250** |

Use the path and direction tagged at source onset for each steady-state probe with translation expected. A wrong, missing or late rendition is an on-time target miss. Compute nearest-rank p95 over all expected renditions, treating missing and wrong output as unbounded latency. Record target misses, no-result counts and sample counts together. Use separate cohorts for additional access/placement combinations and for configured or fault-driven fallback. Qualify their targets before offering them. Section 5.4.3 defines operational collection and alerting.

#### Privacy Requirements

| Requirement | Implementation |
|-------------|----------------|
| **Zero retention (default path)** | Audio buffered only in memory and discarded after inference; no persistent content storage |
| **No transcript storage (default path)** | Text translations discarded immediately after synthesis; persistent storage allowed only for lawful intercept orders or explicit QA opt-in corpora |
| **Subscriber opt-in** | Verify subscriber opt-in and entitlement on each activation request |
| **Other-party policy** | Open the translation speech gate only after the required notice or affirmative response for the current other-party leg |
| **Audit trail** | Logs contain only metadata (no content) |
| **Data sovereignty** | Regional processing (EU, US, APAC) |
| **Consent evidence** | Record the applicable policy version and outcome as metadata without speech or transcripts |

### 3.3 Technical Requirements

#### Network Infrastructure Requirements

```mermaid
graph TB
 subgraph Network_Req["Network Requirements"]
 R1[4G LTE 5G Voice VoLTE VoNR]
 R2[Edge Computing MEC]
 R3[Network Slicing]
 R4[IMS Integration]
 R5[Carrier SBC telephone events and TAS control]
 R6[Regional Cloud Processing]
 R7[Roaming Coverage Policy]
 end
```

| Requirement | Specification |
|-------------|---------------|
| **4G LTE/5G Voice Baseline** | Qualify the proposed service on selected VoLTE and VoNR handset and carrier paths. Group measurements by actual access and worker placement. |
| **Edge Computing (MEC)** | Translation engines deployed at network edge for latency |
| **Network Slicing** | Dedicated slice for translation QoS guarantees |
| **IMS Integration** | Carrier call setup classification, SBC original-media anchoring, TAS control, and leg-specific IVR |
| **Activation Control** | Implement bound A-leg RTP telephone event recognition at the SBC and per-call activation at the TAS |
| **Regional Cloud Processing** | Qualify the regional path separately for eligible coverage and overflow, with the onset target in Section 3.2 |
| **4G Activation Policy** | Use a qualified 4G path under current carrier policy. Disclose the higher latency when selecting the regional path if required. |
| **Roaming Support** | Enable service in eligible roaming markets where policy, routing, and compliance requirements are met |

#### AI/ML Infrastructure Requirements

```mermaid
graph LR
 subgraph AI_Stack["AI/ML Stack"]
 subgraph Input
 ASR[Streaming ASR]
 LID[Language Detection LID]
 end
 subgraph Processing
 MT[Machine Translation MT]
 DM[Dialogue Management]
 end
 subgraph Output
 TTS[Text to Speech TTS]
 VC[Voice Cloning/Characterization]
 end
 end
```

| Component | Technology Options | Selection Criteria |
|-----------|-------------------|-------------------|
| **ASR** | **Streaming**: Deepgram, AssemblyAI, Azure STT, Google Cloud Speech-to-Text (Streaming) | **Streaming capability critical** (batch APIs won't meet latency), accuracy, latency |
| **MT** | GPT-4o, NLLB, MarianMT, Google Translate | Language coverage, conversational context |
| **TTS** | ElevenLabs, Azure TTS, VITS, Commercial APIs | Voice quality, latency, customization |
| **LID** | langdetect, fastText, Custom models | Accuracy on short utterances |
| **Speaker Diarization** | Pyannote, Custom models | Turn-taking accuracy |

### 3.4 Business Requirements

| Category | Requirement |
|----------|-------------|
| **Cost Model** | Subscription-based pricing (Free/Basic/Premium/Enterprise tiers) |
| **Monetization** | Free beta → Paid tiers: Basic ($9.99/mo), Premium ($19.99/mo), Enterprise (custom) |
| **Pricing Strategy** | Competitive with third-party apps (Google Translate consumer app is free; Cloud API is enterprise reference) |
| **Market Positioning** | "Network is the computer" - carrier-native advantage |
| **Go-to-Market** | Beta → Early Adopters → General Availability |
| **Support Model** | 24/7 multilingual customer support |

### 3.5 Regulatory & Compliance Requirements

```mermaid
graph TD
 subgraph Compliance["Regulatory Compliance"]
 subgraph US_Compliance
 C1[CALEA - Lawful Intercept]
 C2[CPNI - Customer Proprietary Network Info]
 C3[FCC Accessibility - ADA]
 C4[Two-Party Consent Laws]
 end
 subgraph EU_Compliance
 C5[GDPR - Data Protection]
 C6[ePrivacy Directive]
 end
 subgraph Global_Compliance
 C7[Data Sovereignty]
 C8[Audit Trails]
 C9[Incident Response]
 end
 end
```

| Regulation | Compliance Requirement |
|------------|----------------------|
| **CALEA (US)** | Support lawful intercept with call content and translation metadata. **Working architecture assumption (pending legal counsel):** place intercept at IMS media path before translation to guarantee original audio capture; treat translated output handling as a jurisdiction-specific legal decision and maintain capability to provide translated artifacts when required by lawful order. |
| **Other-Party Consent (US)** | Carrier legal and policy owners determine where notice or affirmative consent is required. Enforce the approved policy at the per-call gate before LTS receives speech. |
| **CPNI (US)** | Protect customer network information |
| **GDPR (EU)** | Explicit consent, right to opt-out, data minimization |
| **ePrivacy (EU)** | Confidentiality of communications |
| **ADA (US)** | Accessibility for hearing-impaired users |
| **CCPA (US)** | Consumer privacy rights, opt-out rights |

### 3.6 Language Detection Recovery

| Scenario | Detection Error Recovery | User Control |
|-----------|----------------------|--------------|
| **Initial detection fails** | After authorization, retry within the active route's deadlines or use configured language preferences. Restore original voice if a qualified translation cannot be selected. | Use configured language preferences in the lab. |
| **Mid-call correction** | Re-detect only while the current speech grant is valid. Restore original voice if the path misses its admitted-work deadline. | Use configured preferences for MVP. Evaluate interactive overrides after the lab. |
| **Preference override** | Use configured preferences when available for the current call. | CRM-stored preferences may be consulted after eligibility is checked. |

**Detection Accuracy Context:**
- **Greeting accuracy**: 40-60% for short utterances ("hello", "yes", "hola")
- **5-second context accuracy**: 85%+ with sufficient speech content
- **Recovery strategy**: Apply configured preferences after a failed attempt when permitted and use original voice if translation cannot proceed under the current grant.

---

## 4. System Architecture and 5G-Advanced Technical Core

This section defines the proposed carrier-lab software boundaries and runtime behavior. Section 4.6 identifies optional 5G-Advanced integration.

<!-- architecture-diagram-metadata: {"layer":"software","concerns":["runtime_coordination","recovery"]} -->

### 4.1 Overall System Architecture

<!-- architecture-diagram: {"role":"component_dependency","covers":["responsibility_homes","dependency_direction"]} -->
```mermaid
flowchart TB
 A["A: subscriber handset"]
 B["B: other-party handset"]
 Route["Carrier IMS routing<br/>Call classification"]
 TAS["IMS telephony application server<br/>Entitlement and per-call state"]
 Policy["Versioned carrier policy<br/>Eligibility, disclosure and consent"]
 SBC["Carrier SBC media anchor<br/>Original bridge, keypad and selectors"]
 IVR["Carrier IVR / media resource<br/>Leg-specific prompts"]
 GW["LTS gateway<br/>Translation worker routing"]
 Worker["MEC or regional cloud<br/>Streaming ASR, MT and TTS"]
 BSS["CRM / BSS<br/>Subscriber entitlement and opt-in"]
 OSS["OSS<br/>Operational events and service assurance"]
 A -->|Call signaling| Route
 Route -->|Eligible call binding| TAS
 TAS -->|Submit selectors and consent gate| SBC
 TAS -->|Policy lookup| Policy
 TAS -->|Subscriber lookup| BSS
 TAS -->|Play prompt to bound leg| IVR
 IVR -->|Prompt media| SBC
 A <-->|A-leg media| SBC
 SBC <-->|B-leg media| B
 SBC <-->|Authorized translation side path| GW
 GW <-->|Directional streams| Worker
 SBC -->|Anchor and fallback events| OSS
 GW -->|Translation telemetry| OSS
```

Carrier IMS is the base-call authority. Its routing function classifies the call and establishes the base path independently of LTS. Eligible lab calls use the carrier session border controller (SBC) as a media anchor from setup. TAS means IMS Telephony Application Server. The TAS runs the LTS call-state adapter and uses the carrier media resource function (MRF) or equivalent IVR for leg-specific prompts. The anchor owns the actual original-media bridge, DTMF detection, ingress gate and egress selection. Locate the gateway and inference workers in a separate failure and resource domain from the base voice plane. Designated exclusions use the carrier's normal voice route without entering the LTS control path.

#### Structural Integrity

Proposed responsibility changes against `4e2bcac`. The named entry points are lab wiring and acceptance surfaces.

| Responsibility and authority | Proposed home and entry point | Change from reviewed baseline |
|------------------------------|------------------------------|-------------------------------|
| Classify and anchor the call | Carrier IMS call-routing classification at initial setup. SBC establishes the eligible A/B base media association. | Removes emergency handling and base call setup from LTS activation. |
| Resolve per-call intent and consent | TAS LTS adapter consumes anchor keypad events, reads subscriber and policy decisions, and accepts only the current IVR challenge response. | Separates entitlement and call consent from translation orchestration. Keep policy rules independently versioned. |
| Preserve original voice and authorize media | Carrier SBC applies the TAS grant, selects egress and expires grants locally. | Moves original-media selection and recovery from behind the gateway to the surviving base media plane. Keep media resources independent of AI capacity. |
| Route and process translation media | Gateway uses the granted epoch and direction to open two worker streams. Worker owns transient inference state. | Limits the gateway to translation dispatch and result transport. Policy changes stay in the TAS. Model changes stay in the workers. |
| Decide translation placement | LTS placement controller consumes health, reachability, policy and optional network analytics. | Separates worker selection and preparation from RAN mobility control. |

The call-control dependency runs from TAS to carrier media/IVR ports. The media dependency runs from the anchor to the optional gateway port and from the gateway to workers. Exercise those boundaries by removing the gateway and both worker paths, changing consent policy, and rejecting stale results without changing base-call routing. Apply the bulkhead and circuit-breaker patterns to isolate translation resources and stop dispatch to unhealthy workers. The anchor's local grant expiry provides recovery during a control-plane partition.

### 4.2 Call Flow: Translation Activation

**Carrier-lab mechanism.** Use negotiated RTP telephone events for DTMF on the established subscriber A leg. The carrier SBC detects the exact reserved sequence `*87*` on that ingress and reports one activation/deactivation event to the TAS. Validate SDP negotiation, event carriage and interworking with the selected VoLTE/VoNR handsets. Limit code interception to allowlisted, two-party lab calls with both legs qualified for required keypad behavior. Calls to known IVRs, service numbers and excluded destinations and calls without a qualified telephone-event path keep ordinary keypad behavior.

On an eligible A leg, buffer only a possible match, with a proposed 500 ms interdigit gap and a 2 s total cap. Forward unmatched or expired events in their original order with valid timing and de-duplicate retransmitted event packets. Consume the full reserved token only on a complete match. B-leg events pass normally outside a pending consent prompt. During that prompt, `1` and `2` are reserved for the prompted leg after prompt completion and other digits are forwarded. Hold, transfer, replacement of either participant or loss of the authorized media association closes the gate. The exact token is reserved on eligible lab calls, so interactive destinations that rely on it are outside the interception allowlist.

**Binding and policy.** The TAS maps the event from its trusted anchor to the connected IMS call handle, both SIP dialog identifiers and live media leg associations. Its state uses a monotonic translation epoch and a unique consent challenge ID. Ignore duplicate or stale command, grant and response events. Check current eligibility, subscriber opt-in and an approved policy version. The policy resolves explicit consent, disclosure sufficient, or deny. For explicit consent, play the notice to B and request `1` to agree or `2` to decline, using a proposed 10 s response deadline after prompt completion. The TAS accepts responses only from the bound B leg, for the current challenge and within its response window. Prompt failure, refusal, timeout, unknown policy or a stale response leaves both directions on original voice. No speech capture or inference for LTS takes place before that gate opens. Record only decision metadata, including outcome, policy version, timestamp and scoped call/leg correlation. Prior consent does not carry across replacement of a participant or into a different call.

<!-- architecture-diagram: {"role":"sequence","covers":["runtime_coordination"]} -->
```mermaid
sequenceDiagram
 participant A as A handset
 participant R as Carrier IMS routing
 participant S as Carrier SBC anchor
 participant B as B handset
 participant T as IMS TAS and policy
 participant I as Carrier IVR
 participant G as LTS gateway and workers
 A->>R: Establish voice call
 alt Designated exclusion or unknown classification
   R-->>B: Route ordinary original-voice call
 else Eligible lab call
   R->>S: Establish original A ↔ B voice at setup
   R->>T: Bind connected dialog and both media legs
   A->>S: Enter reserved RTP DTMF sequence on A ingress
   S->>T: Detected token with call and leg binding
   T->>T: Check entitlement, opt-in and policy
   opt Eligible policy requires notice or explicit consent
     T->>I: Request prompt for bound B leg and challenge
     I->>B: Deliver pre-processing notice and request response if required
     I-->>T: Bound prompt outcome
     opt Explicit consent required
       B->>S: Enter consent response on B leg
       S-->>T: Report bound response or timeout
     end
   end
   alt Required notice or consent completed
     T->>G: Prepare both directions without call speech
     alt Qualified workers ready for the current epoch
       G-->>T: Confirm ready
       T->>S: Authorize scoped media and bounded selector lease
       S-->>T: Acknowledge current grant
       Note over S,G: Directional speech follows Section 4.3
     else Preparation fails or times out
       T-->>S: Keep original voice and closed speech taps
     end
   else Policy denies or consent gate fails
     T-->>S: Keep original voice and closed speech taps
   end
 end
```

For an active call, a complete reserved token on A ingress requests deactivation. Restore original voice and close the inference gate at the anchor before releasing translation state. A repeated token while activation is pending cancels that attempt. All prompts and control events use the carrier path. Translation becomes active only after the TAS observes the anchor's acknowledgement for the current epoch.

### 4.3 Media Processing Architecture

<!-- architecture-diagram: {"role":"component_dependency","covers":["responsibility_homes","dependency_direction"]} -->
```mermaid
flowchart LR
 subgraph Voice["Carrier SBC media anchor"]
   AI["A ingress"]
   BI["B ingress"]
   BSelect["B egress selector"]
   ASelect["A egress selector"]
   Gate["Consent and epoch ingress gate"]
   AI -->|Original A, default| BSelect
   BI -->|Original B, default| ASelect
   AI -->|A source| Gate
   BI -->|B source| Gate
 end
 subgraph LTS["LTS gateway and authorized worker"]
   AB["A-to-B: ASR A, MT A→B, TTS B"]
   BA["B-to-A: ASR B, MT B→A, TTS A"]
 end
 A["A handset"] --> AI
 B["B handset"] --> BI
 Gate -->|A source, A-to-B grant| AB
 Gate -->|B source, B-to-A grant| BA
 AB -->|Matching epoch and B destination| BSelect
 BA -->|Matching epoch and A destination| ASelect
 BSelect --> B
 ASelect --> A
```

Use independent source conditioning and streaming ASR, MT and TTS per direction. For MVP, each receiving leg hears its selected source: the peer's original speech or the translation of that peer. The carrier anchor consumes only source ingress for translation, never its synthetic egress or prompts. It validates call, direction, destination binding and epoch before playout. It carries base-call codec handling on the original bridge independently of any translation codec adaptation. Keep both translation selectors under one bounded call grant to return both legs to original voice together.

### 4.4 Data Privacy Flow (with CALEA)

<!-- architecture-diagram: {"role":"component_dependency","covers":["responsibility_homes","dependency_direction"]} -->
```mermaid
flowchart LR
 Voice["Carrier original voice plane"]
 Grant{"Current consent and media grant"}
 ASR["Ephemeral audio and ASR"]
 MT["Ephemeral text and MT"]
 TTS["Ephemeral synthesis"]
 Out["Matching leg egress selector"]
 Audit["Metadata-only audit"]
 LI["Separate lawful-intercept path<br/>Subject to legal and security approval"]
 Voice --> Grant
 Grant -->|Open| ASR
 ASR --> MT --> TTS --> Out
 Grant -->|Outcome and policy version| Audit
 Voice -.->|Authorized carrier intercept| LI
```

Before the gate opens, carrier functions may play policy prompts and process keypad responses. No translation speech tap, audio buffer, transcript or inference session receives call speech. After authorization, keep speech and text buffers in memory only under the default processing policy. Close the gate, invalidate the current epoch and discard remaining queued content on termination or fallback. Restrict exceptions to independently authorized legal and explicit QA workflows. The working lawful-intercept assumption uses the carrier original voice plane and requires legal and carrier architecture validation.

### 4.5 Graceful Degradation Architecture

<!-- architecture-diagram: {"role":"state_recovery","covers":["state_recovery"]} -->
```mermaid
stateDiagram-v2
 state "Classify call" as ClassifyCall
 state "Ordinary voice" as OrdinaryVoice
 state "Original voice" as OriginalVoice
 state "Policy gate" as PolicyGate
 state "Prepare workers" as PrepareWorkers
 state "Translated voice" as TranslatedVoice
 [*] --> ClassifyCall
 ClassifyCall --> OrdinaryVoice: designated exclusion or unknown
 ClassifyCall --> OriginalVoice: eligible lab call
 OriginalVoice --> PolicyGate: valid A activation token
 PolicyGate --> OriginalVoice: denied, cancelled, refused or timed out
 PolicyGate --> PrepareWorkers: valid policy outcome
 PrepareWorkers --> OriginalVoice: readiness failure or timeout
 PrepareWorkers --> TranslatedVoice: anchor applies bounded grant
 TranslatedVoice --> OriginalVoice: fault, expiry, deactivation or binding change
 OrdinaryVoice --> [*]: call ends
 OriginalVoice --> [*]: call ends
 PolicyGate --> [*]: call ends
 PrepareWorkers --> [*]: call ends
 TranslatedVoice --> [*]: call ends
```

The anchor keeps both original routes and their base-call resources available throughout the call. The translation grant has a local expiry, renewed only while the control path and both translation directions are healthy. The anchor uses local media-health checks and a bounded response deadline for admitted speech work. It can revoke without a gateway or TAS response. On failure, close both speech taps, fence the failed epoch and select original A → B and B → A before translation teardown. Late packets and stale control messages cannot reinstate the failed epoch. Retain ordinary carrier call signaling and release behavior. Use a short carrier prompt when available without delaying fallback.

| Condition | MVP behavior |
|-----------|--------------|
| **MEC unavailable before activation** | Keep original voice during preparation. Use a qualified regional path only when current policy and path eligibility allow it. Apply the target and any notice for the actual path. |
| **Worker or gateway failure, one direction stalled, or control path lost during translation** | The anchor restores both directions to original voice on local detection or lease expiry. Sustained silence alone is normal. An admitted speech segment with no output by its configured deadline triggers fallback. |
| **Capacity or model recovery** | Keep original voice after fallback. A fresh A-leg request starts a new policy gate and epoch and may select a healthy qualified path. |
| **Anchor or underlying voice network failure** | Use the carrier's base voice resilience procedures. Test those independently of LTS failure isolation. |

Lab acceptance uses a proposed one-second maximum grant lifetime from the last valid refresh and a 250 ms maximum to restore original playout after locally detected failure or grant expiry, measured with continuous test speech in both directions. Use a proposed two-second admitted-work deadline for the qualified short-phrase corpus. Treat these as provisional controls and verify behavior at the selected anchor.

### 4.6 5G-Advanced Technical Core

This subsection folds in the v3.1-Enhanced technical add-on. It extends the baseline architecture with Rel-18 concepts, PDU Set handling, NWDAF-guided orchestration, and roaming/security validation notes. Items marked as assumptions or requiring validation must be checked against official 3GPP source material before being treated as normative requirements.

#### 4.6.1 Rel-18 Functional Mapping

<!-- architecture-diagram: {"role":"component_dependency","covers":["responsibility_homes","dependency_direction"]} -->
```mermaid
flowchart TB
 UE["Handset"] <-->|Radio and access| RAN["RAN"]
 RAN <-->|Mobility coordination| AMF["AMF"]
 AMF <-->|Session coordination| SMF["SMF"]
 SMF -->|User-plane rules| UPF["UPF"]
 RAN <-->|User plane| UPF
 UPF <-->|Carrier voice| Anchor["IMS media anchor"]
 subgraph Analytics["Network analytics"]
   DCCF["Data collection (DCCF)"] --> NWDAF["NWDAF"]
   ADRF["Analytics repository (ADRF)"] <--> NWDAF
 end
 subgraph LTS["Translation service"]
   Placement["Placement controller"] -->|Worker selection| GW["LTS gateway"]
   GW <-->|Directional streams| Worker["MEC / cloud worker"]
 end
 NWDAF -.->|Optional advisory| Placement
 Anchor <-->|Authorized media| GW
```

#### 4.6.2 PDU Set Integration

PDU Sets are the Rel-18 grouped-media concept used as a reference for media QoS. Packet marking, priority and drop behavior are implementation assumptions. The lab activation and original voice controls work independently of PDU Set support.

| Feature | Rel-18 Implementation | Benefit |
|---------|------------------------|---------|
| PDU Set marking | Implementation may carry translation packets with PDU Set metadata and priority hints | Prioritizes sentence fragments as a coherent unit |
| Coordinated dropping | Implementation may suppress an entire PDU Set when delay exceeds threshold | Prevents partial or jittery translated audio |
| QoS monitoring | PDU Set error rate may be reported to NWDAF | Enables proactive codec adaptation |

#### 4.6.3 Intelligent Orchestration

The serving RAN and operator mobility procedures govern radio handover. In 5GS, AMF coordinates applicable core mobility signaling and SMF manages PDU-session and UPF path updates within its authority. Use the equivalent carrier procedures on supported 4G and inter-RAT paths. LTS consumes an allowed advisory or a committed connectivity observation through operator-approved exposure. The application controller selects and optionally prepares workers using reachability, service health, capacity, data location, consent scope and any available network analytics. NWDAF may inform this decision. The radio handover proceeds independently of that decision.

**MVP:** Keep the call's worker while the carrier voice anchor, bound participants, policy and worker reachability remain valid. If the worker becomes unavailable, the anchor immediately follows the failure controls in Section 4.5. A new activation request may select a qualified MEC or regional worker through the consent gate. If the underlying call or its participant/media binding is lost, the carrier handles call continuity and LTS invalidates the grant. The MVP assumes the selected carrier anchor can survive the supported mobility cases and receive any binding changes. Validate that with the selected topology and devices.

**Later option:** The LTS controller can warm an eligible destination without speech and propose a move. Qualify readiness and the data and policy boundary again. If the carrier path and existing worker are healthy, keep that worker until the media anchor can install a new epoch and validate both directional associations at a bounded speech boundary. During cutover, original voice remains selectable. Default to fresh worker context and drop stale output. Any content-bearing state transfer needs separately approved scope and verification. If preparation fails, keep the current authorized path when viable. If neither path is viable, close the grant and restore original voice. This proposal assumes approved event exposure, reachable workers and compatible anchoring. Seamless active-session relocation remains a separate qualification.

<!-- architecture-diagram: {"role":"sequence","covers":["runtime_coordination"]} -->
```mermaid
sequenceDiagram
 participant U as Moving handset
 participant R as Serving / target RAN
 participant C as Carrier mobility core
 participant N as Approved analytics exposure
 participant P as LTS placement controller
 participant S as Carrier SBC anchor
 participant W as Candidate worker
 U->>R: Radio measurements
 R->>C: Coordinate handover as applicable
 C-->>R: Update applicable connectivity and session path
 R-->>U: Complete radio handover
 N-->>P: Optional reachability or analytics advisory
 alt Current route and call binding are healthy
   P-->>S: Keep current authorization and worker
   opt Future separately qualified relocation
     P->>W: Prepare eligible destination without call speech
     W-->>P: Return readiness for proposed binding
     P->>S: Propose switch at a safe boundary
     S-->>P: Confirm new epoch or keep the healthy worker
   end
 else Translation route unavailable or binding invalid
   S-->>P: Report original-voice fallback and invalidated epoch
 end
```

#### 4.6.4 Media Processing Architecture

Use the directional bindings in Section 4.3. A ingress feeds A-to-B processing and returns only to B egress. B ingress feeds B-to-A processing and returns only to A egress. The carrier anchor selects original or translated media at each receiving leg. Maintain a direct original bridge and one call-level translation grant so both directions recover together when a translation dependency fails.

#### 4.6.5 Security and Roaming

| Topic | Technical Position |
|-------|--------------------|
| SEPP | Translation metadata and media control across PLMN boundaries must be validated against TS 33.501 and roaming architecture before implementation |
| Lawful intercept | Home PLMN pre-translation anchoring is a working assumption pending legal and security architecture validation |
| Data handling | Default path is in-memory only; persistent storage is limited to lawful or explicit QA cases |
| Roaming policy | Service is enabled only in eligible roaming markets with compliance approval |

---

## 5. BSS/OSS Integration and TMF ODA

### 5.1 TM Forum Traceability Matrix

This section maps blueprint capabilities to TM Forum artifacts using local mapping plus official TM Forum API reference pages.

| Blueprint Capability | eTOM Process Mapping | ODA Component Mapping | TMF Open API Mapping |
|----------------------|----------------------|-----------------------|----------------------|
| Provision service entitlement and support assurance | `1.4.5` Service Activation Management; `1.4.5.4` Implement, Configure & Activate Service | `TMFC007` ServiceOrderManagement | `TMF641` Service Ordering (`/serviceOrder`). The IMS TAS owns in-call control in Section 4.2. |
| Subscriber order capture, eligibility, consent gating | `1.3.3` Customer Order Processing Management | `TMFC002` ProductOrderCaptureAndValidation | `TMF622` Product Ordering (`/productOrder`), `TMF648` Quote |
| Service inventory updates (status, topology links) | `1.4.4.1` Manage Service Inventory | `TMFC008` ServiceInventory | `TMF638` Service Inventory Management |
| Usage event mediation and charging input | `1.2.16` Product Usage Management; `1.2.17` Product Rating & Rate Assignment | `TMFC040` ProductUsageManagement | `TMF635` Product Usage Management, `TMF677` Usage Consumption (when consumption reporting is required) |
| Invoice generation and billing output | `1.3.9` Customer Bill Invoice Management | `TMFC030` BillGenerationManagement | `TMF678` Customer Bill |
| Party/customer profile and preferences | `1.3.4` Customer Relationship Management; `1.3.6` Customer Information Management | `TMFC028` PartyManagement | `TMF632` Party Management, `TMF683` Party Interaction |
| Privacy consent, retention, erase workflows | `1.3.21` Customer Privacy Management; `1.3.21.2.2` Erase Customer Privacy Profile Information | `TMFC022` PartyPrivacyManagement | `TMF644` Privacy |
| Service assurance and SLA/QoS monitoring | `1.3.8` Customer QoS/SLA Management; `1.4.4.4` Enable Service Quality Management | `TMFC037` ServicePerformanceManagement; `TMFC038` ResourcePerformanceManagement | `TMF656` Service Problem Management (issue lifecycle), plus telemetry APIs per operator stack |
| Fault and anomaly detection/mitigation | `1.4.6` Service Problem Management (related reporting and escalation) | `TMFC043` FaultManagement; `TMFC041` AnomalyManagement | `TMF621` Trouble Ticket, `TMF656` Service Problem Management |
| Policy/permissions and legal agreement controls | Enterprise security/fraud/privacy policy process family (including `1.7.9.2`) | `TMFC035` PermissionsManagement; `TMFC039` AgreementManagement | `TMF651` Agreement Management, `TMF644` Privacy |

**Validation Notes:**
- The matrix above is evidence-backed for eTOM, ODA, and TMF Open API identity using local mapping plus official TM Forum API pages.
- API mappings are capability-level reference mappings; final implementation still requires endpoint-by-endpoint contract validation against selected API versions.

### 5.2 BSS/OSS Overview

```mermaid
graph TB
 subgraph Translation_Service["Live Translation Service"]
 Service[Translation Platform]
 end
 
 subgraph BSS["Business Support Systems"]
 subgraph Customer["Customer Management"]
 CRM[CRM System]
 SelfCare[Self-Service Portal]
 MobileApp[Mobile App]
 end
 subgraph Billing["Billing & Revenue"]
 BRM[Billing System]
 Rating[Rating Engine]
 Invoicing[Invoicing]
 Collections[Payment Processing]
 end
 subgraph Order["Order Management"]
 OMS[Order Management]
 Provisioning[Service Provisioning]
 end
 end
 
 subgraph OSS["Operational Support Systems"]
 subgraph Inventory["Inventory Management"]
 NMS[Network Inventory]
 Resource[Resource Inventory]
 ServiceInst[Service Inventory]
 end
 subgraph Assurance["Service Assurance"]
 FM[Fault Management]
 PM[Performance Management]
 TM[Testing & Diagnostics]
 SA[Service Activation]
 end
 subgraph Configuration["Configuration Management"]
 CMDB[Configuration DB]
 ChangeMgmt[Change Management]
 end
 end
 
 Service --> CRM
 Service --> BRM
 Service --> OMS
 CRM --> Rating
 CRM --> Invoicing
 OMS --> Provisioning
 Provisioning --> Service
 Service --> NMS
 Service --> Resource
 Service --> ServiceInst
 Service --> FM
 Service --> PM
 Service --> TM
 Service --> SA
 FM --> CMDB
 PM --> CMDB
 SA --> CMDB
 CMDB --> ChangeMgmt
 SelfCare --> CRM
 MobileApp --> CRM
```

### 5.3 Business Support Systems (BSS)

#### 5.3.1 Customer Relationship Management (CRM)

```mermaid
graph TB
 subgraph CRM["CRM Integration Points"]
 subgraph Profile["Customer Profile"]
 P1[Subscriber Profile]
 P2[Language Preferences]
 P3[Privacy Settings]
 P4[Service Eligibility]
 end
 subgraph Consent["Consent Management"]
 C1[One-time Opt-in]
 C2[Translation Processing Consent]
 C3[Data Processing Consent]
 C4[Non-Subscriber Acknowledgment]
 end
 subgraph History["Usage History"]
 H1[Translation Usage Logs]
 H2[Quality Feedback]
 H3[Support Tickets]
 end
 end
 
 subgraph Translation["Translation Service"]
 TS[Translation Platform]
 end
 
 TS --> P1
 TS --> P2
 TS --> P3
 TS --> P4
 P1 --> C1
 P2 --> C2
 P3 --> C3
 P4 --> C4
 TS --> H1
 TS --> H2
 TS --> H3
```

**CRM Requirements:**

| Requirement | Description | Integration Method |
|-------------|-------------|-------------------|
| **Subscriber Profile** | Store eligibility, plan type, device info | REST API |
| **Language Preferences** | Default source/target languages, auto-detect setting | REST API |
| **Privacy Settings** | Opt-in/out flags, consent history | REST API |
| **Consent Management** | GDPR-compliant consent capture and versioning | REST API |
| **Other-party policy outcome** | TAS records scoped disclosure, consent or denial metadata. CRM retains subscriber opt-in independently. | Metadata interface to assurance, subject to carrier policy |
| **Usage History** | Aggregated usage metrics (minutes, languages, quality) | Event streaming |
| **Self-Service Portal** | Enable/disable service, view usage, manage preferences | Web UI integration |

#### 5.3.2 Billing & Revenue Management

```mermaid
graph LR
 subgraph Billing["Billing System Architecture"]
 subgraph Rating["Rating Engine"]
 R1[Subscription Rating]
 R2[Plan Logic]
 end
 subgraph Charging["Charging"]
 C1[Online Charging OCS]
 C2[Offline Charging CDF]
 C3[Tier Management]
 end
 subgraph Invoicing["Invoicing"]
 I1[Invoice Generation]
 I2[Bill Presentation]
 I3[Payment Processing]
 end
 end
 
 subgraph Translation["Translation Service"]
 TS[Translation Platform]
 Events[Usage Events]
 end
 
 subgraph Pricing["Pricing Models"]
 M1[Subscription Tiers]
 M2[Annual Discounts]
 M3[Enterprise Custom]
 end
 
 TS --> Events
 Events --> R1
 R1 --> C1
 C1 --> I1
 C2 --> I1
 R2 --> M1
 R2 --> M2
 R2 --> M3
```

**Billing Requirements (Subscription Model):**

| Requirement | Description | Integration Method |
|-------------|-------------|-------------------|
| **Subscription Rating** | Rate subscription tiers monthly (not per-minute) | Diameter/REST API |
| **Usage Event Capture** | Capture start/stop timestamps, language pair, duration | Event streaming (Kafka) |
| **Plan Logic** | Support subscription tiers (Free, Basic, Premium, Enterprise) | Rating engine config |
| **Tier Management** | Free tier, Basic ($9.99/month), Premium ($19.99/month) | Product catalog |
| **Invoice Line Items** | Monthly recurring charge, plan details | Billing system integration |
| **Prorated Billing** | Handle mid-cycle plan changes, suspensions | Billing system logic |
| **Business Billing** | Consolidated invoices for enterprise accounts | Business billing system |

**Pricing Models:**

```mermaid
graph TB
 subgraph Pricing["Pricing Strategy - Subscription Only"]
 subgraph Free["Free Tier"]
 F1[100 minutes/month]
 F2[10 language pairs]
 F3[Beta availability only]
 end
 subgraph Basic["Basic Tier - $9.99/month"]
 B1[Unlimited minutes]
 B2[30 language pairs]
 B3[Standard voices]
 B4[Priority support]
 end
 subgraph Premium["Premium Tier - $19.99/month"]
 P1[Unlimited minutes]
 P2[50+ language pairs]
 P3[Premium voices/accents]
 P4[Custom terminology]
 P5[Priority support]
 end
 subgraph Enterprise["Enterprise Tier"]
 E1[Custom pricing]
 E2[Unlimited languages]
 E3[Branded voices]
 E4[Custom terminology]
 E5[Dedicated support]
 E6[SLA guarantees]
 end
 end
```

#### 5.3.3 Order Management

```mermaid
sequenceDiagram
 participant Customer as Customer
 participant Portal as Self-Service Portal
 participant OMS as Order Management
 participant CRM as CRM
 participant Provisioning as Provisioning
 participant TS as Translation Service
 
 Customer->>Portal: Subscribe to Live Translation
 Portal->>OMS: Create order
 OMS->>CRM: Validate eligibility
 CRM-->>OMS: Eligible
 OMS->>CRM: Capture consent
 CRM-->>OMS: Consent recorded
 OMS->>OMS: Check inventory (available)
 OMS->>Provisioning: Provision service
 Provisioning->>TS: Enable subscriber
 TS-->>Provisioning: Service active
 Provisioning-->>OMS: Provisioning complete
 OMS->>OMS: Update order status
 OMS-->>Portal: Order complete
 Portal-->>Customer: Subscription confirmation
```

**Order Management Requirements:**

| Requirement | Description | Integration Method |
|-------------|-------------|-------------------|
| **Order Creation** | Create subscription orders via portal/CSR | REST API |
| **Eligibility Validation** | Check subscriber eligibility, plan compatibility | REST API to CRM |
| **Consent Capture** | Capture subscriber opt-in for provisioning. Resolve other-party policy per call at the TAS. | REST API to CRM for subscriber opt-in |
| **Inventory Check** | Ensure sufficient capacity for new subscribers | REST API to inventory |
| **Provisioning Workflow** | Orchestrate service activation across systems | Order orchestration engine |
| **Order Status Tracking** | Real-time order status updates | REST API |
| **Modification Handling** | Plan changes, upgrades, downgrades | REST API |
| **Termination Handling** | Graceful deactivation, data purge | REST API |

### 5.4 Operational Support Systems (OSS)

#### 5.4.1 Inventory Management

```mermaid
graph TB
 subgraph Inventory["Inventory Management"]
 subgraph Network["Network Inventory"]
 N1[5G Cells/gNodeBs]
 N2[MEC Locations]
 N3[IMS Resources]
 end
 subgraph Resource["Resource Inventory"]
 R1[GPU Clusters]
 R2[AI Model Deployments]
 R3[Audio Processing Resources]
 end
 subgraph Service["Service Inventory"]
 S1[Translation Service Instances]
 S2[Language Capabilities]
 S3[QoS Profiles]
 end
 end
 
 subgraph Translation["Translation Service"]
 TS[Translation Platform]
 end
 
 subgraph Auto_Discovery["Auto-Discovery"]
 AD1[Network Topology Discovery]
 AD2[Resource Capacity Monitoring]
 AD3[Service Health Checks]
 end
 
 TS --> N1
 TS --> N2
 TS --> N3
 TS --> R1
 TS --> R2
 TS --> R3
 TS --> S1
 TS --> S2
 TS --> S3
 AD1 --> N1
 AD1 --> N2
 AD1 --> N3
 AD2 --> R1
 AD2 --> R2
 AD2 --> R3
 AD3 --> S1
 AD3 --> S2
 AD3 --> S3
```

**Inventory Requirements:**

| Inventory Type | Attributes | Update Frequency |
|---------------|------------|------------------|
| **Network Resources** | Cell ID, MEC location, capacity, status | Real-time (events) |
| **Compute Resources** | GPU count, model versions, load metrics | Every 30 seconds |
| **Service Instances** | Instance ID, language pair, capacity, health | Every 10 seconds |
| **Subscriber Services** | Subscriber ID, service status, preferences | On change |

#### 5.4.2 Fault Management

```mermaid
graph TB
 subgraph FM["Fault Management"]
 subgraph Detection["Fault Detection"]
 D1[Health Checks]
 D2[Threshold Alerts]
 D3[Pattern Detection]
 end
 subgraph Classification["Fault Classification"]
 C1[Severity: Critical/Major/Minor]
 C2[Impact: Service/Network/Customer]
 C3[Type: Hardware/Software/Network]
 end
 subgraph Escalation["Escalation & Notification"]
 E1[Email/IM Alerts]
 E2[PagerDuty Integration]
 E3[Management Dashboard]
 end
 subgraph Resolution["Resolution Workflow"]
 R1[Auto-Remediation]
 R2[Ticket Creation]
 R3[Root Cause Analysis]
 end
 end
 
 subgraph Translation["Translation Service"]
 TS[Translation Platform]
 end
 
 TS --> D1
 TS --> D2
 TS --> D3
 D1 --> C1
 D1 --> C2
 D1 --> C3
 C1 --> E1
 C2 --> E2
 C3 --> E3
 E1 --> R1
 E2 --> R2
 E3 --> R3
```

**Fault Management Requirements:**

| Fault Type | Detection Method | Alert Threshold | Auto-Remediation |
|------------|------------------|-----------------|------------------|
| **Service Down** | Health check failure | Immediate | Restart service |
| **High Latency** | Qualified endpoint cohort misses its Section 3.2 p95 target under the Section 5.4.3 sample rule | Major | Inspect access and inference stage telemetry |
| **Low Accuracy** | Confidence <80% for 10min | Minor | Switch model |
| **GPU Failure** | Hardware health check | Critical | Failover to standby |
| **Network Congestion** | Packet loss >5% | Major | Route to alternate MEC |
| **MEC Site Unavailable** | Heartbeat loss | Critical | Route to cloud fallback |

#### 5.4.3 Performance Management

```mermaid
graph LR
 subgraph PM["Performance Management"]
 subgraph Collection["Data Collection"]
 DC1[Metrics Collection]
 DC2[Log Aggregation]
 DC3[Trace Collection]
 end
 subgraph Analysis["Performance Analysis"]
 PA1[Real-time Dashboards]
 PA2[Trend Analysis]
 PA3[Capacity Planning]
 end
 subgraph Optimization["Optimization"]
 PO1[Auto-scaling]
 PO2[Load Balancing]
 PO3[Model Optimization]
 end
 end
 
 subgraph Translation["Translation Service"]
 TS[Translation Platform]
 end
 
 subgraph Metrics["Key Metrics"]
 M1[Endpoint probe and stage latency]
 M2[Throughput]
 M3[Accuracy]
 M4[Resource Utilization]
 end
 
 TS --> DC1
 TS --> DC2
 TS --> DC3
 DC1 --> M1
 DC1 --> M2
 DC1 --> M3
 DC1 --> M4
 M1 --> PA1
 M2 --> PA2
 M3 --> PA3
 PA1 --> PO1
 PA2 --> PO2
 PA3 --> PO3
```

**Performance Metrics:**

| Measure | Target or use | Collection and aggregation | Retention |
|---------|---------------|----------------------------|-----------|
| **Translated speech onset** | p95 ≤750 ms on 5G + MEC and ≤1,250 ms on 4G + regional cloud | Instrumented handset probes every 15 minutes per path and direction using Section 3.2. Report a rolling 24 h p95 with ≥60 probes per path/direction. Show target misses, no-result counts, sample counts and insufficient samples. | 90 days, timing and outcome metadata |
| **Access and stage timings** | Diagnose latency against the illustrative Section 3.2 allocations | Correlate anchor and worker timestamps per direction and unit. Publish stage distributions separately with path, codec, pair and load tags. | 90 days, metadata only |
| **Activation** | Two separate p95 ≤3 s spans in Section 3.2 | Measure accepted-code-to-prompt and successful-policy-gate-to-media-selection. Count refused, timed out, denied and preparation failures separately. | 90 days, metadata only |
| **Voice fallback** | Confirm original-voice restoration and surface route failures | Count grant drop and path changes by reason. Measure restore interval using the anchor transition plus handset evidence in the lab. Keep fallback and mobility cohorts separate from steady-state translated speech onset. | 90 days, metadata only |
| **Realtime quality proxy** | ASR confidence >0.85 median and repeat-turn rate <15% | Per-call metadata | 90 days |
| **Translation quality benchmark** | ≥0.82 COMET and ≥4.2/5 human adequacy on opt-in samples | Weekly batch | 365 days, opt-in corpus only |
| **Concurrent calls** | Peak 100K | Every 10 seconds | 365 days |
| **GPU utilization** | <80% average | Every 5 seconds | 90 days |
| **Error rate** | <0.1% | Every call | 90 days |

Alert on each qualified path/direction independently when the rolling endpoint p95 misses its target or probe coverage is insufficient. Page on failed original-voice fallback independently of translation performance. Use anchor and worker telemetry for triage. Time stamps taken inside the network exclude handset capture or playout and serve as diagnostics. Retain the source scripts and reference translations for synthetic probes under the test corpus policy. Production measurements use timing and status metadata only.

#### 5.4.4 Service Assurance

```mermaid
graph TB
 subgraph SA["Service Assurance"]
 subgraph Testing["Active Testing"]
 AT1[Synthetic Call Tests]
 AT2[Language Pair Tests]
 AT3[Quality Tests]
 end
 subgraph Monitoring["Passive Monitoring"]
 PM1[Real Call Monitoring]
 PM2[Customer Feedback]
 PM3[Complaint Analysis]
 end
 subgraph Reporting["Reporting"]
 R1[SLA Reports]
 R2[Quality Reports]
 R3[Executive Dashboards]
 end
 end
 
 subgraph Translation["Translation Service"]
 TS[Translation Platform]
 end
 
 subgraph QA["Quality Assurance"]
 QA1[Sample Transcriptions]
 QA2[Human Review]
 QA3[Model Tuning]
 end
 
 AT1 --> TS
 AT2 --> TS
 AT3 --> TS
 TS --> PM1
 PM1 --> QA1
 QA1 --> QA2
 QA2 --> QA3
 QA3 --> R2
 AT1 --> R1
 PM2 --> R2
 PM3 --> R2
 R1 --> R3
 R2 --> R3
```

**Service Assurance Requirements:**

| Assurance Function | Description | Frequency |
|--------------------|-------------|-----------|
| **Synthetic Call Testing** | Automated test calls in all language pairs | Every 15 minutes |
| **Quality Monitoring** | MOS + proxy quality signals for all calls; COMET/human review on opt-in sampled corpus | Real-time + weekly |
| **SLA Monitoring** | Track proposed endpoint targets by path and direction, availability and original-voice fallback separately | Real-time telemetry and rolling endpoint windows |
| **Customer Feedback** | In-call rating, post-call surveys | Per call (optional) |
| **Model Quality Tracking** | Translation accuracy trend analysis | Daily |
| **Compliance Auditing** | Privacy, regulatory compliance checks | Monthly |

#### 5.4.5 Configuration Management

```mermaid
graph TB
 subgraph CMDB["Configuration Management"]
 subgraph Assets["Configuration Items"]
 CI1[Network Elements]
 CI2[Service Instances]
 CI3[AI Models]
 CI4[Subscribers]
 end
 subgraph Changes["Change Management"]
 CH1[Change Requests]
 CH2[Approval Workflow]
 CH3[Deployment Automation]
 end
 subgraph Tracking["Version Control"]
 VC1[Git for Code]
 VC2[Model Registry]
 VC3[Config Versioning]
 end
 end
 
 subgraph Translation["Translation Service"]
 TS[Translation Platform]
 end
 
 TS --> CI1
 TS --> CI2
 TS --> CI3
 TS --> CI4
 CI1 --> CH1
 CI2 --> CH1
 CI3 --> CH1
 CI4 --> CH1
 CH1 --> CH2
 CH2 --> CH3
 CI3 --> VC2
 CH3 --> VC1
 CH3 --> VC2
 CH3 --> VC3
```

**Configuration Management Requirements:**

| Configuration Type | Versioning | Approval | Rollback |
|-------------------|------------|----------|----------|
| **AI Models** | Model registry with versioning | Technical review | Automatic |
| **Service Config** | Git-based, PR workflow | Change manager | Manual |
| **Network Config** | Network device versioning | Network engineering | Manual |
| **Pricing Config** | Product catalog versioning | Product owner | Manual |

### 5.5 BSS/OSS Integration Architecture

```mermaid
sequenceDiagram
 participant Sub as Subscriber
 participant Portal as Self-Service Portal
 participant OMS as Order Management
 participant CRM as CRM
 participant INV as Inventory
 participant PROV as Provisioning
 participant TS as Translation Service
 participant OCS as Online Charging
 participant FM as Fault Management
 participant PM as Performance Management
 
 Sub->>Portal: Subscribe to Translation
 Portal->>OMS: Create order
 OMS->>CRM: Validate eligibility
 CRM-->>OMS: Eligible
 OMS->>CRM: Capture consent
 CRM-->>OMS: Consent recorded
 OMS->>INV: Check inventory
 INV-->>OMS: Capacity available
 OMS->>PROV: Initiate provisioning
 PROV->>TS: Enable subscriber
 TS-->>PROV: Service active
 PROV->>OCS: Register charging
 OCS-->>PROV: Registered
 PROV-->>OMS: Provisioning complete
 OMS-->>Portal: Order complete
 
 Note over Sub,PM: Service Active Phase
 Sub->>TS: Use translation service
 TS->>OCS: Send usage events
 TS->>FM: Health checks
 TS->>PM: Send metrics
 
 alt Fault Detected
 FM->>OMS: Create incident
 OMS->>PROV: Remediation
 end
```


### 5.6 TMF ODA and Autonomous Operations Enhancements

This subsection preserves the detailed V3 BSS/OSS design and adds the V4 TMF ODA and autonomous operations alignment.

#### 5.6.1 Converged Charging

The service is mapped to service-based charging and subscription management.

| Blueprint Tier | Charging / BSS Interpretation | TMF API |
|----------------|-----------------------|---------|
| Free (100 min) | Usage capture and consumption visibility; quota/reservation behavior requires charging design validation | TMF635 Product Usage Management; TMF677 Usage Consumption where consumption reporting is required |
| Basic / Premium | Usage records feed rating/billing; customer bill retrieval and invoice presentation use bill management | TMF635 Usage Management; TMF678 Customer Bill |
| Enterprise | Product order and service order handling for enterprise bundles, terms, and activation | TMF622 Product Ordering; TMF641 Service Ordering |

#### 5.6.2 Autonomous Management

The OSS layer is aligned to autonomous network operations.

| Capability | Behavior |
|------------|----------|
| Self-healing | If ASR confidence falls below threshold, the platform retrains or reallocates resources without manual intervention |
| Energy efficiency | Predictive load data allows translation GPU clusters to enter deep dormant states off-peak |
| Closed-loop control | Consume approved network advisories for worker capacity and placement. Carrier routing and mobility retain their decision authority. |

#### 5.6.3 TMF ODA Integration

| Domain | Integration Intent |
|--------|--------------------|
| TMF Product | Subscription offers, tiering, and entitlements |
| TMF Customer | Customer profile, consent, and identity management |
| TMF Service | Translation service activation and assurance |
| TMF Resource | GPU, MEC, and network resource tracking |
| TMF Billing | Usage management, customer bill retrieval, invoicing, and usage reporting |

#### 5.6.4 Service Assurance

| Assurance Function | Description | Frequency |
|--------------------|-------------|-----------|
| Synthetic call testing | Instrumented handset probes for qualified path/direction cohorts. Run broader language qualification separately. | Every 15 minutes for endpoint cohorts per Section 5.4.3 |
| Quality monitoring | MOS and proxy quality signals on all calls; sampled quality review on opt-in corpora | Real time plus weekly |
| SLA monitoring | Track per-path endpoint p95, availability and original-voice fallback with independent alerts | Rolling endpoint windows and real-time fault signals |
| Customer feedback | Optional in-call rating and post-call surveys | Per call |
| Model quality tracking | Translation accuracy and drift analysis | Daily |
| Compliance auditing | Privacy and regulatory audits | Monthly |

#### 5.6.5 BSS/OSS Integration Flow

```mermaid
sequenceDiagram
    participant Sub as Subscriber
    participant Portal as Self-Service Portal
    participant OMS as Order Management
    participant CRM as CRM
    participant INV as Inventory
    participant PROV as Provisioning
    participant TS as Translation Service
    participant OCS as Online Charging
    participant FM as Fault Management
    participant PM as Performance Management

    Sub->>Portal: Subscribe to translation
    Portal->>OMS: Create order
    OMS->>CRM: Validate eligibility and consent
    CRM-->>OMS: Eligible
    OMS->>INV: Check capacity
    INV-->>OMS: Capacity available
    OMS->>PROV: Initiate provisioning
    PROV->>TS: Enable subscriber
    PROV->>OCS: Register charging
    PROV-->>OMS: Provisioning complete
    TS->>OCS: Send usage events
    TS->>FM: Health checks
    TS->>PM: Send metrics
```

---

## 6. Implementation Roadmap

### 6.1 Timeline Overview

```mermaid
gantt
 title Live Translation Implementation Timeline
 dateFormat YYYY-MM-DD
 axisFormat %Y-%m
 
 section Phase 1: MVP
 Requirements & Design :done, p1a, 2026-02-01, 2026-03-15
 Core Development :active, p1b, 2026-03-01, 2026-06-30
 BSS/OSS Integration :p1c, 2026-05-01, 2026-07-31
 Beta Launch :p1d, 2026-08-01, 2026-10-31
 
 section Phase 2: Scale
 Nationwide MEC Deploy :p2a, 2026-09-01, 2027-02-28
 Custom AI Models :p2b, 2026-10-01, 2027-04-30
 General Availability :p2c, 2027-03-01, 2027-05-31
 
 section Phase 3: Enterprise
 Business Features :p3a, 2027-04-01, 2027-08-31
 Enterprise Launch :p3b, 2027-09-01, 2027-12-31
 Video Translation :p3c, 2027-10-01, 2028-03-31
```

### 6.2 Phase 1: MVP (Months 1-8)

| Workstream | Scope Summary |
|------------|---------------|
| Requirements | Lab eligibility policy, consent policy, CALEA architecture, vendor and handset scope |
| Infrastructure | MEC and qualified regional cloud paths, carrier anchor isolation, GPU capacity and path observability |
| Core Development | Bound RTP keypad events, policy gate and IVR, directional ASR/MT/TTS, original-voice restoration and initial routing exclusions |
| BSS/OSS Integration | Subscriber opt-in, subscription billing rules, order workflow, inventory and assurance |
| Testing | Lab functional, fault, mobility, load, privacy and intercept tests on selected equipment |
| Beta Launch | 5K–10K users, 10 language pairs and qualified two-party handset paths after carrier approval |

**Phase 1 Deliverables:**

| Deliverable | Description | Success criteria |
|-------------|-------------|------------------|
| **MEC Infrastructure** | Edge compute across candidate markets | 3 of 5 markets operational |
| **Translation Engine** | Streaming ASR/MT/TTS | 10 language pairs functional |
| **Activation Control** | Exact `*87*` token from the subscriber A ingress | Demonstrate VoLTE and VoNR on selected phones, including a feature phone. Check complete and partial tokens, timeout, retransmission, ordinary keypad delivery to an excluded IVR, and mismatched or replaced call/leg bindings. |
| **Consent Gate** | B-leg pre-processing notice and policy decision | Demonstrate explicit acceptance, refusal, timeout, stale/wrong-leg digit, disclosure-only policy, missing policy and failed prompt. Inspect both LTS inputs for zero speech before authorization and on denied paths. |
| **Parallel Media Paths** | Directional translation | Use distinct reference phrases. A hears only the selected rendition of B's content and B hears only the selected rendition of A's content. Check return media with wrong direction, epoch or destination is discarded. |
| **Designated Bypass** | Routing classification at setup | Use carrier-approved test routes for 911/988 and other exclusions. Verify ordinary call setup and original voice end to end, with no LTS detection, prompt, gateway or speech tap. Exercise unknown classification too. |
| **Failure Isolation** | Original voice survives loss of translation | Kill gateway, worker and one media direction, and interrupt grant refresh while both parties speak. Verify restoration within Section 4.5 limits, stale output rejection, original-voice continuity without a call release, and a fresh gate on reactivation. |
| **Latency and Assurance** | Separate path and direction cohorts | With at least 100 probes per path and direction at agreed lab load, meet the two proposed endpoint p95 targets, verify configured monitoring and account for late, missing and wrong results. |
| **Mobility** | Carrier handover with stable translation placement in MVP | In qualified mobility cases, show that handover completes with LTS unavailable. With LTS active, verify the healthy worker remains in use and lost reachability or changed participant binding restores original voice. |
| **CALEA Architecture** | Proposed lawful intercept at IMS before translation | Legal and carrier teams validate applicability and handling |
| **BSS Integration** | CRM, billing and order management | End-to-end subscriber flow working |
| **OSS Integration** | Fault, performance and inventory | Monitoring and alerting operational |
| **Beta Launch** | Limited public beta | 5,000 active users and <1% churn |

### 6.3 Phase 2: Scale (Months 9-18)

| Workstream | Scope Summary |
|-----------|---------------|
| Infrastructure | Nationwide MEC expansion, autoscaling, QoS optimization, 4G performance tuning |
| AI/ML | Custom streaming model training, cost reduction, quality improvements, model compression |
| Features | Optional mobile app activation, SMS translation, preference management, analytics, 3-way conference support |
| BSS/OSS | Advanced billing models, enterprise order management, enhanced fault management, predictive analytics |
| Expansion | 30+ language pairs and general availability |

**Phase 2 Deliverables:**

| Deliverable | Description | Success Criteria |
|-------------|-------------|------------------|
| **Nationwide Coverage** | MEC deployment in all major markets | 95% population coverage |
| **Custom Models** | Train proprietary streaming AI models | 50% cost reduction vs. commercial APIs |
| **3-Way Conferences** | Support up to 3 participants with 6 translation directions | Conference translation functional |
| **Mobile App** | Alternative activation method | 30% of users prefer app |
| **General Availability** | Full commercial launch | 100,000+ active users |

### 6.4 Phase 3: Enterprise (Months 19-30)

| Workstream | Scope Summary |
|-----------|---------------|
| Business Features | Enterprise branding, custom terminology, branded voices, tiered pricing, SLA guarantees |
| Advanced Features | Video call translation, Zoom/Teams integration, captioning, accessibility features |
| BSS/OSS | Enterprise billing, consolidated invoicing, custom reporting, dedicated support |
| Expansion | 50+ languages, international expansion, partner integrations |

**Phase 3 Deliverables:**

| Deliverable | Description | Success Criteria |
|-------------|-------------|------------------|
| **Enterprise Features** | Custom branding, terminology, voices | 100 enterprise customers |
| **Video Translation** | Real-time video call translation | Compatible with Zoom, Teams |
| **International Expansion** | Deploy in 3 additional countries | 3 markets operational |
| **Captioning** | Real-time captioning for accessibility | ADA compliant |

---

## 7. Cost Considerations (Technical)

This blueprint intentionally omits detailed financial projections (CAPEX/OPEX/revenue/EBIT) to avoid false precision and to keep the document technically credible. A finance-reviewed model should be produced separately with explicit assumptions and sign-off.

**Primary Cost Drivers (Engineering-Controllable):**
- Inference compute per call-minute (ASR, MT, TTS) and concurrency headroom (p95/p99 latency targets)
- Edge footprint vs. regional cloud footprint (GPU sizing, placement, failover capacity)
- Audio pipeline overhead (codec bridging, echo/noise suppression, VAD/diarization if enabled)
- Observability and QA (metrics volume, synthetic calls, opt-in quality corpora handling)
- Vendor dependencies and licensing (speech codecs, commercial model APIs)

**Primary Cost Levers:**
- Language coverage gating (tiering, regional enablement)
- Model selection and compression (distillation/quantization, streaming optimizations)
- Routing strategy (prefer MEC where it materially improves latency; otherwise regional cloud)
- Failure-mode policy (pass-through behavior, retry thresholds, rate limiting)

**What To Capture For Finance:**
- Measured per-minute compute cost by language pair cohort and codec path
- Peak concurrency by market, with required spare capacity for failover
- Vendor unit costs and committed-use discounts (if any)

---

## 8. Risk Assessment

### 8.1 Risk Matrix

```mermaid
graph TB
 subgraph Risks["Risk Assessment Matrix"]
 subgraph High["High Risk"]
 R1[Privacy Compliance]
 R2[Latency SLAs]
 R3[AI Model Quality]
 end
 subgraph Medium["Medium Risk"]
 R4[Cost Overrun]
 R5[MEC Deployment Delays]
 R6[Regulatory Changes]
 R7[Non-Subscriber Consent]
 end
 subgraph Low["Low Risk"]
 R8[Adoption]
 R9[Competition Materialized]
 R10[Technical Debt]
 end
 end
```

### 8.2 Risk Register

| Risk ID | Risk | Impact | Probability | Mitigation |
|---------|------|--------|-------------|------------|
| **R-001** | Privacy breach (call content leaked) | Critical | Medium | Zero-retention architecture, encryption, audits, strict access controls |
| **R-002** | A qualified path misses its translated-onset target | High | High | Measure by path and direction, tune streaming and queueing, and qualify fallback separately |
| **R-003** | Translation accuracy <85% | High | Medium | Model tuning, quality monitoring, fallback |
| **R-004** | Cost exceeds approved budget | Medium | Medium | Phased deployment, hybrid edge/cloud, capacity planning, vendor negotiations |
| **R-005** | MEC deployment delays | High | Medium | Multiple vendors, phased rollout, cloud backup |
| **R-006** | Regulatory changes (GDPR, CALEA, two-party consent) | Medium | Medium | Legal monitoring, flexible architecture |
| **R-007** | Low adoption (<10K users in Year 1) | Medium | Medium | Beta incentives, marketing, free tier |
| **R-008** | **Competitor launch (T-Mobile, Verizon) - MATERIALIZED** | Medium | **Materialized** | Differentiate with quality, pricing, carrier-native advantage |
| **R-009** | AI vendor lock-in | Low | Medium | Multi-vendor strategy, custom models |
| **R-010** | Other-party processing before policy requirements are met | High | Medium | Gate both speech directions on the current policy outcome, test refusal and timeout, and obtain legal review |

### 8.3 Technical Risks

```mermaid
graph TB
 subgraph Technical["Technical Risks"]
 subgraph Network
 N1[5G Coverage Gaps]
 N2[MEC Capacity]
 N3[Network Slicing QoS]
 N4[4G Fallback Latency]
 N5[Roaming Incompatibility]
 end
 subgraph AI_ML["AI/ML"]
 A1[ASR Accuracy in Noisy Environments]
 A2[MT Context Understanding]
 A3[TTS Voice Naturalness]
 A4[Model Drift]
 A5[Streaming API Availability]
 end
 subgraph Integration
 I1[IMS Compatibility]
 I2[Activation Signaling Latency]
 I3[BSS/OSS Data Consistency]
 end
 end
```

### 8.4 Business Risks

```mermaid
graph TB
 subgraph Business["Business Risks"]
 subgraph Market
 M1[Customer Adoption]
 M2[Competitive Pressure]
 M3[Pricing Pressure]
 end
 subgraph Regulatory
 R1[Privacy Regulations]
 R2[Wiretap Laws]
 R3[Two-Party Consent Laws]
 R4[Accessibility Requirements]
 end
 subgraph Financial
 F1[Cost Overruns]
 F2[Revenue Shortfall]
 F3[ROI Negative]
 end
 end
```

---

## 9. Key Success Factors

### 9.1 Critical Success Factors

| Category | Success Factors |
|----------|----------------|
| Performance | Per-path and per-direction handset onset p95 targets, qualified availability, translation quality and timely original-voice restoration |
| Privacy and Trust | In-memory default path, versioned other-party policy, auditable consent outcome and separately approved lawful intercept |
| Network and Infrastructure | broad 4G/5G coverage, MEC where available, regional cloud path, QoS controls |
| BSS/OSS Integration | seamless billing, self-service management, proactive monitoring and incident response |
| Business Model | competitive pricing, clear value proposition, tiered offerings, subscription stability |
| Customer Experience | easy activation, high audio quality, reliable service, emergency/crisis bypass |

### 9.2 Success Metrics

| Metric | Target | Timeline |
|--------|--------|----------|
| **Translated speech onset (p95)** | ≤750 ms on 5G + MEC and ≤1,250 ms on 4G + regional cloud, each direction using the Section 3.2 corpus | Month 6 lab objective |
| **Availability** | 99.99% | Month 12 |
| **Translation Quality** | >=0.82 COMET + >=4.2/5 human adequacy (opt-in benchmark) | Month 9 |
| **Beta Users** | >5,000 | Month 8 |
| **Active Users (Year 1)** | >10,000 | Month 12 |
| **Active Users (Year 2)** | >100,000 | Month 24 |
| **Customer Satisfaction** | >4.0/5.0 | Ongoing |
| **Churn Rate** | <5% | Ongoing |
| **Cost per Minute** | Finance-owned target (TBD) | Month 18 |
 
---
 
## 10. Conclusion

The proposed service adds streaming voice translation to qualified carrier calls while keeping original speech available at the media anchor. The blueprint covers:

1. **Deep-dive requirements analysis** covering functional, non-functional, technical, business, and regulatory aspects
2. **High-level system architecture** with detailed component design and data flow
3. **Comprehensive BSS/OSS integration** covering customer management, billing, order management, inventory, fault management, performance management, and service assurance
4. **Implementation roadmap** spanning 30 months from MVP to enterprise launch
5. **Cost considerations (technical)** focusing on cost drivers and engineering levers (finance model out of scope)
6. **Risk assessment** with mitigation strategies

**Key Takeaways:**

- **Network-native advantage**: Carrier-hosted AI provides differentiation and customer stickiness
- **Privacy-first design**: Zero-retention model with CALEA-compliant intercept is critical for trust and compliance
- **Edge computing is performance-critical, not universal**: MEC should be preferred where available, with regional cloud paths for broad 4G/5G coverage
- **Streaming inference**: Qualify handset-to-handset onset separately on 5G + MEC and 4G + regional cloud. Use stage timings to locate delays.
- **Directional delivery**: A's speech is translated for B and B's speech is translated for A.
- **Pre-processing policy**: Use the bound carrier keypad request and satisfy the other-party policy at the gate before sending speech to LTS.
- **Designated bypass**: Classify 911/988 and other excluded calls at setup so original voice follows normal carrier routing.
- **Voice continuity**: The carrier anchor restores both original directions after a worker, gateway or control failure. Radio handover and worker relocation follow separate authority.
- **BSS/OSS integration is critical**: End-to-end service management requires tight integration
- **Cost optimization is achievable**: Custom models reduce per-minute costs by 70%
- **Edge footprint is significant**: MEC rollout requires disciplined capacity planning and phased deployment
- **Subscription model preferred**: Predictable revenue aligns with consumer expectations

**Next Steps:**

1. Conduct vendor selection for streaming AI/ML partners (Deepgram, AssemblyAI, Azure)
2. Initiate regulatory review and compliance assessment (CALEA, two-party consent)
3. Partner with Finance on a signed cost model and budget request (TBD)
4. Begin MEC site selection and deployment planning
5. Initiate BSS/OSS integration requirements gathering
6. Design CALEA intercept architecture with legal counsel
7. Qualify carrier keypad and dialog handling, pre-processing policy, initial route exclusions, original-voice recovery, path latency and mobility using the MVP trials in Section 6.2.

---

## Appendix

### A. Glossary

| Term | Definition |
|------|------------|
| **ASR** | Automatic Speech Recognition - Converting speech to text |
| **MT** | Machine Translation - Translating text from one language to another |
| **TTS** | Text-to-Speech - Converting text to spoken audio |
| **MEC** | Multi-access Edge Computing - Computing at network edge |
| **BLEU** | Bilingual Evaluation Understudy - Metric for translation quality |
| **TAS** | Telephony Application Server, the proposed IMS home for LTS call control |
| **DTMF** | Dual-tone multi-frequency keypad signaling, conveyed as RTP telephone events in the lab |
| **IMS** | IP Multimedia Subsystem - Core network for multimedia services |
| **QoS** | Quality of Service - Network performance guarantees |
| **CALEA** | Communications Assistance for Law Enforcement Act - US wiretap law |
| **CPNI** | Customer Proprietary Network Information - US telecom privacy law |
| **SBC** | Session Border Controller - Controls signaling and media for IMS |
| **MRF** | Media Resource Function - Handles media processing in IMS |
| **OCS** | Online Charging System - Real-time rating and charging |
| **CDF** | Charging Data Function - Collects charging data for offline billing |
| **AMR-WB** | Adaptive Multi-Rate Wideband - 16kHz audio codec for voice |
| **EVS** | Enhanced Voice Services - 48kHz audio codec for voice |
| **gNodeB** | gNodeB - 5G base station (Radio Access Network node) |
| **eNodeB** | eNodeB - 4G LTE base station (Radio Access Network node) |
| **D&A** | Depreciation and Amortization - Allocation of capital costs over time |

### B. References

#### Baseline References

1. T-Mobile Live Translation public information (as accessed February 12, 2026): 
 - https://www.t-mobile.com/news/network/live-translation-beta-registration 
 - https://www.t-mobile.com/benefits/live-translation 
 - https://www.t-mobile.com/support/coverage/live-translation 
 - https://www.t-mobile.com/live-translation
2. 3GPP TS 23.501 - System Architecture for 5G System
3. ETSI MEC 001 - Multi-access Edge Computing
4. GDPR - General Data Protection Regulation
5. CALEA - Communications Assistance for Law Enforcement Act
6. Streaming ASR Comparison - Deepgram vs. Whisper latency analysis
7. Two-Party Consent State Laws - Electronic Frontier Foundation

#### Enhanced V4 References

1. Original baseline blueprint: `live-translation-service-implementation-blueprint-v3.md`
2. Enhanced technical add-on: content embedded from the prior V4 draft; standalone `live-translation-service-implementation-blueprint-v3.1-enhanced.md` is not present in this workspace
3. Local validation convention: `specs/VALIDATION.md` from the source-context references; file is not present in this workspace
4. 3GPP architecture and procedure notes: `specs/architecture/ts_23_501.md`, `specs/architecture/ts_23_502.md`, `specs/architecture/ts_23_503.md`, `specs/architecture/ts_23_548.md`
5. IMS and media notes: `specs/architecture/ts_24_229.md`, `specs/architecture/ts_26_114.md`
6. 5GC stage 3 / user-plane notes: `specs/architecture/ts_29_244.md`, `specs/architecture/ts_29_500.md`
7. Security note: `specs/security/ts_33_501.md`
8. RAN notes: `specs/ran/ts_38_300.md`, `specs/ran/ts_38_331.md`, `specs/ran/tr_38_843.md`
9. Charging and management notes: `specs/charging_and_management/ts_28_533.md`, `specs/charging_and_management/ts_32_240.md`, `specs/charging_and_management/ts_32_290.md`, `specs/charging_and_management/ts_32_291.md`
10. TMF mapping evidence: `references/3gpp_to_tmf_mapping.csv` and official TM Forum API reference pages
11. TM Forum Open Digital Architecture and Open APIs

### C. Validation Snapshot

| Claim Area | Current Status | Source Basis / Next Action |
|------------|----------------|----------------------------|
| 5GS SBA architecture, AMF / SMF / UPF, NWDAF / ADRF / DCCF concepts | Verified at architecture-note level | `specs/architecture/ts_23_501.md`; perform clause-level validation before implementation |
| PDU Set use for grouped media handling | Verified as a Rel-18 concept; translation-specific packet marking is an implementation assumption | `specs/architecture/ts_23_501.md` and `specs/architecture/ts_23_502.md`; validate exact packet/QoS behavior against official spec package |
| RAN mobility and translation placement | Separate authority proposed. The lab keeps reachable workers. Active relocation remains a later option. | Validate carrier anchor continuity, approved exposure, reachability and worker readiness. Apply the applicable network specifications for network procedure design. |
| IMS activation and consent | Proposed carrier-lab RTP telephone-event binding with carrier SBC, TAS and leg-specific IVR | Qualify handset, SBC and IMS configuration. Carrier policy and legal owners approve eligibility, notice, consent and retention rules. |
| Security / SEPP roaming behavior | Needs validation | `specs/security/ts_33_501.md`; validate exact roaming trust boundary and metadata handling |
| Lawful intercept anchoring | Assumption | Requires legal, security, and lawful-intercept architecture review |
| Charging hierarchy: TS 32.240 / 32.290 / 32.291 | Verified at source-title level; bridge interpretation needs clause-level validation | `specs/charging_and_management/ts_32_240.md`, `specs/charging_and_management/ts_32_290.md`, `specs/charging_and_management/ts_32_291.md` |
| TMF API mapping used in BSS/OSS traceability | Verified at API identity level from official TM Forum API pages; local mapping covers `TMF635`, `TMF622`, and `TMF641` directly, while `TMF677`, `TMF678`, `TMF632`, `TMF644`, `TMF651`, `TMF656`, `TMF621`, and `TMF683` are supported by official TM Forum API pages | `references/3gpp_to_tmf_mapping.csv`; official TM Forum API pages for `TMF635`, `TMF677`, `TMF678`, `TMF622`, `TMF641`, `TMF632`, `TMF644`, `TMF651`, `TMF656`, `TMF621`, `TMF683` |

---

## Document Control

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-02-11 | OpenArchitect | Initial release |
| 2.0 | 2026-02-11 | OpenArchitect | Major revisions: CALEA architecture clarified, GPU costs corrected, non-subscriber consent added, 4G/roaming fallback defined, parallel media paths added, emergency call handling added, graceful degradation added, 3-way conference scoped, revenue model changed to subscription, EBIT with D&A added, availability target updated to 99.99%, glossary expanded |
| 3.0 Final | 2026-02-11 | OpenArchitect | Final fixes: Section 3.6 moved to correct location (after 3.5), Table of Contents updated with 3.6, CAPEX amortization note aligned (finance-owned) |
| 3.1 | 2026-02-12 | OpenArchitect | Factual alignment update: activation path generalized to `*87*` control signaling (not USSD-only), baseline coverage corrected to 4G LTE/5G with eligible roaming, privacy/quality metrics reconciled (no default content retention), CALEA statement reframed as legal working assumption, emergency bypass expanded to 911/988, TOC anchors corrected, references updated with public sources |
| 3.2 | 2026-02-12 | OpenArchitect | Added TM Forum traceability matrix using local mapping plus TM Forum API reference pages, and documented API mapping limitation due to unavailable local API catalog evidence |
| 3.3 | 2026-02-12 | OpenArchitect | Revalidated TM Forum API references and replaced pending API mappings with concrete TMF Open API references (TMF622, TMF632, TMF638, TMF641, TMF644, TMF648, TMF651, TMF656, TMF678, TMF621) |
| 3.4 | 2026-02-12 | OpenArchitect | Removed Mermaid mindmaps and replaced them with professional tables (requirements, phase scope summaries, critical success factors) |
| 3.5 | 2026-02-12 | OpenArchitect | Removed detailed financial projections and replaced with technical cost considerations to reduce false precision and credibility risk |
| 3.1-Enhanced | 2026-04-12 | OpenArchitect | 5G-Advanced technical add-on with PDU Sets, NWDAF, and TMF ODA alignment |
| 4.0 Final | 2026-04-12 | OpenArchitect | Merged full V3 baseline and enhancement into one master blueprint; preserved V3 detail and added Sections 4.6, 5.6, and Appendix C |
| 4.0 review amendment (proposed) | 2026-11-29 | OpenArchitect | Carrier-lab keypad binding, pre-processing consent, original-voice recovery, path latency and mobility authority |
