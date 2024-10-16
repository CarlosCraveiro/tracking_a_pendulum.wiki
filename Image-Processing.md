## Overview
The pipeline chosen to process the captured frames is simple and consists on the following layers:

- Color filtering layer:
> in order to remove the green and blue channels from the image. 
- Threshold filtering layer:
> to segment the interested object from the image,
- Erosion followed by Dilatation layer:
> to remove residual noise from the previous layers.

However, despite being simple, the chosen approach proved to be quite effective. Resulting in good segmentation of the object of interest.

## Color filtering layer 

## Threshold filtering layer

The next step on our pipeline is **Thresholding**!

This is one of the simplest segmentation methods that exists. The technique consists on the separation based on the variation of intensity between the object pixels and the background pixels. To differentiate the pixels we compare each pixel intensity value with respect to a threshold.
Once we have separated properly the important pixels, we set them with a determined value to identify them (white in our case) and other value to the rest (black). There exist a lot o

## Erosion followed by Dilatation layer
...
