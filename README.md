# Thermodynamic Design of Staged Packed-Bed Reactors

**Chemical engineering portfolio project — Nicolás Forero Parra**

A reproducible Python model of a reversible exothermic catalytic reaction in a four-stage adiabatic packed-bed reactor train with interstage cooling. The project combines reaction engineering, thermodynamics, numerical methods, and process design sensitivity analysis.

## Engineering question

How much conversion can be obtained by cooling the process stream between adiabatic reactors, and what is the associated thermal duty?

## Key results

| Reactor | Outlet temperature (K) | Cumulative conversion | Interstage cooling duty (kW) |
| --- | ---: | ---: | ---: |
| 1 | 474.23 | 29.04% | 6.075 |
| 2 | 445.52 | 53.29% | 5.074 |
| 3 | 422.94 | 73.78% | 4.287 |
| 4 | 397.05 | 89.96% | — |

- Overall conversion: **89.96%**, versus 29.04% in one adiabatic reactor.
- Total intermediate cooling requirement: **15.44 kW** (thermal duty).
- Four-stage conversion decreases to approximately **73.11%** when the intercooler outlet temperature increases from 300 K to 350 K, under the modeled assumptions.
- Numerical checks verify energy conservation, stoichiometry, stage continuity and the equilibrium constraint.

The notebook generates the equilibrium and adiabatic operating diagram when executed.

## Sensitivity analysis

The notebook generates the conversion and cooling-duty sensitivity plots when executed.

## Methods

1. Stoichiometric model for A + B ⇌ C + D with equimolar feed.
2. Temperature-dependent equilibrium via the integrated van't Hoff equation.
3. Adiabatic steady-state energy balance.
4. Nonlinear solution of conversion using SciPy's bracketed Brent method.
5. Validation via physical constraints and textbook partial-answer benchmarks.
6. Scenario analysis across 1–4 reactors and six cooling set points (300–350 K).

## Reproduce the analysis

Open [staged_pbr_design.ipynb](staged_pbr_design.ipynb) in Google Colab or Jupyter and run all cells. No external data are required. For a local Jupyter environment:

```bash
python -m pip install -r requirements.txt
jupyter notebook staged_pbr_design.ipynb
```

## Files

| File | Purpose |
| --- | --- |
| `staged_pbr_design.ipynb` | Documented computational notebook |
| `baseline_results.csv` | Simulated baseline results |
| `sensitivity.csv` | Simulated design scenarios |
| `figures/` | Generated locally when the notebook is run |
| `requirements.txt` | Python dependencies |

## Scope and limitations

This is a thermodynamic feasibility model based on supplied textbook inputs, not a validated plant digital twin or an equipment sizing calculation. It assumes ideal behavior, constant heat capacities, steady-state operation and no pressure drop. Catalyst kinetics, utility sizing, heat-transfer area, equipment costs, and plant data are outside scope. All case results and scenario data are simulated.

## Reference

H. Scott Fogler, *Elements of Chemical Reaction Engineering*, problem P11-9A (edition not specified in the supplied exercise). The implementation, validation and sensitivity study are original work developed from the supplied problem.
