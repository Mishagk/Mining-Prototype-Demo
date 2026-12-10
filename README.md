# Mining Prototype (Demo)

**Live demo:** https://mishagk.github.io/Mining-Prototype-Demo/

A data-driven decision board prototype for an iron ore reverse flotation plant. The platform processes, cleans and structures plant data through medallion layers (bronze, silver, gold) to keep traceability of data quality and prepare features for modeling. Its views go from a high-level process overview down to detailed exploration.

It includes an ML **virtual sensor** (virtual tag) that estimates % silica in the concentrate between delayed lab results, so process behavior can be understood before lab measurements arrive. The model is tracked against a simple baseline (repeating the last lab value), and SHAP feature-impact explanations are shown behind each estimate.

Built from a human product vision with AI-assisted development (Claude Code).

> This repository publishes a **static snapshot** of the application only. The source code is not shared. The demo uses a public dataset; it is not a real industry engagement.

## Technologies

- **Backend:** Python, FastAPI
- **Frontend:** React (npm)
- **Data:** DuckDB, SQLMesh, medallion layers (bronze, silver, gold)
- **Modeling:** CatBoost, SHAP
- **Optional:** local LLM assistant
- **Development:** AI-assisted with Claude Code

## Dataset

Oliveira, E. M. (2017). *Quality Prediction in a Mining Process* [Dataset]. Kaggle. https://www.kaggle.com/datasets/edumagalhaes/quality-prediction-in-mining-process
