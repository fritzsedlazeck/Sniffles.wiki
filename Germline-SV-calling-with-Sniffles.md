# Germline SV calling

Sniffles2 is a fast structural variant caller for long-read sequencing, Sniffles accurately detect SVs on germline, somatic and population-level for PacBio and Oxford Nanopore read data.

* To call germline SV with Sniffles only a indexed *bam* file is needed. In order to output deletion (DEL SV) sequences, the reference genome (.fasta) must be specified using e.g. `--reference reference.fasta`.
* Sniffles2 is fully parallelized and uses 4 threads by default. This value can be adapted using e.g. `--threads 4` as option. 
Memory requirements will increase with the number of threads used.
* To also write the binary SNF file, the `--snf` option is required.
* To output read names in SNF and VCF files, the `--output-rnames` option is required.

## Example
<pre>
sniffles --input sample.bam --vcf sample.vcf.gz --reference reference.fasta --snf sample.snf

</pre>

