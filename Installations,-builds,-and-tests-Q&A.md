This is a collection of issues people trying to get EDTA ready for use. Hopefully, it can provide helps for future users.

1. Dependency error even when creating conda env with EDTA.yml [#250](https://github.com/oushujun/EDTA/issues/250)  
`Error: The RMblast engine is not installed in RepeatMasker`, caused by `RepeatMasker error: mdb_env_open: Cannot allocate memory`, which sometimes occurred when the software tries to build the index for the input fasta file.  
**Solution** by [JiyangChang](https://github.com/oushujun/EDTA/issues/250#issuecomment-1310172430): Adding the following line in the job script may solve this issue:  
`export BLASTDB_LMDB_MAP_SIZE=100000000`



