# EKARA Sentinel — QNX 8.0 Architecture & Integration Plan

> **Document Status:** Phase 0 (Architecture & Integration Boundary Definition — Revised)  
> **Runtime Verification Status:** **Not yet built or executed on QNX 8.0 / QEMU.** QNX support is **not claimed** until an actual QNX C++ build and QEMU runtime test succeed.

---

## 1. Executive Summary

EKARA is an existing voice-first assistance platform for older adults living independently, consisting of a React/TypeScript frontend (`frontend/`), a Node.js/Express MCP and Google Gemini orchestration backend (`server/`), and an Alexa+ MCP add-on package (`addon-package/`).

**EKARA Sentinel** introduces an independent, native **QNX 8.0 C++** real-time safety subsystem under `sentinel/`. Its goal is to execute deterministic safety monitoring in a real-time OS environment (initially **QEMU**), while keeping all cloud AI orchestration, HTTP/MCP handling, and network I/O strictly outside the emergency-critical path.

---

## 2. Preserved Existing Components

Phase 0 makes **zero behavioral or dependency changes** to the existing EKARA application:

| Component | Path | Role | Phase 0 Status |
|---|---|---|---|
| **Frontend UI** | `frontend/` | React 19 + TypeScript + Vite senior-friendly interface (`App.tsx`, `SafetyBanner.tsx`, `StatusCard.tsx`, `AssistantPanel.tsx`, speech hooks, `assistantApi.ts`) | **Preserved** (no changes) |
| **MCP & AI Backend** | `server/` | Node.js + Express + `@modelcontextprotocol/sdk` Streamable HTTP (`/mcp`), `/health`, `/api/assistant` (`gemini.ts`, `orchestrator.ts`) | **Preserved** (no changes) |
| **MCP Tools & Mock Data** | `server/src/tools/`, `server/src/data/` | `get_daily_schedule`, `check_front_door`, `notify_caregiver`, `mockSchedule.ts` | **Preserved** (no changes) |
| **Backend Test Suite** | `server/tests/` | 8 Vitest suites (`assistantEndpoint`, `caregiver`, `frontDoor`, `gemini`, `health`, `mcpProtocol`, `orchestrator`, `schedule`) | **Preserved** (no changes) |
| **Alexa+ Add-on** | `addon-package/` | `addon.json` manifest and deployment docs targeting `/mcp` | **Preserved** (no changes) |

---

## 3. Execution Isolation & Communication Boundary

### 3.1 Execution Domains

EKARA Sentinel enforces a strict separation between two execution domains:

1. **Emergency-Critical Event Processing (`sentinel/qnx/`):**
   - Runs as native QNX 8.0 C++ with static/fixed memory allocation and bounded $O(1)$ per-event processing.
   - Owns sensor/simulator ingestion, the safety state machine, watchdog monitoring, and emergency alert latching.
   - **Never** performs blocking network I/O, HTTP calls, or waits on external processes.
2. **Asynchronous Telemetry Export (`sentinel/gateway/` -> `server/`):**
   - Runs out-of-band at lower priority than the safety core.
   - Reads events/snapshots asynchronously from the fixed-memory export buffer and forwards them to the host-side `server/`.
   - **Network operations, Node.js, Express, MCP, and Google Gemini AI orchestration (`orchestrator.ts` / `gemini.ts`) must never block the safety execution path.**

```text
+-----------------------------------------------------------------------+
|  NON-CRITICAL PATH (Conversational, Cloud AI, Best-Effort HTTP/MCP)   |
|                                                                       |
|  Alexa+ ──HTTPS──► POST /mcp ──┐                                      |
|                                ├──► server/ (Node.js + Express)       |
|  frontend/ ──HTTP──► /api/assistant ──► orchestrator.ts (Gemini)      |
|                                ▲                                      |
|                                │ (Phase 3: Outbound Telemetry Only)   |
|                        sentinel/gateway/                              |
+--------------------------------▲--------------------------------------+
                                 │  Asynchronous, Non-Blocking Export
                                 │  (QEMU virtio-net / TCP / UDP)
+--------------------------------┴--------------------------------------+
|  EMERGENCY-CRITICAL PATH (Native QNX 8.0 C++ Safety Core)             |
|                                                                       |
|  sentinel/simulator/ ──► sentinel/qnx/                                |
|    - Fixed-memory event queue (static allocation, critical reserve)   |
|    - Explicit Safety State Machine (5 states + emergency latch)       |
|    - Watchdog & fault detection (zero cloud/AI/network dependency)    |
+-----------------------------------------------------------------------+
```

### 3.2 Gateway Scope (Initial Implementation)

- **Supported initially (Phase 3):** **Outbound telemetry only** (QNX -> `sentinel/gateway/` -> `server/`).
- **Explicitly deferred:** Remote safety-state modification and inbound commands into QNX (e.g., remote alert reset, remote threshold changes, or remote state injection) are deferred until authenticated, authorized, and safety-gated command contracts are designed and verified.
- **Failure isolation:** If `sentinel/gateway/`, `server/`, or Gemini is offline, stalled, or returning HTTP 502/503/504, `sentinel/qnx/` continues deterministic safety monitoring and local alert latching with zero degradation.

---

## 4. Explicit Safety State Machine

### 4.1 States

| State | Meaning |
|---|---|
| `NORMAL` | Baseline monitoring; no active anomaly, fault, or latched alert. |
| `SUSPECTED` | Potential hazard detected (e.g., soft fall/inactivity threshold); awaiting confirmation or user cancellation within a bounded window. |
| `ALERT_ACTIVE` | Confirmed emergency, direct distress trigger, or critical system fault; emergency alert is latched. |
| `ACKNOWLEDGED` | Alert has been locally acknowledged by a caregiver/operator; hazard/condition is still active or under response. |
| `RECOVERED` | Underlying hazard/fault condition has cleared; awaiting stabilization dwell timer or explicit local reset verification before returning to `NORMAL`. |

### 4.2 Valid Transitions

| From | Trigger / Condition | To | Action / Invariant |
|---|---|---|---|
| `NORMAL` | Soft anomaly detected | `SUSPECTED` | Start confirmation timeout timer. |
| `NORMAL` | Direct critical trigger (e.g., distress button) or fault | `ALERT_ACTIVE` | Set `emergency_latch = true`; emit `CRITICAL` event. |
| `SUSPECTED` | Confirmation trigger OR confirmation timeout expires | `ALERT_ACTIVE` | Fail-safe escalation; set `emergency_latch = true`. |
| `SUSPECTED` | Valid local false-positive cancellation before timeout | `NORMAL` | Cancel confirmation timer; emit `NORMAL` transition. |
| `ALERT_ACTIVE` | Local acknowledgment received | `ACKNOWLEDGED` | Retain `emergency_latch` / response tracking until cleared. |
| `ALERT_ACTIVE` | Underlying condition verified clear (direct local clearance) | `RECOVERED` | Start stabilization dwell timer. |
| `ACKNOWLEDGED` | Underlying condition verified clear | `RECOVERED` | Start stabilization dwell timer. |
| `RECOVERED` | Stabilization dwell timer expires cleanly OR explicit local reset | `NORMAL` | Clear `emergency_latch` only after healthy state verified. |
| `RECOVERED` | New anomaly or fault during dwell window | `ALERT_ACTIVE` | Re-latch emergency immediately. |

### 4.3 Timeout, Fault, Reset, and Invalid Transition Rules

- **Timeout Handling:**
  - `SUSPECTED` confirmation timeout is **fail-safe**: expiry transitions to `ALERT_ACTIVE`, never back to `NORMAL`.
  - `ALERT_ACTIVE` and `ACKNOWLEDGED` **never auto-expire** to `NORMAL` on a timer.
  - `RECOVERED` requires a clean stabilization dwell period (no new triggers) before transitioning to `NORMAL`.
- **Fault Transitions:**
  - Watchdog expiry, sensor-bus timeout, or critical queue invariant fault transitions immediately from any non-alert state to `ALERT_ACTIVE` with a `WATCHDOG_FAULT` / `SYSTEM_FAULT` reason code and sets `emergency_latch = true`.
- **Reset Conditions:**
  - Direct transition from `ALERT_ACTIVE` or `ACKNOWLEDGED` to `NORMAL` is **forbidden**; recovery must pass through `RECOVERED` with verified healthy sensor/watchdog status before `emergency_latch` can be cleared.
- **Invalid Transition Handling:**
  - Any `(current_state, event)` pair not listed in Section 4.2 is a deterministic no-op on the state machine, increments `invalid_transition_count`, and records a diagnostic event without crashing or altering `emergency_latch`.

---

## 5. Fixed-Memory Event Queue

The QNX safety core uses a statically allocated, fixed-capacity event queue with zero dynamic heap allocation (`malloc`/`new`) on the critical path:

- **Fixed Capacity & Memory Allocation:** Pre-allocated `std::array` / ring buffer of fixed size `TOTAL_CAPACITY` initialized at process startup.
- **Reserved Critical-Event Capacity:** `CRITICAL_RESERVE` slots are exclusively reserved for `CRITICAL` priority events. Non-critical (`HIGH`, `MEDIUM`, `LOW`) events may only occupy `TOTAL_CAPACITY - CRITICAL_RESERVE` slots so routine telemetry can never starve emergency events.
- **Non-Blocking Enqueue Semantics:** `try_enqueue()` executes in bounded $O(1)$ time and returns an explicit result (`ENQUEUED`, `DROPPED_NON_CRITICAL`, `LATCHED_CRITICAL_OVERFLOW`). It never blocks, sleeps, or waits on gateway/network I/O.
- **Queue-Full Behavior & No Silent Loss:**
  - *Non-critical region full:* Drop the incoming non-critical event (or evict oldest `LOW` telemetry if configured), increment `non_critical_overflow_count`, and preserve all `CRITICAL` slots.
  - *Critical reserve full:* **Never silently discard.** Set `emergency_latch = true` directly in static safety state, increment `critical_overflow_count`, and retain an active critical-overflow bitmask so the emergency state and overflow condition are guaranteed to surface.
- **Overflow Counters:** Monotonic `non_critical_overflow_count` and `critical_overflow_count` are included in periodic status snapshots.
- **Emergency Alert Latching:** `emergency_latch` is stored independently of the queue in static state memory and remains asserted across queue pressure or gateway disconnects until `RECOVERED -> NORMAL` reset conditions are met.

---

## 6. Versioned Event Schema & Gateway Delivery

### 6.1 Event Contract (`schema_version = "1.0"`)

Every event emitted by `sentinel/qnx/` conforms to a fixed-field, versioned contract:

| Field | Type | Description |
|---|---|---|
| `event_id` | `uint64_t` / string | Monotonically increasing per-source event identifier. |
| `schema_version` | `string` (e.g. `"1.0"`) | Explicit contract version for forward/backward compatibility. |
| `event_type` | `enum` | `STATE_TRANSITION`, `FALL_SUSPECTED`, `EMERGENCY_BUTTON`, `WATCHDOG_FAULT`, `OVERFLOW_NOTICE`, `HEARTBEAT`. |
| `timestamp` | `uint64_t` | Monotonic QNX clock timestamp (ns/ms since boot); gateway may attach wall-clock ISO-8601 `received_at`. |
| `priority` | `enum` | `CRITICAL`, `HIGH`, `MEDIUM`, `LOW`. |
| `source_id` | `string` / `uint32_t` | Originating sensor, simulator channel, or subsystem identifier. |

### 6.2 Duplicate Detection & Gateway Acknowledgment

- **Duplicate Detection:** `sentinel/gateway/` and downstream `server/` consumers deduplicate events by `(source_id, event_id)` using a bounded sliding window so transport retries or reconnect replays are idempotent.
- **Gateway Acknowledgment Behavior:**
  - `sentinel/gateway/` sends explicit per-`event_id` (or high-watermark sequence) acknowledgments to the **outbound export buffer only** to advance the read cursor.
  - Missing or delayed acknowledgments trigger bounded retry/backoff inside the export layer and **never** block `sentinel/qnx/` or alter the safety state machine.

---

## 7. Sentinel Directory Layout

| Directory | Purpose |
|---|---|
| `sentinel/qnx/src/` | Native QNX 8.0 C++ safety state machine, fixed-memory queue, and watchdog. |
| `sentinel/qnx/include/` | Public C++ headers, versioned event contract structs, and state/queue interfaces. |
| `sentinel/qnx/tests/` | Native C++ unit, state-machine, and queue-overflow verification tests. |
| `sentinel/simulator/` | Deterministic sensor/fault/event generator for QEMU testing without physical hardware. |
| `sentinel/gateway/` | Outbound-only, non-blocking bridge forwarding QNX telemetry/alerts to `server/`. |
| `sentinel/benchmarks/` | Timing, latency, and jitter harnesses (populated only with real measured runs). |
| `sentinel/docs/` | QNX build, QEMU image, and runbook documentation. |

---

## 8. Phased Integration Plan

| Phase | Scope | Exit Criteria |
|---|---|---|
| **Phase 0 (Current)** | Repository inspection, `sentinel/` scaffolding, architecture & boundary revision. | Existing codebase untouched; revised architecture approved. |
| **Phase 1: QNX Core** | Implement native C++ safety state machine, fixed-memory queue with critical reserve, and tests in `sentinel/qnx/`. | Compiles cleanly with QNX 8.0 `qcc` and passes `sentinel/qnx/tests/` in QEMU. |
| **Phase 2: Simulator** | Implement deterministic scenario injector in `sentinel/simulator/`. | Reproducible scenario playback drives all 5 states and overflow/fault paths in QEMU. |
| **Phase 3: Outbound Gateway** | Implement outbound-only `sentinel/gateway/` forwarding events to `server/` with deduplication & ack. | End-to-end alert delivery verified while proving `sentinel/qnx/` is unaffected if `server/` is down. |
| **Phase 4: Benchmarks** | Run timing/jitter harnesses in `sentinel/benchmarks/` under QEMU. | Real measured outputs recorded with explicit QEMU caveats. |

---

## 9. Measurement Tiers & Claims Policy

To prevent overstated real-time claims, all verification and benchmark reporting must distinguish four distinct tiers:

1. **Functional Correctness:** State transitions, invalid-transition handling, queue reserve/overflow latching, deduplication, and schema compliance verified by deterministic tests.
2. **Bounded Application Processing:** $O(1)$ enqueue/transition complexity, zero dynamic heap allocation on the critical path, and non-blocking isolation verified by code inspection and execution counts.
3. **QEMU-Observed Timing:** Latency and jitter measured under QNX 8.0 on QEMU. Useful for regression tracking and relative overhead, but subject to host-OS scheduling and virtualization noise.
4. **Actual Hard-Real-Time Guarantees:** Deterministic worst-case execution time (WCET), interrupt latency, and scheduling guarantees on certified bare-metal target hardware.

> **Policy:** **Do not claim hard-real-time guarantees based solely on QEMU measurements.**

---

## 10. Implementation Risks & Mitigations

1. **QNX SDP 8.0 & QEMU Toolchain Availability:** Cross-compilation (`qcc`) and QEMU image boot on Windows require verified QNX SDP 8.0 setup before Phase 1. *Mitigation:* Validate a minimal QNX C++ binary in QEMU first.
2. **QEMU Virtualization Timing vs. Real Hardware:** Host-OS scheduling distorts timing. *Mitigation:* Label all Phase 4 timings as QEMU-observed and never claim bare-metal hard-real-time guarantees from QEMU.
3. **QNX API Accuracy:** Inventing QNX APIs without compiling against QNX 8.0 headers risks rework. *Mitigation:* Keep core logic in portable C++17/20, isolate QNX OS calls behind thin adapters, and compile-check against installed SDP 8.0 headers.
4. **Gateway Backpressure:** Synchronous export could stall safety threads if Node.js/Gemini hangs. *Mitigation:* Enforce fixed-memory non-blocking enqueue, outbound-only gateway scope, and isolated export threads.
5. **Schema Drift:** Mismatch between C++ event structs and `server/` Zod schemas. *Mitigation:* Enforce `schema_version` (`1.0`) and validate at the `sentinel/gateway/` boundary.
