# 28 - Hyperbolic Portfolio TTN

## Overview
Combines **TTN optimization with hyperbolic geometry** for portfolio analysis. Uses the Poincaré disk embedding of asset correlations as the geometric prior for TTN coupling strengths, then performs full variational optimization.

## Files
| File | Description |
|------|-------------|
| `hyperbolic_portfolio_ttn.py` | Hyperbolic-TTN portfolio optimizer (~44 KB) |
| `ttn_portfolio_analysis.py` | Analysis and benchmark comparison (~42 KB) |
| `*.png` | Visualizations: correlation matrix, dendrogram, Poincaré embedding, portfolio comparison |

## Method

### Hyperbolic Geometry as Prior
1. Compute asset return correlation matrix
2. Ward linkage clustering → dendrogram → Poincaré disk positions `z_i`
3. Compute hyperbolic geodesic distances `d_ij`
4. Define TTN coupling: `J_ij = exp(-α d_ij)`

### TTN Optimization
- TTN topology matches the Ward linkage dendrogram
- Quantum rotor model with geometry-based couplings J_ij
- Variational minimization of free energy `F = ⟨H⟩ - T·S`
- Portfolio weights from ground state amplitudes

### Analysis (`ttn_portfolio_analysis.py`)
- Benchmarks: Markowitz MVO, HRP, Equal Weight
- Metrics: Sharpe ratio, max drawdown, annualized return
- Out-of-sample validation with train/test splits

## Outputs
| Output | Description |
|--------|-------------|
| Correlation matrix | Heatmap of asset correlations |
| Dendrogram | Hierarchical clustering structure |
| Poincaré disk | Hyperbolic embedding of assets |
| Portfolio comparison | Weights: TTN vs. Markowitz vs. HRP |

## Dependencies
- `numpy`, `scipy`, `pandas`
- `torch` (with CUDA)
- `matplotlib`
- `yfinance`

## Usage
```bash
python hyperbolic_portfolio_ttn.py
python ttn_portfolio_analysis.py
```
