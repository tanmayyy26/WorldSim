# Setup & Installation Guide

## System Requirements

- **OS**: Windows 10+, macOS 10.15+, or Linux (Ubuntu 18.04+)
- **Python**: 3.8 or higher
- **Node.js**: 16.x or higher
- **npm**: 8.x or higher
- **RAM**: 8GB minimum (16GB recommended for training)
- **GPU**: CUDA 11.8+ (for faster training)

---

## Backend Setup

### 1. Python Environment

```bash
# Navigate to project root
cd c:\path\to\worldsim

# Create virtual environment
python -m venv venv

# Activate virtual environment
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate
```

### 2. Install Dependencies

```bash
# Navigate to backend
cd backend

# Install required packages
pip install -r requirements.txt

# (Optional) Install PyTorch with CUDA support for GPU acceleration
# For CUDA 12.1:
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu121

# For CPU only:
pip install torch torchvision torchaudio
```

### 3. Verify Installation

```bash
python -c "import torch; print(f'PyTorch {torch.__version__}'); print(f'GPU available: {torch.cuda.is_available()}')"
python -c "import pettingzoo; print(f'PettingZoo installed')"
```

---

## Frontend Setup

### 1. Dashboard (Main App)

```bash
# Navigate to dashboard
cd frontend/apps/dashboard

# Install dependencies
npm install

# Start development server
npm run dev
# Opens at http://localhost:5173/

# Build for production
npm run build
```

### 2. Analytics Dashboard

```bash
cd frontend/apps/analytics
npm install
npm run dev
# Opens at http://localhost:5174/
```

### 3. India Regional Dashboard

```bash
cd frontend/apps/india-regional
npm install
npm run dev
# Opens at http://localhost:5175/
```

---

## Running the Simulation

### Training Mode

```bash
cd backend

# Run standard MAPPO training
python training/mappo.py

# Run India-specific training (10 state agents)
python training/India_Module.py

# With verbose output
python training/India_Module.py --verbose
```

### Analysis & Visualization

```bash
# Start Jupyter notebook server
cd backend/notebooks
jupyter notebook

# Open WorldSim_Backend.ipynb for analysis
```

---

## Data Setup

### Downloading Datasets

```bash
# Optional: Run data collection script
python scripts/download_datasets.py

# Or manually:
# 1. Global Precipitation: https://data.unodc.org/
# 2. Trade Data: https://data.worldbank.org/
# 3. Regional Data: https://censusindia.gov.in/
```

### Data Processing

```bash
# Merge India regional data
cd backend/data
python India_Data_Merger.py

# Run data integration pipeline
python data_integration.py
```

---

## Configuration

### Environment Variables

Create a `.env` file in the project root:

```bash
# .env
PYTHONPATH=backend/
NODE_ENV=development
REACT_APP_API_URL=http://localhost:8000
CUDA_VISIBLE_DEVICES=0
```

### Python Configuration

Edit `backend/training/mappo.py` for training parameters:

```python
# Training hyperparameters
N_EPISODES = 500
EPISODE_LENGTH = 100
N_AGENTS = 10
LEARNING_RATE_ACTOR = 1e-4
LEARNING_RATE_CRITIC = 5e-4
GAMMA = 0.99
GAE_LAMBDA = 0.95
CLIP_RATIO = 0.2
```

### Frontend Configuration

Edit `frontend/apps/dashboard/vite.config.ts`:

```typescript
export default defineConfig({
  define: {
    __API_URL__: JSON.stringify(process.env.REACT_APP_API_URL || 'http://localhost:8000'),
  },
})
```

---

## Troubleshooting

### Python Issues

**Issue**: `ModuleNotFoundError: No module named 'torch'`
```bash
# Solution: Verify venv activation and reinstall
pip install --upgrade torch
```

**Issue**: `CUDA out of memory`
```bash
# Solution: Reduce batch size in training config
# Or use CPU instead
export CUDA_VISIBLE_DEVICES=-1
```

### Node/NPM Issues

**Issue**: `npm ERR! code ERESOLVE`
```bash
# Solution: Use legacy peer deps
npm install --legacy-peer-deps
```

**Issue**: Port already in use (5173)
```bash
# Solution: Kill process or specify different port
npm run dev -- --port 5174
```

### Environment Issues

**Issue**: `venv not activating`
```bash
# PowerShell (Windows):
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
venv\Scripts\Activate.ps1
```

---

## Development Workflow

### Code Formatting

```bash
# Backend (Python)
pip install black flake8
black backend/
flake8 backend/

# Frontend (TypeScript/JavaScript)
npm run lint
npm run lint -- --fix
```

### Running Tests

```bash
# Backend tests (if available)
pytest backend/

# Frontend tests
npm run test
npm run test -- --ui  # With UI
```

### Git Workflow

```bash
# Create feature branch
git checkout -b feature/my-feature

# Make changes and format
black backend/
npm run lint -- --fix

# Commit
git commit -m "feat: add feature description"

# Push
git push origin feature/my-feature
```

---

## Docker Setup (Optional)

Create `Dockerfile` for containerization:

```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY backend/requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY backend/ .

CMD ["python", "training/mappo.py"]
```

Build and run:
```bash
docker build -t worldsim-backend .
docker run -it worldsim-backend
```

---

## Production Deployment

### Backend

```bash
# Build distribution
python -m build

# Or package as Docker image
docker build -t worldsim-backend:v1.0 .
docker push your-registry/worldsim-backend:v1.0
```

### Frontend

```bash
# Build production bundle
npm run build

# Test build locally
npm run preview

# Deploy to hosting (e.g., Vercel, Netlify)
# Follow provider's deployment guide
```

---

## Support

For setup issues:
- Check Python/Node versions: `python --version`, `node --version`
- Review error logs carefully
- Try reinstalling packages: `pip install --upgrade -r requirements.txt`
- Clear npm cache: `npm cache clean --force`

---

**Last Updated**: March 2026
