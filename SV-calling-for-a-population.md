This is a short illustration of how to obtain a multi sample vcf file from long reads using Sniffles and SURVIVOR. 

# 1. Obtain calls for each of the samples
This is done by running Sniffles on every sample. For example:

`
./sniffles -m my_sample.bam -v my_sample.vcf
` 

# 2. Merge all the vcf files across all samples
First, obtain SURVIVOR from here: [SURVIVOR_github](https://github.com/fritzsedlazeck/SURVIVOR)

Please sort the files prior to merging. 

Second, we need to put all file paths over all vcf files together e.g.:

`
ls *sample.vcf > vcf_files_raw_calls.txt
`

Third, we call SURVIVOR to merge these into one vcf file:

`
./SURVIVOR merge vcf_files_raw_calls.txt 1000 1 1 -1 -1 -1 merged_SURVIVOR_1kbpdist_typesave.vcf
`

This will generate one VCF file for all the samples, but we lack the information if a SV identified in one sample but not in the other is really absent. 

# 3. Force call all the SVs across all the samples

Next we ran Sniffles again across all the samples similar to this:


`
./sniffles -m my_sample.bam -v my_sample_gt.vcf --Ivcf merged_SURVIVOR_1kbpdist_typesave.vcf
`

After this is run over each sample we merge them again to obtain now a fully genotyped multisample vcf:

`
ls *sample_gt.vcf > vcf_files_gt_calls.txt
`

and 


`
./SURVIVOR merge vcf_files_gt_calls.txt 1000 -1 1 -1 -1 -1 merged_gt_SURVIVOR_1kbpdist_typesave.vcf
`

The -1 for the minimum SV caller is necessary to obtain all calls even if they might be 0/0 in all samples. 



