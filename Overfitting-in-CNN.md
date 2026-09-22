
## Summary of CNN basics:

* Each pixel in a image has n channels 
* Channels form, apart from resolution, another dimension
* Filter scan collapses the channels: Correct. 
* After convolution the number of channels depends on the number filters in the layer
* Filter also contains same number of channels as the input image
* The Frobenius product of 2d filter matrix of given ith channel with matrix of ith channel in the image is calculated and summed together
* The summation of this products are then used in activation


From a nested-loop perspective, you are performing a triple summation to generate a single output pixel for one filter:

$$\text{Output Pixel} = \text{Activation}\left( \sum_{\text{channels}} \left( \sum_{\text{rows}} \sum_{\text{columns}} \text{Filter}_{r,c} \times \text{Patch}_{r,c} \right) + \text{Bias} \right)$$ 

Two-step conceptualization:

   1. Summation 1 (Spatial): The Frobenius product sums up the element-wise multiplications across rows and columns within each individual channel.
   2. Summation 2 (Depth): Those individual channel results are summed together across all channels to collapse the depth into a single final value.



