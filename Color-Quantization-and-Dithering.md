# What is Color Quantization?

In a normal RGB image, each channel can have values ranging from 0 to 255, so there are 256 different colors for the red channel, 256 different colors for the green channel and 256 different colors for the blue channel. By combining these three color channels to get different colors, there are 256 * 256 * 256 different colors.

Quantization is the process of thinking "But what if there weren't 256 different colors for each channel? What if there were only, say 200 different colors for each channel? Or 10 different colors for each channel? Or only 4 different colors for each channel?". This process is useful for a couple of reasons:

* Lower file sizes
* Adapt images for displays with limited color ranges
* Create stylized, artistic effects

# How does it work?

The way I implemented quantization is by mapping each pixel’s color to the nearest available value from a predefined palette.

For example, if there's only 3 available colors (```args.quantize = 3```), then the available colors are [0, 127, 255]. Then, every pixel is mapped to the nearest value in the available colors. This effectively reduces the number of available colors to only these 3.

# Quantizing with RGB and with Grayscale

Since quantization reduces the number of available colors **per channel**, this means that, when quantizing a grayscale image with ```args.quantize = 3```, since there's only one channel then there will only be 3 different colors.

However, when an RGB image is quantized with, say, ```args.quantize = 3```, then there are 3 available colors for each one of the three channels. This means that there are 3 * 3 * 3 = 27 different color combinations.

# Quantization examples

| **Original Image - Grayscale** | **Quantized Image - Grayscale - 16 Colors** | **Quantized Image - Grayscale - 4 Colors** | 
|----------------------|-------------------------|------------------|
| ![processed](https://github.com/user-attachments/assets/b55ef957-f4ee-4ed7-9535-53c1141b1e22) | ![processed](https://github.com/user-attachments/assets/49f36738-4626-4b16-88f0-47a19134edce) | ![processed](https://github.com/user-attachments/assets/1a0e6ce9-d136-4286-9f78-4771ceec1fb3) |


| **Original Image - Grayscale** | **Quantized Image - Grayscale - 16 Colors** | **Quantized Image - Grayscale - 4 Colors** | 
|----------------------|-------------------------|------------------|
| ![dog](https://github.com/user-attachments/assets/ef34f7cb-7dc6-48f9-9ee2-8dd3350ba619) | ![processed](https://github.com/user-attachments/assets/ca941944-bce7-4f9f-99d5-798228cb8d8a) | ![processed](https://github.com/user-attachments/assets/46d77a98-1f95-4a1b-9ff5-987e445efdac) | 


