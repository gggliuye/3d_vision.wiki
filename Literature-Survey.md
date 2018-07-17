# Loop closure
### using bags of words
Loop-closure of ENSTA (http://cogrob.ensta-paristech.fr/loopclosure.html)
### based on segmentation
SegMatch: Segment based loop-closure for 3D point clouds (https://arxiv.org/abs/1609.07720)
### RTAB-MAP method
bags of words method, based on a memory management approch (https://introlab.3it.usherbrooke.ca/mediawiki-introlab/images/b/bc/TRO2013.pdf)
# Geometric Segmentation
### Region Growing Segmentation
(http://pointclouds.org/documentation/tutorials/region_growing_segmentation.php#region-growing-segmentation)

### Min Cut Segmentation
( http://pointclouds.org/documentation/tutorials/min_cut_segmentation.php#min-cut-segmentation)
( http://gfx.cs.princeton.edu/pubs/Golovinskiy_2009_MBS/paper_small.pdf)

### Conditional Euclidean Clustering
sklearn (http://scikit-learn.org/stable/modules/clustering.html#hierarchical-clustering)
AgglomerativeClustering (http://scikit-learn.org/stable/modules/generated/sklearn.cluster.AgglomerativeClustering.html)
K-mean

[Some test](https://github.com/gggliuye/3d_segmentation/blob/master/sklearn_cluster.ipynb)

# 3D segmentation
### pixel level, with completion, outdoor
SEGCloud: Semantic Segmentation of 3D point clouds (https://arxiv.org/pdf/1711.09869.pdf) - 2018

### useful for single object
PointNet: Deep Learning for Point Sets for 3D Classification and Segmentation (https://arxiv.org/pdf/1612.00593.pdf) - 2017

### large scene, indoor, SUNCG, with completion
ScanComplete: Large-Scale Scene Completion and Semantic Segmentation for 3D Scans (https://arxiv.org/abs/1712.10215) - 2017

### voxel level, indoor, SUNCG, with completion, for single image
SSCNET: Semantic Scene Completion from a Single Depth Image (http://sscnet.cs.princeton.edu/) - 2017

(https://github.com/shurans/sscnet)

### bounding box level
A Linear Approach to Matching Cuboids in RGBD Images - 2013

Holistic scene understanding for 3d object detection with rgbd cameras - 2013

Deep sliding shapes for amodal 3d object detection in rgb-d images - 2016
(https://github.com/shurans/DeepSlidingShape)
### superpoint graph (SPG), outdoor
Large-scale Point Cloud Semantic Segmentation with Superpoint Graphs (https://arxiv.org/pdf/1711.09869.pdf) - 2018

(https://github.com/loicland/superpoint_graph)

### feature based, outdoor, RF
SEMANTIC 3D SCENE INTERPRETATION: A FRAMEWORK COMBINING OPTIMAL NEIGHBORHOOD SIZE SELECTION WITH RELEVANT FEATURES - 2014
