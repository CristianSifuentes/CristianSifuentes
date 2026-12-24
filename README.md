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

## Stack

**C# and .NET at the core. TypeScript for the web. Rust where every cycle counts.**

---

## AI, natively in .NET

From logic and probability to models that learn, see, read and reason in production — built in C#, layer by layer, across the full AI lifecycle.

- **Foundations** — Microsoft.Extensions.AI (`IChatClient`, `IEmbeddingGenerator`) with middleware for telemetry, caching, rate limiting, routing and failover; Microsoft.Extensions.VectorData and Microsoft.ML.Tokenizers
- **Orchestration & agents** — Semantic Kernel plugins, memory and Model Context Protocol (MCP); Microsoft Agent Framework for multi-agent workflows
- **Retrieval (RAG)** — document ingestion and chunking, and vector search with Azure AI Search, Qdrant, Milvus or pgvector
- **Local inference & deep learning** — ONNX Runtime and ONNX Runtime GenAI with hardware acceleration (CUDA, DirectML); TorchSharp and TensorFlow.NET for neural networks in C#
- **Classic & probabilistic ML** — ML.NET for regression, classification, clustering, anomaly detection and recommendations, with AutoML and Model Builder; Infer.NET for Bayesian inference
- **Cloud models** — Azure AI Foundry and the Azure AI Inference SDK, plus the Claude and OpenAI APIs
- **Bridges** — models trained in Python (scikit-learn, PyTorch, TensorFlow) served from .NET through ONNX

## IoT, natively in .NET

Down to the silicon, in C#. From reading a pin on a board to orchestrating fleets of devices in the cloud.

- **Hardware access** — System.Device.Gpio for GPIO, I2C, SPI, PWM and serial; Iot.Device.Bindings for displays, LED matrices, sensors and pin expanders
- **Boards & microcontrollers** — Raspberry Pi and Linux ARM/ARM64 boards; .NET nanoFramework and Meadow where full .NET doesn't fit
- **Edge** — Azure IoT Edge modules in C# for business logic, analytics and inference close to the device
- **Cloud & telemetry** — Azure IoT Hub and IoT Central for bidirectional messaging, device lifecycle and Device Update; MQTTnet and AMQP clients publishing to Mosquitto, AWS IoT or ThingsBoard
- **Electronics & firmware** — circuit design, Arduino and ESP32 (ESP-IDF, FreeRTOS) in C
- **Concurrency by design** — coordinated, thread-safe access to buses and pins

---

## This space is where I

- Ship ideas as working products
- Explore .NET architecture, AI, IoT and cloud systems
- Publish notes, experiments and technical essays
- Turn complex problems into simple, reliable solutions

## What you'll find here

- Real-world .NET, TypeScript and Rust projects on the cloud and at the edge
- Architectural experiments and reference implementations, like [MultiTenantApi.Secure](https://github.com/CristianSifuentes/MultiTenantApi.Secure), [TechNotes](https://github.com/CristianSifuentes/TechNotes) and [DotLuv](https://github.com/CristianSifuentes/DotLuv)
- Tools, templates and developer utilities
- Public notes from things I'm actively learning

## I care about

**Simplicity on the far side of complexity, ideas that can evolve without losing their shape, clarity as an act of respect for whoever comes next, and building things that age well.**

---

Building in public.
Shipping over theorizing.
Learning continuously — from the cloud to the edge.
