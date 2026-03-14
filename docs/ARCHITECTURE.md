# WorldSim Architecture

## System Overview

WorldSim is a multi-layer system combining climate modeling, economic simulation, and AI-driven policy optimization.

### Layers

```
┌─────────────────────────────────────────────────────────┐
│ Presentation Layer (Frontend)                           │
│ - React dashboards for visualization                    │
│ - Interactive scenario builders                         │
│ - Real-time metric monitoring                           │
└─────────────────────────────────────────────────────────┘
              ▲                                    │
              │ WebSocket/HTTP                    │
              │                                   ▼
┌─────────────────────────────────────────────────────────┐
│ Simulation Layer (Backend)                              │
│ - PettingZoo environment (AEC pattern)                  │
│ - Climate dynamics (Markov chains)                      │
│ - Trade network modeling                                │
│ - 10+ regional agents with state/action spaces          │
└─────────────────────────────────────────────────────────┘
                    │
                    ▼
┌─────────────────────────────────────────────────────────┐
│ Learning Layer (MAPPO)                                  │
│ - Multi-agent PPO implementation                        │
│ - Centralized critic network                            │
│ - Decentralized actor networks                          │
│ - Optimized for cooperative multi-agent tasks           │
└─────────────────────────────────────────────────────────┘
                    │
                    ▼
┌─────────────────────────────────────────────────────────┐
│ Data Layer                                              │
│ - Global precipitation records (UNODC)                  │
│ - Trade statistics (UN Comtrade)                        │
│ - Development indicators (World Bank)                   │
│ - Regional demographics (Census data)                   │
└─────────────────────────────────────────────────────────┘
```

## Agent Design

### State Space (74-dimensional)
Each regional agent observes:
- Resource availability (water, food, energy)
- Climate indicators (temperature, precipitation)
- Trade relationships (import/export balances)
- Population and economic metrics
- Policy state

### Action Space
Continuous actions for:
- Resource allocation across sectors
- Trade negotiations with neighbors
- Climate adaptation investments
- Policy adjustments

### Observation → Decision Flow

```
┌─────────────────────────────────────┐
│ Regional Observations (74-dim)      │
│ - Resource stocks                   │
│ - Climate state                     │
│ - Trade positions                   │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│ Actor Network (Decentralized)       │
│ - Shared weights across agents      │
│ - Policy π(a|s)                     │
│ - Deterministic mean + stochastic   │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│ Action: [a₁, a₂, ..., aₙ]           │
│ Applied to each regional agent      │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│ Environment Step                    │
│ - Climate shock (Markov)            │
│ - Trade execution                   │
│ - Resource flows                    │
│ - Reward calculation                │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│ Critic Network (Centralized)        │
│ - Sees all observations             │
│ - Computes value V(s)               │
│ - For GAE-Lambda advantage est.      │
└─────────────────────────────────────┘
```

## Training Pipeline

```
Initialization
    ↓
┌───────────────────────────────┐
│ Episode Loop (n_episodes)     │
├───────────────────────────────┤
│  ┌─────────────────────────┐  │
│  │ Agent Selection (AEC)   │  │
│  └──────────┬──────────────┘  │
│             │                  │
│  ┌──────────▼──────────────┐  │
│  │ Actor.forward() → π,σ   │  │
│  └──────────┬──────────────┘  │
│             │                  │
│  ┌──────────▼──────────────┐  │
│  │ Sample action           │  │
│  └──────────┬──────────────┘  │
│             │                  │
│  ┌──────────▼──────────────┐  │
│  │ env.step()              │  │
│  │ - Climate dynamics      │  │
│  │ - Trade resolution      │  │
│  │ - Reward assignment     │  │
│  └──────────┬──────────────┘  │
│             │                  │
│             └──→ Trajectory    │
│                 collection     │
│                                │
│  [Repeat for all agents]       │
└───────────────────────────────┘
    ↓
┌───────────────────────────────┐
│ Advantage Computation          │
│ GAE-Lambda over trajectories   │
└────────┬────────────────────────┘
         │
         ▼
┌───────────────────────────────┐
│ Policy Update                 │
│ PPO clip objective            │
│ Entropy regularization        │
└────────┬────────────────────────┘
         │
         ▼
┌───────────────────────────────┐
│ Value Update                  │
│ MSE loss minimization         │
└────────┬────────────────────────┘
         │
         ▼
    Training Loops Complete
         │
         ▼
    Next Episode
```

## Component Details

### Simulation Environment (PettingZoo AEC)

**Why AEC (Agent-Environment Cycle)?**
- Proper sequential turn-based action resolution
- Accurate reward assignment timing
- Prevents race conditions in multi-agent systems

**Environment Dynamics:**
1. Agent selection (AEC pattern)
2. Action sampling from policy
3. Environment physical simulation
4. Trade network resolution
5. Climate shock application
6. Reward computation
7. Next agent

### Climate Modeling (Markov Process)

Transition matrix defines:
- Dry → Wet probability
- Wet → Dry probability
- Shock events (droughts, floods)

Integrated with regional precipitation data to create realistic environmental variability.

### Trade Network

- Bilateral trade relationships between agents
- Import/export balance constraints
- Commodity price dynamics
- Comparative advantage modeling

---

## Performance Characteristics

- **Training Time**: ~200-500 episodes for convergence (depending on episode length)
- **Batch Size**: Typically 2048-4096 transitions
- **Update Frequency**: Every N accumulated transitions
- **GPU Utilization**: Recommended for 10+ agents
- **Memory Footprint**: ~2-4 GB per training session

---

## Future Extensions

- [ ] Heterogeneous agent capabilities
- [ ] Coalition formation algorithms
- [ ] Curriculum learning strategies
- [ ] Multi-objective reward optimization
- [ ] Hierarchical policy learning
