## The Data set
The data set we will use is a list of 3D-interpolated energy deposits in the HGCAL detector. In the next we call this data 3D-HGCAL images or 3D-images. There are 3D-images with one channel for each pixel (or voxel), it can be compared with a grey image but with real value (real16 or real32). This is very important to keep the floating value resolution in the GSOC coding period. No particular work is required in GSOC'19, only running tools, but according to work done by the selected student.

## The core of the proposal
Base on [Mask R-CNN implementation](https://github.com/matterport/Mask_RCNN/tree/master/mrcnn), we propose to extend it to a 3D one with floating value for each pixel (not RGB integer values). In the next we will call it 3D-floating operation. This implementation runs on our GPUs(V100) platform with samples and our reduced problem HGCAL2D (projections on x-Z, y-z planes of our 3D-image). This core task can be divided in sub-tasks, each of this sub-task must be checked, validated by ruining the whole process (the training and the evaluation):

1. Extend to 3D-floating the ResNet50/ResNet101 part.
2. Extend to 3D-floating the Feature Pyramid Network (FPN) module.
3. Extend to 3D-floating the Region Proposal Network (RPN) with anchor extensions.
4. Extent to 3D-floating to the remaining useful modules (I/O, configurations, etc.). 

## Optional
According to the student skills one or more tasks could be added in the student scheduling. By priority order:
* Train and evaluate on a simple cases (3D HGCAL images)
* Extent to other tools : visualization, evaluation.
* Train on more complex cases (required to build synthetic events or tools to define bounding boxes and masks on real data)
* Optimize the efficiency of the whole process (training and evaluation).