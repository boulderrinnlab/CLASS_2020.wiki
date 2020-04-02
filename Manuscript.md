Results:

I. Run Pipeline 

- [x] features of NF_core and Singularity that are used for reproducibility
- [x] Files that failed 
- [x] Intersecting peaks in replicates for conservative measure
	- [x] DNA binding proteins that failed (MCM etc) -- spoRADic binding.
- [ ] **mRNA group** Global clustering validates known controls (binary)
	- [ ] zoom in on ATF3, Pol II etc with colors
- [x] git hub to reproduce the paper

II. Global Promoter properties of DNA binding (count-occurance)

? Global counting : Statistical significance of elbow @7TFs
* Global binding 
* Profile plots
* mRNA and lncRNA have a 1:2 ratio of binding events at promoters (validates Mele)
	*Globally: Peaks hit in promoters more than expected by genomic chance 
		* which TFs don't have significance in promoter overlap genome wide
	* Globally: The more binding a TF has the more promoters (lncRNA and mRNA) it binds
		* Need for permutation analysis in further analyses

? mRNA/ lncRNA specificity score (permutation and or Z score ala Kelley frip)
? Pony examples of lncRNA and mRNA preferred binding 
? More?


3) Promoter binding and gene expression
* Number of binding events correlates with mRNA and lncRNA expression (flip expression norm on it's head and norm by number of TFs bound as prediction of expression?)

? Are there TFs that are enriched on highly expressed versus lowly expressed (not continuous top 10% vs low 10%$not_ghosts)
? Each promoter as a matrix of TF binding and matrix reduction to identify co-occurences in highly expressed versus lowly expressed genes
? The opposite: are there certain factors that correlated with inhibited expression
? Do highly expressed lncRNA and mRNA promoters look similar relative to lowly expressed genes


4) Lead us to find Ghosts: 1,363
*  7 Tfs (elbow in both mRNA and lncRNA promoters)
  = similar expression (some high and some low and ghosts)
  ** GHOST promoters there is no difference between mRNA and lncRNA promoters.
  ** Neighboring gene explain mRNA = NO
  ** ~1,363 GHOST PROMOTERS (mRNA = 382 / 981 lncRNA{45 AS-lncRNA})
  * account for neighboring promoter being expressed
      *(lncRNA ? mRNA ? ) = No
 
Ghost Features
    feature_type,status,count
    lncRNA_promoters,both_off,69
    lncRNA_promoters,neighbor_on,117
    lncRNA_promoters,not_bidirectional,795
    mRNA_promoters,both_off,20
    mRNA_promoters,neighbor_on,117
    mRNA_promoters,not_bidirectional,245

*  If pol II there are more TFs bound at promoter (why no expression)
?Does nascent transcription explain Pol II + versus Pol II - promoters
?? Find repressor 
?? How many genes < 7 TFs are off and what proteins are on both those groups cannot explain it. 

* No go terms associated (could be due to lncRNAs)
What are the genes where mRNA and lncRNAs look similar 
?? contour plots show similar pattern zoom into that cloud -- PhyloCSF?

5) TEs
? Global map of:  What TF have a more than random genomic average of overlapping with which TEs
? Permutations within a family for TFs that are enriched
? What is enriched in LTRs or ERVs > pony



