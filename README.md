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

## AI Software Engineer

From logic and probability to models that learn, see, read and reason in production. I work across the full AI lifecycle: from the fundamentals of programming and mathematics to training, deploying and operating models with modern tools and practices.

- **Foundations** — logical thinking, statistics and probability, linear algebra (PCA, SVD), Python (OOP, virtual environments, PEP 8, unit testing), SQL and Git
- **Machine learning** — supervised and unsupervised learning, linear regression, decision trees and random forests with scikit-learn, and end-to-end data science projects
- **Deep learning** — neural networks with TensorFlow and PyTorch
- **Vision & language** — computer vision with Python; natural language processing with NLTK, text classification and Hugging Face
- **Language models** — LLM fundamentals, prompt engineering, Claude API and OpenAI API
- **AI systems on Azure** — Retrieval-Augmented Generation (RAG) and Model Context Protocol (MCP) with Microsoft Azure
- **MLOps** — taking machine learning models from experiment to production: deployment, optimization and hands-on production labs
- **AI-assisted engineering** — AI tools for developers, autonomous agents like Devin, and applied software architecture

## Internet of Things

Down to the silicon. I work from electronics fundamentals to advanced microcontroller programming, connecting the physical world to software.

- **Electronics** — electricity and electronics fundamentals, circuit basics and circuit design
- **Microcontrollers** — Arduino, ESP32 and PIC programmed in C; ESP-IDF and FreeRTOS for real-time tasks, storage, digital and analog I/O and PWM
- **Connectivity** — IoT communication protocols, WiFi and long-range LoRa networks, event loops and embedded HTTP servers
- **Smart devices** — web applications that control hardware, like a smart light dimmed over HTTP from an ESP32
- **Low-level programming** — C (functions, control flow) and data structures and algorithms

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
