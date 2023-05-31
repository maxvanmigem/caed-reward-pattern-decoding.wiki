**1. Finding behavioral data with fMRI data set**

TR: time index, certain amount of slices
Marker usually is in terms of the TR: event folder, but in our dataset in terms of onset (seconds). 
3D images with 4th dimension time: one 3D brain image each 1500ms (TR)

**2. Selection of these slices?**

Slices are different slices of the brain, usually: whole brain

Motivated choice, but not randomly select 

Coordinates in the brain

Slices already embedded in 3D, use processed data.

**3. Ventral striatum, how to extract this ROI? **

Anatomical mask, overlap it to the brain mask of the study
If data is normalized to MNI space, you can take any atlas

Based on size of the voxels.
MVPA usually on whole brain, if only to one region: apply mask.

Striatum mask:
https://neurovault.org/images/65086/

https://nilearn.github.io/dev/modules/generated/nilearn.masking.apply_mask.html

**4. Reporting MVPA**

Report p-values? Need to describe analysis, reported results depend on this analysis. 
Report probability given a certain hypothesis
Nilearn examples 

**5. Timings**

Timing for the images. Select only type of event for your epochs, but let the data as a whole (no time selection, event selection)
Report from TR to seconds 

**6. Train data? **
Depending on data-set, program, ...
Motivate best choice 
-> Cross-validation in nilearn


Decoding MVPA: https://nilearn.github.io/stable/decoding/index.html

