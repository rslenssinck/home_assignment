# home_assignment
Title = MRI visualisation and plotting of z-scores distribution
Name = Rozemarijn Lenssinck
Date = 30-11-26
Data from: https://neurosynth.org/analyses/terms/music/ 

Description: This is the take home assigment for the course programming for psychology course of the RM Cognitive Neuropsychology VU. The code imports fMRI data and visualises what brain areas are active while listening to music. The outcome are an functional anatomical brain map and a histogram of the z-score distribution of the voxels. 

File and description:
*'home_assignment.ipynb': Jupyter notebook with all code, two figures and markdown comments
* `music_uniformity-test_z.nii.gz`: Functional data: Neurosynth uniformity-test map
* `anatomical.nii.gz`: Anatomical MRI template used as the background image for the brain map
* `README.md`: This file: project description and overview

Packages used:
* Python 3.14.9
* nilearn
* nibabel
* matplotlib
* numpy
* glob

Classmate Feedback:
* I really like that your code is short and clear with brief comments. I also like the colours you chose for your figures.
* One small suggestion: maybe you could add black edges to the histogram bars, so they're easier to tell apart (edgecolor). Also, you could move the cut coordinates a bit closer to the brightest spot, so the lines go through the hotspot.
