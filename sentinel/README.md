# EKARA Sentinel — Real-Time Safety Subsystem (Phase 0 Scaffolding)

> **Status:** Phase 0 (Architecture & Repository Integration).  
> **Verification Notice:** Native QNX 8.0 build and QEMU runtime execution have **not yet been performed**. QNX support is not claimed until an actual QNX build and runtime test succeed.

## Purpose

**EKARA Sentinel** is an independent, native **QNX 8.0 C++** real-time safety subsystem being added to the existing EKARA voice-first senior care platform.

While the existing EKARA stack (`frontend/`, `server/`, `addon-package/`) provides conversational AI assistance, daily routine management, and Alexa+ MCP integration, **Sentinel** isolates deterministic safety monitoring and emergency state handling into a real-time QNX subsystem—keeping cloud AI orchestration strictly outside the emergency-critical path.

## Directory Structure

```text
sentinel/
├── qnx/
│   ├── src/        # Native QNX 8.0 C++ source files (planned)
│   ├── include/    # Native QNX 8.0 C++ headers & IPC/message contracts (planned)
│   └── tests/      # Native C++ unit & real-time determinism tests (planned)
├── simulator/      # Deterministic sensor & event simulator for QEMU testing (planned)
├── gateway/        # Non-critical-path bridge between QNX Sentinel and EKARA MCP server (planned)
├── benchmarks/     # Latency, jitter, and watchdog timing harnesses (planned)
└── docs/           # Sentinel-specific design notes & runbooks
```

## Architectural Principles

1. **Non-Invasive Integration:** The existing `server/` (Express + MCP + Gemini), `frontend/` (React + Vite), and `addon-package/` (Alexa+ MCP) are preserved as-is. Sentinel does not replace the MCP server or alter existing application dependencies.
2. **AI Outside the Critical Path:** Emergency detection, watchdog timers, and local safety state transitions execute deterministically inside `sentinel/qnx/` without waiting on `server/src/services/orchestrator.ts`, Google Gemini, or external network calls.
3. **QEMU-First Target:** No physical hardware is required. Initial bring-up targets QNX 8.0 running under QEMU, driven by synthetic telemetry from `sentinel/simulator/`.
4. **Evidence-Based Claims:** No QNX build logs, latency numbers, or runtime claims will be published until compiled with the QNX toolchain and executed on a real QNX 8.0 / QEMU target.

## Further Reading

- See [docs/QNX_ARCHITECTURE.md](../docs/QNX_ARCHITECTURE.md) for the full system architecture, communication boundary, preserved components, phased integration plan, and implementation risks.
