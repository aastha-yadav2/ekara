# EKARA Sentinel — Real-Time Safety Subsystem (Phase 0 Scaffolding)

> **Status:** Phase 0 (Architecture & Repository Integration — Revised).  
> **Verification Notice:** Native QNX 8.0 build and QEMU runtime execution have **not yet been performed**. QNX support is not claimed until an actual QNX build and runtime test succeed.

## Purpose

**EKARA Sentinel** is an independent, native **QNX 8.0 C++** real-time safety subsystem being added to the existing EKARA voice-first senior care platform.

While the existing EKARA stack (`frontend/`, `server/`, `addon-package/`) provides conversational AI assistance, daily routine management, and Alexa+ MCP integration, **Sentinel** isolates deterministic safety monitoring into a real-time QNX subsystem—keeping cloud AI orchestration, HTTP/MCP handling, and network I/O strictly outside the emergency-critical path.

## Directory Structure

```text
sentinel/
├── qnx/
│   ├── src/        # Native QNX 8.0 C++ safety core (state machine, fixed queue, watchdog)
│   ├── include/    # Native QNX 8.0 C++ headers & versioned event contracts
│   └── tests/      # Native C++ unit, state-machine, and overflow tests
├── simulator/      # Deterministic sensor & fault scenario injector for QEMU testing
├── gateway/        # Outbound-only, non-blocking telemetry bridge to EKARA server/
├── benchmarks/     # Latency & jitter harnesses (QEMU-observed vs. hardware tiers)
└── docs/           # Sentinel-specific build & QEMU runbooks
```

## Core Architecture Summary

1. **Explicit Safety State Machine:** Five states (`NORMAL`, `SUSPECTED`, `ALERT_ACTIVE`, `ACKNOWLEDGED`, `RECOVERED`) with fail-safe confirmation timeouts, fault escalation to `ALERT_ACTIVE`, mandatory recovery path before reset, and diagnostic tracking of invalid transitions.
2. **Fixed-Memory Event Queue:** Statically allocated capacity with reserved critical-event slots, non-blocking $O(1)$ enqueue, explicit `non_critical_overflow_count` / `critical_overflow_count` counters, and independent `emergency_latch` so critical events are never silently lost.
3. **Execution Isolation:** Emergency-critical event processing (`sentinel/qnx/`) is isolated from asynchronous telemetry export (`sentinel/gateway/`). Network operations, Node.js, HTTP, and AI orchestration never block the safety path.
4. **Versioned Event Contract:** Outbound events carry `event_id`, `schema_version`, `event_type`, `timestamp`, `priority`, and `source_id`, with `(source_id, event_id)` duplicate detection and non-blocking export-cursor acknowledgments.
5. **Outbound-Only Gateway (Initial Scope):** Phase 3 supports outbound telemetry only; remote safety-state modification and inbound commands are deferred.
6. **Measurement & Claims Discipline:** Distinguishes functional correctness, bounded application processing, QEMU-observed timing, and actual hard-real-time guarantees. Hard-real-time guarantees are never claimed from QEMU measurements alone.

## Further Reading

- See [docs/QNX_ARCHITECTURE.md](../docs/QNX_ARCHITECTURE.md) for the complete architecture specification, state transition table, queue invariants, phased integration plan, and implementation risks.
