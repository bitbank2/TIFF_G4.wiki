## Public API
The TIFF_G4 class exposes a few simple methods detailed below. The more challenging part of using it is when you're using a new type of media/file and/or display and need to write your own callback functions. Those are documented below the API section.<br>

This is the entire class definition for TIFFG4:<br>

```C
class TIFFG4 {
  public:
    int openTIFF(uint8_t *pData, int iDataSize, TIFF_DRAW_CALLBACK *pfnDraw);
    int openRAW(int iWidth, int iHeight, int iFillOrder, uint8_t *pData, int iDataSize, TIFF_DRAW_CALLBACK *pfnDraw);
    int openTIFF(char *szFilename, TIFF_OPEN_CALLBACK *pfnOpen, TIFF_CLOSE_CALLBACK *pfnClose, TIFF_READ_CALLBACK *pfnRead, TIFF_SEEK_CALLBACK *pfnSeek, TIFF_DRAW_CALLBACK *pfnDraw);
    void close();
    int decode();
    void setDrawParameters(float scale, int iPixelType, int iStartX, int iStartY, int iWidth, int iHeight, uint8_t *p4BPPBuf);
    int getWidth();
    int getHeight();
    int getLastError();

  private:
    TIFFIMAGE _tiff;
};
```

The class is basically a C++ wrapper of C code which does all of the actual work. The TIFFIMAGE structure is kept private, but is passed as a pointer to the 'worker' functions. This makes it easy to lift out the C code if you want to use it in a pure C project. Here are details of each method:<br>
<br>
**open()**<br>
There are three versions of the open method - two for images in memory (TIFF or RAW) and another for images coming from a file. Both return 1 for success, 0 for failure. The success or failure depends not just on the file successfully opening, but also on the TIFF image file being parsed a little to gather the size and other header info. Once this function returns successfully, you can use `getWidth()` and `getHeight()`.<br>
<br>
**close()**<br>
You can call this any time to close the file handle associated with your image. For files coming from memory, this has no effect.<br>
<br>
**decode()**<br>
This method decodes the current image and returns 1 if it succeeds.<br>
<br>
**setDrawParameters(float scale, int iPixelType, int iStartX, int iStartY, int iWidth, int iHeight, uint8_t *p4BPPBuf);**<br>
This method allows you to specify additional parameters to decode the image at a different scale and with optional anti-aliased output. The pixel type determines if anti-aliasing is used:

decodes the current image and returns 1 if it succeeds. The output type must be set to one of the 3 dithered options. Since this requires more memory than is available in the default JPEGIMAGE structure, you must provide your own RAM pointer which must hold at least width x 16 bytes. For example, if your image is 640x480 and you're decoding it at half-size, you must provide a buffer that is 320x16 = 5120 bytes.<br>
<br>
**getWidth()**<br>
Returns the image width in pixels. This can be called any time after a successful open().<br>
<br>
**getWidth()**<br>
Returns the height in pixels.<br>
<br>
**getLastError()**<br>
Returns the last error or JPEG_SUCCESS of none.<br>
<br>
## The Callback Functions
There are 5 callback functions defined by JPEGDEC. If you're displaying an image from memory, then you only need to provide a single function - JPEG_DRAW_CALLBACK because the memory 'file' functions are provided for you inside the library code. The example sketches contain code which implements this sufficiently to display most JPEGs properly on any LCD. Let's see what's involved in implementing it. Here's the function prototype:<br>

```C
typedef void (JPEG_DRAW_CALLBACK)(JPEGDRAW *pDraw);
```

The JPEGDRAW structure is defined like this:<br>

```C
typedef struct jpeg_draw_tag
{
  int x, y; // corner offset of this block of pixels
  int iWidth, iHeight; // size of this pixel block
  uint8_t *pPixels; // RGB565 pixels
} JPEGDRAW;
```

Hopefully you find the comments for each member variable pretty clear. The JPEGDRAW callback is tasked with drawing the current block of pixels on the display. It's provided with the RGB565 pixel data arranged in a width x height block. The code tries by default to send as many pixels as possible per call. The only way to work efficiently on serial displays is to write as many pixels as possible in each transaction. It also helps if your MCU can use DMA to write those pixels so that it doesn't have to wait for the each write transaction to finish. The examples which use my [bb_spi_lcd](https://github.com/bitbank2/bb_spi_lcd) library make use of DMA on a few systems. The code to manage DMA transactions hasn't been abstracted by the Arduino API, so it must be written uniquely for each MCU. Since we're trying to use as little RAM as possible on the target MCU, we need to make use of the memory built into the LCD controller.<br>
<br>
The other 4 callback functions need to be implemented if you're working with files. They implement the standard functions of open, close, read, and seek:<br>

```C
typedef void * (JPEG_OPEN_CALLBACK)(char *szFilename, int32_t *pFileSize);
typedef void (JPEG_CLOSE_CALLBACK)(void *pHandle);
typedef int32_t (JPEG_READ_CALLBACK)(JPEGFILE *pFile, uint8_t *pBuf, int32_t iLen);
typedef int32_t (JPEG_SEEK_CALLBACK)(JPEGFILE *pFile, int32_t iPosition);
```

The challenge with the file system callbacks is that file access on Arduino is usually not associated with a simple file handle, but with a C++ class. In order to manage this in a generic way that will work for all possible systems, the JPEGDEC class holds onto a `void *` pointer which you would like use to hold a class pointer. Let's look at the JPEG_CLOSE_CALLBACK function I wrote for the Arduino SD library to understand how this is done:<br>

```C
void JPEGCloseFile(void *pHandle)
{
  File *f = static_cast<File *>(pHandle);
  if (f != NULL)
    f->close();
}
```

The trick to making it all work is just to use `static_cast` to convert the `void *` into whatever class you need to access files.<br>
<br>
See any of the sdcard example sketches for how to implement the other callback functions.<br>




