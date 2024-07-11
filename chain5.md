Following https://arxiv.org/pdf/2309.02920:   Gaussian prior on log10Mc with sigma = 0.2.

### Input Files: 
[photometric_fofR/inputs](https://github.com/Sefa76/photometric_fofR/tree/main/inputs)

### likelihood: gaussianprior
* data file: [bbn_log10Mc_gaussianprior.data](https://github.com/Sefa76/photometric_fofR/blob/main/inputs/bbn_log10Mc_gaussianprior.data)
    * (BBN prior on ns and omegab, prior on log10Mc)

### likelihood : euclid_photometric_z_fofr
#### *Weak Lensing optimistic with 2-param baryons BCemu, model: emantis, data: FORGE*
* data file: [wl_opt_fofr_eMantis-FORGE_baryons-priors.data](https://github.com/Sefa76/photometric_fofR/blob/main/inputs/wl_opt_fofr_eMantis-FORGE_baryons-priors.data)
    
* param file: [wl_pes_fofr_eMantis-fitting_baryons.param](https://github.com/Sefa76/photometric_fofR/blob/main/inputs/wl_pes_fofr_eMantis-fitting_baryons.param)

### Proposal CovMat:
[photometric_fofR/results/covmats](https://github.com/Sefa76/photometric_fofR/tree/main//results/covmats)
* [HS6_WL_optbar_emantis.covmat](https://github.com/Sefa76/photometric_fofR/blob/main/results/covmats/HS6_WL_optbar_emantis.covmat)