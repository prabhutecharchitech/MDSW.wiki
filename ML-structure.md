Here is the complete `churn-ml/` project matching every folder and component from the original structure, with working code across all modules, configs, tests, and entry points.

---

## Full Project Tree

```text
churn-ml/
├── configs/
│   ├── base.yaml
│   ├── data/
│   │   └── default.yaml
│   ├── model/
│   │   └── logistic.yaml
│   └── train/
│       └── default.yaml
├── docker/
│   ├── Dockerfile.train
│   └── Dockerfile.serve
├── docs/
│   └── adr-001-model-choice.md
├── infra/
│   └── pipeline.yaml
├── notebooks/
│   └── 01_eda.ipynb
├── scripts/
│   ├── train.py
│   ├── evaluate.py
│   └── batch_predict.py
├── src/
│   └── churn_ml/
│       ├── __init__.py
│       ├── config.py
│       ├── data/
│       │   ├── __init__.py
│       │   └── loader.py
│       ├── features/
│       │   ├── __init__.py
│       │   └── transforms.py
│       ├── models/
│       │   ├── __init__.py
│       │   └── classifier.py
│       ├── training/
│       │   ├── __init__.py
│       │   └── trainer.py
│       ├── inference/
│       │   ├── __init__.py
│       │   └── predictor.py
│       └── utils/
│           ├── __init__.py
│           ├── logging.py
│           └── seed.py
├── tests/
│   ├── conftest.py
│   ├── unit/
│   │   └── test_features.py
│   └── integration/
│       └── test_pipeline.py
├── pyproject.toml
└── Makefile

```

---

## 1. Root Files

### `pyproject.toml`

```toml
[build-system]
requires = ["setuptools>=68.0"]
build-backend = "setuptools.build_meta"

[project]
name = "churn-ml"
version = "0.1.0"
requires-python = ">=3.10"
dependencies = [
    "pandas>=2.0",
    "scikit-learn>=1.3",
    "pydantic>=2.0",
    "pyyaml>=6.0",
    "joblib>=1.3",
]

[project.optional-dependencies]
dev = ["pytest>=7.4", "ruff>=0.4", "mypy>=1.8"]

[tool.setuptools.packages.find]
where = ["src"]

[tool.pytest.ini_options]
testpaths = ["tests"]

```

### `Makefile`

```makefile
install:
	pip install -e ".[dev]"

lint:
	ruff check src tests scripts
	mypy src

test:
	pytest

train:
	python scripts/train.py --config configs/base.yaml

evaluate:
	python scripts/evaluate.py --config configs/base.yaml

predict:
	python scripts/batch_predict.py --config configs/base.yaml

```

---

## 2. Configs (`configs/`)

### `configs/base.yaml`

```yaml
data_config: "configs/data/default.yaml"
model_config: "configs/model/logistic.yaml"
train_config: "configs/train/default.yaml"
artifacts:
  model_path: "artifacts/model.joblib"
  predictions_path: "artifacts/predictions.csv"

```

### `configs/data/default.yaml`

```yaml
target_col: "churn"
test_size: 0.2

```

### `configs/model/logistic.yaml`

```yaml
max_iter: 200
c: 1.0

```

### `configs/train/default.yaml`

```yaml
seed: 42

```

---

## 3. Core Package (`src/churn_ml/`)

*(Create empty `__init__.py` files in `src/churn_ml/`, `data/`, `features/`, `models/`, `training/`, `inference/`, and `utils/`.)*

### `src/churn_ml/config.py`

```python
from pathlib import Path
import yaml
from pydantic import BaseModel


class DataConfig(BaseModel):
    target_col: str
    test_size: float


class ModelConfig(BaseModel):
    max_iter: int = 200
    c: float = 1.0


class TrainConfig(BaseModel):
    seed: int = 42


class ArtifactsConfig(BaseModel):
    model_path: Path
    predictions_path: Path


class AppConfig(BaseModel):
    data: DataConfig
    model: ModelConfig
    train: TrainConfig
    artifacts: ArtifactsConfig


def _read_yaml(path: str | Path) -> dict:
    with open(path, "r", encoding="utf-8") as f:
        return yaml.safe_load(f)


def load_config(base_path: str | Path) -> AppConfig:
    base = _read_yaml(base_path)
    return AppConfig(
        data=DataConfig(**_read_yaml(base["data_config"])),
        model=ModelConfig(**_read_yaml(base["model_config"])),
        train=TrainConfig(**_read_yaml(base["train_config"])),
        artifacts=ArtifactsConfig(**base["artifacts"]),
    )

```

### `src/churn_ml/utils/logging.py`

```python
import logging


def get_logger(name: str) -> logging.Logger:
    logging.basicConfig(
        level=logging.INFO,
        format="%(asctime)s | %(levelname)s | %(name)s | %(message)s",
    )
    return logging.getLogger(name)

```

### `src/churn_ml/utils/seed.py`

```python
import random
import numpy as np


def set_seed(seed: int) -> None:
    random.seed(seed)
    np.random.seed(seed)

```

### `src/churn_ml/data/loader.py`

```python
import pandas as pd
from sklearn.model_selection import train_test_split


def load_dataset() -> pd.DataFrame:
    return pd.DataFrame({
        "tenure_months": [1, 24, 3, 48, 12, 36, 2, 60, 6, 30],
        "monthly_charges": [80.0, 50.0, 90.0, 45.0, 70.0, 55.0, 85.0, 40.0, 75.0, 60.0],
        "churn": [1, 0, 1, 0, 0, 0, 1, 0, 1, 0],
    })


def split_data(df: pd.DataFrame, target_col: str, test_size: float, seed: int):
    X = df.drop(columns=[target_col])
    y = df[target_col]
    return train_test_split(X, y, test_size=test_size, random_state=seed)

```

### `src/churn_ml/features/transforms.py`

```python
import pandas as pd


def build_features(df: pd.DataFrame) -> pd.DataFrame:
    out = df.copy()
    out["total_spend_est"] = out["tenure_months"] * out["monthly_charges"]
    return out[["tenure_months", "monthly_charges", "total_spend_est"]]

```

### `src/churn_ml/models/classifier.py`

```python
from sklearn.linear_model import LogisticRegression
from churn_ml.config import ModelConfig


def create_model(cfg: ModelConfig, seed: int) -> LogisticRegression:
    return LogisticRegression(C=cfg.c, max_iter=cfg.max_iter, random_state=seed)

```

### `src/churn_ml/training/trainer.py`

```python
from pathlib import Path
import joblib
from sklearn.metrics import accuracy_score
from churn_ml.config import AppConfig
from churn_ml.data.loader import load_dataset, split_data
from churn_ml.features.transforms import build_features
from churn_ml.models.classifier import create_model
from churn_ml.utils.logging import get_logger
from churn_ml.utils.seed import set_seed

logger = get_logger(__name__)


def run_training(cfg: AppConfig) -> float:
    set_seed(cfg.train.seed)
    df = load_dataset()
    X_train, X_test, y_train, y_test = split_data(
        df, cfg.data.target_col, cfg.data.test_size, cfg.train.seed
    )

    X_train_feat = build_features(X_train)
    X_test_feat = build_features(X_test)

    model = create_model(cfg.model, cfg.train.seed)
    model.fit(X_train_feat, y_train)

    acc = float(accuracy_score(y_test, model.predict(X_test_feat)))
    Path(cfg.artifacts.model_path).parent.mkdir(parents=True, exist_ok=True)
    joblib.dump(model, cfg.artifacts.model_path)

    logger.info("Saved model to %s (test accuracy: %.2f)", cfg.artifacts.model_path, acc)
    return acc


def evaluate_model(cfg: AppConfig) -> float:
    model = joblib.load(cfg.artifacts.model_path)
    df = load_dataset()
    _, X_test, _, y_test = split_data(
        df, cfg.data.target_col, cfg.data.test_size, cfg.train.seed
    )
    acc = float(accuracy_score(y_test, model.predict(build_features(X_test))))
    logger.info("Evaluation accuracy: %.2f", acc)
    return acc

```

### `src/churn_ml/inference/predictor.py`

```python
from pathlib import Path
import joblib
import pandas as pd
from churn_ml.features.transforms import build_features


def predict_batch(df: pd.DataFrame, model_path: str | Path) -> pd.DataFrame:
    model = joblib.load(model_path)
    features = build_features(df)
    out = df.copy()
    out["churn_pred"] = model.predict(features)
    return out

```

---

## 4. Entry Points (`scripts/`)

### `scripts/train.py`

```python
import argparse
from churn_ml.config import load_config
from churn_ml.training.trainer import run_training


def main() -> None:
    parser = argparse.ArgumentParser()
    parser.add_argument("--config", default="configs/base.yaml")
    args = parser.parse_args()
    run_training(load_config(args.config))


if __name__ == "__main__":
    main()

```

### `scripts/evaluate.py`

```python
import argparse
from churn_ml.config import load_config
from churn_ml.training.trainer import evaluate_model


def main() -> None:
    parser = argparse.ArgumentParser()
    parser.add_argument("--config", default="configs/base.yaml")
    args = parser.parse_args()
    evaluate_model(load_config(args.config))


if __name__ == "__main__":
    main()

```

### `scripts/batch_predict.py`

```python
import argparse
from pathlib import Path
from churn_ml.config import load_config
from churn_ml.data.loader import load_dataset
from churn_ml.inference.predictor import predict_batch


def main() -> None:
    parser = argparse.ArgumentParser()
    parser.add_argument("--config", default="configs/base.yaml")
    args = parser.parse_args()

    cfg = load_config(args.config)
    df = load_dataset().drop(columns=[cfg.data.target_col])
    preds = predict_batch(df, cfg.artifacts.model_path)

    Path(cfg.artifacts.predictions_path).parent.mkdir(parents=True, exist_ok=True)
    preds.to_csv(cfg.artifacts.predictions_path, index=False)


if __name__ == "__main__":
    main()

```

---

## 5. Tests (`tests/`)

### `tests/conftest.py`

```python
import pandas as pd
import pytest


@pytest.fixture
def sample_customers() -> pd.DataFrame:
    return pd.DataFrame({
        "tenure_months": [1, 24, 3, 48, 12, 36, 2, 60, 6, 30],
        "monthly_charges": [80.0, 50.0, 90.0, 45.0, 70.0, 55.0, 85.0, 40.0, 75.0, 60.0],
        "churn": [1, 0, 1, 0, 0, 0, 1, 0, 1, 0],
    })

```

### `tests/unit/test_features.py`

```python
from churn_ml.features.transforms import build_features


def test_build_features_adds_total_spend(sample_customers):
    result = build_features(sample_customers)
    assert "total_spend_est" in result.columns
    assert result["total_spend_est"].iloc[0] == 80.0

```

### `tests/integration/test_pipeline.py`

```python
from churn_ml.config import AppConfig, ArtifactsConfig, DataConfig, ModelConfig, TrainConfig
from churn_ml.inference.predictor import predict_batch
from churn_ml.training.trainer import run_training


def test_train_and_predict_end_to_end(tmp_path, sample_customers):
    model_path = tmp_path / "model.joblib"
    cfg = AppConfig(
        data=DataConfig(target_col="churn", test_size=0.2),
        model=ModelConfig(max_iter=100, c=1.0),
        train=TrainConfig(seed=42),
        artifacts=ArtifactsConfig(
            model_path=model_path,
            predictions_path=tmp_path / "preds.csv",
        ),
    )

    run_training(cfg)
    assert model_path.exists()

    preds = predict_batch(sample_customers.drop(columns=["churn"]), model_path)
    assert len(preds) == len(sample_customers)
    assert "churn_pred" in preds.columns

```

---

## 6. Ops, Docs & Exploration Stubs

* **`docker/Dockerfile.train`**
```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY pyproject.toml .
COPY src/ src/
COPY configs/ configs/
COPY scripts/ scripts/
RUN pip install --no-cache-dir .
CMD ["python", "scripts/train.py", "--config", "configs/base.yaml"]

```


* **`docker/Dockerfile.serve`**
```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY pyproject.toml .
COPY src/ src/
COPY configs/ configs/
COPY scripts/ scripts/
RUN pip install --no-cache-dir .
CMD ["python", "scripts/batch_predict.py", "--config", "configs/base.yaml"]

```


* **`docs/adr-001-model-choice.md`**
```markdown
# ADR 001: Baseline Classifier
- **Context:** Need a fast, interpretable baseline for customer churn.
- **Decision:** Use scikit-learn `LogisticRegression` wrapped in `src/churn_ml/models/classifier.py`.

```


* **`infra/pipeline.yaml`**
```yaml
name: churn-training-pipeline
steps:
  - name: train
    command: python scripts/train.py --config configs/base.yaml
  - name: evaluate
    command: python scripts/evaluate.py --config configs/base.yaml

```


* **`notebooks/01_eda.ipynb`**
```json
{
 "cells": [
  {
   "cell_type": "code",
   "execution_count": null,
   "metadata": {},
   "outputs": [],
   "source": ["from churn_ml.data.loader import load_dataset\n", "load_dataset().head()"]
  }
 ],
 "metadata": {},
 "nbformat": 4,
 "nbformat_minor": 5
}

```

```
-------------------------------------------------------------------
Setup explained
-------------------------------------------------------------------
```


Here are the config, setup, and format files with their exact content preserved, paired with clear explanations of how they work and what the unfamiliar terms mean.

---

## `pyproject.toml`

This is the standard modern Python project configuration file. It defines how your project is packaged, what libraries it requires, and how developer tools (`pytest`, `ruff`, `mypy`) behave.

```toml
[build-system]
requires = ["setuptools>=68.0"]
build-backend = "setuptools.build_meta"

[project]
name = "churn-ml"
version = "0.1.0"
requires-python = ">=3.10"
dependencies = [
    "pandas>=2.0",
    "scikit-learn>=1.3",
    "pydantic>=2.0",
    "pyyaml>=6.0",
    "joblib>=1.3",
]

[project.optional-dependencies]
dev = ["pytest>=7.4", "ruff>=0.4", "mypy>=1.8"]

[tool.setuptools.packages.find]
where = ["src"]

[tool.pytest.ini_options]
testpaths = ["tests"]

```

### What Key Sections Mean

* **`[build-system]`:** Tells `pip` and build tools which packaging library (`setuptools`) is needed to turn this folder into an installable Python package.
* **`[project]`:** Sets the package name (`churn-ml`), version, minimum Python version, and runtime `dependencies` needed just to run the code.
* **`[project.optional-dependencies]` (`dev`):** Extra packages only needed during development (testing, linting, type checking), not required in production.
* **`[tool.setuptools.packages.find]` (`where = ["src"]`):** Tells `setuptools` to look inside `src/` for importable Python packages (`churn_ml`).
* **`[tool.pytest.ini_options]`:** Configures `pytest` defaults, such as looking for tests in the `tests` directory.

---

## `Makefile`

A `Makefile` defines shortcuts (`targets`) for repetitive shell commands so everyone on the team runs the exact same commands.

```makefile
install:
	pip install -e ".[dev]"

lint:
	ruff check src tests scripts
	mypy src

test:
	pytest

train:
	python scripts/train.py --config configs/base.yaml

evaluate:
	python scripts/evaluate.py --config configs/base.yaml

predict:
	python scripts/batch_predict.py --config configs/base.yaml

```

### What `pip install -e ".[dev]"` Does

* **`pip install`:** Installs your project into the active Python environment so any file or script can do `from churn_ml...` without manually adjusting `PYTHONPATH`.
* **`.` (dot):** Refers to the current project directory (where `pyproject.toml` lives).
* **`-e` (editable mode):** Links Python directly to your live source files in `src/churn_ml/` instead of copying them into `site-packages`. When you edit code in `src/`, changes take effect immediately without reinstalling.
* **`[dev]`:** Also installs the optional `dev` dependencies (`pytest`, `ruff`, `mypy`) listed in `pyproject.toml`.

---

## YAML Config Files (`configs/`)

YAML files store settings separately from Python code so you can change hyperparameters, thresholds, or file paths without editing code.

### `configs/base.yaml`

Points to the sub-configs for each part of the workflow and defines output artifact paths.

```yaml
data_config: "configs/data/default.yaml"
model_config: "configs/model/logistic.yaml"
train_config: "configs/train/default.yaml"
artifacts:
  model_path: "artifacts/model.joblib"
  predictions_path: "artifacts/predictions.csv"

```

### `configs/data/default.yaml`

Holds dataset-level settings such as which column is the prediction target and the train/test split ratio.

```yaml
target_col: "churn"
test_size: 0.2

```

### `configs/model/logistic.yaml`

Holds model-specific hyperparameters (`max_iter` and regularization strength `c`).

```yaml
max_iter: 200
c: 1.0

```

### `configs/train/default.yaml`

Holds training run settings, such as the random `seed` for reproducibility.

```yaml
seed: 42

```

---

## Pipeline Config (`infra/pipeline.yaml`)

Describes the sequence of steps in an automated workflow/pipeline and the commands each step runs.

```yaml
name: churn-training-pipeline
steps:
  - name: train
    command: python scripts/train.py --config configs/base.yaml
  - name: evaluate
    command: python scripts/evaluate.py --config configs/base.yaml

```

---

## Dockerfiles (`docker/`)

Dockerfiles are recipes for building container images—isolated environments containing the OS, Python, dependencies, and code so runs behave consistently across machines.

### `docker/Dockerfile.train`

Builds a container image configured to run the training script by default.

```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY pyproject.toml .
COPY src/ src/
COPY configs/ configs/
COPY scripts/ scripts/
RUN pip install --no-cache-dir .
CMD ["python", "scripts/train.py", "--config", "configs/base.yaml"]

```

### `docker/Dockerfile.serve`

Builds a container image configured to run batch inference (`batch_predict.py`) by default.

```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY pyproject.toml .
COPY src/ src/
COPY configs/ configs/
COPY scripts/ scripts/
RUN pip install --no-cache-dir .
CMD ["python", "scripts/batch_predict.py", "--config", "configs/base.yaml"]

```

---

## Notebook JSON (`notebooks/01_eda.ipynb`)

Jupyter notebooks (`.ipynb`) are stored under the hood as JSON text files rather than plain `.py` scripts.

```json
{
 "cells": [
  {
   "cell_type": "code",
   "execution_count": null,
   "metadata": {},
   "outputs": [],
   "source": ["from churn_ml.data.loader import load_dataset\n", "load_dataset().head()"]
  }
 ],
 "metadata": {},
 "nbformat": 4,
 "nbformat_minor": 5
}

```

### What `"cells"` (and Related Fields) Mean

* **`"cells"`:** A JSON list containing every block (cell) in the notebook from top to bottom.
* **`"cell_type"`:** Whether that block is `"code"` (executable Python) or `"markdown"` (formatted notes/text).
* **`"source"`:** The actual lines of code or text inside that cell, stored as an array of strings.
* **`"execution_count"`:** The run number shown next to the cell (`[1]`, `[2]`, etc.), or `null` if it hasn't been executed / outputs were cleared.
* **`"outputs"`:** Saved results produced when the cell ran (tables, plots, text, or errors).
* **`"nbformat"` / `"nbformat_minor"`:** The notebook file format version (`4.5`) used by Jupyter tools to parse the JSON.