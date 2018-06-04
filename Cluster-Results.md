
We visualized the cluster results by creating a composite image for each cluster under each feature
set (complexity, personality, centrality,color.) The idea of the composite is to resize each image
into 128x128 pixels, take the average hue, saturation, and value of each pixel across all the images
in the same cluster, and create a new image using these average values. Each composite image is
essentially an average of the images in a given cluster.
### Clustering by "Complexity"
"Complexity" measures the variability of color and brightness of an image. As we can see from
the composite images(See Figure 5), there is a clear difference between the most complex groups
(whose composites are on the right end) and the least complex groups. Note that the “scale” we
present here is not objective - one can easily rearrange the five composites based on how visually
complex one perceives each one to be. We use letters to represent each composite, and the number
in the parenthesis represents the size of the cluster. For example, A (114) means that composite
A is composed of 114 images.
Figure 5: Composite Images for "Complexity" Feature Set
### Clustering by "Personality"
As we can see from the composite images(See Figure 6), each one has a different “personality” to
it. For instance, composite E appears to be more gloomy than composite D.
Figure 6: Composite Images for "Personality" Feature Set
### Clustering by "Centrality"
Ideally, one of these two composites should not have any discernible edge. However, as shown here
(See Figure 7), both composites images have a clear separation between the central subject and
the edge, with the first one’s central subject spreading out slightly more to its edges.
5
Figure 7: Composite Images for "Centrality" Feature Set
### Clustering Images for "Color"
Figure 8: Composite Images for "Color" Feature Set
We are pleased to present the composite results (See Figure 8) for each color group. We believe
that this feature did a good job at grouping the colors, as most of the 9 colors are clearly and
uniquely visible in its corresponding composite.