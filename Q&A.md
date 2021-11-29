Welcome to the EDTA wiki! Here I will put down some general information and Q&As about EDTA. I will continue to update this page when I think of something to share or someone asked me good questions. You may use the search function to find your keywords if the page gets too busy.

1. **What do "TE_homo_xxx" and "TE_struc_xxx" mean?**   
"TE_homo_xxx" means this entry is annotated based on homology to the TE library. "TE_struc_xxx" means this entry is annotated by structural methods.

2. **Why do some annotations have directions (+/-) and some do not?**  
All homology-based annotations ("TE_homo_xxx") should have directions as assigned by RepeatMasker. The TE library entry is assumed as + when assigning the direction. However, this is certainly not the correct assignment.
Some structural-based LTR annotations ("TE_struc_xxx") may have directions. The direction is determined by the consensus direction of coding sequences in the element. For elements lacking coding sequences or do not have consensus coding directions, their direction is labeled "?".
All structural-based TIR transposons do not have directions and are labeled ".". All structural-based Helitrons have directions.

3. **Why do some TE families have coordinates as their names? e.g., ID=TE_struc_37;Name=Chr2:800875..805238;Classification=DNA/DTT**  
First, these TEs are all structural-based ("TE_struc_37"). Then, they cannot be clustered with other structural TEs, so there's no need to use another name to represent them. Most likely they are single copies in the genome and likely have lower confidence to be a TE. Thus, their sequences are not used to construct the TE library. You may filter them out based on their naming structure.
