---
layout: home
author_profile: true
---
Greetings! My name is Samuel (Sam) Ehrenstein. 

I am currently a postodctoral researcher in the <a href="https://advanced.aorticimaging.radiology.wisc.edu/">Advanced Aortic Imaging for Clinical and Translational Research</a> group of the Department of Radiology at the University of Wisconin–Madison. My research is focused on applying shape analysis and computational geometry to the treatment of aortic disease.

I earned my Ph.D. in computer science in April 2026 from the University of North Carolina at Chapel Hill, advised by Prof. Stephen Pizer (<a href="http://midag.cs.unc.edu">lab website</a>). I earned my M.S. in computer science in 2023, also from UNC. Previously, I graduated in 2021 from Case Western Reserve University with a B.A. in physics and computer science, and before that from the Montgomery Blair High School Magnet in 2017.

Away from academics, you can find me hiking in the forest somewhere, tinkering with my 3D printer, or in the kitchen cooking up a pot of chili.

## Research, Publications, and Patents
<div class="paper-fig-description">
<img src="/assets/images/warped_fold_on_target.png"/>
<div class="paper-description">
<b>Virtual Tagging: Software-based Navigation to Marked Locations in Colonoscopy</b><br/>
<b>Samuel Ehrenstein</b><br/>
<b>MICCAI Doctoral Symposium 2026.</b><br/>
<p><i>I use geometry to implement the first reliable system for navigation in colonoscopy using only geometric features.</i></p>
</div>
</div>

<div class="paper-fig-description">
<img src="/assets/images/method-comparison-clinical.png"/>
<div class="paper-description">
<b>Medial Skeletons for Haustral Fold Detection in Colonoscopy</b><br/>
<b>Samuel Ehrenstein</b>, Sarah McGill, Julian Rosenman, Stephen Pizer<br/>
<b>Workshop on Shape in Medical Imaging at MICCAI 2026.</b><br/>
<i>We present two of the first methods, both medial-shape-based, for detecting individual haustral folds from colonoscopic video: CurvFold, which uses surface curvature derived from monocular depth estimation, and DeepFold, which uses state-of-the-art object detection to directly identify haustral folds. We demonstrate that CurvFold and DeepFold are able to detect haustral folds in video frames with mean chamfer distances to the ground truth of 29 and 9 pixels respectively.</i>
</div>
</div>


<div class="paper-fig-description">
<img src="/assets/images/teaser_figure.png"/>
<div class="paper-description">
<b>Leveraging Near-Field Lighting for Monocular Depth Estimation from Endoscopy Videos</b><br/>
Akshay Paruchuri, <b>Samuel Ehrenstein</b>, Sherry Wang, Inbar Fried, Stephen M. Pizer, Marc Niethammer, Roni Sengupta<br/>
<b>European Conference on Computer Vision, 2024.</b><br/>
[<a href="https://arxiv.org/pdf/2403.17915.pdf">PDF</a>][<a href="https://ppsnet.github.io/">Project Page</a>][<a href="https://github.com/Roni-Lab/PPSNet">Code</a>]
<p>
<i>We utilize Per-Pixel Shading (PPS) to model light reflected from surfaces in endoscopy. Using novel PPS-based, self-supervised loss functions in a teacher-student approach, and building on a pretrained DPT-Hybrid ViT model, we achieve state-of-the-art results on a variety of simulated and in-vivo clinical datasets.</i>
</p>
</div>
</div>

<div class="paper-fig-description">
<img src="/assets/images/fold_paper_teaser_figure.jpg"/>
<div class="paper-description">
<b>Scribble-Supervised Semantic Segmentation for Haustral Fold Detection</b><br/>
<b>Samuel Ehrenstein</b>, Sarah McGill, Julian Rosenman, Stephen M. Pizer <br/>
<b><a href="https://www.cars-int.org/cars-2023/welcome-to-cars-2023/">CARS 2023</a></b><br/>
[<a href="http://midag.cs.unc.edu/pubs/papers/fold_paper_revised_3.pdf">PDF</a>]
[<a href="https://github.com/qscgy/ridge-detector">Code</a>]
<p><i>
We employ a partial labeling technique known as scribble supervision in order to detect haustral folds in the colon during colonoscopy. In scribble supervison, only the most salient pixels of an image are labeled, enabling us to efficienty train a per-pixel semantic segmentation model on a large set of entirely in-vivo images. We ultimately achieve state-of-the-art accuracy and speed.
</i></p>
</div>
</div>

<div class="paper-fig-description">
<img src="assets/images/patent_teaser.png"/>
<div class="paper-description">
<b>Methods, Systems, and Computer Readable Media for Colonoscopic Blind Spot Detection</b><br/>
<b>S. Ehrenstein</b>, S.M. Pizer, S. Sengupta, S. Wang, Y. Zhang, J.-M. Frahm<br/>
<b>PCT/US2024/018732.</b> Patent pending.<br/>
<p>Applied for a patent for our full blindspot detection system.</p>
</div>
</div>

<div class="paper-fig-description">
<img src="assets/images/colde_teaser_figure.png"/>
<div class="paper-description">
<b>ColDE: A Depth Estimation Framework for Colonoscopy Reconstruction</b><br>
Yubo Zhang, Jan-Michael Frahm, <b>Samuel Ehrenstein</b>, Sarah K. McGill, Julian G. Rosenman, Sherry Wang, Stephen M. Pizer<br>
<b>arXiv 2021</b><br>
[<a href="https://arxiv.org/pdf/2111.10371.pdf">PDF</a>]
[<a href="https://github.com/zhangybzbo/ColonHoleDetect">Public code</a>]
<p><i>
In order to address the lack of large amounts of high-quality clinical colonoscopy data with known ground-truth camera poses or pixel depths, we train a convolutional network to predict depth and pose jointly using novel self-supervised losses. This is immediately useful in improving the quality of SLAM reconstructions of the colon surface from colonoscopy video.
</i></p>
</div>
</div>

<div class="paper-fig-description">
<img src="assets/images/ius_teaser_figure.png"/>
<div class="paper-description">
<b>Rank-Assisted Deep Residual Reconstruction Network for Non-Contrast Ultrasound Imaging of Blood Microvessels</b><br>
<b>Samuel Ehrenstein</b>, Eric Abenojar, Reshani Perera, Agata Exner, Mahdi Bayat<br>
<b>IEEE International Ultrasonics Symposium 2021</b><br>
[<a href="https://dx.doi.org/10.1109/IUS52206.2021.9593817">Paper</a>]
<p><i>
We demonstrate a two-stage hybrid approach for tissue-clutter removal in non-contrast ultrasound. First, we employ random projections of spatiotemporal data into a lower-dimensional space in order to efficeintly approximate singular-value thresholding (SVT). This removes much of the tissue clutter signal, which is low-rank, allowing us to further filter out tissue clutter using a trained neural network.
</i></p>
</div>
</div>

<div class="paper-fig-description">
<img src="assets/images/gtc_teaser_figure.png"/>
<div class="paper-description">
<b>Deep Learning For Accessible Non-Contrast Ultrasound Imaging of Blood Microvessels</b><br>
<b>Samuel Ehrenstein</b>, Mahdi Bayat<br>
<b>NVIDIA GTC 2021</b><br>
[<a href="https://www.nvidia.com/en-us/on-demand/session/gtcspring21-s31620/">Presentation</a>]

<p><i>We demonstrate the ability of a trained  neural network to remove tissue clutter in non-contrast ultrasound imaging by utilizing both spatial and temporal components of the received ultrasound echo. After a coarse filtering pass using Singular-Value Thresholding, in which the singular vectors corresponding to the largest singular values of the spatiotemporal data are masked out, we employ a single-level neural network trained on data at a variety of resolutions in order to filter out remaining tissue clutter with minimal impact on the returned signal from blood vessels.</i></p>
</div>
</div>