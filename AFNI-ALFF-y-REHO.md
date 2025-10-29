# AFNI ALFF y ReHO

Para realizar cualquiera de estos análisis con AFNI, es necesario correr el preprocesamiento SIN CENSOR y SIN BANDPASS.

En este ejmplo, corremos este script parecido al preprocesamiento normal, pero sin CENSOR:


```
#!/bin/tcsh

#module load freesurfer/7.4.1 fsl/6.0.7.4 afni/25.2.13 ANTs/2.4.4

# --------------------------------------------------
# note fixed top-level directories

set SUMA=/misc/tezca/egarza/nobackup/afni_practice2025/derivatives_raw20/raw20fs/
set warp=/misc/tezca/egarza/nobackup/afni_practice2025/derivatives_raw20/afniproc/AFNI_01_SSWarp/
set data_root = /misc/tezca/egarza/nobackup/afni_practice2025/
set input_root = $data_root/raw20
set output_root = $data_root/derivatives_raw20/afniproc/AFNI_03_rest_nocensor

set subjects = (sub-021 sub-022 sub-023 sub-024 sub-025 sub-025 \
sub-026 sub-027 sub-028 sub-029 sub-030 sub-031 sub-032 \
sub-033 sub-034 sub-035 sub-036 sub-038 sub-091)

# process all subjects

foreach suj ($subjects)

#sub-022 sub-023 sub-024 sub-025  \
#sub-025 sub-026 sub-027 sub-028 sub-029 sub-030 sub-031 sub-032 \
#sub-033 sub-034 sub-035 sub-036 sub-038 sub-091;

# --------------------------------------------------
   # note input and output directories
   set subj_indir = $input_root/$suj/func
   set subj_outdir = $output_root/$suj

# --------------------------------------------------
   # if output dir exists, this subject has already been processed
   if ( -d $subj_outdir ) then
      echo "** results dir already exists, skipping subject $suj"
      continue
   endif

# --------------------------------------------------
   # otherwise create the output directory, write an afni_proc.py
   # command to it, and fire it up

   mkdir -p $subj_outdir
   cd $subj_outdir

# create a run.afni_proc script in this directory
   cat > run.afni_proc << EOF

afni_proc.py                                                         \
    -subj_id                  ${suj}.rest                             \
    -blocks                   despike tshift align tlrc volreg blur  \
                              mask scale regress                     \
    -radial_correlate_blocks  tcat volreg regress                    \
    -copy_anat                $warp/${suj}_anat_warped/anatSS.${suj}.nii                          \
    -anat_has_skull           no                                     \
    -anat_follower            anat_w_skull anat $warp/${suj}_anat_warped/anatU.${suj}.nii         \
    -anat_follower_ROI        aaseg anat                             \
                              $SUMA/${suj}/SUMA/aparc.a2009s+aseg_REN_all.nii.gz       \
    -anat_follower_ROI        aeseg epi                              \
                              $SUMA/${suj}/SUMA/aparc.a2009s+aseg_REN_all.nii.gz       \
    -anat_follower_ROI        FSvent epi $SUMA/${suj}/SUMA/fs_ap_latvent.nii.gz        \
    -anat_follower_ROI        FSWe epi $SUMA/${suj}/SUMA/fs_ap_wm.nii.gz               \
    -anat_follower_erode      FSvent FSWe                            \
    -dsets                    $subj_indir/${suj}_task-rest_bold.nii.gz                    \
    -align_unifize_epi        local                                  \
    -align_opts_aea           -cost lpc+ZZ                           \
                              -giant_move                            \
                              -check_flip                            \
    -tlrc_base                MNI152_2009_template_SSW.nii.gz        \
    -tlrc_NL_warp                                                    \
    -tlrc_NL_warped_dsets     $warp/${suj}_anat_warped/anatQQ.${suj}.nii $warp/${suj}_anat_warped/anatQQ.${suj}.aff12.1D       \
                              $warp/${suj}_anat_warped/anatQQ.${suj}_WARP.nii                     \
    -volreg_align_to          MIN_OUTLIER                            \
    -volreg_align_e2a                                                \
    -volreg_tlrc_warp                                                \
    -mask_epi_anat            yes                                    \
    -blur_size                4                                      \
    -regress_apply_mot_types  demean deriv                           \
    -regress_motion_per_run                                          \
    -regress_anaticor_fast                                           \
    -regress_anaticor_label   FSWe                                   \
    -regress_ROI_PC           FSvent 3                               \
    -regress_ROI_PC_per_run   FSvent                                 \
    -regress_make_corr_vols   aeseg FSvent                           \
    -regress_est_blur_epits                                          \
    -regress_est_blur_errts                                          \
    -html_review_style        pythonic

EOF
# EOF terminates the 'cat > run.afni_proc' command, above
# (it must not be indented in the script)

   # now run the analysis (generate proc and execute)
   tcsh run.afni_proc

# end loop over subjects
end
```

El script se corre usando 
`tcsh afniproc`

Finalmente, ya podemos correr los scripts creados individualmente en el cluster C13:

```
for suj in sub-021 sub-022 sub-023 sub-024 sub-025 sub-026 sub-027 sub-028 sub-029 sub-030 sub-031 sub-032 sub-033 sub-034 sub-035 sub-036 sub-038 sub-091; do fsl_sub -N afniproc_$suj tcsh -xef $suj/proc.$suj.rest 2>&1 | tee $suj/output.proc.$suj.rest; done
```

Para determinar ALFF y fALFF se usa [`3dRSFC`](https://afni.nimh.nih.gov/pub/dist/doc/program_help/3dRSFC.html). 

```
3dRSFC 0.01 0.1 file
```
