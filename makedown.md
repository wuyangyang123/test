%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#2b3a4a', 'edgeLabelBackground':'#1e1e1e', 'tertiaryColor': '#1e2d3d'}}}%%
graph TB
    subgraph EngineCore [" 🎮 Match Engine Core (C++) "]
        style EngineCore fill:#1b222d,stroke:#4f8cc9,stroke-width:2px,color:#fff,rx:10,ry:10
        
        BoardSystem["<b>Board System</b><br/><i>(Data Structure)</i>"]
        MatchLogic["<b>Match / Combo Logic</b><br/><i>(Rules & Searching)</i>"]
        FSM["<b>Board State Machine (FSM)</b><br/><i>(Control & Flow)</i>"]
        
        style BoardSystem fill:#2d3b4e,stroke:#61afef,stroke-width:1.5px,color:#ffffff,rx:6,ry:6
        style MatchLogic fill:#2d3b4e,stroke:#61afef,stroke-width:1.5px,color:#ffffff,rx:6,ry:6
        style FSM fill:#3b2d4e,stroke:#c678dd,stroke-width:1.5px,color:#ffffff,rx:6,ry:6
        
        %% Internal Relations
        BoardSystem -- "Event: Grid State Changed" --> MatchLogic
        MatchLogic -- "Command: Trigger Combo/Matches" --> FSM
        FSM -- "Command: Update Cells / Drop" --> BoardSystem
    end

    %% API Connection
    EngineCore ==>|" ⚡ Event-Driven API (Observer/Callbacks) "| ViewAdapter

    subgraph ViewAdapter [" 🎨 View / Render Adapter "]
        style ViewAdapter fill:#182b25,stroke:#50a14f,stroke-width:2px,color:#fff,rx:10,ry:10
        
        RenderEngines["<b>Render Drivers</b><br/>(Cocos / Unreal / Raylib / Custom)"]
        FXEngine["<b>FX & UI Subsystem</b><br/>(Fly Dynamics / Bezier Curves)"]
        
        style RenderEngines fill:#254135,stroke:#98c379,stroke-width:1.5px,color:#ffffff,rx:6,ry:6
        style FXEngine fill:#254135,stroke:#98c379,stroke-width:1.5px,color:#ffffff,rx:6,ry:6
    end
