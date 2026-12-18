## Ideas as living organisms

Inspired by Alan Kay's view of biology — millions of independent cells that cooperate by sending messages instead of a single rigid machine — I see ideas the same way: small, autonomous pieces that connect, exchange signals and grow into something larger without breaking. Ideas that **divide, specialize, cooperate and evolve**.

```mermaid
flowchart TB
    IDEA((idea))

    subgraph COLONY[colony]
        direction LR
        C1((cell)) <-->|signals| C2((cell))
    end

    TIS(tissue)
    ORG(organ)
    LIFE(organism)
    IMM{{immune system}}
    NEW((new ideas))

    IDEA -->|divides| COLONY
    COLONY -->|multiplies| TIS
    TIS -->|specializes| ORG
    ORG -->|cooperates| LIFE
    LIFE -.->|evolves| NEW
    IMM -.-|protects| LIFE

    classDef membrane fill:#ffffff,stroke:#222222,stroke-width:1px,color:#111111
    classDef seed fill:#111111,stroke:#888888,stroke-width:2px,color:#ffffff
    class C1,C2,TIS,ORG,LIFE,IMM membrane
    class IDEA,NEW seed
    style COLONY fill:none,stroke:#888888,stroke-width:1px,stroke-dasharray:4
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
