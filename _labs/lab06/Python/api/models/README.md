# Python model board

The Lab 6 Python API can't answer a request without a trained model. This folder holds that model. It's a `pins` board made with `board_folder()`, and the vetiver model is pinned here as `penguin_model`.

```
models/
└── penguin_model/
    ├── 20251224T142035Z-c115b/
    │   ├── data.txt
    │   └── penguin_model.joblib
    └── 20260618T104900Z-91fdd/
        ├── data.txt
        └── penguin_model.joblib
```

## What's in the board

Each timestamped folder is one version of the pin. The `penguin_model.joblib` file is the fitted model. The `data.txt` file holds its metadata (hash, prototype data, and required packages).

## How the model is made

`model.py` fits a linear regression that predicts penguin body mass from bill length, species, and sex. Each time we rerun it, a new version lands in this board.

## How the API and container use it

`mod-api.py` reads the board from `MODEL_PATH`, which defaults to `models/`. The `Dockerfile` copies this folder into the image and sets `MODEL_PATH=/app/models`.

Running the container with `-v "$(pwd)/models":/app/models` mounts the local folder over that copy. A new version then reaches the API without a rebuild.

## Why it's tracked in git

The repo's `.gitignore` ignores every `models/` folder except this one and the R board. That way a fresh clone can build and run the Lab 6 containers.

See [Python API in a container](https://mjfrigaard.github.io/do4ds-labs/py-api-docker.html) for the full walkthrough.
