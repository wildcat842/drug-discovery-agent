drug-discovery-agent/
│
├── frontend/
│   ├── shiny-app/
│   │   ├── app.R
│   │   ├── ui.R
│   │   ├── server.R
│   │   ├── react-chat/
│   │   │   ├── package.json
│   │   │   ├── src/
│   │   │   │   ├── App.jsx
│   │   │   │   ├── ChatWindow.jsx
│   │   │   │   ├── MessageBubble.jsx
│   │   │   │   ├── api.js
│   │   │   └── vite.config.js
│   │   └── www/
│   │       └── react_bundle.js
│   │
│   └── README.md
│
├── backend/
│   ├── main.py
│   ├── routers/
│   │   ├── chat.py
│   │   ├── solver.py
│   │   ├── data_loader.py
│   ├── services/
│   │   ├── llm_openai.py
│   │   ├── llm_claude.py
│   │   ├── problem_agent.py
│   └── models/
│       ├── problem.py
│       ├── request.py
│       ├── response.py
│
├── data/
│   ├── bio_local/
│   │   ├── dataset1/
│   │   ├── dataset2/
│   │   └── papers/
│   └── problems/
│       ├── problem_set.json
│
├── docs/
│   ├── architecture.md
│   ├── api_spec.md
│   └── planning.md
│
├── scripts/
│   ├── run_backend.sh
│   ├── run_shiny.sh
│
├── .env.example
└── README.md
