Do not move the scripts from the directory *src*, otherwise the modular structure will break.

### Example 1: Simple example

The basic use of `prepDyn.py` is running all four steps using a single command. Given an input CSV, whose first column is called *Terminals* and the other columns are the names of genes (each cell containing the correspondent GenBank accession number), the following command will download sequences, trim invariants and orphan nucleotides <10 bp in terminal positions, and identify missing data as *?* (all differences in sequence length in terminal positions are missing data). In the CSV file, if more than one GenBank accession number is specified in the same cell refering to non-overlapping fragments of the same gene (e.g. JX155817/JX155844), the space between them is automatically identified as internal missing data (?).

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
QCAZ 41826,     JX155817/JX155844,NA
SIUC-H 6924,    AY843650,         AY843890
QCAZ 16704,     AY563625,         AY843925
```

```bash
python src/prepDyn.py \
    --CSV_input test_data/tutorial/ex1.1/ex1.1_input.csv \
    --output_file test_data/tutorial/ex1.1/ex1.1 \
    --del_inv T \
    --orphan_method integer \
    --orphan_threshold 10 \
    --partitioning_method None \
    --log T 
```

We specified `partitioning_method None`, which means that partitioning was not performed. As a heuristic, we recommend testing the impact of adding pound signs to the tree optimality scores using a successive partitioning strategy. For instance, if you specify `partitioning_method equal` and `partitioning_round 1`, the sequences will be partitioned into 2 fragments (one pound sign column).

```
python src/prepDyn.py \
    --input_file test_data/tutorial/ex1.2e/ex1.2_input.fasta \
    --output_file test_data/tutorial/ex1.2e/ex1.2e \
    --partitioning_method equal \
    --partitioning_round 1 \
    --log T
```

This process can continue until tree costs reported by POY/PhyG remain stationary or worse. For instance, `partitioning_round 2` divides sequences into three equal-length partitions.

```
python src/prepDyn.py \
    --input_file test_data/tutorial/ex1.2e/ex1.2_input.fasta \
    --output_file test_data/tutorial/ex1.3e/ex1.3e \
    --partitioning_method equal \
    --partitioning_round 2 \
    --log T
```
After tree-alignment, if the tree cost from `partitioning_round 2` is higher than that from `partitioning_round 1`, the analysis can stop according to the successive partitioning rule. Otherwise, the analysis can proceed with `partitioning_round 3` (and so on). Note that the successive partitioning rule is variable: the higher the number of successive rounds where tree costs do not improve, the more severe the test.

```
python src/prepDyn.py \
    --input_file test_data/tutorial/ex1.2e/ex1.2_input.fasta \
    --output_file test_data/tutorial/ex1.4e/ex1.4e \
    --partitioning_method equal \
    --partitioning_round 3 \
    --log T
```

Other methods of partitioning are also available (`conservative`, `equal`, `max`) and the user should explore whether they can reduce tree costs. Given the same parameters used for data collection, trimming, and identification of missing data, the different partitioning methods are comparable via tree costs.

### Example 2: Multiple alignments

Suppose you have a phylogenomic dataset with hundreds of gene alignments in the directory *./data/*. Phylogenomic datasets are usually unavailable in GenBank, but are available in repositories like Dryad and Zenodo. You can preprocess all unaligned gene files in FASTA format using a single command:

```
python src/prepDyn.py \
    --input_file test_data/tutorial/ex3.1/ \
    --input_format fasta \
    --output_file test_data/tutorial/ex3.1/out \
    --MSA T \
    --del_inv T \
    --orphan_method adaptive --orphan_threshold 10 \
    --internal_method semi --internal_threshold 15 \
    --partitioning_method max
```

If the input files are already aligned, change the boolean parameter MSA to False to accelerate preprocessing:

```
python src/prepDyn.py \
    --input_file test_data/tutorial/ex3.2/ \
    --input_format fasta \
    --output_file test_data/tutorial/ex3.2/ \
    --MSA F \
    --del_inv T \
    --orphan_method adaptive --orphan_threshold 10 \
    --internal_method semi --internal_threshold 15 \
    --log T
```

Given that we are handling multiple alignments and checking each of them visually to specify an orphan threshold value is unfeasible, we used the `orphan_method adaptive` to automatically detect orphan blocks (with a maximum size of orphan blocks of 10).

### Example 3: Appending new sequences to a profile alignment

MAFFT is unable to align sequences if pound signs or question marks are present. This is a problem when we try to align new sequences to a prevously preprocessed alignment for dynamic homology. To avoid manual alignment by eye, addSeq.py allows aligning new sequences to profile alignments. Gaps, missing data, and pound signs are not modified for the sequences present in the profile alignment--they are only inserted in the new sequences.

A simple example:

```
python src/addSeq.py \
    --alignment test_data/tutorial/ex4.1/ex4.1_aln.fas \
    --new_seqs test_data/tutorial/ex4.1/ex4.1_new_seqs.fas \
    --output test_data/tutorial/ex4.1/ex4.1_out.fas \
    --log True
```

A more complex example, where new sequences were preprocessed using trimming of blocks of orphan nucleotides of length lesser than 45 bp, replacement of internal blocks of gaps longer than 20 with question marks, and replacement of all IUPAC N with question marks in the sequence *Thoropa_miliaris_CFBH10125*:

```
python src/addSeq.py \
    --alignment test_data/tutorial/ex4.2/ex4.2_aln.fas \
    --new_seqs test_data/tutorial/ex4.2/ex4.2_new_seqs.fas \
    --output test_data/tutorial/ex4.2/ex4.2_out.fas \
    --orphan_threshold 45 \
    --gaps2question 20 \
    --n2question Thoropa_miliaris_CFBH10125 \
    --write_names True \
    --log True
```

Warning: The input `new_seqs` cannot be longer than the input profile `alignment`.

When the input sequences in the parameter `alignment` of `addSeq.py` are not aligned and contain pound signs to delimit partitions, MAFFT and other aligners crash. In this case, use `UP2AP.py` to convert unaligned sequences containing pound signs (UP) into aligned sequences with pound signs (AP). Finally, use the output from `UP2AP.py` as input `alignment` of `addSeq.py`.

### Example 4: Aligning sequences containing non-IUPAC symbols

If you have previously preprocessed DNA sequences containing pound signs and question marks, but they are unaligned, it is possible to align sequences again.

```
python src/UP2AP.py -i test_data/tutorial/ex_up2ap/input.fas \
                    -o test_data/tutorial/ex_up2ap/output.fas
```

### Example 5: Preprocessing long sequences

If sequences are too long, use the parameter `partitioning_max_size`, so that sequences are initially split into equal-length partitions of size X before applying the partitioning methods (balanced, conservative, equal, maximum) in each resulting chunk.

```
python src/prepDyn.py -i test_data/tutorial/ex7/ex7_16S_aligned_GB2MSA.fasta \
                      -o test_data/tutorial/ex7/ex7_pushAdapt10.3 \
                      -om adaptive -oa push -di False \
                      -pm equal -pr 1 -pms 1000 -l True
```

### Example 5: Preprocessing local and GenBank sequences (mixed CSV)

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
python src/prepDyn.py -csv test_data/tutorial/mixed_csv/data.csv \
                      -o output \
                      -om integer -ot 10 \
                      -l T
```