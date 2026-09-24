
## Convolution basics refresher:

* Each **pixel** in a image **has ' $$\text{n} $$ ' channels** 
* Apart from resolution(height, width), **Channels form** another **dimension**
* **Convolution** filter scan **collapses the channels**. 
* **Conv-Filter** also **contains** same number of **channels** as the input image
* After convolution the **number of channels in output is same as the number of filters** in the layer
* The **Frobenius product of 2d filter matrix** of given $$\text{i} {th}$$ channel with matrix of $$\text{i} {th}$$ channel in the image is calculated and summed together across all channels of that pixel
* The **summation** of this products are then **used in activation** of that pixel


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
**It shrinks the image dimensions** based on your chosen pool(matrix/filter) size and stride, but it leaves the number of channels exactly the same.

We only use **one pooling filter** operation. There are **no multiple "filters"** like in convolution because there are no learned weights. The exact same max or average operation is applied independently to every single channel.
And the **output size is determined by the stride and filter size together**.
Here is the quick breakdown:

* Number of filters: Just one operation. It does not change the channel count.
* Output size: Determined by the formula 

$$\lfloor \frac{\text{Input Size} - \text{Filter Size}}{\text{Stride}} \rfloor + 1$$

Since stride is usually equal to the filter size in pooling, a $2\times2$ filter with a stride of 2 will exactly halve the resolution (e.g., a $28\times28$ input becomes $14\times14$).


To Summarize pooling and convolution in parallel.
* Both use a sliding window approach across the spatial dimensions (Height × Width).
* Convolution modifies channels (and can also modify resolution based on stride/padding).
* Pooling modifies resolution only, keeping the number of channels exactly the same.
* Convolution usually use more than one filter, pooling uses only one filter


## The core motive of Convolution and Pooling:
Convolution and pooling in series reduce the spatial and channel dimensions with least loss of information. Making the motive to reduce dimensions in order to do compute efficient processing and extract relevant features and not get lost in vast pixel details

The sequence of convolution and pooling works together to achieve two main goals:

   1. Dimensionality Reduction: It shrinks the spatial size so the network doesn't have to process millions of raw pixels, making the computation incredibly efficient.
   2. Feature Extraction (Information Compression): It distills raw pixels into high-level, abstract features (like edges, shapes, or objects) while discarding noisy, irrelevant background data.

By doing this, the network reduces the data footprint while keeping the most critical information intact for the final classification layers.


Two foundational, authoritative sources perfectly validate these exact conclusions.
## 1. The Classic Foundation: Yann LeCun et al. (1998)
In the seminal paper that introduced modern CNNs, [Gradient-Based Learning Applied to Document Recognition](http://yann.lecun.com/exdb/publis/pdf/lecun-98.pdf), [Yann LeCun](https://www.google.com/search?q=yann+lecun&kgmid=/m/06w5_m8) and his co-authors explicitly describe this motive. [1] 

* The Paper's Stance: Once a feature is detected, its exact location becomes less important; only its relative position to other features matters. The authors state that reducing spatial resolution via downsampling (pooling) is crucial because it reduces computing costs and prevents the network from losing itself in noisy, hyper-precise pixel details.

## 2. The Modern Deep Learning "Bible": Goodfellow, Bengio, and Courville (2016)
In Chapter 9 of the universally recognized textbook, [Deep Learning](https://www.google.com/search?q=Deep+Learning&kgmid=/hkb/Cg4KCGxhbmd1YWdlEgJlbgoMCgR0eXBlEgRCT09LChwKC2VudGl0eV9uYW1lEg1kZWVwIGxlYXJuaW5n) (MIT Press), the authors break down the exact mathematical and functional purpose of pooling. [2, 3] 

* The Book's Stance: They explain that pooling summarizes the responses of a whole local neighborhood. By reporting these summary statistics (like the maximum value) at wider intervals (using strides), the network achieves computational efficiency because fewer downstream pooling units are required. Furthermore, they highlight that it discards redundant information to help the network become invariant to small local translations (shifts) in the input image. [4, 5] 

Both sources explicitly confirm the premise discussed here: the core purpose of this pipeline is to trade raw, expensive spatial precision for highly dense, computationally efficient semantic features. [6, 7] 

[1] [https://yann.lecun.com](http://yann.lecun.com/exdb/publis/pdf/lecun-98.pdf)
[2] [https://davidstutz.de](https://davidstutz.de/notes-on-goodfellows-deep-learning-textbook/)
[3] [https://dokumen.pub](https://dokumen.pub/deep-learning-book-draftnbsped-190-196-203-2.html)
[4] [https://mrcet.com](https://mrcet.com/downloads/digital_notes/CSE/IV%20Year/CSIT_4-1_%28R22A6605%29%20%20DEEP%20LEARNING%20DIGITAL%20NOTES%282025-26%29.pdf)
[5] [https://handuo.top](https://handuo.top/post/pooling/)
[6] [https://arxiv.org](https://arxiv.org/html/2402.15490v1)
[7] [https://www.cs.toronto.edu](https://www.cs.toronto.edu/~hinton/absps/NatureDeepReview.pdf)

