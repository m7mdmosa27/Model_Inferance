# Model_Inferance

YOLO inference notebook that runs a trained Ultralytics model on sample videos or images and writes annotated results to `output/yolo_results`. The repo ships with a pre-trained weight file under `models/Best_Model`.

## Project layout
- `inferance.ipynb` — Jupyter notebook that loads the YOLO model and runs inference.
- `models/Best_Model/model_v2.0.0.pt` (plus .onnx/.engine variants) — trained weights.
- `videos/` and `images/` — drop input media here; sample video `241203095056.mp4` is included.
- `output/yolo_results/results/` — annotated outputs (e.g., `241203095056.avi`).

## Requirements
- Anaconda/Miniconda with Python 3.8+.
- VS Code (recommended editor).
- Dependencies: `ultralytics` (YOLO) and `notebook` for Jupyter.

Create and activate an isolated env with Conda, then install deps:
```powershell
conda create -n yolo-infer python=3.10 -y
conda activate yolo-infer
pip install ultralytics notebook
```

## Running inference
### Option 1: Notebook
1. Activate the Conda environment.
2. Launch Jupyter and open `inferance.ipynb`:
   ```powershell
   jupyter notebook
   ```
3. Update `model_dir`, `input_video`, or `input_image` if needed, then run the cells. Results save to `output/yolo_results/results/`.

### Option 2: VS Code
1. In VS Code, set the interpreter to the `yolo-infer` Conda env (Command Palette ? `Python: Select Interpreter`).
2. Open `inferance.ipynb` in the VS Code notebook UI and run the cells, or open the integrated terminal and run your script version.
3. Adjust `model_dir`, `input_video`, or `input_image` as needed; outputs save to `output/yolo_results/results/`.

## Script variables
If you adapt the notebook cells into a script, set these values before calling `model.predict`:
- `model_dir`: path to the YOLO weights to load (default: `models/Best_Model/model_v2.0.0.pt`).
- `input_video` or `input_image`: the media file you want to process; set one of them.
- `output_dir` / `project`: directory where outputs are written (default: `output/yolo_results`).
- `name`: run name inside the project directory (default: `results`; change to keep multiple runs).

## Notes
- GPU is used if available; otherwise YOLO runs on CPU (slower).
- Keep input media in `videos/` or `images/` and ensure the model path matches the weights you want to run.
- Outputs overwrite prior runs only if `name` matches and `exist_ok=True`; change `name` to keep separate runs.
