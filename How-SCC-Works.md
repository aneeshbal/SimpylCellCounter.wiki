SCC uses [OpenCV](https://docs.opencv.org/4.x/index.html) (Open Source Computer Vision Library) to generate contours from images and filters those contours by size and [circularity](https://www.sciencedirect.com/science/article/pii/S0031320309002660).

## Image Processing
![Stages of SCC Processing](https://media.giphy.com/media/1dIdgnx7g4heZUYIS7/giphy.gif)<BR>
_Stages of processing and filtering_

---
### Grayscale
![L U8 v_0](https://user-images.githubusercontent.com/38331558/200904923-7d790bd6-aff0-4bc9-87e0-8d55f0df35c5.jpg)

After loading the image, it is converted to grayscale with `cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)`

If Fluorescent is checked, the image is also inverted with `cv2.bitwise_not(image)`

### Truncated
![L U8 v_1](https://user-images.githubusercontent.com/38331558/200906260-291fbe17-7eaf-4c91-895a-a4c6efbaf34d.jpg)

The mode pixel value is used to truncate the image with `cv2.threshold(image, mode, 255, cv2.THRESH_TRUNC)[1]`
* Pixels brighter than the mode, which approximately equals the middle of the background brightness, are not candidates for cell expression. Truncating them removes noise from the image.

The resulting image is also blurred with `cv2.GaussianBlur(image, (cell_size,cell_size), 0)` to remove more noise.

### Thresholded
![L U8 v_2](https://user-images.githubusercontent.com/38331558/200906941-0662b19e-5d9d-4d10-9594-c6b00392f179.jpg)

