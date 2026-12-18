## Ideas as living organisms

Inspired by Alan Kay's view of biology — millions of independent cells that cooperate by sending messages instead of a single rigid machine — I see ideas the same way: small, autonomous pieces that connect, exchange signals and grow into something larger without breaking. Ideas that **sense, think and react**.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Georgia, serif','fontSize':'15px','lineColor':'#9c8f80','primaryTextColor':'#2b2622','edgeLabelBackground':'#fbf8f3'},'flowchart':{'curve':'basis','nodeSpacing':45,'rankSpacing':70}}}%%
flowchart LR
    IDEA(("&nbsp;&nbsp;<b>an idea</b>&nbsp;&nbsp;"))
    SEN(["<b>Senses</b><br/><i>cameras · sensors · telemetry</i>"])
    PER(["<b>Perception</b><br/><i>AI that turns signals into meaning</i>"])
    NER(["<b>Nervous system</b><br/><i>events that react in real time</i>"])
    CEL(("<b>Cells</b><br/><i>autonomous pieces,<br/>each guarding<br/>its own state</i>"))
    IMM{{"<b>Immune system</b><br/><i>security · resilience · observability</i>"}}

    IDEA -- "is born" --> SEN
    SEN -- "feels" --> PER
    PER -- "understands" --> NER
    NER <-- "chemical signals" --> CEL
    CEL -. "grows into new ideas" .-> IDEA
    IMM -. "protects" .- NER
    IMM -. "protects" .- CEL

    classDef seed fill:#f4e9d8,stroke:#b08d57,stroke-width:2px,color:#3b2f22
    classDef sense fill:#e6efe0,stroke:#6b8f5e,stroke-width:1.5px,color:#24361e
    classDef mind fill:#e4eaf4,stroke:#5a7099,stroke-width:1.5px,color:#1f2a3d
    classDef nerve fill:#f5e2de,stroke:#b5655a,stroke-width:1.5px,color:#4a1f1a
    classDef cell fill:#ede3f2,stroke:#8a6a9c,stroke-width:1.5px,color:#33243d
    classDef immune fill:#fbf4e2,stroke:#c9a227,stroke-width:1.5px,stroke-dasharray:5 4,color:#4a3c10
    class IDEA seed
    class SEN sense
    class PER mind
    class NER nerve
    class CEL cell
    class IMM immune
    linkStyle default stroke:#a89a8a,stroke-width:1.5px
```

---

## Now exploring: AI × IoT

- Computer vision with **Python, OpenCV and YOLO**: real-time detection of people, objects and events
- Video pipelines over **RTSP / ONVIF** and edge inference on GPUs
- IoT telemetry with **MQTT** and **Node-RED**
- Time-series data and live dashboards over **WebSockets**
- Turning operational signals into **automated, preventive alerts**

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
