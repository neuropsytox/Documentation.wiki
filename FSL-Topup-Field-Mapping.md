Example

```
#!/bin/bash

#######################################################

# SCRIPT FOR Field Mapping using TOPUP

# Written by Eduardo Garza-Villarreal, Instituto Nacional de Psiquiatría, Mexico.

#######################################################

# Variables
rootdir=/media/INP_MRI_Backup/projects/INP/conectome_inp
scripts=/media/INP_MRI_Backup/projects/INP/conectome_inp/scripts
fieldmap=/media/INP_MRI_Backup/projects/INP/conectome_inp/data/preprocessed/rsfmri/fieldmapping
nii=/media/INP_MRI_Backup/projects/INP/conectome_inp/data/nifti
params=/media/INP_MRI_Backup/projects/INP/conectome_inp/data/preprocessed/rsfmri/acqparams

#cat ${scripts}/files_fmepi1_2.txt | while read i;

for i in AD_043 HC_111;

do

echo "!!!!!!!!!!!!! SUBJECT ${i} !!!!!!!!!!!!!!!!!!!!!!!!"

echo fslroi ${nii}/fmri/${i}_fmri.nii ${fieldmap}/${i}_b0_blip_down 0 3
fslroi ${nii}/fmri/${i}_fmri.nii ${fieldmap}/${i}_b0_blip_down 0 3
echo fslroi ${nii}/fm_fmri/${i}_fmfmri ${fieldmap}/${i}_b0_blip_up 0 3
fslroi ${nii}/fm_fmri/${i}_fmfmri ${fieldmap}/${i}_b0_blip_up 0 3
echo fslmerge -t ${fieldmap}/${i}_both_b0 ${fieldmap}/${i}_b0_blip_down ${fieldmap}/${i}_b0_blip_up
fslmerge -t ${fieldmap}/${i}_both_b0 ${fieldmap}/${i}_b0_blip_down ${fieldmap}/${i}_b0_blip_up

echo "!!!!!!!!!!!!! TOPUP SUBJECT ${i} !!!!!!!!!!!!!!!!!!!!!!!!"

topup --imain=${fieldmap}/${i}_both_b0 --datain=${params}/acqparams1.txt --config=b02b0.cnf --out=${fieldmap}/${i}_topup --fout=${fieldmap}/${i}_field -v

echo "!!!!!!!!!!!!! SPM CONVERSION SUBJECT ${i} !!!!!!!!!!!!!!!!!!!!!!!!"

echo fslchfiletype NIFTI_PAIR ${fieldmap}/${i}_field ${fieldmap}/${i}_field_spm
fslchfiletype NIFTI_PAIR ${fieldmap}/${i}_field ${fieldmap}/fpm_${i}_field_spm

#applytopup --imain=${nii}/fmri/${i}_fmri.nii,${nii}/fm_fmri/${i}_fmfmri --inindex=1,2 --datain=${params}/acqparams1.txt --topup=${fieldmap}/${i}_topup --out=${fieldmap}/${i}_fmri_uw --verbose

echo "!!!!!!!!!!!!! SUBJECT ${i} Finished !!!!!!!!!!!!!!!!!!!!!!!!"

done
```