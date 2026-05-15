This tutorial explains how to run prepDyn using Docker. The Docker image already includes all dependencies required to run prepDyn, including Python, MAFFT, and the necessary Python libraries.

# 1. Install Docker

To install Docker, visit [Docker Desktop](https://www.docker.com/products/docker-desktop/). After installation, open a terminal and test whether Docker is working correctly:

```bash
docker --version
```

---

# 2. Download the Docker image

Download the latest prepDyn container image:

```bash
docker pull ghcr.io/dnakamuraz/prepdyn:latest
```

Check the list of images available:

```bash
docker images
```

---

# 3. Prepare your local directory

Using `nano` or other text editor, create an example CSV file called `data.csv`. This CSV should containing GenBank accession numbers:

```bash
Voucher,             12S,              CYTB
MZUSPField_1451,     KU184037,         NA
CFBH_5915,           AY843669,         AY843913
MACN_37791,          AY843569,         AY843791
MNRJ_50124,          KU184024,         MT824112
USNM_303032,         AY549322,         AY549375
USNM_303036,         AY549338,         AY549391
AF_414,              AY843641,         AY843878
CFBH_5642,           AY843676,         AY843919
AMNH-A_165163,       AY549321,         AY843826
MHNLS_20324,         MG596776,         NA
QCAZ_41826,          JX155817/JX155844,NA
SIUC-H_6924,         AY843650,         AY843890
QCAZ_16704,          AY563625,         AY843925
Hyloxalus_sylvaticus,EU342706/DQ501988,NA
```

Docker containers are isolated from your local machine. To allow prepDyn to access input files and write output files locally, we mount the local directory into the container using the parameter `-v`.

General structure:

```bash
docker run --rm \
    -v LOCAL_DIRECTORY:/prepdyn \
    ghcr.io/dnakamuraz/prepdyn:latest \
    COMMAND
```

Explanation of parameters:

| Parameter | Description |
|---|---|
| `--rm` | Automatically removes the container after execution |
| `-v` | Mounts a local directory into the container |
| `/data` | Directory visible inside the container |

On Linux/macOS, the current directory can be mounted using:

```bash
-v "$(pwd)":/prepdyn
```

All files written inside `/prepdyn` in the container will be saved locally in your mounted directory.

---

# 4. Running prepDyn

## 4.1 Quick preprocessing

Given that the number of partitions is heuristically found via successive partitioning and the position of pound sign columns (partition delimiters) is heuristically defined via four methods (balanced, conservative, equal-length, and maximum), the user can run a set of multiple preprocessing strategies in a single command.

```bash
 docker run --rm \
    -v "$(pwd)":/prepdyn ghcr.io/dnakamuraz/prepdyn:latest \
    python src/prepDyn.py \
        --CSV_input /prepdyn/data.csv \
        --output_file /prepdyn/output \
        --del_inv T \
        --orphan_method integer \
        --orphan_threshold 10 \
        --partitioning_method all \
        --partitioning_round 0-3 \
        --log T
```

In this example, all partitioning methods are performed with rounds zero to three.

## 4.2 Step-by-step preprocessing

It is possible to specify each partitioning method and round in different commands.

### 4.2.1 Simple example (no partitioning)

The following command downloads sequences from GenBank, trims invariant columns and orphan nucleotide blocks shorter than 10 bp at terminal positions, identifies terminal missing data as `?`, and writes all output files locally.

```bash
 docker run --rm \
    -v "$(pwd)":/prepdyn ghcr.io/dnakamuraz/prepdyn:latest \
    python src/prepDyn.py \
        --CSV_input /prepdyn/data.csv \
        --output_file /prepdyn/output1/output \
        --del_inv T \
        --orphan_method integer \
        --orphan_threshold 10 \
        --partitioning_method None \
        --log T
```

The directory /prepdyn/ only exists in the container. Locally, output files will be written to:

```text
./output1/
```

---

### 4.2.2 Equal-length partitioning: Round 1

The previous analysis generated unaligned sequences (`output_12S.fasta` and `output_CYTB.fasta`), aligned sequences (`output_12S_aligned_GB2MSA.fasta` and `output_CYTB_aligned_GB2MSA.fasta`), and preprocessed sequences without partitioning (`output_12S_preprocessed.fasta` and `output_CYTB_preprocessed.fasta`). To avoiding downloading data again from GenBank, we can duplicate the preprocessed files from Round 0 to be the input files for next rounds.

```bash
# Duplicate files
cp output1/*preprocessed.fasta .

# Rename
mv output*12S_preprocessed.fasta 12S.fasta 
mv output*CYTB_preprocessed.fasta CYTB.fasta
```

The following example re-preprocesses the preprocessed sequences without partitioning using one round of equal-length partitioning (i.e. sequences are partitioned into two equal-length fragments). As `input_file`, we can specify the current directory.

```bash
 docker run --rm \
    -v "$(pwd)":/prepdyn ghcr.io/dnakamuraz/prepdyn:latest \
    python src/prepDyn.py \
        --input_file /prepdyn/ \
        --output_file /prepdyn/output2/output \
        --partitioning_method equal \
        --partitioning_round 1 \
        --log T
```

This partitions the sequences into two fragments separated by one pound-sign (`#`) column (``).

---

### 4.2.3 Equal-length partitioning: Round 2

Additional rounds of partitioning can be performed iteratively.

```bash
 docker run --rm \
    -v "$(pwd)":/prepdyn ghcr.io/dnakamuraz/prepdyn:latest \
    python src/prepDyn.py \
        --input_file /prepdyn/ \
        --output_file /prepdyn/output3/output \
        --partitioning_method equal \
        --partitioning_round 2 \
        --log T
```

Round 2 divides the sequences into three equal-length partitions.

This process can continue until tree costs obtained in POY or PhyG become stationary. Other partitioning methods can be tested by specifying different values in `partitioning_method`.