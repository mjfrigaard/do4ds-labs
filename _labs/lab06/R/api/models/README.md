# R model board

The Lab 6 R API can't answer a request without a trained model. This folder holds that model. It's a `pins` board made with `board_folder()`, and the vetiver model is pinned here as `penguin_model`.

```
models/
└── penguin_model/
    └── 20261130T170455Z-d2aea/
        ├── data.txt
        └── penguin_model.rds
```

## What's in the board

Each timestamped folder is one version of the pin. The `penguin_model.rds` file is the fitted model. The `data.txt` file holds its metadata (hash, description, and creation time).

## How the model is made

`model.R` fits a linear model (`lm()`) that predicts penguin body mass from bill length, species, and sex. Each time we rerun it, a new version lands in this board.

## How the API and container use it

`plumber.R` reads the board from `MODEL_PATH`, which defaults to `models/`. The `Dockerfile` doesn't copy this folder into the image. It only sets `MODEL_PATH=/data/model`.

Running the container with `-v "$(pwd)/models":/data/model` mounts the local folder at that path. The model stays outside the image, so a new version reaches the API without a rebuild.

## Why it's tracked in git

The repo's `.gitignore` ignores every `models/` folder except this one and the Python board. That way a fresh clone can build and run the Lab 6 containers.

See [R API in a container](https://mjfrigaard.github.io/do4ds-labs/r-api-docker.html) for the full walkthrough.
