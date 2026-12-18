## Ideas as living organisms

Inspired by Alan Kay's view of biology — millions of independent cells that cooperate by sending messages instead of a single rigid machine — I see ideas the same way: small, autonomous pieces that connect, exchange signals and grow into something larger without breaking. Ideas that **sense, think and react**.

```mermaid
flowchart TB
    IDEA((idea))
    SEN[senses]
    PER[perception]
    NER[nervous system]
    CEL[cells]
    IMM{{immune system}}

    IDEA -->|is born| SEN
    SEN -->|feels| PER
    PER -->|understands| NER
    NER <-->|signals| CEL
    CEL -.->|grows| IDEA
    IMM -.- NER
    IMM -.- CEL

    classDef organ fill:#ffffff,stroke:#222222,stroke-width:1px,color:#111111
    classDef seed fill:#111111,stroke:#888888,stroke-width:2px,color:#ffffff
    class SEN,PER,NER,CEL,IMM organ
    class IDEA seed
```

---

## Expertise: AI × IoT

- I build computer vision solutions with **Python, OpenCV and YOLO** for real-time detection of people, objects and events
- I design video pipelines over **RTSP / ONVIF** with edge inference on GPUs
- I implement IoT telemetry with **MQTT** and **Node-RED**
- I deliver time-series data and live dashboards over **WebSockets**
- I turn operational signals into **automated, preventive alerts**

---

## This space is where I

- Ship ideas as working products
- Explore architecture, AI, IoT and cloud systems
- Publish notes, experiments and technical essays
- Turn complex problems into simple, reliable solutions

## What you'll find here

- Real-world .NET, JS, Python, Go, Rust & cloud projects
- Architectural experiments and reference implementations, like [MultiTenantApi.Secure](https://github.com/CristianSifuentes/MultiTenantApi.Secure), [TechNotes](https://github.com/CristianSifuentes/TechNotes) and [DotLuv](https://github.com/CristianSifuentes/DotLuv)
- Tools, templates and developer utilities
- Public notes from things I'm actively learning

## I care about

**Simplicity on the far side of complexity, ideas that can evolve without losing their shape, clarity as an act of respect for whoever comes next, and building things that age well.**

---

Building in public.
Shipping over theorizing.
Learning continuously — from the cloud to the edge.
