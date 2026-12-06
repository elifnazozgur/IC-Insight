# IC Insight

**Machine Learning-Based Routing Congestion and Thermal Hotspot Prediction with Placement Optimization for VLSI Physical Design**

🌐 **Project website:** [ic-insight.github.io/ic-insight](https://ic-insight.github.io/ic-insight/) &nbsp;·&nbsp; 🖥️ **Live demo:** _coming soon_ &nbsp;·&nbsp; 📄 **Reports:** [docs/](docs/)

TOBB University of Economics and Technology (TOBB ETÜ), Department of Computer Engineering
BİL/YAP 495–496 Graduation Project, 2026–2027

---

## About

IC Insight predicts routing congestion and thermal hotspots of placed digital standard-cell designs before routing, and uses these predictions to improve the placement locally. The system follows a **predict → improve → verify** loop:

1. **Graph-to-image features:** the placed design is rasterized into G × G × K grid maps (cell, pin and net density, RUDY, Pin-RUDY, macro mask, power maps).
2. **Prediction:** baselines (Random Forest / XGBoost), FCN and U-Net models predict congestion and thermal risk maps and hotspot regions.
3. **Optimization:** local placement changes (cell inflation, greedy / simulated annealing search, legalization) minimize J = αC + βT + γΔHPWL.
4. **Verification:** original and improved placements are compared with OpenROAD global routing, HPWL, legality checks and thermal recomputation.
5. **Visualization:** a local CLI and a hosted Streamlit web demo.

Data: CircuitNet-N14 (primary), N28 (fallback); OpenROAD-flow-scripts (ORFS) designs when raw placement data are needed. Thermal labels are **simulated reference maps** (2D steady-state solver, checked against HotSpot), not measured chip temperatures.

## Team

| Member | Main responsibilities |
|---|---|
| Elif Naz Özgür | Graph-to-image rasterization, ORFS flow, thermal reference, ablation studies |
| Arjen Tüysüz | Prediction models, data reading and splitting, prediction–optimization integration |
| Ece Gamze Ergün | Optimization formulation, Stage A optimization, OpenROAD verification |
| Melike Korkmaz | Baselines, metrics, user interface, progress tracking |

**Advisor:** Res. Asst. Dr. Muhammed Yılmaz

## Documents

| Stage | Folder |
|---|---|
| Project Proposal | [docs/proposal](docs/proposal/) |
| Project Specifications Report | [docs/specifications](docs/specifications/) |
| Analysis Report | [docs/analysis](docs/analysis/) |
| PKE Plan | [docs/pke-plan](docs/pke-plan/) |
| High-Level Design Report | [docs/high-level-design](docs/high-level-design/) |
| Project Website | [ic-insight.github.io/ic-insight](https://ic-insight.github.io/ic-insight/) ([docs/website](docs/website/)) |

## Repository structure

```
docs/            course deliverables, one folder per stage
src/ic_insight/  Python package, one subpackage per HLD subsystem (BİL 496)
tests/           unit and integration tests (BİL 496)
configs/         YAML run configurations
notebooks/       Colab / Kaggle training notebooks
samples/         bundled ORFS samples (aes, ibex) for the demo
data/            local data cache (git-ignored)
docker/          Dockerfile based on the official ORFS image
```

### Subsystems (High-Level Design, Section 3.2)

| Layer | Subsystem | Package |
|---|---|---|
| Presentation | CLI Front End | `ic_insight.cli` |
| Presentation | Web Demo UI | `ic_insight.web_demo` |
| Application | Workflow Orchestrator | `ic_insight.orchestrator` |
| Processing | Data Ingestion | `ic_insight.ingestion` |
| Processing | Graph-to-Image Rasterizer | `ic_insight.rasterizer` |
| Processing | Thermal Reference | `ic_insight.thermal` |
| Processing | Model Training and Evaluation | `ic_insight.training` |
| Processing | Risk Prediction | `ic_insight.prediction` |
| Processing | Placement Optimization | `ic_insight.optimization` |
| Processing | Verification | `ic_insight.verification` |
| Infrastructure | Artifact and Run Store | `ic_insight.store` |
| Infrastructure | External Interface Gateway | `ic_insight.gateway` |

## Status

BİL 495 (Fall 2026) covers analysis and design; **no implementation yet**. Implementation follows in BİL 496.

## Installation and usage

_To be added in BİL 496._ A third party will be able to run the sample flow by following only this README.

## Model limitations

_To be added in BİL 496._ Predictions are advisory: they do not replace detailed routing, DRC or signoff, and thermal maps are simulated references, not measured temperatures.

## Licenses

The project's own code is released under the [BSD 3-Clause License](LICENSE). Third-party datasets, tools and example designs keep their own licenses; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

| Component | License |
|---|---|
| CircuitNet dataset and code | BSD 3-Clause (downloaded from the official source, not re-hosted) |
| OpenROAD, OpenROAD-flow-scripts | BSD 3-Clause |
| OpenSTA | GPL-3.0-or-later or commercial (not copied or reused) |
| Yosys / KLayout | ISC / GPL-3.0-or-later (used as separate programs via the official image) |
| ORFS example designs | aes: BSD-style (ASICS World Services); ibex: Apache 2.0 (lowRISC); gcd: no license file, not copied |
| HotSpot | Permissive license of the University of Virginia (offline validation only) |
| Python libraries | BSD-style, Apache 2.0 and MIT |
