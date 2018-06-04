## Feature Engineering
Here are the 11 features that we will be using to capture dissimilarity and cluster the collection.
Each image will have a quantitative value for each of its 11 features.
1. **Center**: As shown in the diagram above, we evenly split each (resized ) image into 64 boxes
and take the absolute difference between the average hue of the 16 boxes in the center (colored
in orange) and that of the 48 boxes surrounding them. This feature would help us identify if
there’s something in the center of the image that might be the point of focus.
Figure 1: Demonstration of Center/Edges
2. **Edges**: Measures how a picture’s edge varies in hue via standard deviation. The edge is
defined as the outer 28 boxes . Some pictures include a frame, in which case there would be
very small variability in the hue of the edge.
3. **Value Mean**: Value is a measure of lightness/darkness. The average of an image’s value
across all of its pixels can give us information on the overall brightness of an image relative
to other images.
4. **Value Variance**: Measures how much value varies among an image’s pixels. If there is low
variability, then the pixels all tend to be either light or dark.
5. **Saturation Mean**: Saturation measures the intensity of a color. The mean of an image’s
saturation across all of its pixels can give us information on the overall color intensity of an
image relative to other images.
6. **Saturation Variance**: Measures how much saturation varies among an image’s pixels. If there
is low variability, then the pixels all tend to have intense colors or not.
7. **Dominance**: Using the k-means clustering algorithm (described in the methods section), we
formed 8 clusters for the pixels in an image based on their values of hue, saturation, value. We
recognized that having only eight clusters to represent color might not be able to capture all
the unique colors that can compose an image, but we decided that eight was a good number
to represent the fundamental colors, since the most common retail packages for crayons are
in multiples of eight. Dominance measures the proportion of pixels that are in the largest
cluster. If an image has “dominance” of .8, that means 80 percent of the pixels of the image
are similar in hue, saturation, and value.
8. **2-Neighbors-Left**: We randomly selected 500 pixels from the image and looked at the correlation
between the grayscale intensity of the selected pixel and that of the second pixel to its
left.
2
9. **2-Neighbors-Above**: We randomly selected 500 pixels from the image and looked at the
correlation between the grayscale intensity of the selected pixel and that of the second pixel
above it.
10. **Warmth**: Measures the proportion of warm colored pixels, defined as pixels for which the
hue is less than or equal to 90 or between 330 and 360.
11. **Color**: Outside of these ten features that we used to form clusters, we also created the “color”
feature, which we described in the introduction.

We grouped the set of images based on 4 feature sets (as shown below), which consist of a
subset of the 11 features above. “Colorful” is special because it forms a feature set by itself, on
which we did not need to run clustering algorithm. Each feature set is supposed to represent one
quality that pertains to dissimilarity. For example, the “complexity” feature set contains a set of
features that all aim to capture the uniformity/complexity of a given image, including saturation
variance . Using the clustering algorithm, we can theoretically group images of similar levels of
complexity into their respective clusters.



## Dissimilarity Measure: Manhattan Distance
In order to use these features to group the images into clusters, we used a distance measure to
calculate how different an image is from another image. We decided to use the Manhattan distance,
which is the sum of absolute differences of each of the features for two given images, to measure
distance. A given image has a value for each of the 10 features that we use in our clustering
algorithm. To calculate the Manhattan distance between image A and image B, we took the
difference between the first feature (ex. “center”) for both images and take the absolute value of
that difference.

Note that we had to standardize the values so that the values for the features would be on the same
scale. We did this for each feature in our feature set, and then
summed the absolute differences. This gave us the Manhattan distance between image A and image
B, for that given feature set. Essentially, a larger Manhattan distance implies a more significant
difference in the features of two images for a given feature set.


## Clustering Algorithm
In order to separate the set of images into clusters, we used a clustering algorithm. In essence, a
clustering algorithm uses given dissimilarity measures to group images into clusters. The goal is to
group the images that are least distant from each other (and therefore most similar) into the same
clusters. We chose to implement the k-means partitioning algorithm because it is computationally
efficient, intuitive, and generally works well for large datasets, such as the one we are dealing with
for this project. 

In order to run the k-means partitioning algorithm, we needed to pre-specify the number of
clusters for each feature set (the number of clusters is referred to as k). To do this, we examined
average silhouette plots, which plot the average silhouette on the y-axis and k on the x-axis.
Essentially, average silhouette captures how well the clusters are separated from each other. The
higher the average silhouette, the more clearly separated the clusters are. Since we wanted the
clusters to be distinct from each other, we wanted as high of an average silhouette as possible. The
average silhouette plot we got for the first feature set is shown below.

For both the first and the second feature set, we found that the average silhouette was greatest
at k=2. We were hesitant to use such a small k, as we would risk having dissimilar images clustered
together, since the nearest group means might be very different from the features of a certain image,
but that image would still be grouped in that cluster because its means are the closest. On the
other hand, if we used a large k, we would risk having two otherwise similar images that should be
grouped together being in two different groups, since the differences between two groups’ means
can be very small (which suggests the two groups can potentially just be one group).

We decided to use k=5 for the first feature set and k=6 for the second feature set, as anything
less would probably result in images within each cluster not being as similar, and any value of k
between 5 and 20 and 6 and 20, respectively, resulted in a significantly lower average silhouette.
For the third feature set, centrality, we decided that it made sense to use k=2, as the algorithm
can probably group centered images and un-centered images into two separate clusters.

Average silhouette plot for the "complexity" feature set

We ran a k-means clustering algorithm for each of the three feature sets, creating 5, 6, and 2
clusters for the first, second, and third feature sets, respectively. We also created 9 clusters using
the “colorful” feature: red, orange, yellow, green, blue, purple, black, white, and colorful (which
means the color scheme of an image isn’t primarily of one color.)




