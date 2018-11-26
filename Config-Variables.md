Documenting the variables used in the **options struct**, `ops`. Each variable here is assigned using: `ops.<variableName>` 

(see `StandardConfig_MOVEME.m`).

# Table of contents
1. [Nfilt](#Nfilt)
2. [nNeighPC](#nNeighPC)
3. [nNeigh](#nNeigh)
4. [whitening](#whitening)
5. [nSkipCov](#nSkipCov)
6. [whiteningRange](#whiteningRange)
7. [chanMap](#chanMap)
8. [criterionNoiseChannels](#criterionNoiseChannels)
9. [Nrank](#Nrank)
10. [nfullpasses](#nfullpasses)
11. [maxFR](#maxFR)
12. [ntbuff](#ntbuff)
13. [scaleproc](#scaleproc)
14. [NT](#NT)
15. [Th](#Th)
16. [lam](#lam)
17. [nannealpasses](#nannealpasses)
18. [momentum](#momentum)
19. [shuffle_clusters](#shuffle_clusters)
20. [mergeT](#mergeT)
21. [splitT](#splitT)
22. [nt0](#nt0)
23. [initialize](#initialize)
24. [spkTh](#spkTh)
25. [loc_range](#loc_range)
26. [long_range](#long_range)
27. [maskMaxChannels](#maskMaxChannels)
28. [crit](#crit)
29. [nFiltMax](#nFiltMax)
30. [dd](#dd)
31. [wPCA](#wPCA)
32. [fracse](#fracse)
33. [epu](#epu)
34. [ForceMaxRAMforDat](#ForceMaxRAMforDat)


## Nfilt - Starting Number of Clusters <a name="Nfilt"></a>
Nfilt sets the initial number of clusters to find. This mean the output (before any auto-merging) will usually have this many clusters, but if `shuffle_clusters = 1`, you may find the output deviates from this value. number  
Typically you want this variable to be 2-4 times the number of recording sites (i.e. channels, `Nchan`) you have. However, the lower the input impedance of your recording sites, the lower you can set this value. A low input impedance indicates that you will still receive large amplitude signals relatively further away from the recording site, hence if all your recording sites were low impedance you might find that they essentially record the same signal - KiloSort will therefore not be able to cluster signals base on a waveform signature that spans multiple channels.


## nt0 - Waveform Window (Samples) <a name="nt0"></a>
Sets the number of samples to take on either side of a detected waveform peak to use as a template, and/or to compare the waveform with other templates.

Excellent example here: [#171](https://github.com/cortex-lab/KiloSort/issues/171)