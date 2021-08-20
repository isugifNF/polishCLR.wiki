Since it may be easier to debug a flat description of the full pipeline


**inputs**

```
PRIMARY_ASM=
ALTERNA_ASM=
MITOCHO_ASM=

PACBIO_READS=
ILLUMINA_READS=

k=21
```

## Preprocess

Convert illumina bzip reads to illumina gzip reads

```
PROC=$(((`nproc`-1)/2+1))
parallel -j 2 "bzcat {1} | pigz -p \${PROC} > {1/.}.gz" ::: ${ILLUMINA_READS}
```

Create Meryl database

## 02 ARROW

## 03 Quality Check

## 04 ARROW

## 05 Quality Check

## 06 FreeBayes

## 07 Quality Check

## 08 FreeBayes

## 08 Quality Check



