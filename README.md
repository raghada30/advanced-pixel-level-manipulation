# advanced-pixel-level-manipulation
[![SDAIA Academy Supported](https://img.shields.io/badge/Supported_By-SDAIA_Academy-007A3D?style=for-the-badge&logo=github)](https://github.com/SDAIAAcademy)

## Project Concept and Goal
This project aims to apply digital image processing and pixel-level manipulation without fully relying on built-in filters. The project focuses on understanding how to deal with images as programmatic matrices, apply mathematical transformations, merge random patches, and use kernels to enhance image edges.

## Workflow and Programmatic Steps
### Loading and Displaying Images:
Linking Colab environment to Google Drive and importing images.
### Adjusting Brightness:
Increasing pixel values by 50 degrees while clipping values to remain within the allowed range [0, 255].
### Color Inversion:
Subtracting matrix values from 255 to obtain the photo negative of the image.
### Patch Crop & Paste:
Cropping a random patch of size 30x30 pixels from the sun image, and pasting it into a random location inside the moon image to create a new overlapping image.
### Grayscale Conversion:
Converting original images from RGB colors to grayscale to use them in edge processing.
### Applying Edge Sharpening Kernel:
Designing a filter matrix (Kernel) to clarify edges and applying the results using cv2.filter2D.

## How to Run and Use
1- Open the .ipynb file in Google Colab environment.
2- Make sure to upload two images to your Google Drive account.
3- Run the Drive integration cell and read the paths correctly:

## Tools and Technologies
* Python 3
* NumPy
* OpenCV
* Pillow (PIL)
* Matplotlib
* Google Colab
