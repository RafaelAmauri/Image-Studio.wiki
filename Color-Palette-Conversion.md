# Color Palette Conversion

To convert colors in an image to different palettes, I am using the HSV color model. 

When visualizing the HSV color model as a cone, it is possible to separate the color (Hue channel) from the Saturation and Value channels. This makes it really simple to not only identify what specific color each pixel is, but also how saturated (Saturation channel) and well-lit(Value channel) that pixel is.

![HSV_cone](https://github.com/user-attachments/assets/0174b408-6631-4d62-ac90-405bca7025e5)

In the context of color palette conversion, this opens up some interesting venues:

## Converting With Grayscale

By first converting the image to grayscale, we can now leverage the information in the Value channel after converting the image from grayscale to HSV - the Value channel gives us information about the brightness of each pixel, and in the context of grayscale images, the only information available in the image are the grayscale intensities.

So, we can create a mapping from the available grayscale intensities to HSV values. This is how the Color Palette is created.
Now, all that's left to do is map pixels with corresponding grayscale values to HSV values.


| **Original Image** | **Green Color Palette (Base Hue=130)** |
|----------|-----------|
| ![animegirl_original](https://github.com/user-attachments/assets/06d2dce6-a9ff-4e0a-9999-35d24466a9e6) | ![processed](https://github.com/user-attachments/assets/58733259-37b5-4262-9d8c-38db368b8be4) |


But here's the thing... **EVERY PIXEL** in the image with the Green color palette has the exact same Hue value. Which is fine, it's an artistic choice, but what if there was a way to **EXPAND** the hue values?

That was the driving thought behind the ```--hue-range``` option in the code.

## Hue Range

The hue range defines by how much the hue values can change.

So, if the Base Hue = 170 and Hue Range = 10, then the hue will not be a single value, but an interval going from [160, 180]!

This makes the results more interesting, because now there's more variation in the sorts of results that are possible with this tool.

| **Green Color Palette (Base Hue=130, Hue Range=0)** | **Green Color Palette (Base Hue=130, Hue Range=40)** |
|----------|-----------|
|  ![processed](https://github.com/user-attachments/assets/58733259-37b5-4262-9d8c-38db368b8be4) | ![processed](https://github.com/user-attachments/assets/b66da3c4-4116-469e-b015-12ed2a300ccd) |


In the example above we can now notice that the highlights of the image with Hue Range = 40 start to exhibit a very light green, as opposed to the deep green in the image with Hue Range = 0.

Sometimes, depending on the Hue Range, we can even get multiple colors per image.

| **Orange Color Palette (Base Hue=20, Hue Range=0)** | **Orange Color Palette (Base Hue=20, Hue Range=50)** |
|----------|-----------|
| ![processed](https://github.com/user-attachments/assets/a91bfc27-2394-4cf3-8650-6f34af0404cf) |  ![processed](https://github.com/user-attachments/assets/cb98660c-b1da-47c9-95e4-4707d27463c9) |


## Caveats and Limitations of Converting with Grayscale

After converting the image to Grayscale we just have information about the brightness of each pixel, but not about how **saturated** it is. But we still have to create an entire Color Palette with Saturation values. Because of this, we have to infer that **brighter pixels** also mean **more saturated pixels**. This leads to some interesting results.

| **Original Image (Credits to [Raphael Lacoste](https://www.artstation.com/artwork/lx8be5) on Artstation) | **Purple Color Palette - Grayscale** |
|-----------------|------------------------|
| ![rooftops](https://github.com/user-attachments/assets/b8df6324-f7fd-41f8-94e4-d30bb5c087d1) | ![processed](https://github.com/user-attachments/assets/631f0d7a-b1c2-4748-8acb-5e1aa3ef54d1) |

In this example the moon obviously looks terrible. In the original image it is **bright, but NOT saturated**! Because there's no information in grayscale that tells us what the saturation value for each pixel should be, we can only guess that bright pixels are also saturated. This obviously isn't perfect, and it means that problems such as the one above can happen.

To remedy this, it is possible to convert the color palette for the image in RGB mode. The big difference is that the RGB color model CAN tell us how saturated the color is in each pixel. So, we don't have to guess the saturation based on the brightness anymore. 

## Converting With RGB

By converting color palettes with RGB we don't have to guess the saturation values anymore. And we can create a mapping from the existing Hue values into the Base Hue that the user specified. That is, we don't touch the Saturation and Value channels, and instead only change the values in the Hue channel to those in [Base Hue - Hue Range, Base Hue + Hue Range].

With RGB the problem that existed in the image above is now gone.

| **Original Image (Credits to [Raphael Lacoste](https://www.artstation.com/artwork/lx8be5) on Artstation) |  **Purple Color Palette - RGB**  |**Purple Color Palette - Grayscale** |
|-----------------|------------------------|------------------------|
| ![rooftops](https://github.com/user-attachments/assets/b8df6324-f7fd-41f8-94e4-d30bb5c087d1) | ![rgb](https://github.com/user-attachments/assets/3f94ce35-9696-4ea6-b897-51961e50951c) | ![grayscale](https://github.com/user-attachments/assets/631f0d7a-b1c2-4748-8acb-5e1aa3ef54d1) | 

Now the moon is **bright**, but **not saturated**, as it should be.