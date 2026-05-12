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
└── output/
```

Using `nano` or other text editor, create an example CSV file called `data.csv` containing GenBank accession numbers:

```bash
Voucher,12S,CYTB
MZUSPField 1451,KU184037,NA
CFBH 5915,AY843669,AY843913
MACN 37791,AY843569,AY843791
MNRJ 50124,KU184024,MT824112
USNM 303032,AY549322,AY549375
USNM 303036,AY549338,AY549391
AF 414,AY843641,AY843878
CFBH 5642,AY843676,AY843919
AMNH-A 165163,AY549321,AY843826
MHNLS 20324,MG596776,NA
QCAZ 41826,JX155817/JX155844,NA
SIUC-H 6924,AY843650,AY843890
QCAZ 16704,AY563625,AY843925
Hyloxalus sylvaticus,EU342706/DQ501988,NA
```

Now, your local directory has the following structure:

```text
project/
├── data/
├── output/
└── data.csv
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
    ghcr.io/dnakamuraz/prepdyn:latest \
    python src/prepDyn.py \
        --GB_input data.csv \
        --output_file data/el0 \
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
        --input_file data/el0.fas \
        --output_file output/el1 \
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