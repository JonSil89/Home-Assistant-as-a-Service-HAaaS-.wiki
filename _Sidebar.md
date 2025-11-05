flowchart TD
    subgraph User["👤 User"]
        A[Prompt or Query]
    end

    subgraph LLM["🤖 Large Language Model"]
        B[LLM receives context + tools]
        C[LLM decides which tool to call]
        D[LLM executes Home Assistant tool]
    end

    subgraph HA["🏠 Home Assistant Core"]
        E[Assist API / Custom API]
        F[Tools (e.g. TimeTool, LightControl)]
        G[Entities, States, Services]
    end

    A --> B --> C --> D --> E
    E --> F --> G
    G --> F --> D --> B
