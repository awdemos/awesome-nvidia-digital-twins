# Contributing

Contributions are welcome. Please read this guide before opening a pull request.

## What belongs in this list

This registry is for resources that help developers, architects, and agents build digital twins and physical-AI simulations with NVIDIA technology. Acceptable entries include:

- Official NVIDIA platforms, SDKs, and reference implementations (Omniverse, Isaac Sim, Isaac Lab, Modulus, Earth-2, etc.).
- Connectors, middleware, and integrations that bridge NVIDIA simulation to CAD/PLM, ROS 2, MES, or IoT.
- Community tools, MCP servers, templates, and example projects that extend NVIDIA digital-twin workflows.
- Learning resources and NVIDIA AI Blueprints for simulation and digital twins.

## What does **not** belong

- General 3D or robotics tools with no NVIDIA-specific integration.
- Closed-source or paywalled-only tools with no public documentation.
- Duplicate entries.

## Quality bar

Every submission must be:

1. **Publicly accessible** — open source or publicly documented.
2. **Actively maintained** — last meaningful commit or release within the last 12 months (exceptions for official NVIDIA reference repos).
3. **Documented** — a real README with setup or install instructions.
4. **Correctly categorized** — placed under the digital-twin domain it primarily targets.
5. **Honestly labeled** — use the `Official` or `Community` badge.

## Entry format

Use this pattern:

```markdown
- **[Name](URL)** `Official` — One-sentence description.
  - Install: `command here`
```

If there is no install command, omit the install line.

## Sections

The README is organized by **digital-twin domain**, not by resource type. New sections are allowed only if they contain at least three entries.

## Pull request process

1. Fork the repository.
2. Add your entry in the correct domain section.
3. Run `./scripts/validate-links.sh` and fix any broken links or anchors.
4. Open a pull request with a clear description of the resource and why it fits.

One resource per pull request is preferred.
