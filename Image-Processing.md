## Overview
The pipeline chosen to process the captured frames is simple and consists on the following layers:

- Color filtering layer:
> in order to remove the green and blue channels from the image. 
- Threshold filtering layer:
> to segment the interested object from the image,
- Erosion followed by Dilatation layer:
> to remove residual noise from the previous layers.

However, despite being simple, the chosen approach proved to be quite effective. Resulting in good segmentation of the object of interest.

[Screen-capture of the final segmentation]

## Color filtering layer 

Color filtering or color segmentation is a technique to selectively enhance or suppress the intensity of specific color channels within an image.

In this case, using the BGR (or RGB) color space, an additive color space since the three channels add up to color the final image, the aim was to try an initial segmentation getting rid as much as it was possible of background information, increasing the contrast between the object of interest, our pendulum, and the background, to make the next layer (thresholding layer) more effective.
```python
filtered_im[:, :, 0] = np.clip(filtered_im[:, :, 0] * blue_filter, 0, 255)
filtered_im[:, :, 1] = np.clip(filtered_im[:, :, 1] * green_filter, 0, 255)
filtered_im[:, :, 2] = np.clip(filtered_im[:, :, 2] * red_filter, 0, 255)
```
About our particular case, since the chosen pendulum was a pokeball (sphere with a white and red hemispheres) the red channel is basically the only channel that we want, because in theory with red we preserve the information of both hemispheres getting rid of a lot of background information that at first could be messing up the contrast.

[Image of a pokeball]

[Image of a pokeball - red filter]

## Threshold filtering layer

The next step on our pipeline is **Thresholding**!

This is one of the simplest segmentation methods that exists. The technique consists on the separation based on the variation of intensity between the object pixels and the background pixels. To differentiate the pixels we compare each pixel intensity value with respect to a threshold.
Once we have separated properly the important pixels, we set them with a determined value to identify them (white in our case) and other value to the rest (black). 
```python
# Convert to grayscale and apply threshold
gray_im = cv2.cvtColor(filtered_im, cv2.COLOR_BGR2GRAY)

_, thresholded_im = cv2.threshold(gray_im, threshold_value_setting, max_binary_value, threshold_type_value)
```
There exist a lot o

## Erosion followed by Dilatation layer
The `morph_shape_val` could be: `cv2.MORPH_RECT`, `cv2.MORPH_CROSS` or `cv2.MORPH_ELLIPSE`.
```
[[0 0 0 1 0 0 0]
 [0 1 1 1 1 1 0]
 [1 1 1 1 1 1 1]
 [1 1 1 1 1 1 1]
 [1 1 1 1 1 1 1]
 [0 1 1 1 1 1 0]
 [0 0 0 1 0 0 0]]
```

```python
# Apply morphological transformations
element = cv2.getStructuringElement(morph_shape_val, (2 * kernel_val + 1, 2 * kernel_val + 1), (kernel_val, kernel_val))

eroded_im = cv2.erode(thresholded_im, element)
dilated_im = cv2.dilate(eroded_im, element)
```
...
## References
- https://docs.opencv.org/4.x/db/d8e/tutorial_threshold.html
- https://docs.opencv.org/3.4/db/df6/tutorial_erosion_dilatation.html
- https://www.youtube.com/watch?v=9lqH5XLI-V4 (Structuring Elements of Morphological Operations - Dilatation)
- https://www.youtube.com/watch?v=rP1KZb3llCY&list=PLcQ8H2FtZMugV6cbWfdaIgbkGZjKgOYAx&index=11 (Structuring Elements of Morphological Operations - Erosion)
