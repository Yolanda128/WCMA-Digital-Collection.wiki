Welcome to the WCMA-Digital-Collection wiki!

WCMA’s Mellon Digital Project gives students, faculty, researchers, artists and many others easy access to downloading metadata and thumbnail images for the entire WCMA collection. The availability of such a large collection of over 5000 digitized artworks opens up the possibility of creatively engaging with these works using tools that are not traditionally available to art historians and curators, such as machine learning and data visualization. 

Typically, art historians and curators define dis(similarity) between artworks based on criterion such as artist, genre, date, geography, etc. Our primary goal for this project is to cluster a manageable proportion of the WCMA collection (randomly selected 500 images) according to a set of newly defined features that aim to capture (dis)similarity outside of these typical and rigidly defined categories. 

We present four new ways of thinking of dissimilarity between artworks (we refer to these as feature sets):

\begin{itemize}
\item Complexity: a combined measure of the variation of hue, luminosity, saturation,etc.
\item Personality: a combine measure of the dominance of warm colors, average value/saturation, etc. 
\item Centrality: whether or not there is a central object in the image or if there is some kind of framing in the image.
\item Color: whether or not 40 percent or more of the pixels in an image are primarily of one color (red, orange, yellow, green, blue, purple, black, white, or gray). If not, then we categorize the image as “colorful”. Otherwise, the variable takes the name of the primary color.
\end{itemize}

For the first three ways of defining dissimilarity, we used the k-means clustering algorithm (described in the methods section) to group the images into clusters based on features that we created. For the last one, we did not need to run a clustering algorithm because there is only one feature in it.
