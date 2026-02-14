# Copilot Instructions for Cognitive Firewall

## Project Overview
This is a data science project developing a cognitive firewall system using clustering and weight sensitivity analysis. The project follows a structured ML pipeline with synthetic data generation, feature engineering, baseline scoring, clustering validation, and dashboard export.

## Project Architecture

### Data Pipeline
- **Raw Data** (`data/raw/`): Source datasets
- **Interim** (`data/interim/`): Processed intermediate datasets
- **Processed** (`data/processed/`): Final cleaned data for modeling

### Notebook Workflow (Sequential Execution Order)
1. **01_synthetic_generation.ipynb**: Generate synthetic cognitive firewall datasets
2. **02_feature_engineering.ipynb**: Transform raw features, create derived metrics
3. **03_score_baseline.ipynb**: Establish baseline performance metrics
4. **04_clustering_validation.ipynb** *(fix filename extension)* : Validate clustering approaches
5. **05_weight_sensitivity.ipynb**: Analyze model sensitivity to weight parameters
6. **06_export_for_dashboard.ipynb**: Prepare results for visualization dashboard

### Dependencies
- **Core ML**: pandas, numpy, scikit-learn
- **Visualization**: matplotlib
- **Testing**: pytest
- **Development**: jupyter

## Key Conventions

### Naming Patterns
- Notebooks use zero-padded numbering (`01_`, `02_`, etc.) to enforce execution order
- Data files should follow: `{stage}_{description}_{version}.csv` (e.g., `raw_synthetic_v1.csv`)
- Intermediate outputs: save to `data/interim/` before final processing

### Data Handling
- Always load from `data/raw/` and write processed output to `data/interim/` or `data/processed/`
- Use pandas for tabular data; persist with `to_csv(index=False)` unless indices are meaningful
- Include data validation checks after loading (shape, nulls, dtypes)

### Notebook Practices
- Start with import cell, followed by config/constants
- Set `np.random.seed(42)` for reproducibility in data generation notebooks
- Use markdown cells to document analysis intent and findings
- Save intermediate results for downstream notebooks
- Avoid hardcoded paths; use relative paths from project root
- **Critical**: Notebooks are mostly empty scaffolds; agents must implement core logic

## Critical Workflows

### Running the Full Pipeline
Execute notebooks sequentially in numerical order. Each notebook saves outputs for the next stage:
```
# From project root:
jupyter nbconvert --to notebook --execute 01_synthetic_generation.ipynb
jupyter nbconvert --to notebook --execute 02_feature_engineering.ipynb
# ... continue through 06
```

### Testing
- Use `pytest` for validation functions
- Place tests for utilities in a `tests/` directory if created
- Run: `pytest` (discovers `test_*.py` files)

### Feature Development
- New features should be added in `02_feature_engineering.ipynb`
- Document the feature's purpose and calculation method
- Validate against baseline metrics from `03_score_baseline.ipynb`

## Integration Points

### Model Evaluation Flow
1. **Baseline** (03): Establish control metrics (accuracy, clustering quality)
2. **Validation** (04): Test clustering approaches against baseline
3. **Sensitivity** (05): Measure impact of weight parameter changes
4. **Export** (06): Prepare results with all relevant metrics for dashboard

### Expected Outputs
- Processed data: `data/processed/*.csv`
- Model artifacts: Serialized metrics/models for dashboard consumption
- Visualizations: Saved figures for embedded dashboard display

## Project-Specific Patterns

### Weight Sensitivity Analysis
This project emphasizes weight parameter sensitivity. Document:
- Which weights affect which metrics
- Performance variance across weight ranges
- Optimal weight ranges discovered

### Synthetic Data Generation
Use deterministic random seeds for reproducibility:
- Set `np.random.seed(42)` at notebook start
- Document synthetic data assumptions and parameters

## Quick Reference

| Task | Location | Command |
|------|----------|---------|
| Add features | `02_feature_engineering.ipynb` | Edit cells, save output |
| Check baseline | `03_score_baseline.ipynb` | Review comparison metrics |
| Test clustering | `04_clustering_validation.ipynb` | Run validation cells |
| Analyze weights | `05_weight_sensitivity.ipynb` | Adjust weight ranges, rerun |
| Export results | `06_export_for_dashboard.ipynb` | Execute full notebook |

## Guidelines for AI Agents

1. **Preserve notebook order**: Don't rearrange or rename `01_-06_` sequence
2. **Maintain data lineage**: Always document what data flows between notebooks
3. **Follow sequential dependencies**: Later notebooks depend on earlier outputs
6. **Fix notebook filename**: `04_clustering_validation.ipyn` must be renamed to `.ipynb` extension
7. **Implement missing workflows**: Most notebooks are scaffolds; implement full end-to-end pipeline
8. **Empty directories**: `src/` and `scripts/` are not used; keep all logic in notebooks per project structure
4. **Document synthetic assumptions**: If modifying `01_`, clearly note data distribution changes
5. **Validate metrics consistency**: Changes to features should be tested against baseline
