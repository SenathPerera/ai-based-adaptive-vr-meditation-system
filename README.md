![Laminar VR — VR relaxation revolutionized](docs/assets/laminar-vr-banner.png)

# Laminar VR

**AI-driven adaptive VR meditation · Research group R26-DS-006 · SLIIT**

Laminar VR combines wearable physiology, stress estimation, personalized virtual environments, adaptive audio, and voice-based session validation. A mobile application coordinates the participant workflow and connects the wearable, backend services, and Meta Quest 2 experience.

## Components

### Common component — Wearable and mobile application

- **Wearable:** ESP32-S3 firmware acquires optical PPG using a MAX30100 sensor and sends readings to the phone over Bluetooth Low Energy.
- **Mobile:** React Native and TypeScript handle onboarding, visual/audio preferences, wearable connectivity, session controls, voice check-ins, and session records. Supabase supports authentication and persistent participant/session data when configured.
- **Source:** [Wearable firmware](MindSync-VR/firmware/esp32_s3_wearable_health_monitor/) · [Mobile app and setup](MindSync-VR/react-native-app/README.md)

### Component B — Physiological stress inference

- Processes wearable PPG in a Python backend, extracts heart-rate/HRV features, and estimates four stress levels: relaxed, mild, moderate, and high.
- Combines XGBoost with a neural attention model for causal inference; publishes stress probabilities, a continuous score, heart rate, HRV, signal quality, and window timestamps over WebSocket.
- **Source and setup:** [component-b/](component-b/README.md)

### Component C — Adaptive VR visual environment

- Runs on Meta Quest 2 using Unity 6 LTS, C#, URP, and OpenXR. The current integrated scene is Japanese Temple Pond Garden.
- Initializes the scene from participant preferences and controls five normalized dimensions: illumination, color warmth, atmospheric softness, color richness, and ambient motion.
- Uses a safety-constrained disjoint LinUCB contextual bandit alongside static-personalized and configured rule-based conditions. Actions pass through safety validation and gradual transitions; local pause/emergency controls and telemetry support session operation.
- **Source:** [Visual environment](unity/Assets/Laminar%20VR/) · [Architecture](docs/architecture/ADAPTIVE_VR_LEARNING_RESEARCH_CONTRACT.md) · [Evaluation](analysis/component-c-bandit-evaluation/README.md)

### Component D — Voice-based session validation

- Analyzes pre/post-session voice recordings through audio-quality checks, voice stress scoring, pre/post comparison, cross-modal checks against Component B, and per-user anomaly detection.
- Uses a frozen emotion2vec encoder with a trained prosody/fusion model, exposed through a FastAPI service. English has evaluation support; Sinhala performance is limited and Tamil remains unevaluated.
- **Source and setup:** [component-d/](component-d/README.md)

### Component E — Personalized adaptive audio

- Initializes meditation audio from participant sound preferences and supports static, rule-based, and personalized LinUCB control.
- Adjusts intensity, density, brightness, tempo, fades, and music/ambience balance through bounded actions and smooth transitions. A Lyria backend provides generated clips and realtime music support.
- Retains its own policy, safety checks, rewards, and logs. In the integrated runtime, a shared coordinator arbitrates visual, audio, and content-change turns to protect physiological reward attribution.
- **Source:** [Unity audio](unity/Assets/AdaptiveAudioVR/) · [Audio architecture](docs/architecture/COMPONENT_E_AUDIO_RL_AGENT.md) · [Lyria backend](services/lyria_backend/README.md)

## How the system connects

```text
Wearable --BLE--> Mobile --PPG--> Component B
                    |                 |
             preferences and     stress/physiology
             session controls         |
                    |                 v
               Session relay ---> Quest: Component C + Component E
                    ^                 |
                    +--- telemetry ---+

Mobile --pre/post voice--> Component D <--HRV cross-check-- Component B
```

## Repository guide

| Path | Purpose |
| --- | --- |
| `MindSync-VR/` | Shared wearable firmware and mobile application |
| `component-b/` | Physiological processing, stress models, and inference API |
| `unity/` | Quest application, visual adaptation, and integrated audio |
| `component-d/` | Voice assessment and session validation |
| `services/` | Session relay, Lyria backend, and local project monitor |
| `contracts/` | Versioned cross-component session schemas |
| `analysis/` | Research simulations and evaluation scripts |
| `docs/` | Architecture decisions, setup guides, and validation protocols |
| `tests/` | Shared integration and standalone test harnesses |

## Getting started

1. Follow the setup instructions for [mobile](MindSync-VR/react-native-app/README.md), [Component B](component-b/README.md), [Component D](component-d/README.md), [session relay](services/session_relay/README.md), and [Lyria](services/lyria_backend/README.md). Configure required local environment values and model artifacts.
2. Open `unity/` in **Unity 6000.0.82f1** with Android build support for Quest 2.
3. For the Windows backend launcher, prepare the service environments and Ollama as described in [Running the Local Backends](docs/RUNNING_LOCAL_BACKENDS.md), then run from the repository root:

   ```powershell
   .\demo-backends.cmd start
   .\demo-backends.cmd status
   .\demo-backends.cmd stop
   ```

For a read-only service and live-agent dashboard, see the [Project Monitor](services/project_monitor/README.md).

## Research status

This repository is a research prototype. Simulation results and component tests do not establish human relaxation efficacy, clinical safety, or Quest runtime readiness. See the [simulation protocol](docs/research/COMPONENT_C_SIMULATION_EVALUATION_PROTOCOL.md) and [Quest 2 validation protocol](docs/research/COMPONENT_C_QUEST2_TECHNICAL_VALIDATION_PROTOCOL.md) for evaluation scope and required checks.

## License

[MIT](LICENSE). Third-party assets, models, and services remain subject to their respective terms.
