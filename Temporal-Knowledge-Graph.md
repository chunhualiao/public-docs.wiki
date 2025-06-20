quadruples include time (subject, relation, object, timestamp).

```mermaid
graph LR
  subgraph User Query
    A[Image]
    B[Text / Speech]
    C[GPS&nbsp;+&nbsp;Time<br>(Metadata)]
  end

  subgraph Uni-modal Encoders
    A --> V[Vision Encoder]
    B --> T[Text Encoder]
    C --> M[Metadata Embedder]
  end

  subgraph Multimodal Transformer Model<br>(early-concat self-attention)
    V --> F[JointFeat\nfusion]:::mtm
    T --> F
    M --> F
  end

  subgraph Temporal Knowledge Graph
    K[TKG Lookup & Embedding]:::tkg
  end
  F -- contextual query --> K
  K -- enriched triples --> F

  subgraph Reasoning & Ranking
    R[α·MTM + β·NLP + γ·TKG<br>(Table 1 scoring)]:::rank
  end
  F --> R

  subgraph Decoder-only LLM / NLP
    D[Generative Decoder]:::dec
  end
  R --> D
  D --> O[Natural-language Answer<br>+ maps / routes]

  O -. feedback .->|sensor updates,<br>user ratings| V
  O -. feedback .-> K

  classDef mtm fill:#ffe0cc,stroke:#c37b00;
  classDef tkg fill:#e0ecff,stroke:#3366cc;
  classDef rank fill:#e7ffe7,stroke:#2e8b57;
  classDef dec fill:#fff6d6,stroke:#d4a017;
```