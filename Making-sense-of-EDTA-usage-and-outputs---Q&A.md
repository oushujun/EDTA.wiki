If the page gets too busy, you may use the search function to find your keywords.

1. **What do "TE_homo_xxx" and "TE_struc_xxx" mean?**   
"TE_homo_xxx" means this entry is annotated based on homology to the TE library. "TE_struc_xxx" means this entry is annotated by structural methods. Each TE annotation entry has a unique ID. 

1. **Why do some annotations have directions (+/-) and some do not?**  
All homology-based annotations ("TE_homo_xxx") should have directions as assigned by RepeatMasker. The TE library entry is assumed as + when assigning the direction. However, this is not always the correct assignment because we don't know the direction of some TEs lacking coding information.
Some structural-based LTR annotations ("TE_struc_xxx") may have directions. The direction is determined by the consensus direction of coding sequences in the element. For elements lacking coding sequences or do not have consensus coding directions, their direction is labeled "?".
All structural-based TIR transposons do not have directions and are labeled ".". All structural-based Helitrons have directions.

1. **Why do some TE families have coordinates as their names? e.g., ID=TE_struc_37;Name=Chr2:800875..805238;Classification=DNA/DTT**  
First, these TEs are all structurally annotated ("TE_struc_37"). Further, they cannot be clustered with other structural TEs, so there's no need to use another name to represent them. They are likely single copies in the genome and have lower confidence to be a TE. Thus, their sequences are not used to construct the TE library to avoid inflation of false annotations. You may filter them out based on their naming structure.

1. **How to evaluate the quality of annotation?**  
Without prior knowledge and manual curation, it's difficult to know if the annotation is correct or wrong. One way to estimate the quality of the annotation is to see if the annotation is done consistently. For example, to check if a sequence and its similar sequences are consistently annotated as LTR or not. You may think consistent annotation is a basic requirement, but it's not! It's quite challenging to produce a consistent TE annotation due to the complexity of TE sequences such as nested insertions. In general, genomes annotated by a curated TE library have inconsistency lower than 3%. EDTA has inconsistency of 1% - 40% depending on the TE category, and mostly 10-20%. Other de novo tools may have inconsistency as high as 80%! The original [paper](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-019-1905-y) has more descriptions and discussions.  
You may use the `--evaluation 1` parameter to obtain the annotation consistency. If you forget to add this in your run, you may rerun EDTA with `--step anno --anno 1 --overwrite 0 --evaluation 1`, and it should skip most of the finished steps and start the evaluation. The evaluation step involves all-vs-all blasts and could take quite some time. The evaluation step won't change the annotation at all.

1. **How to improve the annotation quality?**  
There are some ad hoc ways to improve the annotation quality. Because EDTA has low power to annotate SINEs and LINEs, getting this part right is challenging for genomes with high proportions of SINEs/LINEs (i.e., vertebrate genomes).  
I recommend manually preparing a non-redundant SINEs/LINEs library of your species and giving it to EDTA (`--curatedlib lib.fasta`). This will significantly improve the annotation of both SINEs/LINEs and other TEs. As far as I know, there is a [SNIE database](https://sines.eimb.ru/) that collects some curated SINE sequences. NCBI is also a good place to [look at](https://www.ncbi.nlm.nih.gov/nuccore/?term=long+interspersed+nuclear+element). There is a nice annotation pipeline for de novo SINE annotations recently [published](https://academic.oup.com/plphys/advance-article/doi/10.1093/plphys/kiab524/6430992). You may also do a more generic google search regarding your species.  
For post hoc improvements, you may filter out those single-copy elements at the expense of sensitivity.

1. **Can EDTA annotate non-TE repeats?** For example, telomeric repeat, centromeric repeat, knob repeat  
Yes, but not in a  de-novo fashion. You may identify or collect non-TE repeats manually and provide them to EDTA as a curated library (`--curatedlib lib.fasta`), then EDTA will use `RepeatMasker` to annotate sequences similar (≤40% divergence) to these repeats. If the provided repeat sequence is "too short", for example, a 7-bp telomeric repeat, they will not be utilized by `RepeatMasker`, and thus, the final annotation won't have these annotations.

1. **Why the results of multiple runs are different?**  
Because the library-making process in EDTA is random (`./util/cleanup_nested.pl`). This represents the uncertainty we are facing when trying to select representative sequences. Fortunately, the differences are not very big as far as we observed. See more discussions [#246](https://github.com/oushujun/EDTA/issues/246).

1. **How to interpret the annotation GFF3 file?**  
EDTA produces two GFF3 files: `genome.mod.EDTA.intact.gff3` and `genome.mod.EDTA.TEanno.gff3`. The First file collects all structurally intact TEs. The second file contains both structurally intact and fragmented TEs and represents whole-genome TE annotation. Thus, the first file is a subset of the second file. Here is a sample of the `genome.mod.EDTA.TEanno.gff3` file:  
```
Tzi8_chr1       EDTA    Gypsy_LTR_retrotransposon       217199  217303  468     -       .       ID=TE_homo_200;Name=hute_AC204317_8199;Classification=LTR/Gypsy;Sequence_ontology=SO:0002265;Identity=0.762;Method=homology
Tzi8_chr1       EDTA    helitron        217381  219292  9230    +       .       ID=TE_homo_201;Name=TE_00004146;Classification=DNA/Helitron;Sequence_ontology=SO:0000544;Identity=0.932;Method=homology
Tzi8_chr1       EDTA    hAT_TIR_transposon      219293  219391  432     -       .       ID=TE_homo_202;Name=TE_00001127;Classification=MITE/DTA;Sequence_ontology=SO:0002279;Identity=0.752;Method=homology
Tzi8_chr1       EDTA    helitron        219456  221834  20911   +       .       ID=TE_homo_203;Name=TE_00012917;Classification=DNA/Helitron;Sequence_ontology=SO:0000544;Identity=0.97;Method=homology
Tzi8_chr1       EDTA    repeat_region   221830  233499  .       -       .       ID=repeat_region_3;Name=xilon_diguus_AC203313_7774;Classification=LTR/Gypsy;Sequence_ontology=SO:0000657;ltr_identity=0.9910;Method=structural;motif=TGCA;tsd=TTGAT
Tzi8_chr1       EDTA    target_site_duplication 221830  221834  .       -       .       ID=lTSD_3;Parent=repeat_region_3;Name=xilon_diguus_AC203313_7774;Classification=LTR/Gypsy;Sequence_ontology=SO:0000434;ltr_identity=0.9910;Method=structural;motif=TGCA;tsd=TTGAT
Tzi8_chr1       EDTA    long_terminal_repeat    221835  224508  .       -       .       ID=lLTR_3;Parent=repeat_region_3;Name=xilon_diguus_AC203313_7774;Classification=LTR/Gypsy;Sequence_ontology=SO:0000286;ltr_identity=0.9910;Method=structural;motif=TGCA;tsd=TTGAT
Tzi8_chr1       EDTA    Gypsy_LTR_retrotransposon       221835  233494  .       -       .       ID=LTRRT_3;Parent=repeat_region_3;Name=xilon_diguus_AC203313_7774;Classification=LTR/Gypsy;Sequence_ontology=SO:0002265;ltr_identity=0.9910;Method=structural;motif=TGCA;tsd=TTGAT
Tzi8_chr1       EDTA    long_terminal_repeat    230798  233494  .       -       .       ID=rLTR_3;Parent=repeat_region_3;Name=xilon_diguus_AC203313_7774;Classification=LTR/Gypsy;Sequence_ontology=SO:0000286;ltr_identity=0.9910;Method=structural;motif=TGCA;tsd=TTGAT
Tzi8_chr1       EDTA    target_site_duplication 233495  233499  .       -       .       ID=rTSD_3;Parent=repeat_region_3;Name=xilon_diguus_AC203313_7774;Classification=LTR/Gypsy;Sequence_ontology=SO:0000434;ltr_identity=0.9910;Method=structural;motif=TGCA;tsd=TTGAT
...
Tzi8_chr1       EDTA    Mutator_TIR_transposon  328718  329794  .       .       .       ID=TE_struc_906;Name=Tzi8_chr1:328718..329794;Classification=DNA/DTM;Sequence_ontology=SO:0002280;Identity=1;Method=structural;TSD=AATCTTCTTT_AATCTTCTTT_100.0;TIR=GAGTAAAGTA_TACTTTACTC
```
The file follows this format: `seqid source sequence_ontology start end score strand phase attributes`.  
* `sequence_ontology`: the definition of sequence features defined by http://www.sequenceontology.org/. The sequence ontology (SO) ID is provided in the `attributes` field. [Here](https://github.com/oushujun/EDTA/blob/master/util/TE_Sequence_Ontology.txt) is the full list of SOs used by EDTA.  
* `score`: The Smith-Waterman score generated by `RepeatMasker`, so it's only available for homology entries. 300 is used to filter out low-confident matches. You may read more in the [RepeatMasker Documentation](https://www.repeatmasker.org/webrepeatmaskerhelp.html).  
* `phase`: Phasing information required by the GFF3 format. This field is filled with `.`  
* `attributes`: This field contains many information:  
  * ID: unique ID for each TE entry.
  * Name: TE family name.
  * Classification: Superfamily classification. One-to-one corresponded to `sequence_ontology`.
  * Sequence_ontology: Sequence ontology.
  * Identity: Ranging from 0 - 100. The meaning is context-dependent.
    * If `Method=homology`, then this represents the divergence between this sequence and the library sequence.
    * if `Method=structural`, then this represents the divergence between terminal inverted repeat sequences of this element. Only available for TIR elements.
  * ltr_identity: Only available for structural LTR annotations. This is the divergence between the 5' and 3' LTRs of the element.
  * Method: Indicate if this entry is produced by `structural` annotation or `homology` annotation.
  * motif: Only available for structural LTR annotations. This is the di-nucleotide motif at the start and end of the LTR region. For example, `TGCA` means the LTR has `TG` at the start and `CA` at the end.
  * tsd/TSD: Target site duplication, only available for structural LTR and TIR annotations. For TIRs, TSD contains both sequences from the 5' and 3' end of the element. For example, `AATCTTCTTT_AATCTTCTTT_100.0` has `AATCTTCTTT` at the 5' end and `AATCTTCTTT` at the 3' end, and their identity is 100%.
  * TIR: Terminal inverted repeat, only available for structural TIR annotations. It contains both sequences from the 5' and 3' end of the element. For example, `GAGTAAAGTA_TACTTTACTC` has `GAGTAAAGTA` at the 5' end and `TACTTTACTC` at the 3' end.   

9. **Why TE families in the GFF3 file do not have consistent classifications?**  
Structurally intact LTR elements contain the following structural features annotated by `LTR_retriever`:
* `repeat_region`: The entire repeat region including TSD and the LTR element.
* `lTSD`: Left target site duplication.
* `lLTR`: Left long terminal repeat.
* `LTRRT`: The LTR retrotransposon containing lLTR, internal region, and rLTR.
* `rLTR`: Right long terminal repeat.
* `rTSD`: Right target site duplication.
Structurally intact TIR elements have TSD and TIR information in the `attributes` field of the file.

10. **Why are structurally intact LTRs and TIRs represented differently in the GFF3 file?**  


