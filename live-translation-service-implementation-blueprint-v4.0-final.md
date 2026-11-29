# Live Translation Service: Implementation Blueprint (v4.0 Final)

**Document Version:** 4.0 Final  
**Date:** April 12, 2026  
**Classification:** Confidential - Internal Use

**Lineage:** This master blueprint merges the v3.1 baseline document with the v3.1-Enhanced technical add-on. The full v3.1 baseline is preserved, including business, functional, regulatory, roadmap, risk, architecture, and BSS/OSS analysis. The enhanced document is folded into Sections 4 and 5 as additive 5G-Advanced and TMF ODA content.

**Validation posture:** This proposed v4 review amendment builds on `616b9e9`. The carrier-lab design and trial thresholds require qualification. The availability, capacity and quality figures remain rollout objectives. Appendix C identifies the decisions and evidence needed before making service commitments.

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Service Overview](#2-service-overview)
3. [Requirements Analysis](#3-requirements-analysis)
   - 3.1 Functional Requirements
   - 3.2 Non-Functional Requirements, including sustained conversational lag and translation availability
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
| **Network Coverage** | Qualified domestic 4G LTE/5G voice paths. MEC, regional cloud and roaming require current route and policy approval. |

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
| FR-001 | Translate both directions during active calls within the agreed conversational lag and backlog bounds |
| FR-002 | Support 50+ languages with auto-detection (with manual override) |
| FR-003 | Reserve `*87*` on eligible subscriber ingress for in-call activation or deactivation. Preserve ordinary keypad behavior on all other calls and for non-matching events. |
| FR-004 | No-app operation and feature phone compatibility |
| FR-005 | Work for subscriber to non-subscriber calls |
| FR-006 | Provide translation confidence and quality signals (metadata) |
| FR-007 | Optional: SMS/text translation (post-MVP unless required) |
| FR-008 | Language preference overrides (per subscriber, per call) |
| FR-009 | Usage analytics dashboard (aggregated, no content retention by default) |
| FR-010 | Enterprise branding and customization (post-MVP) |
| FR-011 | Apply other-party policy before processing and provide a usable in-call withdrawal control for either participant |
| FR-012 | Route emergency, crisis and other designated exclusions without the translation service from call setup |
| FR-013 | Restore original voice in both directions from the carrier anchor when translation fails |

#### FR-001: Real-Time Bidirectional Voice-to-Voice Translation

| Attribute | Specification |
|-----------|---------------|
| **Description** | Translate both directions of a conversation in real-time during an active call |
| **Latency Budget** | Qualify handset-to-handset onset and sustained conversational lag separately under Section 3.2 |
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

Canonical subscriber entitlement and CRM opt-in are separate prerequisites. Apply other-party policy regardless of subscription status, and include a usable withdrawal control in the initial notice. Section 4.2 binds notice, consent and withdrawal to the call and its current participants.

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
 NFR2[99.99% translation availability objective]
 NFR3[100K+ simultaneous translated calls objective]
 NFR4[Quality benchmark met]
 end
 subgraph Privacy_Security
 NFR5[Zero data retention]
 NFR6[GDPR/CCPA compliance]
 NFR7[CALEA compliance]
 NFR8[Protected hops and approved plaintext endpoints]
 NFR9[Other-party policy and ongoing withdrawal]
 end
 subgraph Quality
 NFR10[Audio MOS >4.0]
 NFR11[Sustained lag and per-direction backlog cap]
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
| **Translation availability** | 99.99% rollout objective | Monthly eligible-demand availability, with technical fallback counted as a miss. Track base voice separately. |
| **Translation capacity** | 100,000+ simultaneous translated calls rollout objective | Qualified peak concurrency by access path, worker placement, and language mix |
| **Translation quality** | Rollout objectives of ≥0.82 COMET and ≥4.2/5 human adequacy for each offered direction | Use the pinned benchmark and release gates in Section 5.4.4 |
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

#### Sustained Conversational Lag

Measure the time from the end of each matched source speech unit at the speaking handset to completion of its intelligible translated meaning at the listening handset. The endpoint corpus includes multi-turn dialogue with long turns, both talkers speaking at once, and interruption followed by a changed or corrected meaning. Score both directions across complete conversations. In parallel with first-unit onset, report completion lag p95, late, missing and reordered units, unintended playback after a stop, and time spent on original voice after a technical fallback. Annotate overlap and interruptions in the agreed corpus and confirm whether meaning arrives in time to answer the next turn. A wrong, missing or stale unit is a miss and ranks as unbounded lag. Use a proposed lab completion-lag p95 of ≤3.5 s for each qualified path and direction, in a separate cohort from short-phrase onset.

For runtime control, use bounded speech units with anchor ingress timestamps and sequence IDs on each direction. The gateway emits completion, queue depth in units, and oldest outstanding unit age using timing metadata. The anchor tracks each accepted unit from its source-unit end marker to last translated frame released at egress, including queued synthesis. An illustrative lab cap is 3 s of outstanding age per direction. Apply the separate Section 4.5 first-output deadline as an earlier guard where applicable. Bound segmentation so a missing end marker cannot bypass either guard. Map all age comparisons to the anchor's monotonic clock. Check age before playout and reject output with expired age or a superseded sequence. During a correction or interruption, track whether the audible result carries the updated meaning before the other party's next relevant response. Ordinary overlap is handled by the two independent directional streams. It cannot extend the age cap. When a cap is crossed or accepted speech cannot be delivered in order within it, the anchor clears both streams and restores original voice. Media Engineering owns the caps and fallback; OSS observes backlog and restricts new admissions on failing paths.


#### Translation Availability and Capacity

**Service objectives.** Retain 99.99% monthly translation availability and 100,000+ simultaneous translated calls as rollout objectives. Original voice continuity and translation availability have distinct outcomes. The carrier voice owner measures base-call continuity and restoration under its own voice service definition. OSS reports translation availability for the offered service cohort using the following demand-based measure.

| Item | Measurement rule |
|------|------------------|
| Eligible demand | Count one attempt per distinct user activation request in an offered cohort on a qualified call from an entitled and opted-in subscriber. Require satisfaction of the other-party policy when it can be evaluated. Exclude definite policy denial, refusal, voluntary cancellation before activation, duplicates and designated exclusions. Keep a separate count of attempts whose eligibility cannot be completed because of a platform fault. Count these as technical misses when known checks otherwise qualify the request. Unavailable approved capacity or route health leaves eligible demand in the denominator. |
| Successful translation | Count attempts that activate both authorized directions by the carrier-set activation deadline for the offered cohort and continue translation until call end, voluntary stop or a participant or policy change that independently ends eligibility. A technical rejection, start failure, loss of either active direction or technical fallback to original voice is a miss, even when the base call continues. A qualified alternative selected before activation can count as success if it meets the offered service policy and applies its documented targets. Tag the actual path separately. |
| Reporting | Assign attempts to the UTC month of the request. Divide successful attempts by eligible demand after the agreed outcome grace window. Publish the handling of late-arriving events and corrections. Correlate request, grant and terminal events, finalize once per attempt and count unresolved platform outcomes as technical misses when the attempt otherwise qualifies. Publish numerator, denominator, pending/unknown counts, excluded reasons and results by offered path. Report synthetic probes separately. A cohort with no eligible demand has no measured availability result. |
| Capacity | Count connected calls simultaneously carrying a valid two-direction translation grant. Report per access and processing path, language-pair mix, codec and load profile. Exclude original-only, pending and duplicate epochs. Load-test increasing concurrency until latency, quality, continuity or resource headroom misses its limits. The 100,000+ objective is aggregate capacity with a documented path and language mix. Monthly active subscriber totals are adoption measures. |

The MVP uses agreed trial loads and failure drills to validate these measurement rules and operational boundaries. The launch owner sets any trial volume or availability threshold with carrier operations from the measured baseline.

#### Privacy Requirements

| Requirement | Implementation |
|-------------|----------------|
| **Zero retention (default path)** | Audio buffered only in memory and discarded after inference; no persistent content storage |
| **No transcript storage (default path)** | Text translations discarded immediately after synthesis; persistent storage allowed only for lawful intercept orders or explicit QA opt-in corpora |
| **Subscriber opt-in** | Verify subscriber opt-in and entitlement on each activation request |
| **Other-party policy** | Open the speech gate only after the required notice or consent. Offer leg-specific withdrawal throughout translation under Section 4.2. |
| **Audit trail** | Logs contain only metadata (no content) |
| **Approved processing path** | Protect each hop to approved trusted plaintext endpoints. Enforce versioned provider, processor, region and retention approval before media enters any path. |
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
| **Regional Cloud Processing** | Admission and fallback may select only a qualified provider and region under the current protected-route policy. Apply the path-specific timing targets. |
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
| **Other-Party Consent (US)** | Carrier legal and policy owners approve notice, consent and withdrawal semantics. Enforce the current policy before and during the grant. |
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
 TAS["IMS TAS<br/>Per-call policy and state"]
 Policy["Carrier policy<br/>Consent and approved routes"]
 SBC["Carrier SBC media anchor<br/>Original bridge, keypad and selectors"]
 IVR["Carrier IVR / media resource<br/>Leg-specific prompts"]
 GW["LTS gateway<br/>Translation worker routing"]
 Worker["MEC or regional cloud<br/>Streaming ASR, MT and TTS"]
 BSS["BSS entitlement store<br/>CRM subscriber opt-in"]
 OSS["OSS<br/>Operational events and service assurance"]
 A -->|Call signaling| Route
 Route -->|Eligible call binding| TAS
 TAS -->|Submit selectors and consent gate| SBC
 TAS -->|Consent and route policy| Policy
 TAS -->|Read entitlement and opt-in| BSS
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
| Resolve call intent, consent and fresh reactivation | TAS validates the anchor event, reads canonical BSS entitlement and CRM opt-in, and resolves approved call and route policy. | Entitlement stays under BSS authority. TAS owns new grant state. |
| Preserve original voice and enforce the grant | Carrier SBC applies the TAS grant and enforces local withdrawal, expiry, backlog and egress selection. | The base media plane owns active-call recovery. OSS changes new admissions. |
| Route and process translation media | The gateway and each worker receive scoped directional media on an approved protected route. Workers own transient inference and queue metadata. | Provider and model eligibility bind to the grant. |
| Decide translation placement | LTS placement consumes route eligibility, health and optional network analytics. | OSS controls new admissions. The later relocation option requires separate carrier approval and cannot be initiated by an OSS fault action. |

The call-control dependency runs from TAS to carrier media/IVR ports. The media dependency runs from the anchor to the optional gateway port and from the gateway to workers. Exercise those boundaries by removing the gateway and both worker paths, changing consent policy, and rejecting stale results without changing base-call routing. Apply the bulkhead and circuit-breaker patterns to isolate translation resources and stop dispatch to unhealthy workers. The anchor's local grant expiry provides recovery during a control-plane partition.

### 4.2 Call Flow: Translation Activation

**Carrier-lab mechanism.** Use negotiated RTP telephone events for DTMF on the established subscriber A leg. The carrier SBC detects the exact reserved sequence `*87*` on that ingress and reports one activation/deactivation event to the TAS. Validate SDP negotiation, event carriage and interworking with the selected VoLTE/VoNR handsets. Limit code interception to allowlisted, two-party lab calls with both legs qualified for required keypad behavior. Calls to known IVRs, service numbers and excluded destinations and calls without a qualified telephone-event path keep ordinary keypad behavior.

On an eligible A leg, buffer only a possible match, with a proposed 500 ms interdigit gap and a 2 s total cap. Forward unmatched or expired events in their original order with valid timing. De-duplicate retransmitted event packets and consume an exact reserved token only on a complete match. Hold, transfer, replacement of either participant or loss of the authorized media association closes the gate. Interactive destinations that rely on either reserved token are outside the lab allowlist.

**Binding and policy.** The TAS maps the event from its trusted anchor to the connected IMS call, both SIP dialogs and live media associations. It reads canonical BSS entitlement, CRM opt-in and the current carrier policy, then binds the fresh epoch and route to this call. It resolves explicit consent, disclosure sufficient or deny. A unique challenge binds B's response to the notified leg, current epoch and proposed 10 s response window after prompt completion. For explicit consent, B presses `1` to agree or `2` to decline. The notice also explains the ongoing B-leg stop control. Prompt failure, refusal, timeout, unknown policy or a stale response keeps both legs on original voice. Workers receive speech only after notice or consent, trusted-route approval and application of the anchor grant. Record decision metadata only, including policy version, outcome and scoped call/leg correlation.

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
   T->>T: Verify canonical entitlement, opt-in and current route policy
   opt Eligible policy requires notice or explicit consent
     T->>I: Request prompt for bound B leg and challenge
     I->>B: Disclose processing and stop control, request consent if required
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
       T->>S: Authorize scoped media with approved route and bounded lease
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

The TAS records translation as active after the anchor acknowledges the current epoch. A repeated A token while activation is pending cancels that attempt. All prompts and keypad control use the carrier path.

**Ongoing withdrawal.** In the lab, the approved policy and B-leg notice explain that B can enter `*88*` after the notice while the attempt awaits consent, prepares workers or has an active translation grant. The anchor binds the command to the current B ingress and call, using the same bounded prefix matching, event de-duplication, and ordered replay of incomplete or unmatched digits as the A-leg parser. In that window it consumes only a complete `*88*` and the separate `1` or `2` consent response during the explicit challenge. Single digits outside the consent challenge and all unmatched sequences retain normal keypad delivery. Outside the disclosed stop window, the B leg forwards every digit normally. Exclude routes and handsets where the stop command cannot be reliably delivered and announced in a supported language.

A valid B stop, or A's `*87*` stop while active, withdraws the grant for both directions. The anchor latches the withdrawal for the rest of the base call, closes both speech taps, invalidates the epoch and flushes queued synthesized audio before selecting both original paths. The stop is enforced locally before any teardown request. The gateway and workers cancel outstanding requests and discard buffers for that epoch. Late or reordered output and grant updates are discarded at the anchor. The TAS records the scoped reason and policy version from the anchor, and a current withdrawal latch blocks all proposed or pending grants even if the TAS misses the first event. MVP policy requires a new eligible base call and fresh notice or consent after withdrawal or explicit refusal. A cancellation by A before a grant, or a technical fallback, can be followed by a fresh A request within the same base call if the current policy allows it. Policy can restrict or disable a route when these semantics cannot be delivered.


<!-- architecture-diagram: {"role":"sequence","covers":["runtime_coordination"]} -->
```mermaid
sequenceDiagram
 participant A as A handset
 participant B as B handset
 participant S as Carrier SBC anchor
 participant T as IMS TAS
 participant G as LTS gateway
 B->>S: Enter reserved stop on the notified B leg
 S->>S: Latch withdrawal, revoke grant and clear playout queues
 S-->>A: Select original speech from B
 S-->>B: Select original speech from A
 S-->>T: Report withdrawal for the bound call and epoch
 S-->>G: Cancel both directions and discard buffered content
 G-->>S: Possible in-flight result from the old epoch
 S->>S: Discard the old result
 A->>S: Subsequent activation request on same base call
 S-->>A: Original-voice service continues
```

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
flowchart TB
 subgraph Carrier["Carrier trust boundary"]
   Voice["SBC and IVR<br/>Plaintext only inside trusted endpoints"]
   Grant{"Consent and<br/>approved route grant"}
   Audit["Outcome metadata"]
   LI["Separate lawful intercept"]
   Voice --> Grant
   Grant -->|Decision metadata| Audit
   Voice -.->|Authorised carrier intercept| LI
 end
 subgraph Route["Approved provider and region"]
   Gateway["Trusted gateway"]
   Worker["Trusted inference worker<br/>In-memory speech and text"]
   Gateway <-->|Authenticated protected stream| Worker
 end
 Grant <-->|Protected media hops when authorised| Gateway
```

**Protected hops and trusted endpoints.** The carrier SBC terminates the approved media protection to bridge, select and fork media. The carrier IVR/MRF handles prompt media within the carrier trust boundary. The authorised gateway and the selected ASR/MT/TTS workers process the necessary plaintext audio or text inside explicitly trusted environments. Use the carrier's approved voice and access protection on the handset path, authenticated SRTP (or carrier-approved equivalent) on routed RTP hops where required by that path's profile, and mutually authenticated TLS for control and service streams, including approved provider ingress. Qualify each hop's identity, encryption, key handling and any interworking exception before permitting the route. Keep plaintext out of signaling, observability, diagnostic captures and durable storage on the standard service path.

The carrier security and privacy policy publishes a versioned allowlist of provider and processor identities, region, permitted hops, supported languages, protected endpoints and retention terms for each complete route. Include every inference stage and downstream processor. Require in-memory service handling, approved deletion limits for transient buffers, and provider settings that disable audio/text logging, retention and training for standard calls. Keep separate, explicitly authorised lawful-intercept and opt-in quality workflows. Enforce the current route policy before preparation and before opening speech taps. Bind the route and policy version to the lease, and check approval on refresh. Missing, expired or mismatched provider, region, transport or retention approval denies the route. The same default-deny rule applies to regional overflow, cloud fallback and any later relocation. Original voice remains available if no route qualifies. A revoked route stops through the grant controls in Section 4.5.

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
 state "Original voice, stop latched" as WithdrawnVoice
 [*] --> ClassifyCall
 ClassifyCall --> OrdinaryVoice: designated exclusion or unknown
 ClassifyCall --> OriginalVoice: eligible lab call
 OriginalVoice --> PolicyGate: valid A activation token
 PolicyGate --> OriginalVoice: denied, cancelled or timed out
 PolicyGate --> PrepareWorkers: valid policy outcome
 PrepareWorkers --> OriginalVoice: readiness failure or timeout
 PrepareWorkers --> TranslatedVoice: anchor applies bounded grant
 TranslatedVoice --> OriginalVoice: technical fault, expiry or invalid binding
 OrdinaryVoice --> [*]: call ends
 OriginalVoice --> [*]: call ends
 PolicyGate --> [*]: call ends
 PrepareWorkers --> [*]: call ends
 TranslatedVoice --> [*]: call ends
 PolicyGate --> WithdrawnVoice: explicit refusal or B stop after notice
 PrepareWorkers --> WithdrawnVoice: B stop
 TranslatedVoice --> WithdrawnVoice: A or B withdraws
 WithdrawnVoice --> [*]: call ends
```

The anchor keeps both original routes and their base-call resources available. Its bounded grant renews only while the approved route, control path and both directions remain healthy. On local fault, backlog violation, authorized route revocation, withdrawal or expiry, the anchor closes both speech taps, fences the old epoch, flushes queued translated audio and selects original A → B and B → A before teardown. It can do this while the gateway or TAS is unreachable. Late packets and stale control messages cannot reopen an old grant. Use a short carrier notice when available without delaying fallback.

| Condition | MVP behavior |
|-----------|--------------|
| **MEC unavailable before activation** | Keep original voice during preparation. An alternate path, including cloud, requires current provider, region, hop and retention approval. Apply notice and targets for the selected path. |
| **Worker or gateway failure, one direction stalled, or control path lost during translation** | The anchor restores both directions to original voice on local detection or lease expiry. Sustained silence alone is normal. An admitted speech segment with no output by its configured deadline triggers fallback. |
| **Capacity or model recovery** | OSS may open approved paths to new admission. After technical fallback the TAS can use a fresh A request to evaluate current gates and issue a new epoch. Honor any withdrawal or refusal latch. |
| **Anchor or underlying voice network failure** | Use the carrier's base voice resilience procedures. Test those independently of LTS failure isolation. |

Lab acceptance uses a proposed one-second maximum grant lifetime from the last valid refresh and a 250 ms maximum to restore original playout after local detection, withdrawal or grant expiry. Measure with continuous test speech in both directions. Use a proposed two-second first-output deadline for admitted work in the qualified short-phrase corpus and the separate outstanding-age cap in Section 3.2.

**Authority during a call.** OSS and its placement controller observe health and adjust capacity, circuit breakers, and model or route eligibility for new admissions. They may drain a worker by refusing new work while preserving its active grants. The anchor owns local active-call stop, original-voice selection and grant expiry. The TAS owns the request for a fresh epoch after a new A-leg activation attempt. An authorised carrier policy or security revocation is enforced through the TAS and the anchor's grant and expiry controls. OSS monitors those events and has no direct active-call reroute or lease authority.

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

**MVP:** Keep the worker while carrier anchor, bound participants, policy and reachability stay valid. If the worker becomes unavailable, the anchor applies Section 4.5. A fresh eligible A request may select an approved route after the TAS qualifies its current gates. If the underlying call or binding is lost, the carrier owns base-call continuity and the anchor invalidates the grant. Verify stable anchor continuity and prompt binding updates on the selected topology and devices.

**Later option:** A separately authorized carrier program can qualify live relocation. The LTS controller may prepare an approved destination without speech and propose a fresh epoch at a bounded speech boundary. Qualify current policy, provider, region, protected hops and retention again. Keep the healthy worker if preparation fails. When neither path qualifies, the anchor restores original voice. Default to fresh worker context. Content-bearing state transfer needs separate approval. The MVP and OSS fault controls leave live relocation out of scope.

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
| Data handling | Apply the trusted endpoint, hop protection, provider, region and default-deny retention rules in Section 4.4 to all paths, including roaming and regional cloud |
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
 Service[IMS TAS and LTS telemetry]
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
 EntStore[Canonical Service Entitlement Store]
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
 SA[Service Assurance]
 end
 subgraph Configuration["Configuration Management"]
 CMDB[Configuration DB]
 ChangeMgmt[Change Management]
 end
 end
 
 Service -->|Read subscriber opt-in| CRM
 Service -->|Grant usage events| BRM
 CRM --> Rating
 CRM --> Invoicing
 OMS --> Provisioning
 Provisioning -->|Versioned entitlement writes| EntStore
 Provisioning -->|Register and reconcile charging| BRM
 Service -->|Read entitlement per activation| EntStore
 Service --> NMS
 Service --> Resource
 Service --> ServiceInst
 Service --> FM
 Service --> PM
 Service --> TM
 Service -->|Grant and fallback outcomes| SA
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
flowchart LR
 Portal["Portal / customer support"]
 CRM["CRM<br/>Profile, preferences and opt-in"]
 Store["BSS Entitlement Store<br/>Effective service entitlement"]
 TAS["IMS TAS"]
 Assurance["Approved assurance metadata"]
 Portal -->|Manage profile and opt-in| CRM
 TAS -->|Read current opt-in| CRM
 TAS -->|Read active status and revision| Store
 TAS -->|Report scoped consent and withdrawal outcomes| Assurance
```

**CRM Requirements:**

| Requirement | Description | Integration Method |
|-------------|-------------|-------------------|
| **Subscriber Profile** | Store customer and plan-eligibility attributes. The BSS Entitlement Store owns effective service entitlement. | REST API |
| **Language Preferences** | Default source/target languages, auto-detect setting | REST API |
| **Privacy Settings** | Opt-in/out flags, consent history | REST API |
| **Consent Management** | GDPR-compliant consent capture and versioning | REST API |
| **Other-party policy outcome** | TAS records scoped disclosure, consent or denial metadata. CRM retains subscriber opt-in independently. | Metadata interface to assurance, subject to carrier policy |
| **Usage History** | Aggregated usage metrics (minutes, languages, quality) | Event streaming |
| **Self-Service Portal** | Enable/disable service, view usage, manage preferences | Web UI integration |

#### 5.3.2 Billing & Revenue Management

```mermaid
flowchart LR
 Provision["Provisioning"]
 Store["Canonical entitlement and billing event"]
 Charging["Charging registration<br/>Stable operation key"]
 Billing["Recurring billing<br/>Activation effective time"]
 TAS["IMS TAS"]
 Usage["Per-call usage<br/>Deduplicated by epoch"]
 Ops["Billing Operations<br/>Reconciliation"]
 Provision -->|Stage and commit| Store
 Provision <-->|Register and query outcome| Charging
 Store -->|Committed activation event| Billing
 TAS -->|Read entitlement per request| Store
 TAS -->|Anchor-confirmed start and stop| Usage
 Usage -->|Allowances and reporting| Billing
 Store --> Ops
 Charging --> Ops
 Billing --> Ops
```

**Billing Requirements (Subscription Model):**

| Requirement | Description | Integration Method |
|-------------|-------------|-------------------|
| **Subscription Rating** | Rate subscription tiers monthly from the committed effective time. | Approved carrier charging interface |
| **Usage Event Capture** | Record anchor-confirmed start and stop by call and epoch. Reconcile retries and incomplete pairs. | Durable event delivery, with receiver deduplication |
| **Plan Logic** | Support subscription tiers (Free, Basic, Premium, Enterprise) | Rating engine config |
| **Tier Management** | Free tier, Basic ($9.99/month), Premium ($19.99/month) | Product catalog |
| **Invoice Line Items** | Monthly recurring charge from the committed paid activation effective time. | Idempotent billing activation event and reconciliation |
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
 participant P as Portal and order management
 participant C as CRM
 participant V as Provisioning
 participant E as Service Entitlement Store
 participant B as Charging and Billing Ops
 P->>C: Verify profile eligibility and subscriber opt-in
 P->>V: Fulfil subscription revision
 V->>E: Stage pending entitlement
 V->>V: Verify service setup and record operation key
 V->>B: Ensure charging registration with stable key
 alt Durable registration receipt for current revision
   B-->>V: Confirm prepared registration
   V->>E: Commit active entitlement and billing event atomically
   E-->>V: Return effective time and committed revision
   E-->>B: Publish activation event for recurring billing
   V-->>P: Confirm paid entitlement activation
 else Registration missing, failed or outcome unknown
   V->>B: Query by key and reconcile partial or unknown outcome
   V-->>P: Report pending or confirmed failure
 end
```

**Entitlement and billing authority.** The durable BSS Service Entitlement Store owns the versioned subscriber entitlement. Provisioning is the controlled writer, acting on the order, with one ordered transition for each subscription revision. CRM owns subscriber opt-in, preferences and profile data. The TAS reads the canonical entitlement and current opt-in at every activation and checks the current call's consent separately. The store exposes plan, status, revision and effective time by subscription. Missing, stale or unresolved entitlement keeps original voice. Service activation reads use the canonical store or an authority-validated view with equivalent current revision guarantees. CRM, order status and charging registration can expose status to users without authorizing calls.

**Paid activation point.** Provisioning stages the entitlement as pending and requests charging registration with a stable operation key. First confirm service setup and a durable charging registration receipt for the same subscription revision. Then atomically commit the BSS entitlement as active, its effective time, and a durable billing activation event to publish. That committed effective time starts recurring subscription billing. Registration holds prepared charging state until charging consumes the activation event idempotently. An order may complete only after the active entitlement is confirmed. A handset's per-call translation grant is a separate event. Publish usage start when the anchor acknowledges the live grant. Stop usage at grant end, original-voice restore or call release, whichever first ends translation. Use the bound call and epoch plus event kind to deduplicate start and stop. Rate the monthly paid plan as specified and use per-call usage for allowance and reporting.

**Registration, retry and recovery.** Provisioning persists the operation key, requested revision and payload fingerprint before dispatch. The key binds subscription, order, operation and desired revision. Charging returns the same recorded outcome for a replay with the same payload and rejects a conflicting payload under that key. After timeout, query charging by that key before retrying and use the same key for every replay of the same operation. Stop automatic retries after the agreed bounded reconciliation window and route the unresolved case to Billing Operations. Keep pending entitlement unavailable until the outcome is confirmed. Use version checks to fence stale results and concurrent order changes. Do not treat an unknown acknowledgement as a decline. Re-read an uncertain entitlement commit and its durable activation event before compensating or retrying.

Billing Operations owns reconciliation of unmatched registration, entitlement and invoice records, with Provisioning executing entitlement repair. If registration succeeded and service setup or commit definitively failed, reconcile and cancel the unused registration or staged entitlement with its own linked idempotent action. If activation committed and billing delivery is missing, replay the durable activation event with the same ID and effective time. Reconcile usage received before activation against this record before counting it. Keep unresolved cases pending or restricted until accountable operators resolve them, with no duplicate entitlement or charge. Trace registration, activation, compensation and reconciliation through their receipts without call content.

**Order Management Requirements:**

| Requirement | Description | Integration Method |
|-------------|-------------|-------------------|
| **Order Creation** | Create subscription orders via portal/CSR | REST API |
| **Eligibility Validation** | Check subscriber eligibility, plan compatibility | REST API to CRM |
| **Consent Capture** | Capture subscriber opt-in for provisioning. Resolve other-party policy per call at the TAS. | REST API to CRM for subscriber opt-in |
| **Inventory Check** | Ensure sufficient capacity for new subscribers | REST API to inventory |
| **Provisioning Workflow** | Confirm setup and charging registration, then commit active entitlement and billing event. Reconcile partial and unknown outcomes. | Ordered subscription revisions and durable receipts |
| **Order Status Tracking** | Publish pending, failed or complete from provisioning evidence. A complete order requires confirmed durable entitlement. | Read model over order outcome |
| **Modification Handling** | Plan changes, upgrades, downgrades | REST API |
| **Termination Handling** | Commit a new inactive entitlement revision and reconcile charging. At in-call checks enforce carrier policy and anchor grant controls. | Versioned entitlement and billing interfaces |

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
flowchart TB
 Anchor["Carrier SBC anchor<br/>Local active-call fallback"]
 TAS["IMS TAS<br/>Fresh activation request and epoch"]
 Worker["Gateway and workers<br/>Health and backlog"]
 OSS["OSS<br/>Correlate, page and investigate"]
 Admit["Admission controls<br/>New grants only"]
 Anchor -->|Grant and fallback outcomes| OSS
 Worker -->|Path telemetry| OSS
 OSS -->|Pause, drain or limit new work| Admit
 TAS -->|Consult for new requests| Admit
 TAS -->|New qualified grant| Anchor
```

**Fault Management Requirements:**

| Fault or signal | OSS response | Active-call owner and behavior |
|-----------------|--------------|--------------------------------|
| **Service, GPU or MEC failure** | Page on technical misses. Quarantine the unhealthy path for new admissions and restore standby capacity under the approved route policy. | Carrier anchor revokes locally on detected failure or lease expiry and restores both original directions. |
| **Congestion, latency or sustained backlog** | Inspect the affected path and direction. Limit new admissions if the path cannot meet its approved operating envelope. | Anchor enforces the current grant's admitted-work and oldest-outstanding-age caps. |
| **Low ASR confidence or drift** | Open a language-pair investigation under Section 5.4.4. | Keep healthy grants on the approved version. |
| **Site recovery or approved alternate** | Restore new admissions on qualified paths after the recorded health and policy checks. | TAS accepts a fresh A request through the gates in Section 4.2. Base calls remain on original voice until a new grant is applied. |
| **Original voice fallback fails** | Page the carrier voice owner independently of translation health. | Carrier voice incident procedures apply. |

Changes to OSS admission settings never replace an active grant. The carrier security and policy revocation path remains governed as described in Section 4.5.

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
 PO1[Capacity for new admissions]
 PO2[Qualified new-route selection]
 PO3[Investigate model drift]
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
| **Translated speech onset** | Report against the original 500/1,000 ms service objectives and the 750/1,250 ms lab targets | Instrumented handset probes every 15 minutes per qualified path and direction. Use the Section 3.2 endpoint definition and a rolling 24 h p95 with ≥60 probes per path/direction. Show late, wrong and missing results and the sample count. | 90 days, timing and outcome metadata |
| **Access and stage timings** | Diagnose latency against the illustrative Section 3.2 allocations | Correlate anchor and worker timestamps per direction and unit. Publish stage distributions separately with path, codec, pair and load tags. | 90 days, metadata only |
| **Activation** | Two separate p95 ≤3 s spans in Section 3.2 | Measure accepted-code-to-prompt and successful-policy-gate-to-media-selection. Count refused, timed out, denied and preparation failures separately. | 90 days, metadata only |
| **Base voice continuity and fallback** | Measure original-voice restoration independently of translation service availability | Record grant drop, restore interval and cause. Use handset evidence for the lab and report technical fallback as a translation miss. | 90 days, metadata only |
| **Realtime quality proxy** | Confidence and repeat-turn trends trigger investigation by direction under Section 5.4.4 | Per-call metadata | 90 days |
| **Translation quality benchmark** | ≥0.82 COMET and ≥4.2/5 human adequacy for each offered direction on a pinned approved corpus | At candidate promotion and periodic reassessment | Approved corpus and evidence retention |
| **Simultaneous translated calls** | 100,000+ aggregate rollout objective at a documented mix | Count unique active two-direction grants by access path, location and language mix. Report peak and trial load separately. | 365 days, metadata only |
| **GPU utilization** | <80% average | Every 5 seconds | 90 days |
| **Error rate** | <0.1% | Every call | 90 days |
| **Translation availability** | 99.99% monthly rollout objective over eligible demand | Correlate attempts, grant and terminal events under Section 3.2. Report fallback and unknown outcomes, with probes separate. | 90 days, metadata only |
| **Sustained lag and backlog** | Proposed p95 ≤3.5 s completion lag and 3 s anchor age cap in lab | Use complete dialogue probes with overlap and interruption. Record per-direction outstanding age, queue depth, late/missing units and technical fallback events. | 90 days, metadata only |

Alert separately on first-unit onset, sustained dialogue lag and backlog by path and direction. Report insufficient probes, technical fallback and translation availability using Sections 3.2 and 4.5. Page the carrier voice owner on failed original-voice fallback. Anchor and worker timings support diagnosis. Production telemetry carries timing, IDs and outcomes under the metadata policy.

#### 5.4.4 Service Assurance

```mermaid
flowchart LR
 Live["Service telemetry and feedback<br/>Metadata only"]
 OSS["OSS / Model Quality Engineering<br/>Investigate by language direction"]
 Corpus["Approved synthetic, licensed<br/>or opt-in evaluation corpus"]
 Assess["Pinned baseline and candidate<br/>COMET and human adequacy"]
 Release["Carrier release approval"]
 New["Canary or prior qualified version<br/>New admissions"]
 Live -->|Trigger investigation| OSS
 Corpus --> Assess
 OSS -->|Scope evaluation| Assess
 Assess -->|Per-direction evidence| Release
 Release --> New
 New -->|Version and outcome telemetry| OSS
```

**Service Assurance Requirements:**

| Assurance Function | Description | Frequency |
|--------------------|-------------|-----------|
| **Synthetic Call Testing** | Probe qualified path and direction cohorts independently. Exercise complete dialogue and failover cases separately. | Every 15 minutes for onset cohorts; dialogue and fault trials per release plan |
| **Quality Monitoring** | Investigate confidence and repeat-turn trends. Evaluate per-direction COMET and blinded human adequacy on approved pinned corpora. | Signals continuously, evaluation on the release schedule |
| **SLA Monitoring** | Report eligible-demand translation availability, original-voice continuity and simultaneous translated capacity independently. Track onset and sustained lag by path and direction. | Real-time telemetry, rolling probe windows and monthly availability |
| **Customer Feedback** | In-call rating, post-call surveys | Per call (optional) |
| **Model Quality Tracking** | Model Quality Engineering investigates trends and drift. Candidate promotion and rollback follow the release gate below. | Daily trend review and before model changes |
| **Compliance Auditing** | Privacy, regulatory compliance checks | Monthly |

**Model quality and release control.** ASR confidence, repeat-turn rate, feedback and drift signals open an investigation. They are proxy signals and can reflect codec, noise, routing or input changes. Model Quality Engineering investigates by language pair and direction using synthetic, licensed, or explicitly opted-in data approved for that purpose. Standard call traffic contributes metadata only. No confidence threshold initiates retraining, switches an active model, or authorizes new data collection.

Before promotion, record the immutable candidate ASR/MT/TTS and calibration versions, COMET evaluator checkpoint and configuration, corpus manifest and split, language directions, normalization and adjudication method, and the previous approved baseline. Keep the evaluation corpus separate from training data. Report COMET and blinded human adequacy for each offered direction and agreed test cohorts, including sampling and uncertainty. Preserve the objectives of COMET ≥0.82 and human adequacy ≥4.2/5 for each offered direction on the agreed benchmark. Require the candidate to meet the approved quality and non-regression gates, including applicable latency, backlog and original-voice recovery checks. Keep insufficiently covered directions on a qualified version or closed to new admission.

Model Quality Engineering owns the evaluation evidence. The carrier release authority approves the exact route and model versions for a canary of new admissions and records rollback triggers and the previous qualified version. OSS monitors and may pause new admissions or route them to the approved rollback version under that change record. Healthy active grants stay pinned to their approved version. If a release loses route, policy or security approval, the authorised control path revokes affected grants through the anchor and restores original voice. Investigate the rollback and require new evidence for another promotion.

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
 CH3[Approved new-admission rollout]
 end
 subgraph Tracking["Version Control"]
 VC1[Git for Code]
 VC2[Pinned route and model registry]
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
| **AI Models** | Pin full model, route, evaluator and corpus versions in the registry | Carrier release authority reviews the per-direction evidence and change record | Qualified prior version for new admissions. Use the authorized anchor revocation path when required. |
| **Service Config** | Version and approve policy for new admissions | Change manager and relevant policy owner | Revert admission settings. The anchor retains active fallback authority. |
| **Network Config** | Network device versioning | Network engineering | Manual |
| **Pricing Config** | Product catalog versioning | Product owner | Manual |

### 5.5 BSS/OSS Integration Architecture

```mermaid
sequenceDiagram
 participant S as Carrier SBC anchor
 participant T as IMS TAS
 participant E as BSS Entitlement Store
 participant C as CRM opt-in
 participant B as Charging
 participant O as OSS
 S->>T: Report fresh A-leg request
 T->>E: Read current durable entitlement
 T->>C: Read current opt-in
 alt Active entitlement and current per-call gates satisfied
   T->>S: Issue scoped grant for a fresh epoch
   S-->>T: Confirm live grant
   T-->>B: Send idempotent usage start for call and epoch
   S-->>O: Report grant and health telemetry
   opt Active fault or stop
     S->>S: Close gates and select both original paths
     S-->>T: Report grant ended
     T-->>B: Send idempotent usage stop for call and epoch
     S-->>O: Report fallback outcome
   end
 else Entitlement or another gate unresolved
   T-->>S: Continue original voice
 end
```


### 5.6 TMF ODA and Autonomous Operations Enhancements

This subsection preserves the detailed V3 BSS/OSS design and adds the V4 TMF ODA and autonomous operations alignment.

#### 5.6.1 Converged Charging

Section 5.3.3 defines the durable provisioning and charging boundary. Subscription entitlement takes effect at BSS activation commit after charging registration. Carry the committed activation event and the per-call usage events under separate keys. Validate the operator's charging interfaces and any quota reservation before rollout.

| Blueprint Tier | Charging / BSS Interpretation | TMF API |
|----------------|-----------------------|---------|
| Free (100 min) | Usage capture and consumption visibility; quota/reservation behavior requires charging design validation | TMF635 Product Usage Management; TMF677 Usage Consumption where consumption reporting is required |
| Basic / Premium | Recurring charges use the committed entitlement effective time. Usage events support allowances and reporting. | TMF635 Usage Management; TMF678 Customer Bill |
| Enterprise | Product order and service order handling for enterprise bundles, terms, and activation | TMF622 Product Ordering; TMF641 Service Ordering |

#### 5.6.2 Autonomous Management

| Capability | Behavior |
|------------|----------|
| Capacity and load | Adjust capacity or drain workers for new admissions. Preserve active grants and voice resources. |
| Energy efficiency | Use load forecasts to idle capacity after active grants end. |
| Network advisories | Guide qualified new admissions and placement within approved policy. Carrier routing and radio mobility retain their authority. |
| Model health | Send confidence and drift signals to Model Quality Engineering. Promote or roll back through the governed release process in Section 5.4.4. |

#### 5.6.3 TMF ODA Integration

| Domain | Integration Intent |
|--------|--------------------|
| TMF Product | Subscription offers and tiering. Durable service entitlement is read from the BSS Service Entitlement Store. |
| TMF Customer | Customer profile, consent, and identity management |
| TMF Service | Translation service activation and assurance |
| TMF Resource | GPU, MEC, and network resource tracking |
| TMF Billing | Usage management, customer bill retrieval, invoicing, and usage reporting |

#### 5.6.4 Service Assurance

| Assurance Function | Description | Frequency |
|--------------------|-------------|-----------|
| Synthetic call testing | Instrumented handset probes for qualified path/direction cohorts. Run broader language qualification separately. | Every 15 minutes for endpoint cohorts per Section 5.4.3 |
| Quality monitoring | Operational metadata signals and per-direction approved evaluation | Real-time signals and release-gated evaluation |
| SLA monitoring | Track path/direction onset and sustained lag, eligible-demand translation availability, and original-voice restoration independently | Rolling windows and real-time fault signals |
| Customer feedback | Optional in-call rating and post-call surveys | Per call |
| Model quality tracking | Investigate drift by language direction and qualify candidates through the release process | Daily trends and prior to promotion |
| Compliance auditing | Privacy and regulatory audits | Monthly |

#### 5.6.5 BSS/OSS Integration Flow

```mermaid
sequenceDiagram
 participant P as Provisioning
 participant E as BSS Entitlement Store
 participant B as Charging
 participant O as Billing Operations
 O->>P: Inspect operation and receipt by stable key
 O->>B: Query durable registration and invoice outcome
 O->>E: Read entitlement revision and activation event
 alt Active commit confirmed, billing event missing
   O->>E: Request replay of original activation event
   E-->>B: Deliver same event ID and effective time
 else Failure confirmed with unused staged state
   O->>P: Authorize linked compensation
   P->>B: Cancel prepared registration with idempotent key
   P->>E: Resolve staged entitlement with revision check
 else Evidence remains unresolved
   O->>P: Keep pending or restricted and escalate for review
 end
```

---

## 6. Implementation Roadmap

**Roadmap basis.** Milestone months are relative planning assumptions from an approved program start. The dated Gantt below records the illustrative historical planning baseline. It carries no progress or commitment status.

### 6.1 Timeline Overview

```mermaid
gantt
 title Illustrative Historical Planning Baseline
 todayMarker off
 dateFormat YYYY-MM-DD
 axisFormat %Y-%m
 
 section Phase 1: MVP
 Requirements & Design :p1a, 2026-02-01, 2026-03-15
 Core Development :p1b, 2026-03-01, 2026-06-30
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
| **Consent and withdrawal** | Per-call policy and usable stop on either leg | Verify affirmative, refusal, timeout and disclosure-only paths. Verify B receives the stop instruction. Exercise complete and partial `*88*`, duplicates, wrong-leg commands, queued and late output, and a reactivation request after withdrawal. Confirm both original paths resume and the old speech grant remains fenced. |
| **Parallel Media Paths** | Directional translation | Use distinct reference phrases. A hears only the selected rendition of B's content and B hears only the selected rendition of A's content. Check return media with wrong direction, epoch or destination is discarded. |
| **Designated Bypass** | Routing classification at setup | Use carrier-approved test routes for 911/988 and other exclusions. Verify ordinary call setup and original voice end to end, with no LTS detection, prompt, gateway or speech tap. Exercise unknown classification too. |
| **Failure isolation and admission control** | Anchor preserves original voice while OSS controls new admissions | Kill a gateway or direction and drain workers via OSS with active grants. Confirm only the anchor restores original voice within Section 4.5 and only a fresh TAS-authorized request can create another epoch after technical fallback. |
| **Latency and sustained lag** | Qualify both endpoint onset and conversational completion by path and direction | Run at least 100 onset probes per path/direction at trial load plus complete dialogue scripts with overlap, interruptions and late meaning. Force backlog beyond the cap. Verify stale output is dropped, both original paths resume, and monitoring retains the failed samples. |
| **Mobility** | Carrier handover with stable valid translation placement in MVP | Demonstrate supported handovers with LTS unavailable, and with a healthy active grant. Verify binding or path failure restores both original directions and no OSS command reroutes an active call. |
| **Protected routing** | Full route eligibility and hop protection | Reject unknown provider, region, endpoint identity, hop profile and retention combinations, including cloud overflow. Verify zero media to denied routes. Revoke approval for a test route through the authorized carrier control path and verify the anchor closes both speech taps and restores original voice. |
| **Model quality and release** | Reproducible per-direction evaluation and governed rollout | Pin the evaluator, corpus and candidate stack. Verify per-direction scores and approval, block promotion for a failed or uncovered direction, and exercise rollback for new admissions. Confirm a confidence event opens investigation only. |
| **CALEA Architecture** | Proposed lawful intercept at IMS before translation | Legal and carrier teams validate applicability and handling |
| **Entitlement and paid activation** | Durable entitlement and reconciled billing activation | Inject duplicate registration, stale revision, timeout with unknown outcome, confirmed registration with failed setup or commit, and committed activation with dropped billing delivery. Verify original voice while pending, one effective entitlement and one recurring charge after reconciliation, and idempotent usage start/stop. |
| **OSS measurement** | Translation availability, base continuity and capacity reported separately | Validate denominators, technical fallback and unknown outcome accounting, duplicate handling, and simultaneous grants by path and language mix at the agreed trial load. |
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
| **General Availability** | Full commercial launch | Adoption objective of 100,000+ active users. Qualify simultaneous translated-call capacity separately. |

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
- Routing strategy uses currently approved MEC or regional cloud paths and applies each path's operating envelope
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
| **R-001** | Call content exposed on a processing path | Critical | Medium | Protect each hop, enforce default-deny route terms and verify trusted plaintext endpoints, provider region and retention. |
| **R-002** | Onset or sustained lag misses a path objective | High | High | Measure endpoint cohorts, bound backlog and enforce timely original-voice recovery. |
| **R-003** | An offered direction fails its translation quality objective | High | Medium | Use pinned per-direction COMET and human evaluation, investigate drift, and govern promotion and rollback. |
| **R-004** | Cost exceeds approved budget | Medium | Medium | Phased deployment, hybrid edge/cloud, capacity planning, vendor negotiations |
| **R-005** | MEC deployment delays | High | Medium | Phase deployment and qualify alternate routes under the provider, region and retention policy. |
| **R-006** | Regulatory changes (GDPR, CALEA, two-party consent) | Medium | Medium | Legal monitoring, flexible architecture |
| **R-007** | Low adoption (<10K users in Year 1) | Medium | Medium | Beta incentives, marketing, free tier |
| **R-008** | **Competitor launch (T-Mobile, Verizon) - MATERIALIZED** | Medium | **Materialized** | Differentiate with quality, pricing, carrier-native advantage |
| **R-009** | AI vendor lock-in | Low | Medium | Multi-vendor strategy, custom models |
| **R-010** | Speech is processed before policy approval or after withdrawal | High | Medium | Verify both speech gates, usable stop controls, epoch fencing and authorized carrier policy. |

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
| Performance | Qualify onset, sustained lag, availability and simultaneous translated calls using their defined measures. Track original-voice continuity separately. |
| Privacy and Trust | Approved providers, regions and plaintext endpoints, protected hops, auditable consent and withdrawal, and separately approved lawful intercept |
| Network and Infrastructure | broad 4G/5G coverage, MEC where available, regional cloud path, QoS controls |
| BSS/OSS Integration | seamless billing, self-service management, proactive monitoring and incident response |
| Business Model | competitive pricing, clear value proposition, tiered offerings, subscription stability |
| Customer Experience | easy activation, high audio quality, reliable service, emergency/crisis bypass |

### 9.2 Success Metrics

| Metric | Target | Timeline |
|--------|--------|----------|
| **Translated speech onset (p95)** | Service objectives of <500 ms on 5G + MEC and <1,000 ms on 4G + regional cloud. Proposed lab targets are ≤750 ms and ≤1,250 ms respectively. | Month 6 lab characterization with separate service-objective reporting |
| **Translation availability** | 99.99% monthly over eligible demand, counting technical fallback as a miss | Month 12 rollout objective |
| **Simultaneous translated calls** | 100,000+ peak calls at documented access-path and language-pair mix | Scale objective, distinct from active users |
| **Sustained conversational lag** | Proposed p95 ≤3.5 s by path and direction, with separate backlog control | Lab target |
| **Translation Quality** | ≥0.82 COMET and ≥4.2/5 human adequacy per offered direction on a pinned approved benchmark | Month 9 rollout objective |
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
- **Protected processing**: Carrier-approved hops connect trusted plaintext endpoints and enforce provider, region and retention terms.
- **Placement**: Qualify MEC and regional cloud paths independently. Route to cloud only when the complete path has current approval.
- **Streaming inference**: Measure first intelligible output and conversational completion separately. Bound backlog at the anchor.
- **Directional delivery**: A's speech is translated for B and B's speech is translated for A.
- **Participant controls**: Apply pre-processing policy and provide either participant a leg-bound stop. Restore original voice and discard queued translation on withdrawal.
- **Designated bypass**: Classify 911/988 and other excluded calls at setup so original voice follows normal carrier routing.
- **Voice continuity**: The anchor handles active fallback, OSS manages admissions, and TAS authorizes fresh translation. Technical fallback counts against translation availability.
- **Entitlement and billing**: TAS reads the durable entitlement. Paid activation follows confirmed registration and a committed effective time. Billing Operations reconciles unknown or partial outcomes.
- **Model changes**: Use approved per-language-direction evaluation and a governed release and rollback path.
- **Edge footprint is significant**: MEC rollout requires disciplined capacity planning and phased deployment
- **Subscription model preferred**: Predictable revenue aligns with consumer expectations

**Next Steps:**

1. Conduct vendor selection for streaming AI/ML partners (Deepgram, AssemblyAI, Azure)
2. Initiate regulatory review and compliance assessment (CALEA, two-party consent)
3. Partner with Finance on a signed cost model and budget request (TBD)
4. Begin MEC site selection and deployment planning
5. Initiate BSS/OSS integration requirements gathering
6. Design CALEA intercept architecture with legal counsel
7. Qualify the call, media, security, BSS and model-release boundaries with the carrier-lab trials in Section 6.2.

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
| IMS activation, consent and withdrawal | Proposed carrier-lab leg binding and stop control with SBC, TAS and IVR | Qualify handset and keypad behavior, policy notice, consent and response windows, withdrawal latch and epoch fencing. |
| Security / SEPP roaming behavior | Needs validation | `specs/security/ts_33_501.md`; validate exact roaming trust boundary and metadata handling |
| Protected inference routes | Proposed trusted plaintext endpoints and protected, approved hops | Carrier security and privacy owners qualify provider, region, transport, retention and fallback rules. |
| Entitlement and paid activation | Proposed durable authority and idempotent charging workflow | Carrier BSS and Billing Operations validate the registration receipt, activation point, invoice and reconciliation semantics. |
| Translation SLI and model release | Proposed measurement and approval rules | Carrier operations agree the offered cohort, activation deadline and load profile. Model Quality Engineering pins evaluator and corpus and validates per-direction release thresholds. |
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
| 4.0 review amendment round 2 (proposed) | 2026-11-29 | OpenArchitect | Admission authority, processing trust, withdrawal, sustained lag, entitlement, service measures, model governance and roadmap status |
