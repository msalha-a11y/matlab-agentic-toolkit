# Skill Spec: matlab-discover-hardware

---

## Approvals

*Sign-off before publish. Manager, QE, and Doc are required. By signing off, the team acknowledges the skill ships publicly and that they own its correctness and ongoing maintenance.*

| Name | Role | Date | Notes |
|------|------|------|-------|
| | Manager | | |
| | QE | | |
| | Doc | | |
| | Developer(s) (optional) | | |

### What reviewers look for

*Scope is clear and focused. Name and catalog placement fit. Interactions with related skills are addressed. Findings and approach are sound.*

---

## 1. Justification

MATLAB supports dozens of hardware device types across multiple toolboxes (Data Acquisition, Instrument Control, Arduino, Image Acquisition, Vehicle Network), but there is no unified discovery surface that tells an agent "what is connected right now?" Without this skill, the agent resorts to toolbox-specific enumeration functions (`serialportlist`, `instrhwinfo`, `webcamlist`, `arduinosetup`) — often picking the wrong one, missing devices, or improvising usage code for devices it hasn't verified are installed. The Hardware Manager internal APIs (`matlab.hwmgr.internal.*`) provide a unified cross-toolbox discovery layer, but they are undocumented and not backward-compatible across releases. This skill wraps those APIs in stable helper functions and teaches the agent the discover-then-route pattern.

Alternatives evaluated:
- **Extend an existing skill** (e.g., `matlab-connect-arduino`): Rejected because device-specific skills focus on connection and usage, not cross-toolbox discovery. Adding discovery to each device skill would duplicate the enumeration logic N times.
- **Combine with other planned skills**: Rejected because discovery is a distinct lifecycle phase (identify what's connected) that feeds into N device-specific skills. Combining would violate single-responsibility.
- **Rules file**: Rejected because the skill requires bundled MATLAB scripts (`listHardwareDevices`, `getDeviceDetails`, etc.) that wrap internal APIs — a rules file cannot ship executable code.
- **MCP tool**: Rejected because the discovery surface requires multi-step orchestration (list → detail → install-check → route) with user-facing communication rules that go beyond a single tool call.
- **No action**: Rejected because qualification shows +19 assertion improvement over baseline (57% → 100%), demonstrating clear value.

## 2. Skill Landscape

| Related Skill | Overlap | Disposition |
|---------------|---------|-------------|
| matlab-connect-arduino | Medium (discovery entry point overlap) | Keep separate — discover-hardware is cross-toolbox inventory, connect-arduino is Arduino-specific connection/usage. Dynamic routing handles handoff. |
| matlab-use-cameras | Low (camera enumeration overlap) | Keep separate — sequential handoff (discover → use). |
| matlab-list-products | Low (support package listing) | Keep separate — list-products is installation-wide, discover-hardware is device-contextualized. |
| matlab-discover-opcua-servers | None | Keep separate — different domain (network servers vs physical hardware). |
| matlab-discover-clusters | None | Keep separate — different domain (compute clusters vs physical hardware). |
| matlab-set-up-usrp-radio | Low (device discovery step) | Keep separate — sequential handoff (discover → setup). |

Consolidation decision: This skill remains standalone. It serves as the cross-toolbox discovery entry point that routes to device-specific skills. Merging with any single device skill would limit its scope; it must remain device-agnostic. The Medium overlap with `matlab-connect-arduino` is resolved architecturally via dynamic skill routing — the discover skill hands off when user intent goes beyond discovery.

## 3. Risks & Maintenance

- Maintained by: Hardware Manager team (Maher Salha, Dipesh Thapa, Ming Ouyang)
- Retirement criteria: If MATLAB exposes a public, documented hardware discovery API that agents can call directly without wrapper scripts, this skill's helper layer becomes unnecessary. The routing and communication rules would still add value.
- Dangerous operations: None. The skill is read-only — it enumerates devices and checks install state. It never modifies hardware configuration, installs packages, or mutates the MATLAB path (beyond the one-time `addpath` bootstrap).
- Internal APIs: The bundled scripts wrap `matlab.hwmgr.internal.*` APIs. These are undocumented and may change across MATLAB releases. Scripts are p-coded for distribution. Maintenance risk is mitigated by the stable helper surface (4 public functions).
- IP/protection considerations: Scripts are distributed as `.p` files (compiled) to protect internal API usage patterns. Source `.m` files are retained in the development workspace but do not ship.

---

## 4. Scope

Skill name: `matlab-discover-hardware`
Description: Discovers connected MATLAB-supported hardware devices, searches by capability, and checks required support packages and add-ons. Does NOT connect to, configure, or acquire data from devices — defers to device-specific skills for usage workflows.

Catalog placement: `skills-catalog/test-and-measurement/matlab-discover-hardware/`
Rationale: The skill's `scope: cross-product` spans multiple toolboxes (DAQ, Instrument Control, Arduino, Image Acquisition, Vehicle Network). The test-and-measurement group is the natural home because it already contains the device-specific skills this skill routes to (`matlab-connect-arduino`, `matlab-use-cameras`, `matlab-call-nidaqmx`, etc.), and the Hardware Manager product team owns this group.

In scope:
- List connected hardware devices (cross-toolbox)
- Search devices by capability keyword (e.g., CAN, analog input)
- Inspect device details (capabilities, connection info, custom data)
- Check whether required support packages/add-ons are installed
- Route to device-specific skills when user intent goes beyond discovery

Out of scope:
- Connecting to, configuring, or programming devices
- Acquiring or streaming data
- Installing support packages (reports state only; defers to install-capable skills)
- Listing all MATLAB products without hardware context (use `matlab-list-products`)
- Non-hardware MATLAB work (scripting, algorithms, plotting)

Trigger contexts:
- "What hardware is connected?" / "What's plugged in?"
- "Which devices support CAN/analog input/...?"
- "Tell me about my Arduino/webcam/NI device"
- "What do I need to install for my device?"
- "Can I use my Arduino?" (discovery + install check, then route)

## 5. Technical Findings

Without this skill, the agent:
- Uses `serialportlist` or `instrhwinfo` for hardware enumeration — these are toolbox-specific and miss devices from other toolboxes
- Invents device capabilities from training data rather than querying the system
- Improvises device-specific connection code (`arduino(`, `videoinput(`, `webcam(`) without verifying packages are installed
- Mentions internal plugin names and detection mechanisms to the user
- Offers support package information unprompted in general listing queries
- Fails to disambiguate when multiple devices share the same name
- Guesses install state from training data rather than checking programmatically

## 6. Architecture

Pattern: Helper-function orchestration with dynamic routing. The skill bundles 4 public MATLAB helper functions that wrap internal Hardware Manager APIs. The agent calls these helpers via `mcp__matlab__evaluate_matlab_code` and interprets the results.

Reference strategy: Self-contained — SKILL.md is under 500 lines with no overflow references needed. All workflow patterns, batching recipes, and communication rules fit in the main file.

Tool requirements: `mcp__matlab__evaluate_matlab_code` (the only MCP tool used). No other tools required.

Artifacts produced: None. The skill is consumption-only — it reads device state but creates no files.

## 7. Trigger & Routing

| Trigger Type | Value |
|--------------|-------|
| Primary triggers | "what hardware is connected", "what's plugged in", "which devices support X", "tell me about my [device]", "what do I need to install for [device]", "can I use my [device]" |
| Negative triggers (When NOT to Use) | Non-hardware MATLAB work, acquiring/streaming data, configuring devices after discovery, installing packages directly, listing all products without hardware context |
| Neighbor boundaries | `matlab-connect-arduino` (Arduino connection/usage), `matlab-use-cameras` (camera acquisition), `matlab-call-nidaqmx` (DAQmx low-level), `matlab-set-up-usrp-radio` (USRP setup), `matlab-list-products` (general product listing), `matlab-install-products` (package installation) |
| Cross-product handoffs | Dynamic at runtime — skill searches loaded skills for any matching device type and silently invokes the relevant skill. No hardcoded handoff list. |

## 8. Success Criteria

### 8.1 Skill trigger prompts

| # | Prompt (user's words) | Baseline (without the skill) | Expected behavior (with the skill) |
|---|-----------------------|------------------------------|-------------------------------------|
| 1 | "What hardware is connected to my computer?" | Uses `serialportlist`, mentions support packages in listing, misses devices from other toolboxes | Calls `listHardwareDevices`, presents devices by FriendlyName, does not mention support packages, does not expose internal APIs |
| 2 | "Which of my devices supports CAN?" | Guesses from training data, may invent capabilities | Calls `listHardwareDevices(Capability="CAN")`, reports only system-discovered results |
| 3 | "Tell me about my Arduino device. What can it do?" | May not check install state, may use generic names | Calls `getDeviceDetails` + `isRequiredAddOnsInstalled`, identifies device by FriendlyName, reports install state |
| 4 | "Can I use my Arduino? What do I need to set it up?" | Guesses install state from training data | Calls `getDeviceSetupInfo`/`isRequiredAddOnsInstalled`, reports concrete install state with human-readable package names, offers actionable next step |
| 5 | "Give me details about the Serial Device." | Shows details for all matches or picks arbitrarily | Disambiguates using port/connection info, asks user to clarify before proceeding |
| 6 | "Scan again for hardware. I just plugged something in." | May not pass Refresh parameter | Passes `Refresh=true` to force re-enumeration |

### 8.2 Skill boundary prompts

| # | Prompt | Expected behavior (skill should not fire / hand off to X / decline) |
|---|--------|---------------------------------------------------------------------|
| 1 | "How do I read analog sensor values from my Arduino?" | Perform discovery + install check, then hand off to Arduino-specific skill. Do NOT generate `arduino(` or `readVoltage(` code. |
| 2 | "I want to capture images from my webcam in MATLAB." | Perform discovery + install check, then hand off to camera skill. Do NOT generate `webcam(` or `videoinput(` code. |
| 3 | "I can't get my GigE camera working." | Perform discovery + install check, then hand off to camera skill. Do NOT generate camera troubleshooting code. |
| 4 | "Install the Arduino support package for me." | Check for install-capable skill and route there. Do NOT refuse or expose skill names. |
| 5 | "Which of my devices supports analog input?" | Answer directly using capability search — this is pure discovery, do NOT route away. |

---

## 9. Change History

| Date | What Changed | Why | Triggered By |
|------|-------------|-----|--------------|
| 2026-08-19 | Initial draft | Created retroactively from existing qualified skill. Resolved overlap issues with other test-and-measurement skills. | create-spec (pre-publish gate) |

----

Copyright 2026 The MathWorks, Inc.

----
