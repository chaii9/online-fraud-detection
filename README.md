# Vehicle Maintenance Predictor

A Random Forest classification project with a Gradio web interface. It predicts
the `Maintenance_Required` target from vehicle telemetry and maintenance features.

## Project structure
- `data/vehicle_maintenance_dataset.csv` — included dataset
- `src/app.py` — preprocessing, model training, evaluation and Gradio app
- `requirements.txt` — Python dependencies

## Run locally
```bash
python -m venv .venv
# Windows: .venv\\Scripts\\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python src/app.py
```
Open the local URL printed by Gradio.

## Dataset / target
The app uses `Maintenance_Required` as the target. `Vehicle_ID` is excluded
from training because it is an identifier. Missing values are imputed inside
the training pipeline, and categorical values are one-hot encoded.

## Notes
This is an educational machine-learning demo, not a substitute for a
professional vehicle inspection. Evaluate it on representative data before use.
