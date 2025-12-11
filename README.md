# Model_Inferance

YOLO inference notebook that runs a trained Ultralytics model on sample videos or images and writes annotated results to `output/yolo_results`. The repo ships with a pre-trained weight file under `models/Best_Model`.

## Project layout
- `inferance.ipynb` — Jupyter notebook that loads the YOLO model and runs inference.
- `models/Best_Model/model_v2.0.0.pt` (plus .onnx/.engine variants) — trained weights.
- `videos/` and `images/` — drop input media here; sample video `241203095056.mp4` is included.
- `output/yolo_results/results/` — annotated outputs (e.g., `241203095056.avi`).

## Requirements
- Python 3.8+ recommended.
- Dependencies: `ultralytics` (installs YOLO). Install extras like `notebook` if you want to run the notebook UI.

Install into a virtual environment (Windows example):
```powershell
python -m venv .venv
.venv\Scripts\activate
pip install ultralytics notebook
```

## Running inference (notebook)
1. Activate the virtual environment.
2. Launch Jupyter and open `inferance.ipynb`:
   ```powershell
   jupyter notebook
   ```
3. Update the `model_dir`, `input_video`, or `input_image` variables if needed, then run the cells. Results are saved under `output/yolo_results/results/`.

## Running inference (scripted)
Run the same logic from the terminal without Jupyter:
```powershell
python - <<'PY'
from ultralytics import YOLO

model = YOLO("models/Best_Model/model_v2.0.0.pt")  # change path if you swap weights
input_video = "videos/241203095056.mp4"            # or set input_image instead

results = model.predict(
    input_video,
    save=True,
    project="output/yolo_results",
    name="results",
    exist_ok=True,
)
print("Saved outputs to output/yolo_results/results")
PY
```

## Notes
- GPU is used if available; otherwise YOLO runs on CPU (slower).
- Keep input media in `videos/` or `images/` and ensure the model path matches the weights you want to run.
- Outputs overwrite prior runs only if `name` matches and `exist_ok=True`; change `name` to keep separate runs.
