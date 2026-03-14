# Data Sources & Integration

## Overview

WorldSim integrates multiple global datasets to create a comprehensive simulation environment. This document details each data source, its purpose, and how it's used.

---

## 1. Global Precipitation Modeling Dataset

### Source
- **Provider**: OEMC Hackathon – Global Precipitation Modeling
- **Access**: https://data.unodc.org/
- **Format**: Raster data, CSV time series
- **Update Frequency**: Monthly/Quarterly

### Purpose in WorldSim
- Climate variability modeling
- Rainfall-driven resource fluctuations
- Drought and extreme weather event simulation
- Environmental shock generation for agents

### Technical Details
- **Variables**: 
  - Daily/monthly precipitation (mm)
  - Temperature indices
  - Evapotranspiration rates
  
- **Coverage**: Global (1-degree resolution)
- **Time Period**: 1980-Present
- **Markov Chain Integration**: Transition matrices derived from historical data

### Usage in Simulation
```python
# backend/data/climate_markov.py
# Generates climate states: DRY → WET transitions
# Probability matrix updated from precipitation patterns
climate_state_transition = [
    [0.7, 0.3],    # P(Dry→Dry), P(Dry→Wet)
    [0.4, 0.6]     # P(Wet→Dry), P(Wet→Wet)
]
```

---

## 2. Global Commodity Trade Statistics (UN Comtrade)

### Source
- **Provider**: United Nations Commodity Trade Statistics
- **Database**: UN Comtrade (https://comtrade.un.org/)
- **Format**: CSV, API access available
- **Update Frequency**: Annual

### Purpose in WorldSim
- Modeling inter-region trade relationships
- Import/export dependency analysis
- Resource exchange simulation
- Trade network construction between agents

### Technical Details
- **Variables**:
  - Bilateral trade flows (USD)
  - HS-6 commodity codes
  - Trade value and quantity
  
- **Coverage**: 200+ countries/regions
- **Time Period**: 2010-Present
- **Network Metrics**: 
  - Comparative advantage indices
  - Trade intensity ratios
  - Commodity concentration

### Usage in Simulation
```python
# Trade network modeled as weighted directed graph
# Agents exchange goods based on:
# 1. Historical bilateral trade patterns
# 2. Comparative advantage
# 3. Current resource availability
# 4. Regional policies
```

---

## 3. World Bank Development Indicators

### Source
- **Provider**: World Bank Open Data
- **Access**: https://data.worldbank.org/
- **Format**: CSV, JSON API
- **Update Frequency**: Annual

### Purpose in WorldSim
- Regional development status modeling
- Economic capacity indicators
- Infrastructure quality assessment
- Adaptive capacity metrics

### Key Indicators Used
| Indicator Code | Description | Purpose |
|---|---|---|
| NY.GDP.MKTP.CD | GDP (current USD) | Economic scale |
| SP.POP.TOTL | Total population | Resource demand |
| IC.BUS.EASE.XQ | Ease of doing business | Trade friction |
| NY.ADJ.AEDU.CD | Adjusted savings | Sustainability |
| EN.ATM.CO2E.KT | CO2 emissions | Environmental impact |
| AG.LND.AGRI.ZS | Agricultural land | Food production capacity |

### Usage in Simulation
```python
# Initial regional agent capabilities based on:
# - GDP → production capacity multiplier
# - Population → resource consumption
# - Infrastructure → trade efficiency
# - Education → learning rate adjustment
```

---

## 4. India Census & Regional Data

### Source
- **Provider**: Census of India / Ministry of Statistics
- **Access**: https://censusindia.gov.in/
- **Format**: District/State-level aggregations
- **Update Frequency**: Decennial + annual estimates

### Purpose in WorldSim
- State-agent initialization (10 Indian states)
- Regional heterogeneity modeling
- Sub-national trade pattern analysis
- Policy effectiveness measurement

### Data Collected
- **Demographics**: Population, urbanization rate, literacy
- **Agriculture**: Land area, crop production, irrigation
- **Industry**: Factory output, employment, productivity
- **Infrastructure**: Roads, electricity, water access
- **Trade**: Inter-state commerce, exports statistics

### India States Included
1. Maharashtra
2. Gujarat
3. Tamil Nadu
4. Karnataka
5. Uttar Pradesh
6. Rajasthan
7. Bihar
8. West Bengal
9. Telangana
10. Kerala

### Usage in Simulation
```python
# India_Module.py
# Specialized environment for deeper state-level analysis
# 10 agents represent major economic regional clusters
# Enhanced regional interdependencies and cultural factors
```

---

## 5. International Trade Database (Derived)

### Source
- **Base**: UN Comtrade + World Bank Trade Statistics
- **Derived**: Custom network construction
- **Format**: GraphML, adjacency matrices

### Purpose
- Bilateral trade network generation
- Economic linkage strength measurement
- Cascade effect modeling
- Policy spillover analysis

### Network Properties
- **Nodes**: 194 countries/regions
- **Edges**: 38,000+ directed trade links
- **Weights**: Annual bilateral trade value (USD millions)
- **Attributes**: Product diversity, concentration

---

## Data Processing Pipeline

### Workflow

```
Raw Data Collection
        ↓
┌─────────────────────────┐
│ Validation & Cleaning   │
│ - Missing value handling │
│ - Outlier detection     │
│ - Temporal alignment    │
└─────────────────────────┘
        ↓
┌─────────────────────────┐
│ Feature Engineering     │
│ - Normalization         │
│ - Scaling               │
│ - Dimension reduction   │
└─────────────────────────┘
        ↓
┌─────────────────────────┐
│ Model Integration       │
│ - Climate Markov chains │
│ - Trade networks        │
│ - Regional initialization│
└─────────────────────────┘
        ↓
┌─────────────────────────┐
│ Simulation Ready        │
│ - Agent parameters      │
│ - Initial conditions    │
│ - Transition matrices   │
└─────────────────────────┘
```

### Python Modules

| Module | Purpose | Input | Output |
|---|---|---|---|
| `data_integration.py` | Main pipeline orchestration | Raw CSV files | Preprocessed arrays |
| `climate_markov.py` | Climate state modeling | Precipitation records | Transition matrices |
| `India_Data_Merger.py` | Regional consolidation | Census + trade data | State profiles |

---

## Data Format Standards

### CSV Requirements
```
Columns: country_code, year, trade_value, commodity_code
Data type: int64, int32, float32, str
Missing values: NaN (will be forward-filled)
Temporal: Complete calendar years only
```

### JSON Structure (Trade Network)
```json
{
  "nodes": [
    {"id": "IND", "label": "India", "region": "Asia"}
  ],
  "edges": [
    {
      "source": "IND",
      "target": "CHN",
      "weight": 15000000000,
      "year": 2023
    }
  ]
}
```

---

## Data Access & Updates

### Manual Download

1. **Precipitation Data**:
   - Visit https://data.unodc.org/
   - Select region and date range
   - Download as CSV

2. **Trade Data**:
   - Visit https://comtrade.un.org/data
   - Select reporters, partners, products
   - Export to CSV

3. **Indicators**:
   - Visit https://data.worldbank.org/
   - Select indicators and countries
   - Download as CSV

### Automated Updates (Recommended)

```bash
# Run data crawler (if implemented)
python scripts/download_datasets.py --update-all

# Verify data integrity
python -c "from backend.data.data_integration import validate_data; validate_data()"
```

---

## Data Privacy & Attribution

- All data sources are public access
- Proper attribution required in publications
- UN Comtrade: CC0 Public Domain
- World Bank: Creative Commons 4.0
- Census of India: Government Open Data

---

## Known Limitations & Caveats

1. **Temporal Lag**: Trade data often 1-2 years behind
2. **Spatial Resolution**: Precipitation at 1° grid (111 km)
3. **Commodity Diversity**: HS-6 classification may be too detailed for aggregation
4. **India Regional**: Sub-national trade data less reliable than bilateral
5. **Climate Stationarity**: Assumes historical climate patterns remain representative

---

## Future Data Enhancements

- [ ] Real-time satellite precipitation data integration
- [ ] High-frequency trade data (monthly instead of annual)
- [ ] Supply chain complexity metrics
- [ ] Climate projection data (RCPs, SSPs)
- [ ] Social indicators (inequality, conflict)
- [ ] Migration patterns by region

---

**Last Updated**: March 2026
