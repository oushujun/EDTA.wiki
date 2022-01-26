You may use the search function to find your keywords if the page gets too busy.

1. **What do "TE_homo_xxx" and "TE_struc_xxx" mean?**   
"TE_homo_xxx" means this entry is annotated based on homology to the TE library. "TE_struc_xxx" means this entry is annotated by structural methods.

2. **Why do some annotations have directions (+/-) and some do not?**  
All homology-based annotations ("TE_homo_xxx") should have directions as assigned by RepeatMasker. The TE library entry is assumed as + when assigning the direction. However, this is certainly not always the correct assignment.
Some structural-based LTR annotations ("TE_struc_xxx") may have directions. The direction is determined by the consensus direction of coding sequences in the element. For elements lacking coding sequences or do not have consensus coding directions, their direction is labeled "?".
All structural-based TIR transposons do not have directions and are labeled ".". All structural-based Helitrons have directions.

3. **Why do some TE families have coordinates as their names? e.g., ID=TE_struc_37;Name=Chr2:800875..805238;Classification=DNA/DTT**  
First, these TEs are all structurally annotated ("TE_struc_37"). Then, they cannot be clustered with other structural TEs, so there's no need to use another name to represent them. Most likely they are single copies in the genome and likely have lower confidence to be a TE. Thus, their sequences are not used in the TE library. You may filter them out based on their naming structure.

4. **How to evaluate the quality of annotation?**  
Without prior knowledge and manual curation, it's difficult to know if the annotation is correct or wrong. One way to estimate the quality of the annotation is to see if the annotation is done consistently. For example, to see if a sequence and its similar sequences are consistently annotated as LTR or not. You may think consistent annotation is a basic requirement but it's not! It's quite challenging to produce a consistent TE annotation due to the complexity of TE sequences such as nested insertions. In general, genomes annotated by a curated TE library have inconsistency lower than 3%. EDTA has inconsistency of 1% - 40% depending on the TE category, and mostly 10-20%. Other de novo tools may have inconsistency as high as 80%! The original [paper](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-019-1905-y) has more descriptions and discussions.  
You may use the `--evaluation 1` parameter to obtain the annotation consistency. If you forget to add this in your run, you may rerun EDTA with `--step anno --anno 1 --overwrite 0` and it should be able to skip most of the finished steps and start the evaluation. 

5. **How to improve the annotation quality?**  
There are some ad hoc ways to improve the annotation quality. Because EDTA has low power to annotate SINEs and LINEs, getting this part right is challenging for genomes with high proportions of SINEs/LINEs.  
I recommend manually preparing a SINE/LINE library of your species and giving it to EDTA (`--curatedlib file.fasta`). This way will significantly improve both SINE/LINE and other TEs. As far as I know, there is a [SNIE database](https://sines.eimb.ru/) that collects some curated SINE sequences. NCBI is a also good place to [look at](https://www.ncbi.nlm.nih.gov/nuccore/?term=long+interspersed+nuclear+element). There is a nice annotation pipeline for de novo SINE annotations recently [published](https://academic.oup.com/plphys/advance-article/doi/10.1093/plphys/kiab524/6430992). You may also do a more generic google search regarding your species.  
For post hoc improvements, you may filter out those single-copy elements at the expense of sensitivity.

6. **Can EDTA annotate non-TE repeats? For example, telomeric repeat, centromeric repeat, knob repeat**  
Yes, but not in a  de-novo fashion. You may identify non-TE repeats manually and provide them to EDTA as a curated library (`--curatedlib file.fasta`), then EDTA will use `RepeatMasker` to annotate sequences "similar" to these repeats, allowing divergence not exceeding 40%. If the provided repeat sequence is "too short", for example, a 7-bp telomeric repeat, then they will not be utilized by `RepeatMasker` and thus the final annotation won't have these annotations.

7. **Why the results of multiple runs are different?**  
Because the library-making process in EDTA is random (./util/cleanup_nested.pl). This represents the uncertainty we are facing when trying to select for representative sequences. Fortunately, the differences are not very big as far as we observed. See more discussions [#246](https://github.com/oushujun/EDTA/issues/246).

Upcoming items:
Where can I find the superfamily, family information for an annotated TE
Why are LTRs (multiple lines) and TIRs (single line) represented differently in the output file?