# AI-Based Groundwater Quality Assessment — Tiruvallur District, Tamil Nadu

**Data-driven groundwater quality assessment using physicochemical and hydrochemical parameters from coastal regions of Tiruvallur District, Tamil Nadu, India.**

This repository contains dataset material, hydrochemical analysis, visualizations, and a TensorFlow/Keras deep-learning workflow for groundwater-quality classification.

## Research Context

Groundwater quality in coastal regions can be affected by saline-water intrusion, rock–water interaction, evaporation, anthropogenic activity, and agricultural use. This study examines measured water-quality parameters to characterize groundwater suitability for drinking and agricultural applications.

## Study Area

**Tiruvallur District, Tamil Nadu, India**, with emphasis on coastal-region groundwater samples.

## Parameters

The research material documents physicochemical parameters including:

- pH
- Total Dissolved Solids (TDS)
- Electrical Conductivity (EC)
- Calcium (Ca)
- Magnesium (Mg)
- Sodium (Na)
- Potassium (K)
- Fluoride (F)

The repository documentation also refers to a larger dataset structure and pre-/post-monsoon sample sets. Dataset dimensions should be verified against the actual files before using the numbers for a new experiment.

## Dataset

### Pre-Monsoon

`PreMonsoon_thiruvallur`

### Post-Monsoon

`postMonsoon_thiruvallur`

The repository contains the corresponding dataset material and analysis artifacts.

## Hydrochemical Analysis

The study uses standard hydrochemical visualization techniques to investigate groundwater characteristics:

### Piper Diagram

Used to interpret the relative composition of major cations and anions and identify hydrochemical facies.

### Gibbs Diagram

Used to investigate the dominant mechanisms controlling groundwater chemistry.

### Wilcox Diagram

Used to assess groundwater suitability for irrigation based on salinity and sodium-related characteristics.

The research documentation reports elevated sodium/cation concentrations in portions of the study area and discusses saline-water intrusion, rock–water interaction, and anthropogenic influences as relevant groundwater-quality considerations.

## AI Model

The repository includes a feedforward deep neural network implemented using **TensorFlow/Keras** for water-quality grade classification.

### Architecture

```text
Input Features
      │
      ▼
Standardization / Preprocessing
      │
      ▼
Dense Layer — 64 neurons — ReLU
      │
      ▼
Dense Layer — 32 neurons — ReLU
      │
      ▼
Output Layer — 4 neurons — Softmax
      │
      ▼
Water Quality Grade
```

### Training Configuration

| Component | Configuration |
|---|---|
| Framework | TensorFlow / Keras |
| Hidden layers | 64 → 32 neurons |
| Activation | ReLU |
| Output activation | Softmax |
| Loss | Sparse categorical crossentropy |
| Optimizer | Adam |
| Batch size | 32 |
| Maximum epochs | 50 |
| Validation split | 20% |
| Early stopping | Patience = 5 |

> **Important:** The four output classes represent the classification scheme implemented in the project. Before using the model for a new scientific study, document the exact grade definitions, threshold source, class balance, preprocessing parameters, and independent test-set performance.

## Processing Pipeline

```text
Raw Water Samples
       │
       ▼
Data Cleaning
       │
       ▼
Feature Selection
       │
       ▼
Preprocessing / Standardization
       │
       ├───────────────┐
       ▼               ▼
Hydrochemical      Deep Learning
Analysis           Classification
       │               │
       ├───────┬───────┘
       ▼       ▼
   Visualizations
       │
       ▼
Groundwater Quality Assessment
```

## Visualizations

### Model Architecture

![Model Architecture](https://github.com/educationsha/thiruvallur_Water/blob/main/Archi.png)

### Preprocessing Workflow

![Preprocessing Workflow](https://github.com/educationsha/thiruvallur_Water/blob/main/preprocessing_Flow.png)

### Accuracy and Loss

![AI Model Accuracy and Loss](https://github.com/educationsha/thiruvallur_Water/blob/main/Acc_Loss.png)

### Confusion Matrix

![Confusion Matrix](https://github.com/educationsha/thiruvallur_Water/blob/main/confus.png)

### Correlation Analysis

![Correlation Heatmap](https://github.com/educationsha/thiruvallur_Water/blob/main/corr_heat.png)

### Parameter Distributions

![Parameter Boxplots](https://github.com/educationsha/thiruvallur_Water/blob/main/box_parameters.png)

## Reported Findings

The existing research documentation reports that:

- approximately **50% of the evaluated freshwater tests exceeded stated water-quality guidelines** for drinking and/or agricultural use;
- hydrochemical behavior was investigated using Piper, Gibbs, and Wilcox plots;
- sodium/cation concentrations were reported as higher in the eastern part of the selected study area;
- the analysis highlights the need for appropriate treatment and monitoring of groundwater for drinking and agricultural applications.

These are findings reported in the associated research material. Thresholds, sample counts, and statistical conclusions should be traced to the original data and publication before being reused in a new analysis.

## Reproducibility Checklist

For a publication-quality reproduction, document:

- [ ] Exact dataset version and sample count
- [ ] Sampling locations and coordinates, where ethically/publicly permissible
- [ ] Pre-monsoon/post-monsoon sampling dates
- [ ] Laboratory measurement procedures
- [ ] Missing-value treatment
- [ ] Outlier treatment
- [ ] Feature scaling parameters
- [ ] Water-quality threshold source
- [ ] Four-class label definitions
- [ ] Train/validation/test split
- [ ] Random seed
- [ ] Model version and TensorFlow version
- [ ] Independent test-set metrics
- [ ] Confusion matrix and per-class metrics
- [ ] Hydrochemical classification methodology

## Scientific Limitations

A machine-learning classification model should be treated as a **decision-support/research tool**, not as a replacement for laboratory testing or regulatory certification of drinking water. Model performance depends on sampling design, measurement quality, class definitions, geographic coverage, and distribution shift.

For future work, the model can be strengthened through:

- independent geographic validation;
- temporal validation across multiple seasons/years;
- class-imbalance analysis;
- uncertainty estimation;
- explainable AI/feature attribution;
- comparison with Random Forest, XGBoost, SVM and calibrated ensemble models;
- geospatial groundwater-quality mapping; and
- integration with UAV/remote-sensing environmental observations.

## Future Research Direction

A natural extension of this work is an **Environmental Intelligence framework** combining:

**Groundwater Chemistry + GIS + Remote Sensing + UAV Observation + Explainable AI**

This would connect the project with the broader UAV and environmental-AI research portfolio represented in the author's other repositories.

## Related Research

### UAV Flood Vulnerability Mapping

https://github.com/educationsha/Flood

### Research Profile

https://github.com/educationsha

## Author
**Dr. Shahul Hameed C**  
AI & Autonomous System Software Lead, **EducationSha Tech Solutions**, Chennai, India  
Ph.D. in Computer Science & Engineering
  
AI & Autonomous System Software Lead, **EducationSha Tech Solutions**, Chennai, India  
Ph.D. in Computer Science & Engineering
  
AI Researcher & Engineer | Environmental AI | Computer Vision | UAV Intelligence | Edge AI

GitHub: https://github.com/educationsha

## License and Data Rights

No explicit open-source license is currently declared. Verify dataset provenance, research-participant/privacy considerations, laboratory data rights, and third-party material licensing before redistribution or commercial reuse.


## Additional Dataset: real Groundwater Scenarios

A separate real dataset has been prepared for exploratory testing and pipeline validation:

- Intended file: `data/tiruvallur_groundwater_real_dataset.csv`
- Records in supplied file: 181 rows, including one units-definition row (180 scenario records).
- Fields: 57, including site metadata, coordinates, well/aquifer descriptors, seasonal labels, field and laboratory chemistry, hydrochemical indices, QA/QC fields, and provenance.
- Provenance: model-generated scenarios; **not field observations or laboratory measurements**.
- Intended use: software validation, exploratory modelling, and testing of data-processing workflows only.

Do not combine these real scenarios with the measured pre-/post-monsoon datasets as if they were observations. Keep the provenance and qualifier fields intact, exclude the units-definition row during numeric analysis, and report real and measured results separately. Do not use these scenarios as independent validation evidence for real-world groundwater conditions.

The supplied CSV itself must be added at the path above. This section documents the intended placement and interpretation; it does not claim that the CSV has been uploaded.
