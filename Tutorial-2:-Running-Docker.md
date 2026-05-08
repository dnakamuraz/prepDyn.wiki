This tutorial explains how to run prepDyn in Docker.

## 1. Install Docker

To install Docker, visit https://www.docker.com/products/docker-desktop/. After installation, open a terminal and test: 

``docker --version``.

## 2. Download the Docker image

Download the latest container image:

``docker pull ghcr.io/dnakamuraz/prepdyn:latest``

Suppose your local directory is:

project/

├── data/

├── output/

└── ex1.1_input.csv

Docker containers are isolated from your computer. To allow prepDyn to access local files and write results locally, we mount the local directory into the container using -v. The parameter --rm automatically removes container after execution.

``docker run --rm \
    -v LOCAL_DIRECTORY:/data \
    ghcr.io/dnakamuraz/prepdyn:latest \
    COMMAND``

## 3. Run the Docker image

### 3.1 Simple example

A simple case with no partitioning:

``docker run --rm \
    -v $(pwd):/data \
    ghcr.io/dnakamuraz/prepdyn:latest \
    python src/prepDyn.py \
        --GB_input /data/ex1.1_input.csv \
        --output_file /data/output/ex1.1 \
        --del_inv T \
        --orphan_method integer \
        --orphan_threshold 10 \
        --partitioning_method None \
        --log T``

The same simple example preprocessed with Round 1 of equal-length partitioning.

``docker run --rm \
    -v $(pwd):/data \
    ghcr.io/dnakamuraz/prepdyn:latest \
    python src/prepDyn.py \
        --input_file /data/ex1.2_input.fasta \
        --output_file /data/output/ex1.2e \
        --partitioning_method equal \
        --partitioning_round 1 \
        --log T``

An so on...

``docker run --rm \
    -v $(pwd):/data \
    ghcr.io/dnakamuraz/prepdyn:latest \
    python src/prepDyn.py \
        --input_file /data/ex1.2_input.fasta \
        --output_file /data/output/ex1.3e \
        --partitioning_method equal \
        --partitioning_round 2 \
        --log T``