### Writing PNGs
#### General Procedure:
Suppose you have some image data and want to save it as a png file using the `tga::writePNG()` function.
You probably have some storage similar to this:
```cpp
struct Image
{
    uint32_t width, height;
    std::vector<Pixel> data;
};
```
The width and the height are the dimensions of your image and the data vector contains all the pixel data in linear memory.
A single `Pixel` contains the data for a single point in your image. This means it is a collection of up to 4 color channels (red, green, blue, alpha).
Since the `tga::writePNG()` function expects a `std::vector<uint8_t>`, the first thing you need to do is convert your Pixel data into an array of `uint8_t`.
```cpp
Image myImage;
std::vector<uint8_t> pngData;
for(const Pixel& pixel: myImage.data){
    uint8_t redByte = convertToByte(pixel.red);
    uint8_t greenByte = convertToByte(pixel.green);
    uint8_t blueByte = convertToByte(pixel.blue);
    uint8_t alphaByte = convertToByte(pixel.alpha);

    pngData.push_back(redByte);
    pngData.push_back(greenByte);
    pngData.push_back(blueByte);
    pngData.push_back(alphaByte);
}
```
If your Pixel doesn't have certain components (e.g. no alpha channel) then you would just omit the corresponding code.
The only thing left is to determine the correct `tga::Format` for the function call.
For that we need to know the *number* of components a pixel has, the *size* of a single component in bits and the *type* of our components.
The *size* and *type* of the components is predetermined by the function as `uint8_t` is expected. `uint8_t`has a *size* of 8 bits and is of *type* unsigned integer.
The *number* of components is determined by the format of your pixel.
If your pixel only has a single value (eg. for red or for gray), the corresponding Format would be:
`tga::Format::r8_uint`
For two components it would be:
`tga::Format::r8g8_uint`
For three (rgb):
`tga::Format::r8g8b8_uint`
And for four (rgba):
`tga::Format::r8r8g8b8a8_uint`

With the name you want to save your image as, you now know everything and have everything to call the function.
Here is how you would do it for a Pixel with red, green, blue and alpha:
```cpp
Image myImage;
std::vector<uint8_t> pngData;
/*Convert image data to vector of uint8_t*/
tga::writePNG("MyImage.png",myImage.width,myImage.height,tga::Format::r8g8b8a8_uint,pngData);
```

#### Specialized Example:
Suppose your image data is stored using a `glm::vec3`. 
The challenge here is to convert the float values to uint8_t values. For that you need to know the minimum and maximum value an individual color channel can have. If you know that, you can write a function like this:
```cpp
#include "tga/tga_utils.hpp"
#include "tga/tga_math.hpp"
struct Image
{
    uint32_t width, heigth;
    std::vector<glm::vec3> data;
};
void saveImageAsPNG(Image const& myImage, glm::vec3 const& minPerChannel, glm::vec3 const& maxPerChannel, std::string const& imageName)
{
    std::vector<uint8_t> pngData;
    for(const glm::vec3& pixel: myImage.data){
        // Convert the float values to uint8_t
        glm::u8vec3 pixelAsBytes = glm::remap(pixel,minPerChannel,maxPerChannel,glm::vec3(0),glm::vec3(255));
        pngData.push_back(pixelAsBytes.r);
        pngData.push_back(pixelAsBytes.g);
        pngData.push_back(pixelAsBytes.b);
    }
    // Since we have red, green and blue, the format of the pixel also has 'r', 'g', and 'b' but no 'a'
    tga::writePNG(imageName,myImage.width,myImage.heigth,tga::Format::r8g8b8_uint,pngData);
}
```
  