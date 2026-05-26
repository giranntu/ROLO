# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

ROLO (Recurrent YOLO) — a Python ML research project for simultaneous object detection and tracking using YOLO + LSTM. See `README.md` for full description.

### Architecture

- **Legacy code** (`utils/ROLO_utils.py`, `ROLO_demo_test.py`, `experiments/`, `heatmap/`, `MOLO/`): Python 2 syntax, uses deprecated TensorFlow 0.x API (`from tensorflow.models.rnn import rnn, rnn_cell`). Cannot run on Python 3 or modern TensorFlow without porting.
- **Modernized code** (`update/utils/`, `update/src/`): Python 3 compatible utilities and TF modules.
- **Unit tests** (`update/unit_test/`): Python 3 compatible tests for the `update/utils/` modules.

### Dependencies

Installed via pip: `numpy`, `scipy`, `opencv-python-headless`, `matplotlib`, `tensorflow-cpu`. No `requirements.txt` exists in the repo.

### Running tests

```bash
# Tests that pass (Python 3 compatible, no external data needed):
cd update/unit_test && python3 test_utils_natural_sort.py
cd update/unit_test && python3 test_utils_convert_coord.py
```

### Known issues

1. **Python 2/3 incompatibility in `test_utils_io_folder.py`**: `create_dummy_files_in_folder()` uses `io.FileIO` with `file.write("Hello!")` — requires `b"Hello!"` on Python 3. This affects `test_utils_io_folder.py`, `test_utils_io_file.py`, and `test_utils_io_list.py`.
2. **Hardcoded paths**: `test_utils_io_coord.py`, `test_utils_dataset.py` reference `/home/ngh/dev/...` (author's machine) and require the OTB benchmark dataset.
3. **Legacy scripts**: All scripts in the root directory and `experiments/` use Python 2 `print` statements and the deprecated `tensorflow.models.rnn` API. They require TensorFlow ~0.x-1.x and cannot run on modern TensorFlow 2.x.
4. **No linter config**: The project has no linting configuration (no `.flake8`, `pyproject.toml`, `setup.cfg`, etc.).
5. **Benchmark data required for demos**: The main ROLO demo scripts need downloaded benchmark data (`benchmark/DATA/`) and model weights (`weights/YOLO_small.ckpt`) from URLs in the README.
