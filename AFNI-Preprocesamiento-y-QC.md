# Primero correr todo en FSL

```
fsl_sub -N N4afni N4BiasFieldCorrection -d 3 -i sub-020_T1w.nii -o sub-20_T1w_N4.nii
```

```module load freesurfer/7.4.1```

```fsl_sub -N sub-20 recon-all -subject sub-20 -i sub-20_T1w_N4.nii -all```

```export SUBJECTS_DIR=/misc/tezca/egarza/Practica/afniproc```

# Al terminar, se corre todo para convertirlo a formato SUMA

 ```@SUMA_Make_Spec_FS -sid sub-20 -NIFTI```

# Antes de correr afni_proc.py correr este SSWarper para obtener transformaciones y cerebro T1w sin craneo.

```tcsh SSwarper```

```
#!/bin/tcsh

set mainpath="/misc/tezca/egarza/Practica/afniproc"
set SUMA="/misc/tezca/egarza/Practica/afniproc/SUMA"

@SSwarper -input $mainpath/sub-20_T1w_N4.nii                    \
                    -subid $mainpath/sub20                      \
                    -odir  $mainpath/sub20_anat_warped  \
                    -base  MNI152_2009_template_SSW.nii.gz
```

```
#!/bin/tcsh

set mainpath="/misc/tezca/egarza/Practica/afniproc"
set SUMA="/misc/tezca/egarza/Practica/afniproc/SUMA"
set warp="/misc/tezca/egarza/Practica/afniproc/sub20_anat_warped"

afni_proc.py                                                                                            \
    -subj_id                  sub-020.rest                                                              \
    -blocks                   despike tshift align tlrc volreg blur                                     \
                              mask scale regress                                                        \
    -radial_correlate_blocks  tcat volreg regress                                                       \
    -copy_anat                $warp/anatSS.sub20.nii                                                            \
    -anat_has_skull           no                                                                        \
    -anat_follower            anat_w_skull anat $warp/anatU.sub20.nii                                           \
    -anat_follower_ROI        aaseg anat                                                                \
                              $SUMA/aparc.a2009s+aseg_REN_all.nii.gz                                            \
    -anat_follower_ROI        aeseg epi                                                                 \
                              $SUMA/aparc.a2009s+aseg_REN_all.nii.gz                                            \
    -anat_follower_ROI        FSvent epi $SUMA/fs_ap_latvent.nii.gz                                             \
    -anat_follower_ROI        FSWe epi $SUMA/fs_ap_wm.nii.gz                                                    \
    -anat_follower_erode      FSvent FSWe                                                               \
    -dsets                    $mainpath/sub-020_task-rest_bold.nii.gz        \
    -tcat_remove_first_trs    2                                                                         \
    -align_unifize_epi        local                                                                     \
    -align_opts_aea           -cost lpc+ZZ                                                              \
                              -giant_move                                                               \
                              -check_flip                                                               \
    -tlrc_base                MNI152_2009_template_SSW.nii.gz                                           \
    -tlrc_NL_warp                                                                                       \
    -tlrc_NL_warped_dsets     $warp/anatQQ.sub20.nii $warp/anatQQ.sub20.aff12.1D                                \
                              $warp/anatQQ.sub20_WARP.nii                                                       \
    -volreg_align_to          MIN_OUTLIER                                                               \
    -volreg_align_e2a                                                                                   \
    -volreg_tlrc_warp                                                                                   \
    -blur_size                4                                                                         \
    -mask_epi_anat            yes                                                                       \
    -regress_motion_per_run                                                                             \
    -regress_ROI_PC           FSvent 3                                                                  \
    -regress_ROI_PC_per_run   FSvent                                                                    \
    -regress_make_corr_vols   aeseg FSvent                                                              \
    -regress_anaticor_fast                                                                              \
    -regress_anaticor_label   FSWe                                                                      \
    -regress_censor_motion    0.2                                                                       \
    -regress_censor_outliers  0.05                                                                      \
    -regress_apply_mot_types  demean deriv                                                              \
    -regress_est_blur_epits                                                                             \
    -regress_est_blur_errts                                                                             \
    -html_review_style        pythonic
```

# Correr 
```tcsh afni_script3.test```

# Correr afniproc.py
```
fsl_sub -N sub20afniproc tcsh -xef proc.sub-020.rest |& tee output.proc.sub-020.rest
````