# 🌍 WorldSim: Multi-Agent Adaptive Regional Simulation

A sophisticated platform for simulating adaptive regional dynamics under resource scarcity, climate variation, and international trade interactions using Multi-Agent Reinforcement Learning (MARL).

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Project Structure](#project-structure)
- [Tech Stack](#tech-stack)
- [Quick Start](#quick-start)
- [Architecture](#architecture)
- [Data Integration](#data-integration)
- [Documentation](#documentation)
- [License](#license)

---

## 🎯 Overview

**WorldSim** is an advanced simulation platform that combines:

- 🌧️ **Climate Modeling**: Global precipitation patterns and environmental shocks
- 💰 **Economic Systems**: International trade networks and resource distribution
- 🤖 **AI Governance**: Multi-Agent Proximal Policy Optimization (MAPPO) for adaptive regional policies
- 📊 **Interactive Dashboards**: Real-time visualization and scenario analysis

The system simulates 10+ regional agents competing for resources while navigating climate variability, trade dependencies, and policy decisions.

---

## ✨ Features

### Core Capabilities
✅ Multi-agent reinforcement learning with MAPPO algorithm  
✅ Dynamic climate and precipitation modeling using Markov chains  
✅ Bilateral trade network generation from real-world data  
✅ GAE-Lambda advantage estimation and PPO clipping  
✅ Centralized critic with decentralized actor architecture  
✅ Real-time simulation visualization dashboards  
✅ Region-specific analysis (India state-level focus available)  

### Datasets Integrated
- 🌐 Global Precipitation (OEMC/UNODC)
- 📊 UN Comtrade - Global commodity trade statistics
- 🏦 World Bank development indicators
- 🗺️ International trade databases

---

## 📁 Project Structure

```
worldsim/
├── backend/                          # Python simulation & training
│   ├── simulation/                   # Core simulation engines
│   │   ├── petting_zoo.py           # PettingZoo multi-agent environment
│   │   └── merged.py                # Combined simulation logic
│   │
│   ├── training/                     # MAPPO training modules
│   │   ├── mappo.py                 # MAPPO algorithm (fixed v2)
│   │   ├── India_Module.py          # India-specific trainer
│   │   └── MAPPO-MAML.py            # Meta-learning variant
│   │
│   ├── data/                         # Data processing & datasets
│   │   ├── climate_markov.py        # Markov chain climate modeling
│   │   ├── data_integration.py      # Data pipeline integration
│   │   ├── India_Data_Merger.py     # Regional data consolidation
│   │   └── worldsim_final_sample.csv # Sample dataset
│   │
│   ├── notebooks/                    # Jupyter analysis notebooks
│   │   └── WorldSim_Backend.ipynb   # Backend analysis & visualization
│   │
│   └── requirements.txt              # Python dependencies
│
├── frontend/                         # TypeScript/React dashboards
│   ├── apps/
│   │   ├── dashboard/               # Main interactive dashboard
│   │   │   ├── src/
│   │   │   ├── package.json
│   │   │   └── vite.config.ts
│   │   │
│   │   ├── analytics/               # Extended analytics dashboard
│   │   │   ├── src/
│   │   │   └── package.json
│   │   │
│   │   └── india-regional/          # India state-level dashboard
│   │       ├── src/
│   │       └── package.json
│   │
│   └── shared-components/           # (Recommended) Shared UI library
│
├── docs/                            # Documentation
│   ├── ARCHITECTURE.md              # System architecture details
│   ├── SETUP.md                     # Installation & setup guide
│   ├── DATA_SOURCES.md              # Data source documentation
│   └── API.md                       # API reference (if applicable)
│
├── scripts/                         # Utility scripts
│   ├── setup_env.ps1               # Environment setup (PowerShell)
│   └── download_datasets.py         # Dataset acquisition
│
├── .github/
│   └── workflows/                   # CI/CD pipelines
│       ├── test.yml
│       └── deploy.yml
│
├── Data_collection.txt              # Data collection notes
├── n8n-workflow/                    # n8n automation workflows
├── .gitignore
├── LICENSE
└── README.md                        # This file
```

---

## 🛠️ Tech Stack

### Backend
| Component | Technology | Version |
|-----------|-----------|---------|
| **ML Framework** | PyTorch | Latest |
| **Multi-Agent Environment** | PettingZoo | - |
| **Simulation** | gymnasium, NetworkX | - |
| **Data Processing** | NumPy, Pandas, scikit-learn | - |
| **Notebooks** | Jupyter | - |

### Frontend
| Component | Technology | Version |
|-----------|-----------|---------|
| **Framework** | React 18 | 18.x |
| **Language** | TypeScript | 5.x |
| **Build Tool** | Vite | 7.3.0+ |
| **Styling** | TailwindCSS | 3.x |
| **UI Components** | Radix UI | Latest |
| **Animations** | GSAP | 3.12+ |
| **Charts** | Chart.js / Recharts | Latest |

### DevOps
- **Node.js**: v16+ recommended
- **Python**: 3.8+
- **Package Manager**: npm (frontend), pip (backend)

---

## 🚀 Quick Start

### Prerequisites
- Node.js v16+ and npm
- Python 3.8+
- Git

### Frontend Setup

```bash
# Navigate to frontend app
cd frontend/apps/dashboard

# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build
```

**Access at**: `http://localhost:5173/`

### Backend Setup

```bash
# Navigate to backend
cd backend

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run training
python training/mappo.py

# Or for India-specific training
python training/India_Module.py
```

### Running Jupyter Analysis

```bash
jupyter notebook notebooks/
# Open WorldSim_Backend.ipynb
```

---

## 🏗️ Architecture

### System Design

```
┌─────────────────────────────────────────┐
│         Interactive Frontend            │
│  (Dashboard | Analytics | India-Region) │
└──────────────┬──────────────────────────┘
               │ HTTP REST/WebSocket
┌──────────────▼──────────────────────────┐
│     Backend API (FastAPI/Flask)         │
│    (Optional - Recommended Addition)    │
└──────────────┬──────────────────────────┘
               │
┌──────────────▼──────────────────────────┐
│  Simulation Engine (PettingZoo AEC)     │
│  - 10+ Regional Agents                  │
│  - Markov Climate Model                 │
│  - Trade Network Dynamics               │
└──────────────┬──────────────────────────┘
               │
┌──────────────▼──────────────────────────┐
│   MAPPO Training Loop                   │
│  - Centralized Critic                   │
│  - Decentralized Actors                 │
│  - Parameter Sharing                    │
│  - GAE-Lambda Advantage                 │
└─────────────────────────────────────────┘
```

### Agent Architecture

**Decentralized Actor**
- Input: 74-dimensional state observation (regional metrics)
- Output: Policy actions (resource allocation decisions)
- Shared weights across all agents

**Centralized Critic**
- Input: Concatenated observations from all agents
- Output: Value estimate for advantage calculation
- Sees global state for better value estimation

---

## 📊 Data Integration

### Data Sources

| Dataset | Source | Purpose | Variables |
|---------|--------|---------|-----------|
| **Global Precipitation** | OEMC Hackathon / UNODC | Climate variability | Rainfall, drought patterns |
| **Trade Statistics** | UN Comtrade | Economic networks | Imports, exports, commodities |
| **Development Data** | World Bank | Regional economics | GDP, population, infrastructure |
| **Regional Data** | India Census | State-level dynamics | Demographics, resources |

### Data Pipeline

```
Raw Data (CSV/JSON)
        ↓
[data_integration.py] → Validation & Cleaning
        ↓
[climate_markov.py] → Stochastic Modeling
        ↓
[India_Data_Merger.py] → Consolidation
        ↓
[Simulation Environment] → Agent Training
        ↓
[Dashboard Visualization] → User Interface
```

---

## 📚 Documentation

- **[ARCHITECTURE.md](docs/ARCHITECTURE.md)** - Detailed system architecture
- **[SETUP.md](docs/SETUP.md)** - Installation and configuration
- **[DATA_SOURCES.md](docs/DATA_SOURCES.md)** - Data source details and updates

---

## 🔧 Development

### Linting & Formatting

```bash
# Frontend
cd frontend/apps/dashboard
npm run lint

# Backend (recommended: black, flake8)
pip install black flake8
black backend/
flake8 backend/
```

### Testing

```bash
# Frontend unit tests (uses Vitest)
npm run test

# Backend tests (pytest)
pytest backend/
```

### Building for Production

```bash
# Frontend
npm run build
npm run preview

# Backend
# Package as Docker image or wheel
```

---

## 🤝 Contributing

1. Create a feature branch: `git checkout -b feature/your-feature`
2. Commit changes: `git commit -am 'Add feature'`
3. Push to branch: `git push origin feature/your-feature`
4. Submit a pull request

---

## 📄 License

This project is licensed under the [MIT License](LICENSE) - see LICENSE file for details.

---

## 📞 Support & Contact

For issues, questions, or collaboration opportunities:
- 📧 Email: team@worldsim.dev
- 🐛 Report bugs via GitHub Issues
- 💬 Discussion forum: [Link to forum]

---

## 🎓 References

### Key Papers

- **MAPPO**: Yu et al. (2022) - "The Surprising Effectiveness of PPO in Cooperative Multi-Agent Games" ([arXiv:2103.01955](https://arxiv.org/abs/2103.01955))
- **PPO**: Schulman et al. (2017) - "Proximal Policy Optimization" ([arXiv:1707.06347](https://arxiv.org/abs/1707.06347))
- **GAE**: Schulman et al. (2015) - "High-Dimensional Continuous Control Using GAE" ([arXiv:1506.02438](https://arxiv.org/abs/1506.02438))

---

## 📈 Project Status

- ✅ Multi-agent RL engine operational
- ✅ Frontend dashboards ready
- ⚠️ API layer recommended (in progress)
- ⚠️ CI/CD pipelines (in progress)
- 📋 Docker containerization (planned)

---

**Last Updated**: March 2026  
**Version**: 1.0.0
