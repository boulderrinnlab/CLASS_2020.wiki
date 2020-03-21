1) Run Pipeline -- Intersect peaks in all replicates : widest window.
? Global data set and reproducible 
? LOLA matrix

2) Number of TFs bound at a given promoter
* Validates mRNAs have more TFs
* histogram
* This similar by expression to marta

3) Lead us to find Ghosts: 1,363
  A)*  7 Tfs (elbow in both mRNA and lncRNA promoters)
  = similar expression (some high and some low and ghosts)
  ** GHOST promoters there is no difference between mRNA and lncRNA promoters.
  ** Neighboring gene explain mRNA = NO
  ** ~1,363 GHOST PROMOTERS (mRNA = 382 / 981 lncRNA{45 AS-lncRNA})
  * account for neighboring promoter being expressed
      *(lncRNA ? mRNA ? ) = No
 
  B) Ghost Features
    feature_type,status,count
    lncRNA_promoters,both_off,69
    lncRNA_promoters,neighbor_on,117
    lncRNA_promoters,not_bidirectional,795
    mRNA_promoters,both_off,20
    mRNA_promoters,neighbor_on,117
    mRNA_promoters,not_bidirectional,245

   C) ** If pol II there are more TFs bound at promoter (why no expression)
? Does nascent transcription explain Pol II + versus Pol II - promoters
?? Find repressor 
?? How many genes < 7 TFs are off and what proteins are on both those groups cannot explain it. 

** No go terms associated (could be due to lncRNAs)


4) What are the genes where mRNA and lncRNAs look similar 
?? contour plots show similar pattern zoom into that cloud -- PhyloCSF?


5) TEs