# EKARA Sentinel — QNX 8.0 Architecture & Integration Plan

> **Document Status:** Phase 0 (Architecture & Integration Boundary Definition)  
> **Runtime Verification Status:** **Not yet built or executed on QNX 8.0 / QEMU.** QNX support is **not claimed** until an actual QNX C++ build and QEMU runtime test succeed.

---

## 1. Executive Summary

EKARA is an existing voice-first assistance platform for older adults living independently, consisting of a React/TypeScript frontend (`frontend/`), a Node.js/Express MCP and Google Gemini orchestration backend (`server/`), and an Alexa+ MCP add-on package (`addon-package/`).

**EKARA Sentinel** introduces an independent, native **QNX 8.0 C++** real-time safety subsystem under `sentinel/`. Its goal is to handle deterministic safety monitoring (such as distress button latches, inactivity watchdogs, and simulated fall/door-hazard state transitions) in a real-time OS environment (initially **QEMU**), while keeping all cloud AI orchestration and conversational MCP workflows strictly outside the emergency-critical path.

---

## 2. Preserved Existing Components

Phase 0 makes **zero behavioral or dependency changes** to the existing EKARA application. The following components are preserved intact:

| Component | Path | Role | Phase 0 Status |
|---|---|---|---|
| **Frontend UI** | `frontend/` | React 19 + TypeScript + Vite senior-friendly interface (`App.tsx`, `SafetyBanner.tsx`, `StatusCard.tsx`, `AssistantPanel.tsx`, speech hooks, `assistantApi.ts`) | **Preserved** (no changes) |
| **MCP & AI Backend** | `server/` | Node.js + Express + `@modelcontextprotocol/sdk` Streamable HTTP (`/mcp`), `/health`, `/api/assistant` (`gemini.ts`, `orchestrator.ts`) | **Preserved** (no changes) |
| **MCP Tools & Mock Data** | `server/src/tools/`, `server/src/data/` | `get_daily_schedule`, `check_front_door`, `notify_caregiver`, `mockSchedule.ts` | **Preserved** (no changes) |
| **Backend Test Suite** | `server/tests/` | 8 Vitest suites (`assistantEndpoint`, `caregiver`, `frontDoor`, `gemini`, `health`, `mcpProtocol`, `orchestrator`, `schedule`) | **Preserved** (no changes) |
| **Alexa+ Add-on** | `addon-package/` | `addon.json` manifest and deployment docs targeting `/mcp` | **Preserved** (no changes) |

---

## 3. System Architecture & Communication Boundary

### 3.1 High-Level Topology

```text
+-----------------------------------------------------------------------+
|  NON-CRITICAL PATH (Conversational, Cloud AI, Best-Effort HTTP/MCP)   |
|                                                                       |
|  Alexa+ ──HTTPS──► POST /mcp ──┐                                      |
|                                ├──► server/ (Node.js + Express)       |
|  frontend/ ──HTTP──► /api/assistant ──► orchestrator.ts (Gemini)      |
|                           │                                           |
|                           ▼ (Future Phase: Optional Read/Notify)      |
|                   sentinel/gateway/ (Host-side Bridge)                |
+---------------------------▲-------------------------------------------+
                            │  Bounded, Non-Blocking Telemetry/Events
                            │  (e.g., QEMU virtio-net / TCP / UDP)
+---------------------------┴-------------------------------------------+
|  EMERGENCY-CRITICAL PATH (Native QNX 8.0 Real-Time Subsystem)         |
|                                                                       |
|  sentinel/simulator/ ──► sentinel/qnx/ (Native C++ Safety Core)       |
|                          - Deterministic state machine                |
|                          - Watchdog & deadline monitoring             |
|                          - Local alert latch (no cloud dependency)    |
+-----------------------------------------------------------------------+
```

### 3.2 Communication Boundary Rules

1. **AI Orchestration Outside the Emergency-Critical Path:**
   - `server/src/services/orchestrator.ts` and `server/src/services/gemini.ts` invoke external cloud APIs (`@google/genai`) with non-deterministic network latency and HTTP timeouts (currently 45s client timeout in `frontend/src/services/assistantApi.ts`).
   - `sentinel/qnx/` **must never** block on, wait for, or depend on the Node.js server, MCP endpoints, or Gemini responses to transition into an emergency/alert state or trigger local safety actions.
2. **Isolation of `sentinel/gateway/`:**
   - `sentinel/gateway/` is the sole integration boundary between the QNX guest (running in QEMU) and the existing EKARA `server/`.
   - Data flowing **out of QNX** to the gateway consists of asynchronous, bounded-size safety status snapshots and alert events.
   - If `sentinel/gateway/` or `server/` is offline, overloaded, or experiencing cloud API failures (HTTP 502/503/504), `sentinel/qnx/` continues operating deterministically with zero degradation.
   - Commands flowing **into QNX** from the gateway (e.g., caregiver acknowledgment or non-critical mode queries) must be validated, rate-limited, and processed at lower priority than safety-critical sensor/watchdog threads.
3. **Existing `SafetyBanner` & Prototype Boundaries:**
   - As documented in `frontend/src/components/SafetyBanner.tsx` and `server/src/services/orchestrator.ts`, EKARA's conversational layer is not a 911 dispatch system. Sentinel's role is to provide deterministic local monitoring and structured event handoff, not to replace certified medical or 911 infrastructure.

---

## 4. Sentinel Directory Layout

| Directory | Purpose |
|---|---|
| `sentinel/qnx/src/` | Native QNX 8.0 C++ implementation of the safety state machine, watchdog, and event loop. |
| `sentinel/qnx/include/` | Public C++ headers, fixed-size telemetry/event structs, and internal interfaces. |
| `sentinel/qnx/tests/` | Native C++ unit tests and state-machine verification tests. |
| `sentinel/simulator/` | Deterministic sensor/event generator for QEMU testing without physical hardware. |
| `sentinel/gateway/` | Non-blocking bridge translating QNX safety events into formats consumable by `server/`. |
| `sentinel/benchmarks/` | Timing, latency, and jitter measurement harnesses (populated only with real measured runs). |
| `sentinel/docs/` | Low-level QNX build, QEMU image, and runbook documentation. |

---

## 5. Phased Integration Plan

| Phase | Scope | Exit Criteria |
|---|---|---|
| **Phase 0 (Current)** | Repository inspection, directory scaffolding (`sentinel/`), architecture & boundary documentation (`docs/QNX_ARCHITECTURE.md`, `sentinel/README.md`). | Existing codebase untouched; architecture and risk list reviewed. |
| **Phase 1: QNX Core** | Implement native C++ safety state machine, fixed-memory event queue, and watchdog in `sentinel/qnx/`. | Compiles cleanly with QNX 8.0 toolchain (`qcc`) and passes `sentinel/qnx/tests/` in QEMU. |
| **Phase 2: Simulator** | Implement deterministic fault/fall/inactivity scenario injector in `sentinel/simulator/`. | Reproducible scenario playback drives `sentinel/qnx/` state transitions in QEMU. |
| **Phase 3: Gateway & MCP Bridge** | Implement `sentinel/gateway/` to forward non-blocking QNX alerts to `server/` (e.g., `notify_caregiver` or read-only status). | End-to-end alert flow verified without blocking `sentinel/qnx/` when `server/` is down. |
| **Phase 4: Benchmarks & Hardening** | Run latency/jitter benchmarks in `sentinel/benchmarks/` under QEMU and document real observed metrics. | Measured timing results recorded with exact QEMU/QNX environment metadata. |

---

## 6. Implementation Risks & Mitigations

1. **QNX SDP 8.0 & QEMU Toolchain Availability:**
   - *Risk:* Cross-compilation (`qcc`) and QEMU image boot on a Windows host require QNX SDP 8.0 licensing, environment setup (`qnxsdp-env`), and QEMU networking configuration.
   - *Mitigation:* Verify toolchain availability and a minimal "hello world" QNX binary in QEMU before writing complex subsystem code.
2. **QEMU Virtualization Timing vs. Real Hardware Determinism:**
   - *Risk:* Running QNX under QEMU introduces host-OS scheduling jitter that does not reflect bare-metal microkernel latency.
   - *Mitigation:* Clearly label all Phase 4 benchmarks as QEMU-measured, avoid claiming bare-metal real-time guarantees, and focus tests on bounded state-machine logic and relative latency.
3. **QNX API Accuracy:**
   - *Risk:* Inventing or misusing QNX-specific IPC/resource-manager APIs without compiling against actual QNX 8.0 headers.
   - *Mitigation:* Design portable standard C++17/C++20 core logic in `sentinel/qnx/` where possible, isolate QNX-specific calls behind thin adapters, and compile-check every QNX API against installed SDP 8.0 headers.
4. **Gateway Coupling & Backpressure:**
   - *Risk:* A naive synchronous socket or HTTP call from QNX to `server/` could block real-time safety threads if Node.js stalls or Gemini times out.
   - *Mitigation:* Enforce non-blocking, bounded ring-buffer / fire-and-forget telemetry export from the QNX safety core to `sentinel/gateway/`.
5. **Telemetry Schema Drift:**
   - *Risk:* Mismatch between `sentinel/qnx/` binary/JSON event payloads and `server/src/tools/` Zod schemas (`frontDoor.ts`, `caregiver.ts`).
   - *Mitigation:* Define explicit versioned message schemas in `sentinel/qnx/include/` and validate at the `sentinel/gateway/` boundary.
