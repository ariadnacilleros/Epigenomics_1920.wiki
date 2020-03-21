## Delivery Epigenomics 19-20
### Ariadna Cilleros Portet

**Describe the workflow of a ChIP-seq experiment.** 

Chromatin Immunoprecipitation (ChIP) is an experimental technique based on the usage of a specific antibody directed against a Transcriptional Factor (TF) or histone mark of our interest. It can target a limited number of loci (ChIP-qPCR or ChIP-on-chip) or the whole genome (ChIP-seq). So, ChIP-seq is a technique for genome-wide profiling of DNA-binding proteins, histones modifications or nucleosomes. For example, if we want to identify the locations of the genome where a specific TF is bounded, the first thing that we will do will be a formaldehyde treatment of our sample (cross-linking). This step will allow us to fix all the proteins bounded in the DNA, even the ones we are not interested in. Once fixed, we will cut the DNA into small fragments (aprox. 300bp) by sonication or enzymatic digestion, for example. And we will select the fragments where our protein of interest is bound using a specific antibody against our TF. The problem of using only one specific antibody is that it can recognize other proteins very similar, so to avoid having false positives, we will isolate the proteins bound by the first antibody with a second antibody and we will wash everything else away (immunoenrichment). Once we only have out DNA fragments of interest, we will reverse the formaldehyde treatment by warming up everything and wash away the proteins, in this case, the TFs. With the obtained DNA fragments, we will prepare a library to sequence them in the next step, usually by next-generation sequencing.

**Why do we need a control in ChIP-seq experiments?**

We use controls because of two main reasons; the DNA breakage by sonication is not uniform and platform-specific sequencing biases. The DNA breakage by sonication is not uniform in some regions of the genome because states of open chromatin are preferentially represented in the sonicated sample, while tightly packed regions are sheared to a lesser extent. This may lead to false-positives read enrichment in open-chromatin regions. Also the platforms to perform the sequencing, have an specific bias which can increase the nonuniformity of the sample. 

**Explain at which stage of a ChIP-seq processing analysis and how we combine the information of ChIP and control reads. Describes the output files we get if we are using the tool MACS2.**

The stage where is combined the information of ChIP and control reads is the peak calling. From the sequencing, we obtain small fragments sequenced at the 5’ end of the DNA sequence where proteins are bound. So, profiles for the two strands are combined either by shifting each distribution towards 3’ end or by extending the mapped sequence and then adding the fragments together. Once a combined profile from the two strands is built, a typical peak caller algorithm divides the genome in consecutive windows and scans it for enriched sites, by computing the fold enrichment of the amount of reads in the ChIP sample relative to that of the controls. After all this, the information of ChIP and control reads is again combined to compute the multiple testing correction. 

In the case of MACS2 we combine the information of ChIP with the controls to compute the combined profile of the two strands when the shifting method is used, to calculate the fold enrichment and the False Discovery Rate (FDR) for multiple testing. From MACS2 peak calling we obtain two types of files; Bed and Wig. Bed files mainly contain the genomic coordinates of the peaks detected by MACS2, while the Wig can contain three types of information: pile-up signal, fold-enrichment, and p-value. The pile-up signal is the signal created after doing the extension, but it doesn’t take in count the controls, so this data can contain some bias. The fold-enrichment signal is the difference between the number of reads that you have in your experiment (ChIP) versus the ones that you have in your controls. 

**What is a pipeline? In the case of the ENCODE ChIP-seq pipeline, which steps of the analysis of ChIP-seq data does it contain?**

A processing pipeline is a set of analysis that may be versioned as changes are made to the code and software components. For example, the [ENCODE](https://www.encodeproject.org/pages/pipelines/) Data Coordinating Centre Uniform Processing Pipelines are designed to create high-quality, consistent, and reproducible data. These pipelines are composed of discrete steps that can represent an algorithm, a software tool, or a file format manipulation. These steps are applied to the primary data (generated from an experimental assay) to produce visualizable data. In the case of Chromatin Immunoprecipitation pipelines of ENCODE, the pipelines take input fastqs from replicated experiments and controls as well as reference fasta’s for the initial read mapping. 

We can make two distensions inside the ChIP-seq pipeline; histone ChIP-seq and TF ChIP-seq. Both start with a reference genome which is indexed. With this genome index and our reads a fastq concatenation, alignment and filtering are performed. This give us a following alignments and unfiltered alignments. From the alignments, through peak calling and signal generation, we obtain fold change over control, signal p-value and peaks. In the histone ChIP-seq pipeline we obtain these three objects from the same procedure which is done by MACS and BEDTools. But in TF ChIP-seq in one hand obtained the peaks by the peak calling step performed by SPP and Phantompeakqualtools. And in the other hand, the fold change and the p-value are obtained by a signal generation procedure by MACS. This difference is because TF tend to have more narrow peaks than histone modifications, and this end up with different background distributions, so we have to use different peak callers. In the case of histone ChIP-seq, with the peaks obtained, if the experiment has replicates, a replicate concordance is performed. In the case of unreplicated experiment, the partition concordance step is a naïve overlap strategy used to identify stable peaks across pseudoreplicates. In the case of TF ChIP-seq, Irreproducible Discovery Rate (IDR) analysis is performed from which we obtain conservative and optimal IDR peaks. Conservative IDR peaks are peaks derived from IDR analysis of biological replicates, and optimal IDR peaks are the largest set of peaks derived from IDR analysis of biological replicates and pseudoreplicates. In the case of unreplicated experiment, there are no corresponding optimal and conservative peak sets in the unreplicated case because there are no true replicates. 

In summary, from replicate histone ChIP-seq we obtain a bigBed with all the peaks and another bigBed with the replicated peaks. In the case of unreplicate ChIP-seq, we also obtain a bigBed with all the peaks, and a bigBed with the stable peaks. 

For replicate TF ChIP-seq experiment, we obtain a bigBed with all the peaks, and another one which also includes the results of the IDR analysis (conservative and optimal peaks). But in the case of unreplicate TF ChIP-seq analysis, apart from a file with all the peaks, we obtain another bigBed which contains the pseudoreplicades IDR threshold peaks. 

### EN-TEx ChIP-seq data

**For the same EN-Tex donor that we have used in the hands-on session in class, use the Experiment Search Toolbar from the ENCODE portal to find all released experiments testing chromatin accessibility in stomach and sigmoid colon (assembly GRCh38).**

**Which filters did you use?**
* Assay type: DNA accessibility.
* Assay title: ATAC-seq AND DNAse-seq.
* Status: released. 
* Genome assembly: GRCh38.
* Biosample term name: sigmoid colon AND stomach. 

**How many experiments are there?**

I found 4 experiments: ATAC-seq of stomach (ENCSR851SBY), ATAC-seq of sigmoid colon (ENCSR086OGH), DNAse-seq of stomach (ENCSR163PKT) and DNAse-seq of sigmoid colon (ENCSR391YAV).

**Paste here the link to download the corresponding metadata file.** 

https://www.encodeproject.org/metadata/?type=Experiment&replicates.library.biosample.donor.uuid=d370683e-81e7-473f-8475-7716d027849b&status=released&assay_slims=DNA+accessibility&assembly=GRCh38&biosample_ontology.term_name=sigmoid+colon&biosample_ontology.term_name=stomach

**Download the metadata and parse it to get:**
* File ID of bigWig file for fold-change over control in sigmoid colon ATAC-seq experiment: ENCFF997HHO
* File ID of bigWig file for fold-change over control in stomach ATAC-seq experiment: ENCFF415RKU
* Paste the code used and the corresponding IDs. 

`../bin/download.metadata.sh “https://www.encodeproject.org/metadata/?type=Experiment&replicates.library.biosample.donor.uuid=d370683e-81e7-473f-8475-7716d027849b&status=released&assay_slims=DNA+accessibility&assembly=GRCh38&biosample_ontology.term_name=sigmoid+colon&biosample_ontology.term_name=stomach”`

`grep -F sigmoid_colon metadata.tsv | grep -F fold_change | grep -F ATAC-seq | awk 'BEGIN{FS=OFS="\t"; print "file_id\ttissue\ttarget\tsample"}$2=="bigWig"{print $1, $7, $19, "IP"}' > bigWig_colon.ids.txt`

`grep -F stomach metadata.tsv | grep -F fold_change | grep -F ATAC-seq | awk 'BEGIN{FS=OFS="\t"; print "file_id\ttissue\ttarget\tsample"}$2=="bigWig"{print $1, $7, $19, "IP"}' > bigWig_stomach.ids.txt`

### Aggregation plot

**What is an aggregation plot?**
 
An aggregation plot is a plot which allows us to inspect the distribution of continuous ChIP-seq signal (pile-up, fold-change or p-value) over a set of genomic coordinates provided in BED format. In the hands-on we generate an aggregation plot of the FC signal around the TSS because we were studying the H3K4me3 histone mark which is known to be related to promoters of actively expressed genes. The genomic coordinates were a set of protein-coding genes. 

**Which tool do we use to generate one?**

The tool that allows us to create the aggregation plot is the R script aggregation.plot.R, but we use a few tools before this one to prepare the input data. 

**Which input data do we need?**

As input, we need bigWig files, in this case, FC, and the expression matrices of our genomic coordinates of interest, which in this case are going to be the 1000 most and least expressed genes of stomach and sigmoid colon tissues. As additional data, in this case, we also use a Gencode annotation file, which allows us to select protein-coding genes in a previous step of the aggregation plot.  

**Have a look at the aggregation plot done during the hands-on. Are the plots consistent between the two tissues?**

In my opinion, both plots are consistent because they show the same pattern even if we are talking about different tissues. Looking at the pattern, we can see the characteristics peaks of H3K4me3, but we can see that the fold-change between ChIP and controls, is greater in the most expressed genes and lower with the least expressed. This could mean that this mark is more present in the promoters of the protein-coding genes actively expressed, and less abundant when we are talking about genes with lower expression. 

**Is this what you would expect, given the relationship between H3K4me3 and gene expression?**

Taking in count that H3K4me3 is a histone mark which is related to the promoters of actively expressed genes, we expected to see higher levels of the mark in the most expressed genes and lower levels in the least expressed. And this is what we can clearly observe from the plots. But we can observe that in the stomach, the aggregation plot doesn’t have much difference between the two distributions than in sigmoid colon. I suppose that this effect could be related to a biological aspect because at the end they are different tissues, but without more information, I wouldn’t discard that this could be related to technical or batch effects. 

**Why is it important to know the approximate location of a specific histone mark with respect to the gene?**

This information is required in the step in which we build the matrix to compute the correlation between the gene expression and the histone mark. When we build the matrix, we compute the mean of the signal of the mark, so we need to know which position of a canonical gene it is located in. In the case of H3K4me3 we did the mean of the signal in the promoter region, which was defined as ± 2Kb from the Transcriptional Start Site. If we don’t have details regarding the position of the mark respect to the gene, trying to find the “correct” mean signal will be like looking for a needle in a haystack, and we couldn’t perform correctly the correlation. 

![aggregation plot sigmoid_colon](https://user-images.githubusercontent.com/43587721/77225671-7369a000-6b71-11ea-9a96-80bf32959887.png)

![aggregation plot stomach](https://user-images.githubusercontent.com/43587721/77225721-fa1e7d00-6b71-11ea-8652-f941f756de1f.png)

### Scatter plot

**What type of plot are we using to visualize the correlation between two variables?**

To visualize the correlation between two variables, we use a scatter plot (scatterplot.correlation.R).

**Have a look at the plots generated during the hands-on to assess the correlation between expression and H3K4me3. Are the results consistent between the two tissues?**

In my opinion, both plots are consistent because they show the same pattern even if we are talking about different tissues. Looking at the pattern, we can see that we don’t obtain a high correlation (cc value near 1) because even if it seems that the mark is well correlated with the low expression, the high expression, is not that good correlated. So, we can say that these two plots are consistent because both follow the same pattern, and this is shown because the correlation values are similar even if we come from different data.  

**Would you expect this degree of correlation? Formulate an interpretation of the results.**

I wouldn’t expect this degree of correlation, I would expect a degree nearer to one, having a better correlation, because it seems that the presence of H3K4me3 is very well correlated with the high expression in theory. But here we see that this clear correlation described in different sites is more sensible that we can think at the beginning.  This lack of correlation in the second term could be because of two reasons: 1) the expression of a gene not depends only in one epigenetic mark and related to this 2) the histone mark has some limitations compared to the wide range of expression of a gene. What I am trying to say is that for each gene we have two copies from the progenitors, which will be regulated by one nucleosome each, but each nucleosome has two histones of each type. Therefore, you may have at most 4 histones H3 tri-methylated at Lysine 4 inside a cell, this gives you a dynamic range from 0 (having any mark H3K4me3 in that gene) to 4 (having all the possible marks H3K4me3 in that gene). But, as we said, the expression of a gene is a wide range, so a gene can rapidly reach all the 4 copies of H3 tri-methylated at its promoter and keep increasing the expression due to other factors. For example, imagine that we have two genes A and B, in which A have 50 TPMs and B 100 TPMs. Both have the 4 methylations (H3K4me3), even though the expression levels are very different. This will result in a low level of correlation. 

So, the lack of co-factors, like other epigenomic events, and the limitation of the dynamic range of one histone mark compared to the wide range of gene expression levels, could produce this low correlation. 

![scatterplot correlation sigmoid_colon](https://user-images.githubusercontent.com/43587721/77225738-2934ee80-6b72-11ea-8486-559ed13b1a64.png)

![scatterplot correlation stomach](https://user-images.githubusercontent.com/43587721/77225753-4bc70780-6b72-11ea-8eac-044ef8ff320b.png)

### Boxplot

**During the hands-on session, we have checked the level of expression of genes with tissue-specific H3K4me3 marking. Are these results consistent with the degree of correlation we have observed in point 8?**

What we can see is that for unspecific genes, the ones that are marked are more expressed than ones that aren’t marked, and this accomplish what is affirmed in Kimura et al.(2013), “_Among histone modifications, trimethylated H3K4 (H3K4me3) is a good marker associated with actively transcribed genes. In active genes, H3K4me3 is enriched around transcription start sites (TSS)._” Even if it is proving the theory affirmed in Kimura (2013), these results are not consistent with the correlation observed. As we said, in the correlation plot we obtained a low correlation value because the high expression wasn’t well correlated with the presence of the mark due to the limitations of considering only one histone mark as a result of the expression range. This bad correlation is not observed in the boxplot; therefore, we can’t say that the results are consistent. 

**Do you observe any unexpected behaviour?**

These boxplots compare the distribution of expression values between genes marked by H3K4me3 in both tissues, genes with sigmoid colon-specific marking, genes with stomach-specific marking and genes not marked in any of the two tissues. With these results we can draw two main observations. 

In one hand, we can see that unspecific genes are more expressed when they are marked than when they are not. This is not unexpected, as we said above, this is what we can expect. The only thing that we can say about this is that even in the scatter plot wasn’t observed a good correlation between the high levels of expression and the presence of the mark, the statement was accomplish in the distribution of the gene expression values. 

In the other hand, the genes with stomach specific marking are more expressed in stomach than in colon, which is completely expected because these genes are tissue specific and what we wait to see is that they are more expressed in the tissue from where the mark comes from. Even this is observed, the log2(TPMs+1) is not very high in the case of the stomach, which we could say that this is unexpected but taking in count that the expression of a gene is a multifactorial event, this observation could be expected. In the case of sigmoid colon-specific marking, we see that there is more expression of these genes in this organ than in stomach, but here what we can highlight is that even these genes are marked in a tissue specific way, they are also expressed in the other tissue. This could be easily related to the fact that the gene expression depends in many events, and maybe what we are observing is that other epigenomic marks are allowing the expression of these genes in the stomach. But this doesn’t take away that in that in this case we are talking about an H3K4me3 which is ubicated there because of the tissue specificity, and this is reflected in the fact that in general the expression of these set of genes is higher in the sigmoid colon than in the stomach. 

![boxplot_expression](https://user-images.githubusercontent.com/43587721/77226044-5c2cb180-6b75-11ea-9788-a95f2c272c5c.png)

**How would you relate the presence of gene with tissue-specific marking with the GO terms obtained?**

In the case of the stomach, we obtained that most of the genes specifically marked in this tissue were involved in the immune system. This makes sense because as it is said in G. Vinghi et. al(2008), “_The gastrointestinal system plays a central role in immune system homeostasis. It is the main route of contact with the external environment and is overloaded every day with external stimuli, sometimes dangerous as pathogens (bacteria, protozoa, fungi, viruses) or toxic substances, in other cases very useful as food or commensal flora. The crucial position of the gastrointestinal system is testified by the huge amount of immune cells that residue within it._” So, we can relate the presence of these genes with tissue-specific marking with the GO terms obtained due to the central role in the immune system of the gastrointestinal system. 

In the case of the sigmoid colon, we obtained very few GO terms enriched and with lower log p-values compared with the stomach. The most enriched pathway is the homophilic cell adhesion via plasma membrane adhesion molecules. It is well known that epithelial tissues, like the ones that can be found in the sigmoid colon, achieve a highly organized structure due to cell-cell junction complexes (M. Bujko, 2015), so this enrichment can be expected. In the case of myelination, it is explained in AmiGO2 that this is a process in which myelin sheaths are formed and maintained around neurons. Even that we obtained this process enriched, this is very common in different parts of the body and there isn’t many information about this in the sigmoid colon. So, maybe compared to the conditions of the samples of the stomach this process is enriched in the sigmoid colon, but this is not exclusive of it. The third biological process was anterior/posterior axis specification which in AmiGO2 is defined as, “_The establishment, maintenance and elaboration of the anterior/posterior axis. The anterior-posterior axis is defined by a line that tuns from the head or mouth of an organism to the tail or opposite end of the organism._” This makes sense because the sigmoid colon is one of the last parts of the gastrointestinal system just before the rectum, so the enrichment of this pathways specifically in the sigmoid colon is due to anatomic reasons of the body systems. The case of cellular polysaccharide biosynthetic process makes sense as well because as it is reported in A. Lovegrove et al.(2017), the polysaccharides are one of the major energy sources for the colonic epithelial cells, moderates hepatic lipid metabolism and are also fermented by the bacterial enzymes of the colon. Finally, the adult locomotory behaviour is the specific movement from place to place of an organism in response to external or internal stimuli (AmiGO2, 2020). Again, this is not specific from sigmoid colon, but it is reported that the administration of low molecular weight heparins on colon anastomosis in rats produced a differential expression of genes involved in locomotory behavior (N. Krzesniak, 2011).

In conclusion in the case of the stomach the biological processes where more enriched and strategically associated with this organ due to its immunological role. And in the case of sigmoid colon, the processes weren’t that enriched and few of them have more or less specific meaning in the organ, but even there were specifically marked compared to the stomach, most of the GO terms obtained were general. 

![GO_stomach](https://user-images.githubusercontent.com/43587721/77225778-a7919080-6b72-11ea-92f1-8d1b793feff6.png)

![GO_sigmoid_colon](https://user-images.githubusercontent.com/43587721/77225777-a6f8fa00-6b72-11ea-8c77-3c744bd1b714.png)

### Venn diagram

**Have a look at the Venn diagram generated in the last task. Comment on the number of peaks shared: is there more sharing peaks if different type in the same tissue (e.g. H3K4me3 & POLR2A of the stomach), or between peaks of the same type in different tissues (e.g. H3K4me3 of the stomach and sigmoid colon)?**

The greatest number of peaks (5359) are achieved between peaks of the same type in different tissue, like in the case of stomach H3K4me3 and sigmoid colon H3K4me3. This could be due to that the major number of peaks are common and not tissue specific. Also, there is a big number of peaks (5839) between the mark H3K4me3 and POLR2A in both tissues, which could be indicating that there could be a high correlation between these two types of marks. J. Vanhove & M. Pistoni et. al(2016) affirms that “_Gene activity has been linked to high levels of tri and demethylation of histone 3 lysine 4 (H3K4me3/me2) together with the binding of RNA polymerase II (POL2RA) at transcriptional start sites_”. So, the observation of these peaks makes sense because both marks are correlated with gene activity in the same way, and as we said the expression of a gene depends on different events, so probably these two are complementing each other. Another point where we can see a big number of common peaks in the zone where we found the H3K4me3 mark in both tissues and POLR2A in the sigmoid colon (3263). This means that these peaks are founded with H3K4me3 in the stomach and sigmoid colon, but also with POLR2A in the case of the second tissue, respectively. But this doesn’t happen when the distinction mark POLR2A is found in the stomach (428) and not in the sigmoid colon. I didn’t find research on this issue, but it seems for any reason that it is more common to found H3K4me3 mark in sigmoid colon and stomach at the same time than POLR2A in the first tissue, respectively, but not when this happens in the stomach. In general, we can see that there are more common peaks in different tissues when we talk about H3K4me3, but in the case of POLR2A, it seems to have more common peaks within the same tissue than the same mark. Also, a part of these two general ideas, there seems to be a good correlation between H3K4me3 and POLR2A as it was described previously in other publications. 

![H3K4me3_POLR2A_Venn](https://user-images.githubusercontent.com/43587721/77225866-a4e36b00-6b73-11ea-943c-03b4820053aa.png)

### H3K27ac

**(Extra question) Compute the percentage of genes with peaks of H3K4me3 and H3K27ac in the same donor and tissues we have used during hands-on. Provide the code. (We previously have bigBed files for H3K4me3 from the hands-on)**

#Obtain ids for H3K27ac

`grep -F H3K27ac-human metadata.tsv |awk 'BEGIN{FS=OFS="\t"} $2=="bigBed_narrowPeak" && $3=="stable_peaks" && $44!="hg19" {print $1, $7, $19}' | sort -k2,2 >> bigBed.peaks.ids.txt`

#Download files 

`awk '$3=="H3K27ac-human"{print $1}' bigBed.peaks.ids2.txt |while read filename; do    wget -P bigBed.files "https://www.encodeproject.org/files/$filename/@@download/$filename.bigBed"; done`

#Convert bigBed to bed

`awk '$3=="H3K27ac-human"{print $1}' bigBed.peaks.ids.txt |while read filename; do    ../software/bigBedToBed bigBed.files/"$filename".bigBed bed.files/"$filename".bed; done`

#Genes with peaks H3K27ac in both tissues

`grep -F H3K27ac bigBed.peaks.ids.txt |cut -f-2 |while read filename tissue; do    bedtools intersect -a bed.files/gencode.v24.protein.coding.non.redundant.TSS.bed -b bed.files/"$filename".bed -u |  cut -f7 |sort -u > downstream.analyses/peaks.analysis/genes.with.peaks."$tissue".H3K27ac.txt; done`

#Venn Diagram

`Rscript ../bin/VennDiagram.4groups.R --setA downstream.analyses/peaks.analysis/genes.with.peaks.stomach.H3K4me3.txt --setB downstream.analyses/peaks.analysis/genes.with.peaks.stomach.H3K27ac.txt --setC downstream.analyses/peaks.analysis/genes.with.peaks.sigmoid_colon.H3K4me3.txt --setD downstream.analyses/peaks.analysis/genes.with.peaks.sigmoid_colon.H3K27ac.txt --output downstream.analyses/peaks.analysis/Venn.Diagram.H3K4me3.H3K27ac.png`

**Provide the Venn Diagram of the intersection.**

![H3K27ac_H3K4me3_Venn](https://user-images.githubusercontent.com/43587721/77226017-12dc6200-6b75-11ea-9697-18cd47441129.png)

