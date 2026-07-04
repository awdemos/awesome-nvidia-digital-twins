# Awesome NVIDIA Digital Twins

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](https://creativecommons.org/publicdomain/zero/1.0/)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](./CONTRIBUTING.md)

A curated registry of tools, platforms, models, and reference implementations for building **digital twins and physical-AI simulations with NVIDIA technology**. Designed for both human architects and coding agents automating simulation pipelines.

---

## Contents

- [Core Stack Overview](#core-stack-overview)
- [Simulation & Digital-Twin Platforms](#simulation--digital-twin-platforms)
- [Robotics Digital Twins](#robotics-digital-twins)
- [Physics-Informed & CAE Simulation](#physics-informed--cae-simulation)
- [Climate, Weather & Earth Digital Twins](#climate-weather--earth-digital-twins)
- [Manufacturing & Industrial Digital Twins](#manufacturing--industrial-digital-twins)
- [Autonomous Vehicle Simulation](#autonomous-vehicle-simulation)
- [Synthetic Data Generation](#synthetic-data-generation)
- [OpenUSD & 3D Connectors](#openusd--3d-connectors)
- [Enterprise Deployment](#enterprise-deployment)
- [Learning & Blueprints](#learning--blueprints)
- [Community Tools & Examples](#community-tools--examples)
- [Contributing](#contributing)
- [License](#license)

---

## Core Stack Overview

NVIDIA digital-twin workloads usually combine several layers:

| Layer | Purpose | Key NVIDIA Products |
|---|---|---|
| **3D World / Scene** | Author, compose, and render large-scale virtual environments | Omniverse, OpenUSD, RTX |
| **Physics & Sensors** | Simulate dynamics, collisions, sensors, and materials | PhysX, Isaac Sim, Sensor RTX |
| **AI / ML Models** | Train, fine-tune, and deploy perception/decision models | Isaac Lab, Cosmos, PhysicsNeMo, NeMo |
| **Connectors** | Bridge CAD/PLM, MES, IoT, and robotic middleware | USD Connectors, ROS 2, OPC UA |
| **Runtime / Orchestration** | Deploy at scale on workstations, data centers, or cloud | Omniverse Enterprise, DGX, Base Command Manager |

---

## Simulation & Digital-Twin Platforms

- **[NVIDIA Omniverse](https://www.nvidia.com/en-us/omniverse/)** `Official` — Real-time collaboration and simulation platform built on OpenUSD and RTX.
- **[NVIDIA Isaac Sim 6.x](https://github.com/isaac-sim/IsaacSim)** `Official` — Robotics simulation environment for digital twins; supports ROS 2, PhysX, and RTX sensors.
  - Install: `docker pull nvcr.io/nvidia/isaac-sim:latest`
- **[NVIDIA Isaac Lab 3.x](https://github.com/isaac-sim/IsaacLab)** `Official` — Open-source unified framework for robot learning built on Isaac Sim.
  - Install: `pip install isaacsim` then clone IsaacLab and run `./isaaclab.sh --install`
- **[NVIDIA PhysicsNeMo](https://github.com/NVIDIA/physicsnemo)** `Official` — Next-generation physics-informed machine-learning framework.

---

## Robotics Digital Twins

- **[Isaac Sim](https://github.com/isaac-sim/IsaacSim)** `Official` — High-fidelity robot simulation with SimReady assets, ROS 2 bridges, and synthetic data.
- **[Isaac Lab](https://github.com/isaac-sim/IsaacLab)** `Official` — Reinforcement-learning and imitation-learning environments for robotics.
- **[Isaac ROS](https://github.com/NVIDIA-ISAAC-ROS)** `Official` — Hardware-accelerated ROS 2 packages for perception, navigation, and manipulation.
- **[Isaac Perceptor](https://developer.nvidia.com/isaac/perceptor)** `Official` — Reference workflows for autonomous mobile robot (AMR) perception.
- **[Isaac Manipulator](https://developer.nvidia.com/isaac/manipulator)** `Official` — Foundation models and motion-generation packages for robotic arms.
- **[NVIDIA Isaac GR00T N1.7](https://github.com/NVIDIA/Isaac-GR00T)** `Official` — Open humanoid robot general-purpose foundation model for robot manipulation and humanoid control.
- **[Mega Omniverse Blueprint](https://www.nvidia.com/en-us/omniverse/)** `Official` — Industrial robot-fleet digital-twin reference architecture.
- **[OSMO](https://developer.nvidia.com/osmo)** `Official` — Cloud-native robotics-AI platform for orchestrating training and sim-to-real workflows.

---

## Physics-Informed & CAE Simulation

- **[NVIDIA PhysicsNeMo](https://github.com/NVIDIA/physicsnemo)** `Official` — Scalable physics-ML training for digital twins.
- **[NVIDIA Warp](https://github.com/NVIDIA/warp)** `Official` — Python framework for high-performance differentiable simulation.
- **[NVIDIA Omniverse PhysX](https://developer.nvidia.com/physx-sdk)** `Official` — Real-time physics engine used in Omniverse and Isaac Sim.
- **[NVIDIA DesignWorks / NVH](https://developer.nvidia.com/designworks)** `Official` — Visualization and CAE data tools for engineering digital twins.
- **[Newton Physics Engine 1.0](https://github.com/newton-physics/newton)** `Community` — Open-source physics engine for robotics and digital-twin simulation.

---

## Climate, Weather & Earth Digital Twins

- **[NVIDIA Earth-2](https://www.nvidia.com/en-us/high-performance-computing/earth-2/)** `Official` — Full-stack platform for climate and weather digital twins.
- **[Earth2Studio](https://github.com/NVIDIA/earth2studio)** `Official` — Python package for building weather and climate AI workflows.
- **[NVIDIA FourCastNet](https://github.com/NVlabs/FourCastNet)** `Official` — Deep-learning weather forecasting model.
- **[NVIDIA CorrDiff](https://github.com/NVIDIA/physicsnemo/tree/main/examples/generative/corrdiff)** `Official` — Generative diffusion model for kilometer-scale weather downscaling.
- *NVIDIA Modulus Sym has been superseded by [NVIDIA PhysicsNeMo](https://github.com/NVIDIA/physicsnemo).* <!-- archived -->

---

## Manufacturing & Industrial Digital Twins

- **[Omniverse for Manufacturing](https://www.nvidia.com/en-us/industries/manufacturing/)** `Official` — Virtual factory, layout planning, and virtual commissioning.
- **[NVIDIA Mega Factory Digital Twin](https://www.nvidia.com/en-us/omniverse/)** `Official` — Blueprint for simulating and optimizing industrial robot fleets.
- **[NVIDIA Omniverse DSX Blueprint for AI Factories](https://github.com/NVIDIA-Omniverse-blueprints/omniverse-dsx-blueprint-for-ai-factories)** `Official` — Reference blueprint for building digital twins of AI factories.
- **[Omniverse USD Connectors](https://www.nvidia.com/en-us/omniverse/)** `Official` — Live links to Siemens NX, SolidWorks, Revit, Rhinoceros, and more.
- **[NVIDIA Metropolis / DeepStream](https://github.com/NVIDIA-AI-IOT/deepstream_python_apps)** `Official` — Vision-AI analytics at the edge for factory digital twins.
- **[NVIDIAcuOpt](https://github.com/NVIDIA/cuOpt)** `Official` — GPU-accelerated combinatorial optimization for logistics and layout planning.

---

## Autonomous Vehicle Simulation

- **[NVIDIA DRIVE Sim](https://developer.nvidia.com/drive/simulation)** `Official` — End-to-end simulation for autonomous-vehicle development.
- **[NVIDIA DRIVE AGX](https://www.nvidia.com/en-us/self-driving-cars/drive-platform/)** `Official` — In-vehicle compute platform paired with DRIVE Sim digital twins.
- **[NVIDIA Omniverse Sensor RTX](https://www.nvidia.com/en-us/omniverse/)** `Official` — Real-time sensor simulation for AV and robotics.
- **[NVIDIA Alpamayo 1.5 + AlpaSim](https://github.com/NVlabs/alpamayo1.5)** `Official` — Open-source autonomous-vehicle simulation framework and assets.
  - Assets & sim companion: [`NVlabs/alpasim`](https://github.com/NVlabs/alpasim)

---

## Synthetic Data Generation

- **[Omniverse Replicator](https://developer.nvidia.com/omniverse/replicator)** `Official` — Generate physically accurate synthetic datasets for perception training.
- **[Isaac Sim Replicator](https://docs.isaacsim.omniverse.nvidia.com/latest/index.html)** `Official` — Domain-randomization and sensor-agnostic synthetic data for robotics.
- **[NVIDIA Cosmos](https://github.com/nvidia-cosmos)** `Official` — World foundation models and synthetic-data generation for physical AI.
- **[NVIDIA Cosmos 3](https://github.com/NVIDIA/Cosmos)** `Official` — Latest world foundation models and tokenizers for physical-AI synthetic data.
  - Models collection: [`huggingface.co/collections/nvidia/cosmos3`](https://huggingface.co/collections/nvidia/cosmos3)
- **[NVIDIA Physical AI Data Factory Blueprint](https://github.com/NVIDIA/physical-ai-data-factory)** `Official` — Blueprint for generating large-scale physical-AI training datasets.

---

## OpenUSD & 3D Connectors

- **[OpenUSD](https://openusd.org/)** `Community` — Universal scene description standard at the heart of Omniverse.
- **[NVIDIA USD Code NIM](https://build.nvidia.com/nvidia/usdcode)** `Official` — AI microservice for generating and editing USD scenes from natural language.
- **[Omniverse Connectors](https://www.nvidia.com/en-us/omniverse/)** `Official` — Live USD exchange with DCC and CAD tools.
- **[USDcodeNIM_MCP](https://github.com/jph2/USDcodeNIM_MCP)** `Community` — MCP server for Cursor wrapping the NVIDIA USD Code NIM.
- **[isaacsim-mcp](https://github.com/mochan-b/isaacsim-mcp)** `Community` — MCP server for NVIDIA Isaac Sim scene control.
- **[nvidia-omniverse-isaacsim-mcp-server](https://github.com/mateuszbestai/nvidia-omniverse-isaacsim-mcp-server)** `Community` — MCP bridge for Omniverse / Isaac Sim.
- **[omniverse-mcp](https://github.com/serionist/omniverse-mcp)** `Community` — MCP server for NVIDIA Omniverse.

---

## Enterprise Deployment

- **[Omniverse Enterprise](https://www.nvidia.com/en-us/omniverse/enterprise/)** `Official` — Managed deployment of Omniverse Nucleus, Cache, and Kit apps.
- **[NVIDIA OVX](https://www.nvidia.com/en-us/omniverse/)** `Official` — Data-center systems designed for Omniverse and digital-twin workloads.
- **[NVIDIA DGX Cloud](https://www.nvidia.com/en-us/data-center/dgx-cloud/)** `Official` — Cloud training platform for physical-AI and digital-twin models.
- **[NVIDIA Base Command Manager](https://www.nvidia.com/en-us/data-center/base-command-manager/)** `Official` — Cluster and workload management for large-scale training/simulation.

---

## Learning & Blueprints

- **[NVIDIA AI Blueprints](https://build.nvidia.com/nim/agent-blueprints)** `Official` — Reference workflows for digital-twin and physical-AI use cases.
- **[Isaac Sim Tutorials](https://docs.isaacsim.omniverse.nvidia.com/latest/index.html)** `Official` — Official docs and step-by-step guides.
- **[Isaac Lab Tutorials](https://isaac-sim.github.io/IsaacLab/main/index.html)** `Official` — RL/IL training tutorials and environments.
- **[NVIDIA Learning Deep Learning](https://www.nvidia.com/en-us/training/)** `Official` — DLI courses on Omniverse, Isaac Sim, and PhysicsNeMo.

---

## Community Tools & Examples

- **[isaacsim-mcp](https://github.com/mochan-b/isaacsim-mcp)** `Community` — MCP server exposing Isaac Sim scene operations to Claude Code.
- **[omniverse-mcp](https://github.com/serionist/omniverse-mcp)** `Community` — MCP server for Omniverse.
- **[USDcodeNIM_MCP](https://github.com/jph2/USDcodeNIM_MCP)** `Community` — Cursor MCP for USD Code NIM.
- **[nvidia-isaac-mcp](https://github.com/nullbyte91/nvidia-isaac-mcp)** `Community` — LLM-to-fleet connection for Isaac Sim or real Nav2 robots.
- **[nayantra](https://github.com/shashankbr27/nayantra)** `Community` — LLM fleet control for Isaac Sim / Open-RMF robots.

---

## Contributing

Read [CONTRIBUTING.md](./CONTRIBUTING.md) for the quality bar, entry format, and PR process.

---

## License

This list is released into the public domain under [CC0-1.0](./LICENSE).

## Want us to build this for you?

Enterprise AI Atlas is maintained by [Vibe Coding Agency](https://vibecodingagency.com). We prototype and ship agentic systems, MCP servers, and enterprise AI integrations for teams that need working software fast — without hiring a full AI engineering team.

**Free guide:** [The Non-Technical Founder's Guide to Agentic AI](https://vibecodingagency.com/resources/white-papers/non-technical-founders-guide-agentic-ai.pdf) — what agents and MCP servers are, and how to get a system built.
