
## CNN basics refresher:

* Each pixel in a image has n channels 
* Channels form, apart from resolution, another dimension
* Filter scan collapses the channels. 
* After convolution the number of channels depends on the number filters in the layer
* Filter also contains same number of channels as the input image
* The Frobenius product of 2d filter matrix of given ith channel with matrix of ith channel in the image is calculated and summed together
* The summation of this products are then used in activation


From a nested-loop perspective, you are performing a triple summation to generate a single output pixel for one filter:

$$\text{Output Pixel} = \text{Activation}\left( \sum_{\text{channels}} \left( \sum_{\text{rows}} \sum_{\text{columns}} \text{Filter}_{r,c} \times \text{Patch}_{r,c} \right) + \text{Bias} \right)$$ 

Two-step conceptualization:

   1. Summation 1 (Spatial): The Frobenius product sums up the element-wise multiplications across rows and columns within each individual channel.
   2. Summation 2 (Depth): Those individual channel results are summed together across all channels to collapse the depth into a single final value.


## Pooling

Before looking at pooling, the status of dimensions, directly after the activation function is following:
* Channels: Equal to the number of filters applied.
* Resolution: Remains unchanged from the convolution output (determined by your convolution stride and padding).

Pooling is **done directly after the activation** function. Pooling reduces the spatial resolution (Height and Width).
**It shrinks the image dimensions** based on your chosen pool size and stride, but it leaves the number of channels exactly the same.

We only use **one pooling filter** operation. There are **no multiple "filters"** like in convolution because there are no learned weights. The exact same max or average operation is applied independently to every single channel.
And the **output size is determined by the stride and filter size together**.
Here is the quick breakdown:

* Number of filters: Just one operation. It does not change the channel count.
* Output size: Determined by the formula 

$$\lfloor \frac{\text{Input Size} - \text{Filter Size}}{\text{Stride}} \rfloor + 1$$

Since stride is usually equal to the filter size in pooling, a $2\times2$ filter with a stride of 2 will exactly halve the resolution (e.g., a $28\times28$ input becomes $14\times14$).


To Summarize.
* Both use a sliding window approach across the spatial dimensions (Height × Width).
* Convolution modifies channels (and can also modify resolution based on stride/padding).
* Pooling modifies resolution only, keeping the number of channels exactly the same.

Would you like to move on to how the network flattens these channels and resolutions to feed them into fully connected layers?


## The core motive of Convolution and Pooling:
Convolution and pooling in series reduce the spatial and channel dimensions with least loss of information. Making the motive to reduce dimensions in order to do compute efficient processing and extract relevant features and not get lost in vast pixel details

The sequence of convolution and pooling works together to achieve two main goals:

   1. Dimensionality Reduction: It shrinks the spatial size so the network doesn't have to process millions of raw pixels, making the computation incredibly efficient.
   2. Feature Extraction (Information Compression): It distills raw pixels into high-level, abstract features (like edges, shapes, or objects) while discarding noisy, irrelevant background data.

By doing this, the network reduces the data footprint while keeping the most critical information intact for the final classification layers.

