# I'm new to the lab, what do I do?

First, make sure you have MATLAB installed. I prefer if your OS is Ubuntu Linux 64-bit, or at least that you have access to it. 
Depends on what you are doing you will need to download different software for analysis. Here are links to the usual software and toolboxes we use. Make sure you download the latest versions.

It is your responsibility to install the software yourself. 

* [DCM2NII](https://www.nitrc.org/projects/dcm2nii/)

* [SPM](http://www.fil.ion.ucl.ac.uk/spm/)

* [FSL](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/)

* [AFNI](https://afni.nimh.nih.gov/afni)

* [MRtrix](http://www.mrtrix.org/)

* [CONN Toolbox](https://www.nitrc.org/projects/conn/)


All DICOM raw data must be kept in a separate folder and must not be used.
All DICOM raw data must be anonymized in a new separate DICOM_ANON folder with this structure:
`/root/data/dicom_anon/subject_id/sequence`

Example:
`/media/INP/project_addiction/data/dicom_anon/036/t1`

To anonymize Dicoms, use this python script [https://github.com/chop-dbhi](https://github.com/chop-dbhi), then you can use or change my script [https://github.com/GarzaLab/script_examples/blob/master/dicomanon.sh](https://github.com/GarzaLab/script_examples/blob/master/dicomanon.sh)
