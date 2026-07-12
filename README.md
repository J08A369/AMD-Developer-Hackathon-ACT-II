# AMD-Developer-Hackathon-ACT-II
Hybrid Router Agent  Hybrid Router Agent is a lightweight and token-efficient AI routing system developed for the AMD Developer Hackathon: ACT II. The project intelligently routes tasks between local processing and the Fireworks API to achieve a balance between accuracy, execution speed, and token efficiency.

Architecture
Input Tasks
      │
      ▼
Hybrid Router
      │
      ├── Local Sentiment Analysis
      │        │
      │        ▼
      │   Direct Response
      │
      └── Fireworks API
               │
               ▼
       Complex AI Inference
               │
               ▼
        Output Results JSON

Project Goals
Maximize task accuracy.
Minimize token consumption.
Reduce API usage whenever reliable local inference is possible.
