1. Finding behavioral data with fMRI data set

_TR: time index, certain amount of slices_
_Marker usually is in terms of the TR: event folder, but in our dataset in terms of onset (seconds). _
_3D images with 4th dimension time: one 3D brain image each 1500ms (TR)_

2. Selection of these slices?

_Slices are different slices of the brain, usually: whole brain_

_Motivated choice, but not randomly select _

_Coordinates in the brain_

_Slices already embedded in 3D, use processed data._

3. Ventral striatum, how to extract this ROI? 

_Anatomical mask, overlap it to the brain mask of the study_
_If data is normalized to MNI space, you can take any atlas_

_Based on size of the voxels._
_MVPA usually on whole brain, if only to one region: apply mask._

_Striatum mask:_
_https://neurovault.org/images/65086/_

_https://nilearn.github.io/dev/modules/generated/nilearn.masking.apply_mask.html_

4. Reporting MVPA

_Report p-values? Need to describe analysis, reported results depend on this analysis. _
_Report probability given a certain hypothesis_
_Nilearn examples _

5. Timings

_Timing for the images. Select only type of event for your epochs, but let the data as a whole (no time selection, event selection)_
_Report from TR to seconds _

6. Train data? 
_Depending on data-set, program, _
_Motivate best choice _
_-> Cross-validation in nilearn_


Decoding MVPA: https://nilearn.github.io/stable/decoding/index.html

