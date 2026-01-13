┌─────────────────────┬──────────────────────────────────────────────────────┐
│ RAG Type            │ Key Characteristics                                  │
├─────────────────────┼──────────────────────────────────────────────────────┤
│ 1. Naive RAG        │ • Simple embed → retrieve → generate                 │
│                     │ • Fast but may retrieve irrelevant docs              │
│                     │ • Best for: Simple factual queries                   │
├─────────────────────┼──────────────────────────────────────────────────────┤
│ 2. Advanced RAG     │ • Adds re-ranking step                               │
│                     │ • Better relevance through cross-encoder             │
│                     │ • Best for: Queries needing high precision           │
├─────────────────────┼──────────────────────────────────────────────────────┤
│ 3. Self-RAG         │ • Self-reflection on retrieval need                  │
│                     │ • Evaluates document relevance                       │
│                     │ • Best for: Mixed query types                        │
├─────────────────────┼──────────────────────────────────────────────────────┤
│ 4. Corrective RAG   │ • Evaluates retrieval quality                        │
│                     │ • Takes corrective actions when needed               │
│                     │ • Best for: Unreliable knowledge bases               │
├─────────────────────┼──────────────────────────────────────────────────────┤
│ 5. Adaptive RAG     │ • Dynamically selects strategy                       │
│                     │ • Adapts to query complexity                         │
│                     │ • Best for: Diverse query workloads                  │
├─────────────────────┼──────────────────────────────────────────────────────┤
│ 6. Modular RAG      │ • Component-based architecture                       │
│                     │ • Easy to customize and extend                       │
│                     │ • Best for: Production systems                       │
├─────────────────────┼──────────────────────────────────────────────────────┤
│ 7. Agentic RAG      │ • Agent decides actions dynamically                  │
│                     │ • Can use tools and iterate                          │
│                     │ • Best for: Complex multi-step reasoning             │
└─────────────────────┴──────────────────────────────────────────────────────┘
