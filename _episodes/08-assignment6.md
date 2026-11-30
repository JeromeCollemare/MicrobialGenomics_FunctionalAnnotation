---
title: "Functional annotation: Assignment 6 - case study for genome mining"
teaching: 0
exercises: 45
questions:
- How can we identify the biosynthetic genes involved in the production of a metabolite of interest? 
objectives:
- Predict biosynthetic gene clusters encoded in a fungal genome
- Identify similar biosynthetic genes
- Explore biosynthetic genes encoded at the locus
keypoints:
- Biological knowledge is needed to elaborate hypotheses for the mining
- Genome mining is a step-by-step approach that requires different bioinformatics tools
---

#  Background

In this exercise, we want to identify a candidate biosynthetic gene cluster (BGC) for the production of talaroderxine C by the fungus *Periconia macrospinosa*.

This molecule is an aromatic polyketide with three benzene rings, of which one is reduced, it is a dimer and it is structurally related to the viriditoxin compound for which the BGC is characterized in *Paecilomyces variotii*.

Based on these observations, we can elaborate several hypotheses that will guide the genome mining:
1) The biosynthesis involves a non-reducing polyketide synthase (nrPKS) similar to VdtA in the viriditoxin pathway
2) A multi copper oxidase (also known as laccase) is involved in making the dimer, similar to VdtB in the viriditoxin pathway
3) A short chain dehydrogenase/reductase is involved in reducing the ring, similar to vdtF in the viriditoxin pathway
4) The three genes in *P. macrospinosa* are homologs of the viriditoxin BGC genes

#  Genome mining

We first need to retrieve the assembly and gene prediction. The assembly file (GCA_003073855.1_Perma1_genomic.fna) and gene prediction (annotation features) file (genomic.gff) for *Periconia macrospinosa* were downloaded from the NCBI genome repository and are available on the server.

To start the genome mining, we first use fungiSMASH (https://fungismash.secondarymetabolites.org/#!/start) to identify genomic regions that encode putative BGCs. Upload the assembly and gff files. Choose "relaxed" detection strictness. Turn off all "Extra features" and then select the following extra features: “MIBiG cluster comparison”, “Cluster Pfam analysis”, “Pfam-based GO term annotation”. It will take about 30 minutes.

While fungiSMASH is running, go to the NCBI homepage (https://www.ncbi.nlm.nih.gov).

> ## Question 1
> 
> Search for the VdtA (viriditoxin nrPKS) and VdtB (viriditoxin laccase) proteins in the NCBI Protein repository. Open both protein webpages in different tabs in your browser or copy the full protein sequences in fasta format in a text file
>
>> ## Solution
>> 
>> Protein accession numbers are A0A443HK81.1 for VdtA and A0A443HK79.1 for VdtB
>>
> {: .solution}
{: .challenge}

Run BlastP on NCBI (https://blast.ncbi.nlm.nih.gov/Blast.cgi) using the VdtA and VdtB protein sequences as query, and choose as Organism (in Choose search set box) *Periconia macrospinosa* (taxid:97972).
NB: use the link to Run BLAST on the protein webpages or copy paste both sequences on the BlastP webpage.

Click on the accession number of the best hit for each search to access information about the *P. macrospinosa* protein and retrieve information about the CDS (“locus tag” and “coded by” which corresponds to gene IDs and scaffold number and genome coordinates).

> ## Question 2
> 
> Are the best hit for each protein encoded at the same locus in *P. macrospinosa*?
>
>> ## Solution
>> 
>> The best VdtA hit is PVI03119.1 (total score 608, 84% coverage, e-value 0, 51% identity). The locus tag is DM02DRAFT_698930, which is coded by join (KZ805335.1:183496..183782,KZ805335.1:183833..184118,KZ805335.1:184241..185765,KZ805335.1:185832..190426,KZ805335.1:190482..190535).
>> It means this VdtA homolog with protein ID 698930 is encoded on scaffold KZ805335.1, between the coordinates 183496 and 190535. 
>>
>> The best VdtB hit is PVI03118.1 (total score 1963, 100% coverage, e-value 0, 44% identity). The locus tag is DM02DRAFT_521543, which is coded by join (KZ805335.1:<180093..180258,KZ805335.1:180271..180335,KZ805335.1:180391..181953).
>> It means this VdtB homolog with protein ID 521543 is encoded on scaffold KZ805335.1, between the coordinates 180093 and 181953.
>>
>> Both proteins are encoded on the same scaffold and separated by 1543 bp only. We can conclude that they are located at the same locus in the genome. 
>>
> {: .solution}
{: .challenge}

Now, go to the fungiSMASH results that should be ready, and let's try to find a candidate BGC.

> ## Question 3
> 
> Look at the overview on top and figure out which information is provided in this panel. How many regions encoding PKSs are present in the genome (some regions encode different types and are indicated as hybrid)? A representation of the locus with gene annotation is showed when you click on a region.
>
>> ## Solution
>> 
>> Regions encoding PKSs are indicated in orange: 35 loci encode PKSs.
>> Regions encoding different types of core enzymes are indicated in light blue. Out of 18 regions, 8 encode a PKS.
>>
> {: .solution}
{: .challenge}

We expect an nrPKS to be involved in the production of talaroderxine C. nrPKSs are characterized by the following conserved domains: SAT-KS-AT-PT-TE, while reducing PKSs start immediately with the KS domain. Such organization is found in the NRPS/PKS domains tab of the fungiSMASH results on each region description.

> ## Question 4
> 
> How many nrPKSs are encoded in the regions identified by fungiSMASH?
>
>> ## Solution
>> 
>> Out of the 35 PKS-containing regions, the 4.1, 17.1, 18.1, 36.2, 48.1, 117.1, 146.1, 256.1 and 364.1 (9 loci) encode an nrPKS. Out of the 8 hybrid regions, 153.1 and 354.1 (2 loci) also encode an nrPKS.
>>
> {: .solution}
{: .challenge}

Use the information from the Blast analysis to identify the corresponding fungiSMASH result and look at the locus. An overview of the predicted conserved domains are found in the Pfam domains tab.

> ## Question 5
> 
> Which other enzymatic functions are encoded at the locus? Can you find a gene that encodes a short chain dehydrogenase/reductase?
>
>> ## Solution
>> 
>> The VdtA and VdtB best hits are located on scaffold KZ805335.1, which comprises two PKS regions, 36.1 and 36.2. Only region 36.2 encodes an nrPKS and the localisation on the scaffold, 153,496 - 220,535, correspond to the coordinates of the homologues found by Blast.
>> We indeed find DM02DRAFT_698930 as the VdtA homologue and DM02DRAFT_521543 as the VdtB homologue. Downstream of the PKS gene, we find 13 predicted genes, for which 4 contain Pfam conserved domains according to fungiSMASH: 2 transcription factors, 1 Hemerythrin protein and 1 peptidase. Upstream of the laccase gene, we find 9 predicted genes, for which 4 contain Pfam conserved domains according to fungiSMASH: 1 MFS transporter, 2 fatty acid synthases and 1 short chain dehydrogenase. Thus, we indeed find at the locus the expected function encoded by DM02DRAFT_521457.
>>
> {: .solution}
{: .challenge}

So far, the combination of BLAST and locus analysis indicates that we have found a promising BGC candidate for the production of talaroderxine C.

> ## Question 6
> 
> What is the next step to link this BGC to the production of talaroderxine C?
>
>> ## Solution
>> 
>> The genome mining identified a candidate BGC only. A possible next step is to look at gene expression during the production of talaroderxine C, and if possible, compare expression levels to a condition where the compound is not produced. Other approaches like targeted gene deletion or heterologous expression could also be used, but these experiments are usually performed once the candidate BGC is supported with expression data.
>>
> {: .solution}
{: .challenge}


{% include links.md %}
