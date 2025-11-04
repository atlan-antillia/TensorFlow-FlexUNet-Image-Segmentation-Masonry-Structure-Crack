<h2>TensorFlow-FlexUNet-Image-Segmentation-Masonry-Structure-Crack (2025/11/05)</h2>
<!--
Toshiyuki Arai<br>
Software Laboratory antillia.com<br>
 -->
This is the first experiment of Image Segmentation for <b>Masonry Structure Crack Singleclass</b> based on 
our <a href="./src/TensorFlowFlexUNet.py">TensorFlowFlexUNet</a>
 (<b>TensorFlow Flexible UNet Image Segmentation Model for Multiclass</b>)
, and a 768x576 pixels dataset 
<a href="https://drive.google.com/file/d/1ToWXOQxPygTcJec9afYxbjfmtSf2RZBg/view?usp=sharing">
<b>Augmented-Crack900-ImageMask-Dataset.zip</b></a>  
which was derived by us from <b>RGB</b> subset of 
<a href="https://data.mendeley.com/datasets/kz84t85z66/1">
<b>Crack900</b>
</a>
<br><br>
As demonstrated in <a href="https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-STARE-Retinal-Vessel">
TensorFlow-FlexUNet-Image-Segmentation-STARE-Retinal-Vessel</a>,
 our Multiclass TensorFlowFlexUNet, which uses categorized masks, can also be applied to 
single-class image segmentation models. 
This is because it inherently treats the background as one category and your single-class mask data as 
a second category. In essence, your single-class segmentation model will operate with two categorized classes within our Multiclass UNet framework.
>
<br><br>
<b>Data Augmentation Strategy</b><br>
To address the limited size of <b>Crack900</b>, which contains 914 images and labels respectively in total,
we used our offline augmentation tool <a href="https://github.com/sarah-antillia/Image-Distortion-Tool"> 
Image-Distortion-Tool</a>
 to augment the original dataset, and upscaled the image pixel size by 2 times to improve the segmentation accuracy.
<br><br>
<hr>
<b>Actual Image Segmentation for Images of 768x576 pixels</b><br>
As shown below, the inferred masks predicted by our segmentation model trained on the 
Augmented dataset appear similar to the ground truth masks, but they lack precision in certain areas.<br>
<br>
<table>
<tr>
<th>Input: image</th>
<th>Mask (ground_truth)</th>
<th>Prediction: inferred_mask</th>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/MSCrack/mini_test/images/1018.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/MSCrack/mini_test/masks/1018.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/MSCrack/mini_test_output/1018.png" width="320" height="auto"></td>
</tr>
</tr>
<td><img src="./projects/TensorFlowFlexUNet/MSCrack/mini_test/images/1550.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/MSCrack/mini_test/masks/1550.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/MSCrack/mini_test_output/1550.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/MSCrack/mini_test/images/1598.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/MSCrack/mini_test/masks/1598.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/MSCrack/mini_test_output/1598.png" width="320" height="auto"></td>
</tr>
</table>
<hr>
<br>
<h3>
1 Dataset Citation
</h3>
The dataset used here was obtained from <b>0.Annotation</b> and <b>1.RGB</b> subset of 
<a href="https://data.mendeley.com/datasets/kz84t85z66/1">
<b>Crack900</b>
</a>
<br>
<br>
Cheng Zhang,Hong Huang,Yiming Lu<br>
Zhang, Cheng; Huang, Hong; Lu, Yiming (2023), “Crack900”, Mendeley Data, V1, doi: 10.17632/kz84t85z66.1<br>
<br>
<b>Description</b><br>
A large pixel-labeled dataset of masonry structure cracks is built, including five types of images: 
RGB, IR, fused, RGB_T and RGB_IR. Originated in the Research Lab of Automation in Construction Engineering and Management (ACEM), 
Department of Civil Engineering, Xi'an Jiaotong-Liverpool University
<br>
<br>
<b>LICENSE</b><br>
<a href="https://interoperable-europe.ec.europa.eu/licence/creative-commons-attribution-40-international-cc-40">CC BY 4.0</a>
<br>
<br>

<h3>
2 MSCrack ImageMask Dataset
</h3>
 If you would like to train this MSCrack Segmentation model by yourself,
 please download <a href="https://drive.google.com/file/d/1ToWXOQxPygTcJec9afYxbjfmtSf2RZBg/view?usp=sharing">
 <b>Augmented-Crack900-ImageMask-Dataset.zip</b></a>
on the google drive, expand the downloaded, and put it under dataset folder to be:
<pre>
./dataset
└─MSCrack
    ├─test
    │  ├─images
    │  └─masks
    ├─train
    │  ├─images
    │  └─masks
    └─valid
        ├─images
        └─masks
</pre>
<b>MSCrack Statistics</b><br>
<img src ="./projects/TensorFlowFlexUNet/MSCrack/MSCrack_Statistics.png" width="512" height="auto"><br>
<br>
As shown above, the number of images of train and valid datasets is large enough to use for a training set of our segmentation model.
<br><br>
<b>Train_images_sample</b><br>
<img src="./projects/TensorFlowFlexUNet/MSCrack/asset/train_images_sample.png" width="1024" height="auto">
<br>
<b>Train_masks_sample</b><br>
<img src="./projects/TensorFlowFlexUNet/MSCrack/asset/train_masks_sample.png" width="1024" height="auto">
<br>
<br>
<h3>
3 Train TensorFlowFlexUNet Model
</h3>
 We trained MSCrack TensorFlowFlexUNet Model by using the following
<a href="./projects/TensorFlowFlexUNet/MSCrack/train_eval_infer.config"> <b>train_eval_infer.config</b></a> file. <br>
Please move to ./projects/TensorFlowFlexUNet/MSCrack and, and run the following bat file.<br>
<pre>
>1.train.bat
</pre>
, which simply runs the following command.<br>
<pre>
>python ../../../src/TensorFlowFlexUNetTrainer.py ./train_eval_infer.config
</pre>
<hr>

<b>Model parameters</b><br>
Defined a small <b>base_filters = 16</b> and large <b>base_kernels = (9,9)</b> for the first Conv Layer of Encoder Block of 
<a href="./src/TensorFlowFlexUNet.py">TensorFlowFlexUNet.py</a> 
and a large num_layers (including a bridge between Encoder and Decoder Blocks).
<pre>
[model]
image_width    = 512
image_height   = 512
image_channels = 3

num_classes    = 2

base_filters   = 16
base_kernels   = (9,9)
num_layers     = 8
dropout_rate   = 0.05
dilation       = (1,1)

</pre>

<b>Learning rate</b><br>
Defined a very small learning rate.  
<pre>
[model]
learning_rate  = 0.00007
</pre>

<b>Online augmentation</b><br>
Disabled our online augmentation.  
<pre>
[model]
model         = "TensorFlowFlexUNet"
generator     = False
</pre>

<b>Loss and metrics functions</b><br>
Specified "categorical_crossentropy" and <a href="./src/dice_coef_multiclass.py">"dice_coef_multiclass"</a>.<br>
You may specify other loss and metrics function names.<br>
<pre>
[model]
loss           = "categorical_crossentropy"
metrics        = ["dice_coef_multiclass"]
</pre>
<b>Learning rate reducer callback</b><br>
Enabled learing_rate_reducer callback, and a small reducer_patience.
<pre> 
[train]
learning_rate_reducer = True
reducer_factor     = 0.5
reducer_patience   = 4
</pre>

<b>Early stopping callback</b><br>
Enabled early stopping callback with patience parameter.
<pre>
[train]
patience      = 10
</pre>

<b>RGB Color map</b><br>
rgb color map dict for MSCrack 1+1 classes.
<pre>
[mask]
mask_datatype    = "categorized"
mask_file_format = ".png"
;                    crack:white
rgb_map = {(0,0,0):0,(255,255,255):1,}
</pre>

<b>Epoch change inference callback</b><br>
Enabled <a href="./src/EpochChangeInferencer.py">epoch_change_infer callback (EpochChangeInferencer.py)</a></b>.<br>
<pre>
[train]
epoch_change_infer       = True
epoch_change_infer_dir   =  "./epoch_change_infer"
num_infer_images         = 6
</pre>

By using this callback, on every epoch_change, the inference procedure can be called
 for 6 images in <b>mini_test</b> folder. This will help you confirm how the predicted mask changes 
 at each epoch during your training process.<br> <br> 

<b>Epoch_change_inference output at starting (epoch 1,2,3)</b><br>
<img src="./projects/TensorFlowFlexUNet/MSCrack/asset/epoch_change_infer_at_start.png" width="1024" height="auto"><br>
<br>
<b>Epoch_change_inference output at middlepoint (epoch 18,19,20)</b><br>
<img src="./projects/TensorFlowFlexUNet/MSCrack/asset/epoch_change_infer_at_middlepoint.png" width="1024" height="auto"><br>
<br>

<b>Epoch_change_inference output at ending (epoch 38,39,40)</b><br>
<img src="./projects/TensorFlowFlexUNet/MSCrack/asset/epoch_change_infer_at_end.png" width="1024" height="auto"><br>
<br>


In this experiment, the training process was terminated at epoch 40.<br><br>
<img src="./projects/TensorFlowFlexUNet/MSCrack/asset/train_console_output_at_epoch40.png" width="720" height="auto"><br>
<br>

<a href="./projects/TensorFlowFlexUNet/MSCrack/eval/train_metrics.csv">train_metrics.csv</a><br>
<img src="./projects/TensorFlowFlexUNet/MSCrack/eval/train_metrics.png" width="520" height="auto"><br>

<br>
<a href="./projects/TensorFlowFlexUNet/MSCrack/eval/train_losses.csv">train_losses.csv</a><br>
<img src="./projects/TensorFlowFlexUNet/MSCrack/eval/train_losses.png" width="520" height="auto"><br>

<br>

<h3>
4 Evaluation
</h3>
Please move to a <b>./projects/TensorFlowFlexUNet/MSCrack</b> folder,<br>
and run the following bat file to evaluate TensorFlowUNet model for MSCrack.<br>
<pre>
./2.evaluate.bat
</pre>
This bat file simply runs the following command.
<pre>
python ../../../src/TensorFlowFlexUNetEvaluator.py ./train_eval_infer.config
</pre>

Evaluation console output:<br>
<img src="./projects/TensorFlowFlexUNet/MSCrack/asset/evaluate_console_output_at_epoch40.png" width="720" height="auto">
<br><br>Image-Segmentation-MSCrack

<a href="./projects/TensorFlowFlexUNet/MSCrack/evaluation.csv">evaluation.csv</a><br>

The loss (categorical_crossentropy) to this MSCrack/test was low, and dice_coef_multiclass high as shown below.
<br>
<pre>
categorical_crossentropy,0.0068
dice_coef_multiclass,0.9964
</pre>
<br>
<h3>
5 Inference
</h3>
Please move to a <b>./projects/TensorFlowFlexUNet/MSCrack</b> folder<br>
,and run the following bat file to infer segmentation regions for images by the Trained-TensorFlowFlexUNet model for MSCrack.<br>
<pre>
./3.infer.bat
</pre>
This simply runs the following command.
<pre>
python ../../../src/TensorFlowFlexUNetInferencer.py ./train_eval_infer.config
</pre>
<hr>
<b>mini_test_images</b><br>
<img src="./projects/TensorFlowFlexUNet/MSCrack/asset/mini_test_images.png" width="1024" height="auto"><br>
<b>mini_test_mask(ground_truth)</b><br>
<img src="./projects/TensorFlowFlexUNet/MSCrack/asset/mini_test_masks.png" width="1024" height="auto"><br>

<hr>
<b>Inferred test masks</b><br>
 
<img src="./projects/TensorFlowFlexUNet/MSCrack/asset/mini_test_output.png" width="1024" height="auto"><br>
<br>
<hr>
<b>Enlarged images and masks for Images of 768x576 pixels </b><br>

<table>
<tr>

<th>Image</th>
<th>Mask (ground_truth)</th>
<th>Inferred-mask</th>
</tr>

<td><img src="./projects/TensorFlowFlexUNet/MSCrack/mini_test/images/1025.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/MSCrack/mini_test/masks/1025.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/MSCrack/mini_test_output/1025.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/MSCrack/mini_test/images/1083.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/MSCrack/mini_test/masks/1083.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/MSCrack/mini_test_output/1083.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/MSCrack/mini_test/images/1550.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/MSCrack/mini_test/masks/1550.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/MSCrack/mini_test_output/1550.png" width="320" height="auto"></td>
</tr>


<tr>
<td><img src="./projects/TensorFlowFlexUNet/MSCrack/mini_test/images/1317.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/MSCrack/mini_test/masks/1317.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/MSCrack/mini_test_output/1317.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/MSCrack/mini_test/images/1694.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/MSCrack/mini_test/masks/1694.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/MSCrack/mini_test_output/1694.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/MSCrack/mini_test/images/1598.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/MSCrack/mini_test/masks/1598.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/MSCrack/mini_test_output/1598.png" width="320" height="auto"></td>
</tr>


</table>
<hr>
<br>

<h3>
References
</h3>
<b>1. Automatic crack classification and segmentation on masonry surfaces using convolutional<br>
 neural networks and transfer learning
</b><br>
Dimitris Dais, İhsan Engin Bal, Eleni Smyrou, Vasilis Sarhosis<br>
<a href="https://www.sciencedirect.com/science/article/pii/S0926580521000571?via%3Dihub">
https://www.sciencedirect.com/science/article/pii/S0926580521000571?via%3Dihub</a>
<br>
<br>
<b>2.Crack detection for masonry surfaces</b><br>
Dimitris Dais<br>
<a href="https://github.com/dimitrisdais/crack_detection_CNN_masonry">
https://github.com/dimitrisdais/crack_detection_CNN_masonry</a>
<br>
<br>
<b>3. Deep learning-based masonry crack segmentation and real-life crack length measurement</b><br>
L. Minh Dang, Hanxiang Wang, Yanfen Li, Le Quan Nguyen, Tan N. Nguyen<br>
, Hyoung-Kyu Song, Hyeonjoon Moon<br>
<a href="https://www.sciencedirect.com/science/article/abs/pii/S095006182203094X">https://www.sciencedirect.com/science/article/abs/pii/S095006182203094X</a>
<br>
<br>
<b>4. TensorFlow-FlexUNet-Image-Segmentation-Model</b><br>
Toshiyuki Arai antillia.com <br>
<a href="https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Model">
https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Model
</a>
<br>
<br>

