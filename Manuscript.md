Results:

[Michael Snyder / Figure Presentation slides](https://docs.google.com/presentation/d/1ucUmG60y1J6ZAyPvqwoynAyrRhfqyH2w-osrPk-Jkfk/edit?usp=sharing)

I. Run Pipeline 

- [x] features of NF_core and Singularity that are used for reproducibility
- [x] Files that failed 
- [x] Intersecting peaks in replicates for conservative measure
	- [x] DNA binding proteins that failed (MCM etc) -- spoRADic binding.
- [ ] **mRNA_team_global_clustering** validates known controls (binary)
	- [ ] zoom in on ATF3, Pol II etc with colors
- [x] git hub to reproduce the paper

II. Global Promoter properties of DNA binding (count-occurance)
- [ ] Permute peaks with promoters which TFs are significantly overlapped at promoter than by chance (which are not)

? mRNA/ lncRNA specificity score (permutation and or Z score ala Kelley frip)
? Pony examples of lncRNA and mRNA preferred binding 
? More?

- [ ] **lncRNA_team_profile_plots** 
- [ ] **TE_team_histogram** of # of co-occurances (#tf's bound per promoter)
- [ ] **mRNA_team_feature_count_plot** of number of peaks per TF vs number of overlaps (linear). 
- [ ] **mRNA team_lncRNA_vs_mRNA** plot of number of peaks per TF vs lncRNA and mRNA promoters separately (slope ~ .5, validates Mele et al.)
- [ ] **mRNA_team_permuted_feature_overlaps** Permute to determine which TFs prefer lncRNA versus mRNA promoters (example of each)

III. Promoter binding events versus expression

- [ ] **lncRNA_team_expression_versus_binding** number of binding events and expression correlation (linear -- validates mele).
- [ ] **mRNA team** mRNA promoter binding events versus experssion for mRNA and lncRNA separately.
- [ ] **lncRNA team** Compare and contrast expressed lncRNA and mRNA promoters for similarities and differences in binding factors
- [ ] **TE team** distribution of binding events at "not expressed promoters" -- elbow at 7. (pony example)
- [ ] **TE team** subset permutations are there TFs that are enriched on highly expressed versus lowly expressed (not continuous top 10% vs low 10% ghosts). 
	

IV. Ghosts

- [ ] **mRNA team** Lead us to find Ghosts: 1,363. Characterize mRNA, lncRNA and bidirectional distributions
- [ ] **TE team** permutation subset of TFs in Ghosts versus non-ghosts.
- [ ] **lncRNA team** ghost promoters with Pol II versus no pol II (number of binding events different?)
- [ ] ? Nascent RNA seq ?


GHOST initial results:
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

V. Repeat family properties of DNA binding

- [ ] **TE team** Permutation analysis of significant overlap with a given "family of repeats" (pony example)
- [ ] **TE team** Globabal heat map of significant overlaps and clustering.
- [ ] **TE team** Ponies for each family 



