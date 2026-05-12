This tutorial explains how to run prepDyn using Docker. The Docker image already includes all dependencies required to run prepDyn, including Python, MAFFT, and the necessary Python libraries.

# 1. Install Docker

To install Docker, visit:

[Docker Desktop](https://www.docker.com/products/docker-desktop/)

After installation, open a terminal and test whether Docker is working correctly:

```bash
docker --version
```

---

# 2. Download the Docker image

Download the latest prepDyn container image:

```bash
docker pull ghcr.io/dnakamuraz/prepdyn:latest
```

---

# 3. Prepare your local directory

Suppose your local directory has the following structure:

```text
project/
├── data/
├── output/
└── ex1.1_input.csv
```

Docker containers are isolated from your local machine. To allow prepDyn to access input files and write output files locally, we mount the local directory into the container using the parameter `-v`.

We also use the parameter `-w` to define the working directory inside the container. This allows all file paths to be written relative to the mounted directory.

General structure:

```bash
docker run --rm \
    -v LOCAL_DIRECTORY:/data \
    -w /data \
    ghcr.io/dnakamuraz/prepdyn:latest \
    COMMAND
```

Explanation of parameters:

| Parameter | Description |
|---|---|
| `--rm` | Automatically removes the container after execution |
| `-v` | Mounts a local directory into the container |
| `-w` | Sets the working directory inside the container |
| `/data` | Directory visible inside the container |

On Linux/macOS, the current directory can be mounted using:

```bash
-v "$(pwd)":/data
```

All files written inside `/data` in the container will be saved locally in your mounted directory.

---

# 4. Running prepDyn

## 4.1 Simple example (no partitioning)

The following command downloads sequences from GenBank, trims invariant columns and orphan nucleotide blocks shorter than 10 bp at terminal positions, identifies terminal missing data as `?`, and writes all output files locally.

```bash
docker run --rm \
    -v "$(pwd)":/data \
    -w /data \
    ghcr.io/dnakamuraz/prepdyn:latest \
    python src/prepDyn.py \
        --GB_input ex1.1_input.csv \
        --output_file output/ex1.1 \
        --del_inv T \
        --orphan_method integer \
        --orphan_threshold 10 \
        --partitioning_method None \
        --log T
```

Output files will be written to:

```text
./output/
```

---

## 4.2 Equal-length partitioning: round 1

The following example preprocesses the alignment using one round of equal-length partitioning.

```bash
docker run --rm \
    -v "$(pwd)":/data \
    -w /data \
    ghcr.io/dnakamuraz/prepdyn:latest \
    python src/prepDyn.py \
        --input_file ex1.2_input.fasta \
        --output_file output/ex1.2e \
        --partitioning_method equal \
        --partitioning_round 1 \
        --log T
```

This partitions the sequences into two fragments separated by one pound-sign (`#`) column.

---

## 4.3 Equal-length partitioning: round 2

Additional rounds of partitioning can be performed iteratively.

```bash
docker run --rm \
    -v "$(pwd)":/data \
    -w /data \
    ghcr.io/dnakamuraz/prepdyn:latest \
    python src/prepDyn.py \
        --input_file ex1.2_input.fasta \
        --output_file output/ex1.3e \
        --partitioning_method equal \
        --partitioning_round 2 \
        --log T
```

Round 2 divides the sequences into three equal-length partitions.

This process can continue until tree costs obtained in POY or PhyG become stationary.