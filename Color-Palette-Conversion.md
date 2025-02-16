# Color Palette Conversion

To convert colors in an image to different palettes, I am using the HSV color model. 

When visualizing the HSV color model as a cone, it is possible to separate the color (Hue channel) from the Saturation and Value channels. This makes it really simple to not only identify what specific color each pixel is, but also how saturated (Saturation channel) and well-lit(Value channel) that pixel is.

![HSV_cone](https://github.com/user-attachments/assets/0174b408-6631-4d62-ac90-405bca7025e5)

In the context of color palette conversion, I can change the colors in the image by just mapping the values in the Hue channel to a different, user-specified Hue. This enabled me to get results like this:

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