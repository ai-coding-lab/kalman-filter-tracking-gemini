# System Structure - Cyber Kalman Tracker

## Directory Structure
```
kalman-filter-tracking-gemini/
├── PROMPT.md           # Project requirements
├── README.md           # Project overview
├── CONVERSATION.md     # Development log
├── Dockerfile          # Container config
├── docker-compose.yml  # Docker compose config
├── nginx.conf          # Nginx server config
├── .gitignore          # Git ignore patterns
├── doc/                # Documentation
│   └── system-structure.md
└── src/                # Source code
    ├── index.html      # Main application
    ├── summary.html    # Summary for video
    └── narration-script.json
```

## Libraries
| Name | Version | Description |
|------|---------|-------------|
| Vanilla JS | N/A | Core logic and UI |
| Canvas API | N/A | Rendering engine |

## Container Level Data Flow
```mermaid
graph TD
    User([User Mouse]) --> WebBrowser[Web Browser]
    subgraph Docker Container
        Nginx[Nginx Server]
        SourceCode[(src/ Files)]
        Nginx --> SourceCode
    end
    WebBrowser <--> Nginx
```

## Module Level Data Flow
```mermaid
graph LR
    Input[Mouse Event] --> Noise[Gaussian Noise Generator]
    Noise --> Observation[Observation Vector z]
    Observation --> KF[Kalman Filter]
    KF --> Predict[Predict Step]
    Predict --> Update[Update Step]
    Update --> State[State Estimate x]
    State --> Render[Canvas Renderer]
    State --> HUD[HUD Controller]
    KF --> Covariance[Covariance Ellipse]
    Covariance --> Render
```
