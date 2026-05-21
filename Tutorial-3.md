Tutorials if you installed `prepDyn` using Conda. 

## 1. Install Conda

To install Conda, visit [Conda](https://docs.conda.io/projects/conda/en/stable/user-guide/install/index.html). After installation, open a terminal and test whether Conda is working correctly:

```bash
conda --version
```

---

## 2. Install prepDyn

To install prepDyn, type: 

```bash
# Install last release
conda create -n prepdyn -c dnakamuraz -c bioconda -c conda-forge prepdyn

# Activate the environment
conda activate prepdyn
```

Keep it updated:

```bash
conda deactivate prepdyn
conda update -c dnakamuraz prepdyn
conda activate prepdyn
```

---

## 3. Examples

### Example 1: Simple example

The basic use of `prepDyn.py` is running all four steps using a single command. Given an input CSV, whose first column is called *Terminals* and the other columns are the names of genes (each cell containing the correspondent GenBank accession number), the following command will download sequences, trim invariants and orphan nucleotides <10 bp in terminal positions, and identify missing data as *?* (all differences in sequence length in terminal positions are missing data). In the CSV file, if more than one GenBank accession number is specified in the same cell refering to non-overlapping fragments of the same gene (e.g. JX155817|JX155844), the space between them is automatically identified as internal missing data (?).

```
Voucher,        12S,              CYTB
MZUSPField 1451,KU184037,         NA
CFBH 5915,      AY843669,         AY843913
MACN 37791,     AY843569,         AY843791
MNRJ 50124,     KU184024,         MT824112
USNM 303032,    AY549322,         AY549375
USNM 303036,    AY549338,         AY549391
AF 414,         AY843641,         AY843878
CFBH 5642,      AY843676,         AY843919
AMNH-A 165163,  AY549321,         AY843826
MHNLS 20324,    MG596776,         NA
QCAZ 41826,     JX155817|JX155844,NA
SIUC-H 6924,    AY843650,         AY843890
QCAZ 16704,     AY563625,         AY843925
```

```bash
python -m prepDyn \
       --CSV_input test_data/tutorial/ex1/ex1_input.csv \
       --output_file test_data/tutorial/ex1/ex1 \
       --del_inv T \
       --orphan_method integer \
       --orphan_threshold 10 \
       --partitioning_method all --partitioning_round 0-3 \
       --log T 
```

First, we downloaded sequences from GenBank based on accession numbers specified in the `CSV_input`. We also trimmed flanking invariants (`del_inv T`) and defined orphan nucleotides as flanking contiguous strings (= block) of nucleotides o size <10 separated by the adjacent block of nucleotides by a block of gaps of size >10 (`orphan_method integer` and `orphan_threshold 10`). Finally, we specified `partitioning_method all`, which performs all partitioning methods (balanced, conservative, equal-length, and maximum), and `partitioning_round 0-3`, which partitions using rounds 0, 1, 2, and 3 for all methods specified in `-pm`. Given the same parameters used for data collection, trimming, and identification of missing data, the different partitioning methods are comparable via tree costs.

### Example 2: Multiple alignments

Suppose you have a phylogenomic dataset with hundreds of gene alignments in the directory *test_data/tutorial/ex2/*. Phylogenomic datasets are usually unavailable in GenBank, but are available in repositories like Dryad and Zenodo, so you can download them and parse them as local files in `prepDyn`. 

Preprocess all unaligned FASTA files inside a directory using a single command:

```
python -m prepDyn \
       --input_file test_data/tutorial/ex2/ \
       --output_file test_data/tutorial/ex2/ex2 \
       --aligner mafft \
       --MSA T \
       --del_inv T \
       --orphan_method adaptive_2 --orphan_threshold 10 \
       --internal_method semi --internal_threshold 15 \
       --partitioning_method max
```

The command above parsed local sequences specified in `input_file`, aligned them using MAFFT (`MSA T` and `aligner mafft`), trimmed flanking invariants (`del_inv T`), trimmed orphan blocks of size <10 (`orphan_threshold 10`) using the `orphan_method adaptive_2`, treated blocks of internal gaps of size >15 as missing data (`internal_method semi` and `internal_threshold 15`), and inserted pound signs around all blocks of missing data (`partitioning_method max`).

If the input files are already aligned, we can change the boolean parameter MSA to False to accelerate preprocessing:

```
python -m prepDyn \
       -i test_data/tutorial/ex2/ \
       -o test_data/tutorial/ex2/ex2 \
       -msa F \
       -di T \
       -om adaptive_2 -ot 10 \
       -g2q semi -g2q_t 15 \
       -l T
```

Note that the parameters have a full and short name ([see list](https://github.com/dnakamuraz/prepDyn/blob/main/tables/parameters.md)).

### Example 3: Appending new sequences to a profile alignment

MAFFT is unable to align sequences if pound signs or question marks are present. This is a problem when we try to align new sequences to a prevously preprocessed alignment for dynamic homology. To avoid manual alignment by eye, addSeq.py allows aligning new sequences to profile alignments. Gaps, missing data, and pound signs are not modified for the sequences present in the profile alignment--they are only inserted in the new sequences.

A simple example:

```
python -m addSeq \
       --alignment test_data/tutorial/ex3.1/ex3.1_aln.fas \
       --new_seqs test_data/tutorial/ex3.1/ex3.1_new_seqs.fas \
       --output test_data/tutorial/ex3.1/ex3.1_out.fas \
       --log True
```

A more complex example, where new sequences were preprocessed using trimming of blocks of orphan nucleotides of length lesser than 45 bp, replacement of internal blocks of gaps longer than 20 with question marks, and replacement of all IUPAC N with question marks in the sequence *Thoropa_miliaris_CFBH10125*:

```
python -m addSeq \
       --alignment test_data/tutorial/ex3.2/ex3.2_aln.fas \
       --new_seqs test_data/tutorial/ex3.2/ex3.2_new_seqs.fas \
       --output test_data/tutorial/ex3.2/ex3.2_out.fas \
       --orphan_threshold 45 \
       --gaps2question 20 \
       --n2question Thoropa_miliaris_CFBH10125 \
       --write_names True \
       --log True
```

When the input sequences in the parameter `alignment` of `addSeq.py` are not aligned and contain pound signs to delimit partitions, MAFFT and other aligners crash. In this case, use `UP2AP.py` to convert unaligned sequences containing pound signs (UP) into aligned sequences with pound signs (AP). Finally, use the output from `UP2AP.py` as input `alignment` of `addSeq.py`.

### Example 4: Aligning sequences containing non-IUPAC symbols

If you have previously preprocessed DNA sequences containing pound signs and question marks, but they are unaligned, it is possible to align sequences again.

```
python -m UP2AP -i test_data/tutorial/ex_up2ap/input.fas \
                -o test_data/tutorial/ex_up2ap/output.fas
```

### Example 5: Preprocessing long sequences

If sequences are too long, use the parameter `partitioning_max_size` to split sequences into equal-length partitions of size X before applying the downstream partitioning methods (balanced, conservative, equal, maximum) in each resulting chunk.

```
python -m prepDyn -csv test_data/tutorial/ex_pms/input.csv \
                  -o test_data/tutorial/ex_pms/ex7_pushAdapt10.3 \
                  -om adaptive_1 -oa push \
                  -pm equal -pr 1 -pms 1000 -l True
```

The command downloaded the sequences from GenBank specified in the CSV file, realigned blocks of orphan nucleotides (`oa push`) using the method (`om adaptive`), partitioned sequences into initial equal-length partitions of 1,000 bp (`pms 1000`), followed by 1 round of equal-length partitioning (`pm equal` an `pr 1`).

### Example 6: Preprocessing local and GenBank sequences (mixed CSV)

If the user possesses local sequences (e.g. newly sequenced FASTA files) that should be incorporated to GenBank sequences, a mixed CSV should be created. For instance, suppose you are in the directory `mixed_csv` containing a directory called `local` (with FASTA sequences inside). The following CSV file called data.csv contains GenBank accession numbers and two terminals containing local sequences (in `local` directory).

```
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
QCAZ_41826,          JX155817|JX155844,NA
SIUC-H_6924,         AY843650,         AY843890
QCAZ_16704,          AY563625,         AY843925
CFBHT22200, local/Hylodes_dactylocinus_CFBHT22200_12S.fas,NA
Hyloxalus_sylvaticus_local,local/Hyloxalus_sylvaticus_KU219756_H1a.fas|local/Hyloxalus_sylvaticus_KU219756_H1b.fas,NA
```

The local sequences refer to the terminals CFBHT22200 and Hyloxalus_sylvaticus_local. Specifically, Hyloxalus_sylvaticus_local presents two amplicons (two sequences from the same gene and specimen), which will be parsed by prepDyn.

```
python -m prepDyn -csv test_data/tutorial/mixed_csv/data.csv \
                  -o output \
                  -om integer -ot 10 \
                  -l T
```