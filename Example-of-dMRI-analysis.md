# Example of dMRI analysis with the scripts from this repository 

Note - AP acquisition containing both diffusion-weighted volumes (e.g. b-value=1000) and b0 images, and PA acquisition with b0 images only are expected in this specific example.

## Prepare data for correcting of susceptibility induced distortions (FSL's topup)

```
# Split input AP DWI 4D volume and get _b0 and _dwi files
separate_b0_and_dwi dwi_AP.nii.gz
# Fetch total readout time    
readout_time=$(get_readout dwi_AP.json)
# Create txt topup config file and merge AP and PA b0 files
prepare_topup_files dwi_AP_b0.nii.gz dwi_PA.nii.gz "AP-PA" ${readout_time}
# Run FSL's topup
topup ...
```

## Prepare data for correcting of eddy currents and movements (FSL's eddy)

```
# Merge original complete AP 4D DWI and PA 4D DWI b0
fslmerge -t dwi_merged.nii.gz dwi_AP.nii.gz dwi_PA.nii.gz
# Create .bval and .bvec files for PA b0 DWI
create_dummy_b0_bval_and_bvec dwi_PA.nii.gz
# Merge bval and bvec files for AP and PA acquisitions 
merge_bval_bvec_files dwi_AP.bval dwi_PA.bval
merge_bval_bvec_files dwi_AP.bvec dwi_PA.bvec
# Create index.txt file for eddy
prepare_eddy_file bvals_merged     
# Run FSL's eddy on merged data
eddy ...
```

At this moment, data are preprocessed and ready for diffusion model fitting (dtifit, bedpostx, ...)