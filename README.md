# Data Engineering Zoomcamp labs

I learn by running a small experiment and writing down what I understand. My first [DataTalksClub Zoomcamp](https://github.com/DataTalksClub/data-engineering-zoomcamp) exercise asks a practical question. When a script runs inside a container, where does its output go?

## Follow a month through the pipeline

From the repository root with [uv](https://docs.astral.sh/uv/) and Python 3.13, run

```bash
cd docker-workshop/pipeline
uv run --locked --no-dev python pipeline.py 4
uv run --locked --no-dev python -c "import pandas as pd; print(pd.read_parquet('output_4.parquet'))"
```

[The script](docker-workshop/pipeline/pipeline.py) converts its first argument to an integer and assigns it to both rows of a small pandas DataFrame. Here’s the data read back from `output_4.parquet` in that directory.

| day | num_passengers | month |
| --- | --- | --- |
| 1 | 3 | 4 |
| 2 | 4 | 4 |

The month also determines the filename. A second run with the same number replaces that file. There’s no calendar range check.

## Keep the file after a Docker run

With a running Docker engine, stay in `docker-workshop/pipeline`. The [Dockerfile](docker-workshop/pipeline/Dockerfile) sets `/code` as the working directory and runs `python pipeline.py` as its entry point. Pass only the month after the image name.

```bash
docker build -t zoomcamp-month .
docker run --name month-demo zoomcamp-month 4
docker cp month-demo:/code/output_4.parquet ./from-container.parquet
docker rm month-demo
```

The copy happens before removing the stopped container. Using `--rm` on the first run would discard the file along with it.

The [Docker workshop](docker-workshop/) also contains file-reading experiments and a taxi-data notebook. Orchestration, analytics engineering and streaming are later study goals. This example needs neither a database nor a dataset download.

[MIT license](LICENSE)
