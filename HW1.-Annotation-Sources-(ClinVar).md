# ClinVar

### What sort of data is it? What sort of information does it offer us?
Housed in NCBI, ClinVar aggregates reports pertaining to the relationship between human variation and phenotypes. In particular, it provides information about a) variants found in patient samples; b) interpretations of clinical significance and evidence for such assertions; c) submitter information; and d) other data supporting the clinical significance. 

The supporting evidence is also rated based on the review status as per ClinVar's guidelines and given a gold star rating to represent the strength of said evidence. Additional information of the process can be found [here](https://www.ncbi.nlm.nih.gov/clinvar/docs/review_status/#ac).

### When and where was it published? Was it published?
It was originally published in 2014 ([ClinVar: public archive of relationships among sequence variation and human phenotype](https://pubmed.ncbi.nlm.nih.gov/24234437/)). Further, it continuously being updated, with the most recent publishing data being 2020 ([ClinVar: improvements to accessing data](https://pubmed.ncbi.nlm.nih.gov/31777943/)).

### Is this annotation set updated regularly or is it a static source?
This annotation set is updated regularly. New reports are regularly submitted to ClinVar, with submissions welcomed from clinical testing labs, research labs, expert panels, etc. Further, the submitting party is able to update their report at any time. The data in ClinVar's website is updated weekly.

### Where can I find this data? 
The data for ClinVar can be downloaded from its [ftp site]( https://ftp.ncbi.nlm.nih.gov/pub/clinvar/). Further, it is possible to access the information programatically via its web services and the UNIX command line.

### How is the data formatted and released? Does it exist in some sort of standard file format?
The data is formatted and released as the following:
* The complete public dataset is provided in XML format and updated weekly
* Information regarding short variants stored in dbNSFP and ClinVar are released in VSF format and updated monthly
* Summary information regarding genes or variants are provided in TSF format and updated monthly
* Disease names and gene-disease relationships are provided in TSV format and updated daily

Specifics regarding each, including the update cycle, path, and coverage can be found [here](https://www.ncbi.nlm.nih.gov/clinvar/docs/maintenance_use/).

### What identifiers are associated with these annotations?
A ClinVar record is identified using their ClinVar accession and version number, as well as identifiers for the gene/allele that the report is referring to using the HGVS expression, published allele names, and other database identifiers. 

## References
Landrum MJ, Chitipiralla S, Brown GR, Chen C, Gu B, Hart J, Hoffman D, Jang W, Kaur K, Liu C, Lyoshin V, Maddipatla Z, Maiti R, Mitchell J, O'Leary N, Riley GR, Shi W, Zhou G, Schneider V, Maglott D, Holmes JB, Kattman BL. ClinVar: improvements to accessing data. Nucleic Acids Res. 2020 Jan 8;48(D1):D835-D844. doi: 10.1093/nar/gkz972. PMID: 31777943; PMCID: PMC6943040.