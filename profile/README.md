<div align="center">
  <img src="./assets/riwa-logo.png" alt="RIWA — The Story Continues" width="750" />
  <h1>RIWA | Autonomous Museum Guide Robot</h1>
  <p><em>A dependable museum companion for stories that deserve to continue.</em></p>
  <p><strong>Mechatronics Engineering Graduation Project · Ain Shams University · 2026–2027</strong></p>
  <p><strong>Status:</strong> In development · Autonomous robotics · Cultural heritage</p>
  <p><a href="#about-riwa">About</a> · <a href="#visitor-experience">Experience</a> · <a href="#system-architecture">Architecture</a> · <a href="#engineering-teams">Teams</a> · <a href="#engineering-workflow">Workflow</a></p>
</div>

## About RIWA

**RIWA** is an autonomous, interactive museum guide robot being developed as a multidisciplinary graduation project at Ain Shams University. Designed around the visitor experience at Zafaran Palace, RIWA brings together robotics, artificial intelligence, human–robot interaction and trusted museum knowledge to make cultural heritage more engaging and accessible.

RIWA is not intended to replace human storytelling. Its purpose is to give the museum another way to welcome visitors, share its stories and guide exploration while prioritizing safety and long-term serviceability.

> **Repeatable · Recoverable · Serviceable · Traceable**

## Visitor Experience

The intended experience connects seven moments into one continuous visit:

| Moment | Experience |
| --- | --- |
| 01 · Welcome | Greet the visitor and introduce the museum experience. |
| 02 · Understand | Adapt the tone, depth and pace of interaction to visitor needs. |
| 03 · Choose | Offer a game, story or presentation. |
| 04 · Explore | Let visitors select artifacts and points of interest. |
| 05 · Converse | Tell stories, display information, ask and answer questions. |
| 06 · Continue | Guide visitors to another chapter of the museum journey. |
| 07 · Safety | Stop, replan and continue only when safe. |

RIWA's proposed interface has two complementary channels: an expressive **face screen** for social presence and a **body display** for maps, artifacts, games and visitor controls.

## System Architecture

The following text-based flow shows the intended high-level system relationships, rather than a finalized wiring or ROS 2 interface specification.

```text
Visitor <-> Human-Robot Interaction <-> Conversation & Experience Coordination
                                           |                    |
                                  Museum Knowledge       Route Planning
                                                                |
Perception ------------------------------------------> Navigation
    |                                                           |
    +-------------------> Safety & Fault Management <-----------+
                                     ^
                                     |
                           Electrical & Power Monitoring

Safety & Fault Management --> Approved Motion Commands
                           --> Embedded Control & Mobility
                           --> Mechanical Platform

Safety & Fault Management --> System Records & Verified Recovery
```

| Technical subsystem | Intended responsibility |
| --- | --- |
| Perception | Observe the visitor and surroundings; support artifact recognition and environmental awareness. |
| Conversation | Listen, understand and respond through voice and interactive displays. |
| Knowledge | Retrieve museum-approved artifact information, labels, locations and answers. |
| Navigation | Plan multi-artifact routes, localize, avoid obstacles and adapt to changes. |
| Power & safety | Monitor electrical health, manage energy, stop safely and support verified recovery. |
| Mechanics | Provide stable mobility, modular structure, articulated interaction and maintenance access. |

## Engineering Teams

This organization is the shared engineering workspace for RIWA. Each section owns its subsystem. A dedicated repository is planned for system integration.

| Section | Repository | Scope |
| --- | --- | --- |
| AI & Computer Vision | [`ai-computer-vision`](https://github.com/Museum-Guide-Robot/ai-computer-vision) | Vision models, perception, AI and museum knowledge processing. |
| Software & Games Programming | [`Software-and-Games-Programming`](https://github.com/Museum-Guide-Robot/Software-and-Games-Programming) | Visitor interfaces, expressive face, games and interactive experiences. |
| Autonomous & ROS 2 | [`Autonomous-and-ROS2`](https://github.com/Museum-Guide-Robot/Autonomous-and-ROS2) | Mapping, localization, planning, navigation and sensor integration. |
| Electrical Design & Embedded Systems | [`Electrical-Design-and-Embedded-Systems`](https://github.com/Museum-Guide-Robot/Electrical-Design-and-Embedded-Systems) | Firmware, motor control, power distribution, protection and hardware interfaces. |
| Mechanical Design & Manufacturing | [`Mechanical-Design-and-Manufacturing`](https://github.com/Museum-Guide-Robot/Mechanical-Design-and-Manufacturing) | CAD, structural design, manufacturing, modular assemblies and service access. |
| System Integration | `system-integration` (planned) | Cross-subsystem interfaces, integration tests and system-level validation. |

Subsystem repositories are intended for authorized team members. Access depends on organization permissions.

## Technology Stack

Tools used or under evaluation across RIWA's engineering work:

| Domain | Technologies |
| --- | --- |
| AI & vision | Python, PyTorch, OpenCV, custom Vision Transformers |
| Robotics | ROS 2, autonomous navigation, mapping and sensor integration |
| Compute & sensing | Edge computing; NVIDIA Jetson Orin Nano and RGB-D sensing are proposed hardware choices |
| Embedded & electrical | Microcontroller firmware, motor interfaces, battery monitoring and protection |
| Mechanical | CAD, modular assemblies, structural validation and manufacturing |
| Engineering workflow | Git, GitHub, pull requests, issue tracking and automated tests |

Hardware selections and subsystem interfaces remain subject to integration testing and design review.

## Safety, Knowledge & Continuity

RIWA's design principles are as important as its features:

- **Perception before motion:** movement is conditional on safe distance, clear routes and appropriate speed.
- **Predictable fault response:** detect → stop → isolate → record → recover after verification; no silent restart.
- **Controlled electrical design:** battery management, charging protection, fusing, thermal monitoring and emergency shutdown are design objectives.
- **Trusted museum content:** prioritize approved artifact information and traceable sources over unsupported fluent answers.
- **Maintainability:** record component purpose, location, test history and approved replacement procedures for future handover.
- **Responsible interaction:** minimize visitor data collection and treat model predictions as uncertain; review privacy and consent before deployment.

These are engineering targets, not claims of completed validation or safety certification.

## Engineering Workflow

Proposed collaboration conventions for all teams:

1. Create an issue in the responsible repository and agree on acceptance criteria.
2. Develop in a descriptive branch, such as `feature/navigation-planner` or `fix/sensor-interface`.
3. Open a pull request with a summary, test evidence and relevant interface changes.
4. Request review from the responsible section and resolve feedback before merging.
5. Record integration findings and keep subsystem documentation up to date.

Use [Projects](https://github.com/orgs/Museum-Guide-Robot/projects) for cross-team coordination and the repository Issues tabs for implementation work. Automated CI should verify applicable code changes; hardware and safety checks require dedicated validation.

## Project Status

RIWA is under active development. The team is working toward subsystem implementation, integration, controlled testing and a maintainable handover. Proposed capabilities remain subject to implementation, integration and validation.

---

<div align="center">
  <strong>RIWA — The Story Continues.</strong><br />
  <sub>Built to carry the story forward, safely and dependably.</sub><br /><br />
  <a href="https://github.com/Museum-Guide-Robot">Museum-Guide-Robot on GitHub</a>
</div>
