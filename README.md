# ThermalTrack #

Autonomous systems struggle in snow-covered environments where visual cues disappear and terrain properties become homogeneous. Traditional perception systems fail to leverage the most reliable navigation cues available in these conditions: the physical imprint of previously traversed paths. This research addresses the critical need for robust wheel track detection to enable safe winter autonomy.

## Solution ##

Following existing tracks provides verified path stability through compacted snow, predictable vehicle dynamics from preserved kinematic patterns, and optimal traction from pre-deformed terrain. These physical advantages persist even in white-out conditions, offering a failsafe navigation solution when other features vanish.

## Methods ##

We present a wheel track detection system that leverages RGB-Thermal (RGB-T) imaging, where thermal channels reveal critical temperature differentials between compacted tracks and loose snow - tracks exhibit higher thermal inertia and lower reflectivity, emitting stronger radiation signatures even in visually homogeneous conditions. By fusing these distinctive thermal patterns with RGB spatial information, our method reliably identifies navigable tracks, enabling robust path-following in complete white-out conditions where snow textures and terrain features become indistinguishable.

### Self-supervised learning ###

![alt text](/images/selfsupervised_labels.jpg)

* Get vehicle trajectories from recorded GNSS/LiDAR data
* Calculate wheel track contact points from vehicle trajectories
* Project wheel track contact points to images as labels

### Image fusion ###

![alt text](/images/image_fusion.png)

* The RGB image and thermal image are downsampled to 512 x 512 pixels
* Image alignment via a static homography transformation
* Contrast Limited Adaptive Histogram Equalization (CLAHE) is applied to enhance the contrast of aligned images

### Encoder-decoder design ###

![alt text](/images/neural_network_design.png)

* Use ResNet-18 as backbone of encoder
* Attention Gates focus on wheel tracks by amplifying rare pixel classes (addressing severe class imbalance).
* Atrous Convolutions preserve boundaries with multi-scale context. (handling spatial imbalance).

### Model training and validation ###

* 10 epochs with a batch size of 4 and an image size of 512 x 512
* Adam optimizer with a learning rate scheduler starting at 1e-4
* L2 regularizer

## Results ##



## Data ##

Labeled sequences can be downloaded here [wads](https://digitalcommons.mtu.edu/wads/).

The dataset follows the [semanticKITTI](http://www.semantic-kitti.org/dataset.html) format. Please refer to the directory structure described there.


### License ###

This data is made available under the [Creative Commons Attribution-NonCommercial-ShareAlike license](https://creativecommons.org/licenses/by-nc-sa/4.0/). You are free to share and adapt the data, but have to give appropriate credit and may not use the work for commercial purposes.
The following works must be cited:

The paper that introduces this dataset:
```
@misc{kurup2021dsor,
	title={DSOR: A Scalable Statistical Filter for Removing Falling Snow from LiDAR Point Clouds in Severe Winter Weather}, 
	author={Akhil Kurup and Jeremy Bos},
	year={2021},
	eprint={2109.07078},
	archivePrefix={arXiv}
}
```

And the original dataset:
```
@inproceedings{bos2020autonomy,
	author = {Jeremy P. Bos and Derek Chopp and Akhil Kurup and Nathan Spike},
	title = {{Autonomy at the end of the Earth: an inclement weather autonomous driving data set}},
	volume = {11415},
	booktitle = {Autonomous Systems: Sensors, Processing, and Security for Vehicles and Infrastructure 2020},
	organization = {International Society for Optics and Photonics},
	publisher = {SPIE},
	pages = {36 -- 48},
	keywords = {LiDAR, autonomous vehicles, robotics, autonomous systems},
	year = {2020},
	URL = {https://doi.org/10.1117/12.2558989}
}
```

### Maintainers ###

* Yiming Yang <yimingya@mtu.edu>
* Jeremy Bos <jpbos@mtu.edu>
