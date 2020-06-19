Results:

[Class Manuscript](https://docs.google.com/document/d/1XI32dzDuttwfmmk8lWD3O2IgnxHG-81CvdvtqGRXmfI/edit)

[Manuscript-Figures]()

[Michael Snyder / Figure Presentation slides](https://docs.google.com/presentation/d/1ucUmG60y1J6ZAyPvqwoynAyrRhfqyH2w-osrPk-Jkfk/edit?usp=sharing)

I. Run Pipeline 

- [x] features of NF_core and Singularity that are used for reproducibility
- [x] Files that failed 
- [x] Intersecting peaks in replicates for conservative measure
	- [x] DNA binding proteins that failed (MCM etc) -- spoRADic binding.
- [ ] **[mRNA_team_global_clustering](https://github.com/boulderrinnlab/CLASS_2020/issues/29)** validates known controls (binary)
	- [ ] zoom in on ATF3, Pol II etc with colors
- [x] git hub to reproduce the paper

II. Global Promoter properties of DNA binding (count-occurance)
- [ ] Permute peaks with promoters which TFs are significantly overlapped at promoter than by chance (which are not)

? mRNA/ lncRNA specificity score (permutation and or Z score ala Kelley frip)
? Pony examples of lncRNA and mRNA preferred binding 
? More?

- [ ] **[lncRNA_team_profile_plots](https://github.com/boulderrinnlab/CLASS_2020/issues/30)** Show some example profiles for TSS
- [ ] **[TE_team_density_plot](https://github.com/boulderrinnlab/CLASS_2020/issues/31)** of # of co-occurances (#tf's bound per promoter)
- [ ] **[mRNA_team_feature_count_plot](https://github.com/boulderrinnlab/CLASS_2020/issues/32)** of number of peaks per TF vs number of overlaps (linear). 
- [ ] **[mRNA_team_lncRNA_vs_mRNA](https://github.com/boulderrinnlab/CLASS_2020/issues/34)** plot of number of peaks per TF vs lncRNA and mRNA promoters separately (slope ~ .5, validates Mele et al.)
- [ ] **[mRNA_team_lncRNAmRNA_overlaps](https://github.com/boulderrinnlab/CLASS_2020/issues/34)** Determine which TFs prefer lncRNA versus mRNA promoters (example of each)

III. Promoter binding events versus expression

- [ ] **[lncRNA_team_expression_versus_binding](https://github.com/boulderrinnlab/CLASS_2020/issues/35)** number of binding events and expression correlation (linear -- validates mele). Trend line for for mRNA and lncRNA separately.
- [ ] **[TE_team_density_plots](https://github.com/boulderrinnlab/CLASS_2020/issues/36)** Histograms for number of binding events for expressed and non-expressed and lncRNA and mRNA separately (see slide 19 of Snyder presentation for example).

	

IV. Ghosts

- [ ] **[mRNA_team_low_expression_enriched](https://github.com/boulderrinnlab/CLASS_2020/issues/37)** Look at enrichment of TFs on reservoirs with Chi-Squared test.
- [ ] **[lncRNA_team_polII_vs_nonPolII](https://github.com/boulderrinnlab/CLASS_2020/issues/38)** ghost promoters with Pol II versus no pol II (number of binding events different?)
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

- [ ] **[TE_team_repeat_enrichment](https://github.com/boulderrinnlab/CLASS_2020/issues/39)** Permutation analysis of significant overlap with a given "family of repeats" (pony example), Global heat map of significant overlaps and clustering, Ponies for each family 



