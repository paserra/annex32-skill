<!-- Annex32 manuale 2.99.29, sezione "LovyanGFX Graphics Library" (testo verbatim, immagini omesse) -->

LovyanGFX Graphics Library
LovyanGFX is a powerful and flexible graphics library integrated into Annex 32 RDS starting from Release 2+. This library significantly enhances graphical capabilities for ESP32-based projects, replacing
the previous TFT_eSPI library. It provides advanced features and optimizations to support complex graphical operations while maintaining efficiency and compatibility with the previous implementation.

Key Features:

Font Management
   -   Custom Fonts: Supports loading fonts in Adafruit GFX format, converted using the Annex Font Converter.
   -   Flexible Text Rendering: Allows customization of font size, alignment, padding, and colors.
Image Handling
   -   Supported Formats: Displays BMP, JPG, and PNG images directly on the TFT display or sprites.
   -   Advanced Manipulation: Includes options for scaling, cropping, rotation, and transparency.
Sprite Support
   -   Off-Screen Buffers: Enables creation and manipulation of sprites for smooth animations and advanced graphical effects.
   -   Dynamic Drawing: Allows text and image rendering directly onto sprites.
   -   Advanced Sprite Management: Up to 10 sprites can be used simultaneously, numbered from 0 to 9. Sprites can be resized, superposed, merged, rotated between them to create complex graphic
        effects and animations easily.
   -   Important Note: Sprites consume RAM memory, so it is essential to use them cautiously, especially if the ESP32 device lacks PSRAM. Excessive use of sprites can lead to out-of-memory issues,
        affecting the stability and performance of your application.
Geometric Drawing
   -   Shapes: Provides drawing functions for lines, rectangles (including rounded corners), circles, ellipses, arcs, triangles, and wedge lines.
   -   Customization: Supports smoothing, thickness adjustments, and filled shapes.
Hardware Integration
   -   Efficient SPI Usage: Optimized for high-performance rendering with adjustable SPI frequencies.
   -   Brightness Control: Allows adjustment of TFT display brightness.
QR Code Generation
   -   Integrated Functionality: Includes support for generating QR codes directly on the display.

Implementation Notes
LovyanGFX commands are mapped to Annex 32 RDS functions, making it easy to leverage its capabilities within the firmware. You can use dedicated commands for text rendering, image handling, sprite
management, geometric drawing, and more.

This integration not only ensures compatibility with the previous TFT_eSPI library but also significantly expands the range of functions available for graphical applications.
For each command/function, the corresponding LovyanGFX reference has been included so that you can consult the official LovyanGFX documentation for further details.

Color Management
Colors in LovyanGFX are managed at 16 bits in RGB565 format. This encoding uses 5 bits for red, 6 bits for green, and 5 bits for blue, resulting in efficient color representation. Colors can be expressed
either as a 16-bit number or as a predefined color from a table provided in the documentation. This approach ensures compatibility with various graphical operations while maintaining high performance
across supported devices.

GFX Functions

TFT.RGB(r, g, b)
Description: Converts RGB color values to a 16-bit color format.

Arguments:

   - r: Red component (from 0 to 255).
   - g: Green component (from 0 to 255).
   - b: Blue component (from 0 to 255).

Return: 16-bit color value.

TFT Command: tft3->color565()

LovyanGFX Command: color565()

TFT.COLOR colorName

Description: Retrieves a predefined color based on its name.

Arguments:

   - colorName: Name of the color.

Return: Color value.

TFT Command: get_TFT_Color()

LovyanGFX Command: N/A (Custom function)

The list of the colors and their corresponding RGB565 values (in hex format) is shown below :
            Color Name    RGB565 Value
BLACK    0x0000
NAVY    0x000F
DARKGREEN    0x03E0
DARKCYAN    0x03EF
MAROON    0x7800
PURPLE    0x780F
OLIVE    0x7BE0
LIGHTGREY    0xD69A
DARKGREY    0x7BEF
BLUE    0x001F
GREEN    0x07E0
CYAN    0x07FF
RED    0xF800
MAGENTA    0xF81F
YELLOW    0xFFE0
WHITE    0xFFFF
ORANGE    0xFDA0
GREENYELLOW    0xB7E0
PINK    0xFE19
BROWN    0x9A60
GOLD    0xFEA0
SILVER    0xC618
SKYBLUE    0x867D
VIOLET    0x915C

TFT.WIDTH

Description: Gets the width of the TFT display.

Arguments: None

Return: Width of the display.

TFT Command: dest->width()

LovyanGFX Command: width()

TFT.SPRITE.WIDTH spriteNum

Description: Gets the width of the specified sprite.

Arguments:

   - spriteNum: Sprite number.

Return: Width of the sprite.

TFT Command: dest->width()

LovyanGFX Command: width()

TFT.HEIGHT

Description: Gets the height of the TFT display.

Arguments: None

Return: Height of the display.

TFT Command: dest->height()

LovyanGFX Command: height()

TFT.SPRITE.HEIGHT spriteNum
Description: Gets the height of the specified sprite.

Arguments:

   - spriteNum: Sprite number.

Return: Height of the sprite.

TFT Command: dest->height()

LovyanGFX Command: height()

TFT.GETPIXEL x, y

Description: Gets the color of a pixel at specified coordinates on the TFT display.

Arguments:

   - x: X-coordinate of the pixel.
   - y: Y-coordinate of the pixel.

Return: Color of the pixel.

TFT Command: dest->readPixel()

LovyanGFX Command: readPixel()

TFT.SPRITE.GETPIXEL spriteNum, x, y

Description: Gets the color of a pixel at specified coordinates on the specified sprite.

Arguments:

   - spriteNum: Sprite number.
   - x: X-coordinate of the pixel.
   - y: Y-coordinate of the pixel.

Return: Color of the pixel.

TFT Command: dest->readPixel()

LovyanGFX Command: readPixel()

TFT.SIZE filename$

Description: Gets the size of an image file.

Arguments:

   - filename$: Path to the image file.

Return: Image size.

TFT Command: getImageSize()

LovyanGFX Command: N/A (Custom function)

TFT.FRAMEGIF [loop = 0]

Description: Plays the next frame of a GIF animation.

Arguments:

   - loop (optional): Loop the GIF if set to 1.

Return: Pause duration until the next frame or 0 if the end of the animation is reached.

TFT Command: gif->playFrame()

LovyanGFX Command: playFrame()

GFX Commands

TFT.LOADFONT path$, font_num

Description: Loads a font from a file for use in text rendering.

Arguments:

   - path$: Path for the file .bin containing the font.
   - font_num: font number (from 1 to 4 or 10 to 13);

Return: None

TFT Command: loadFont_generic()

LovyanGFX Command: lgfx::GFXfont, setFont()

Notes: The font must be in Adafruit GFX format converted with the Annex Font Converter

TFT.INIT [rot]

Description: Initializes the TFT display with a specified rotation.

Arguments:

   - rot (optional): Rotation value (default is 1).

Return: None

TFT Command: doTftInit()

LovyanGFX Command: init(), setRotation(), fillScreen(), setTextFont()

TFT.INVERT inv

Description: Invert (negative) the colors on the TFT display

Arguments:

   - inv: 1 = invert , 0 = no invert

Return: None

TFT Command: doTftInit()

LovyanGFX Command: invertDisplay()

TFT.SETFREQ freq [, read_freq]

Description: Sets the TFT SPI frequency.

Arguments:

   - freq: Frequency value.
   - read_freq (optional): If provided, sets the read clock frequency.

Return: None

TFT Command: tft3->getPanel()->getBus()->setClock(TFT_SPI_frequency)

LovyanGFX Command: getPanel(), getBus(), setClock()

TFT.TEXT.POS x, y

Description: Sets the cursor position for text drawing on the TFT display or a specified sprite.

Arguments:

   - x: X-coordinate for the cursor position.
   - y: Y-coordinate for the cursor position.

Return: None

TFT Command: doTftTextPos()

LovyanGFX Command: setCursor()

TFT.SPRITE.TEXT_POS spriteNum, x, y

Description: Sets the cursor position for text drawing on the specified sprite.

Arguments:

   - spriteNum: Sprite number.
   - x: X-coordinate for the cursor position.
   - y: Y-coordinate for the cursor position.

Return: None

TFT Command: doTftTextPos()

LovyanGFX Command: setCursor()

TFT.TEXT.COLOR col [, back]
Description: Sets the text color and optionally the background color for the TFT display.

Arguments:

   - col: Text color.
   - back (optional): Background color.

Return: None

TFT Command: doTftTextCol()

LovyanGFX Command: setTextColor()

TFT.SPRITE.TEXT.COLOR spriteNum, col [, back]
Description: Sets the text color and optionally the background color for the specified sprite.

Arguments:

   - spriteNum: Sprite number.
   - col: Text color.
   - back (optional): Background color.

Return: None

TFT Command: doTftTextCol()

LovyanGFX Command: setTextColor()

TFT.TEXT.SIZE size [, font]

Description: Sets the text size and optionally the font for the TFT display.

Arguments:

   - size: Text size.
   - font (optional): Font number.

Return: None

TFT Command: doTftTextSize()

LovyanGFX Command: setTextSize(), setTextFont()

TFT.SPRITE.TEXT.SIZE spriteNum, size [, font]

Description: Sets the text size and optionally the font for the specified sprite.

Arguments:

   - spriteNum: Sprite number.
   - size: Text size.
   - font (optional): Font number.

Return: None

TFT Command: doTftTextSize()

LovyanGFX Command: setTextSize(), setTextFont()

TFT.PRINT str$ [, x] [, y] [, fontnum]

Description: Prints text or data to the TFT display.

Arguments:

   -   str$: String to print.
   -   x (optional): X-coordinate for printing.
   -   y (optional): Y-coordinate for printing.
   -   fontnum (optional): Font number.

Return: None

TFT Command: doTftPrint(dest)

LovyanGFX Command: print()

TFT.SPRITE.PRINT spriteNum, str$ [, x] [, y] [, fontnum]

Description: Prints text or data to the specified sprite.

Arguments:

   -   spriteNum: Sprite number.
   -   str$: String to print.
   -   x (optional): X-coordinate for printing.
   -   y (optional): Y-coordinate for printing.
   -   fontnum (optional): Font number.

Return: None

TFT Command: doTftPrint(dest)

LovyanGFX Command: print()

TFT.BMP filename$ [, x] [, y] [, scale]

Description: Draws a BMP image on the TFT display.

Arguments:

   -   filename$: Path to the BMP file.
   -   x (optional): X-coordinate for the image.
   -   y (optional): Y-coordinate for the image.
   -   scale (optional): Scale factor.

Return: None

TFT Command: dotftbmp()

LovyanGFX Command: drawBmpFile()

TFT.JPG filename$ [, x] [, y] [, scale]

Description: Draws a JPG image on the TFT display.

Arguments:

   -   filename$: Path to the JPG file.
   -   x (optional): X-coordinate for the image.
   -   y (optional): Y-coordinate for the image.
   -   scale (optional): Scale factor.

Return: None

TFT Command: dotftjpg()

LovyanGFX Command: drawJpgFile()

TFT.IMAGE filename$ [, x] [, y] [, zoom] [, x1] [, y1] [, w] [, h]

Description: Draws an image (BMP, JPG, or PNG) on the TFT display.

Arguments:

   -   filename$: Path to the image file.
   -   x (optional): X-coordinate for the image.
   -   y (optional): Y-coordinate for the image.
   -   zoom (optional): Zoom factor.
   -   x1, y1 (optional): Cropping coordinates.
   -   w, h (optional): Width and height for cropping.

Return: None

TFT Command: doTftImage()

LovyanGFX Command: drawBmpFile(), drawJpgFile(), drawPngFile()

TFT.SPRITE.IMAGE spriteNum, filename$ [,x] [,y] [,zoom] [,x1] [,y1] [,w] [,h]

Description: Draws an image (BMP, JPG, or PNG) on the TFT display or a specified sprite.

Arguments:

   -   spriteNum: Sprite number.
   -   filename$: Path to the image file.
   -   x (optional): X-coordinate for the image.
   -   y (optional): Y-coordinate for the image.
   -   zoom (optional): Zoom factor.
   -   x1, y1 (optional): Cropping coordinates.
   -   w, h (optional): Width and height for cropping.

Return: None

TFT Command: doTftImage()

LovyanGFX Command: drawBmpFile(), drawJpgFile(), drawPngFile()

TFT.BRIGHTNESS brt

Description: Sets the brightness of the TFT display.

Arguments:

   - brt: Brightness intensity (0-255).

Return: None

TFT Command: dotftbrightness()

LovyanGFX Command: setBrightness()

TFT.TEXT.FONT fontnum

Description: Sets the font for text rendering on the TFT display.

Arguments:

   - fontnum: Font number.

Return: None

TFT Command: setTextFontandSize()

LovyanGFX Command: setTextFont()

TFT.SPRITE.TEXT.FONT spriteNum, fontnum

Description: Sets the font for text rendering on the specified sprite.

Arguments:

   - spriteNum: Sprite number.
   - fontnum: Font number.

Return: None

TFT Command: setTextFontandSize()

LovyanGFX Command: setTextFont()

TFT.TEXT.DRAW str$, x, y [, fontnum]

Description: Draws a string at specified coordinates on the TFT display .

Arguments:

   -   str$: String to draw.
   -   x: X-coordinate for the text.
   -   y: Y-coordinate for the text.
   -   fontnum (optional): Font number.

Return: None

TFT Command: doTftPrint(dest)

LovyanGFX Command: drawString()

TFT.SPRITE.TEXT.DRAW spriteNum, str$, x, y [, fontnum]
Description: Draws a string at specified coordinates on the TFT display or a specified sprite.

Arguments:

   - spriteNum: Sprite number.
   - str$: String to draw.

   - x: X-coordinate for the text.
   - y: Y-coordinate for the text.
   - fontnum (optional): Font number.

Return: None

TFT Command: doTftPrint(dest)

LovyanGFX Command: drawString()

TFT.TEXT.ALIGN datum

Description: Sets the text alignment (datum) for rendering on the TFT display.

Arguments:

   - datum: Alignment value.

Return: None

TFT Command: doTftTextAlign()

LovyanGFX Command: setTextDatum()

TFT.SPRITE.TEXT.ALIGN spriteNum, datum

Description: Sets the text alignment (datum) for rendering on the specified sprite.

Arguments:

   - spriteNum: Sprite number.
   - datum: Alignment value.

Return: None

TFT Command: doTftTextAlign()

LovyanGFX Command: setTextDatum()

TFT.TEXT.PADDING padding

Description: Sets the text padding for rendering on the TFT display.

Arguments:

   - padding: Padding value.

Return: None

TFT Command: doTftTextPadding()

LovyanGFX Command: setTextPadding()

TFT.SPRITE.TEXT.PADDING spriteNum, padding

Description: Sets the text padding for rendering on the TFT display or a specified sprite.

Arguments:

   - spriteNum: Sprite number.
   - padding: Padding value.

Return: None

TFT Command: doTftTextPadding()

LovyanGFX Command: setTextPadding()

TFT.QRCODE str$, x, y, w [, version]

Description: Draws a QR code on the TFT display.

Arguments:

   -   str$: QR code content.
   -   x: X-coordinate for the QR code.
   -   y: Y-coordinate for the QR code.
   -   w: Width of the QR code.
   -   version (optional): QR code version.

Return: None

TFT Command: tft3->qrcode()

LovyanGFX Command: qrcode()

TFT.CREATESPRITE spriteNum, w, h

Description: Creates a sprite with specified dimensions.

Arguments:

   - spriteNum: Sprite number.
   - w: Width of the sprite.
   - h: Height of the sprite.

Return: None

TFT Command: LovyanSprite[spriteNum].createSprite(w, h)

LovyanGFX Command: createSprite()

TFT.DELETESPRITE spriteNum
Description: Deletes a specified sprite.

Arguments:

   - spriteNum: Sprite number to delete.

Return: None

TFT Command: LovyanSprite[spriteNum].deleteSprite()

LovyanGFX Command: deleteSprite()

TFT.SPRITE.FROMBMP spriteNum, filename$

Description: Creates a sprite from a BMP file.

Arguments:

   - spriteNum: Sprite number.
   - filename$: Path to the BMP file.

Return: None

TFT Command: LovyanSprite[spriteNum].createFromBmpFile()

LovyanGFX Command: createFromBmpFile()

TFT.SPRITE.FROMIMG spriteNum, filename$

Description: Creates a sprite from an image file (BMP, JPG, or PNG).

Arguments:

   - spriteNum: Sprite number.
   - filename$: Path to the image file.

Return: None

TFT Command: doTftImage()

LovyanGFX Command: createFromBmpFile(), drawBmpFile(), drawJpgFile(), drawPngFile()

TFT.LINE x1, y1, x2, y2, col [, radius]

Description: Draws a line on the TFT display.

Arguments:

   -   x1: Starting X-coordinate.
   -   y1: Starting Y-coordinate.
   -   x2: Ending X-coordinate.
   -   y2: Ending Y-coordinate.
   -   col: Line color.
   -   radius (optional): Radius for line width or smoothness. (-1 = aliased, >1 thickness)

Return: None

TFT Command: doTftLine()

LovyanGFX Command: drawLine(), drawSmoothLine(), drawWideLine()

TFT.SPRITE.LINE spriteNum, x1, y1, x2, y2, col [, radius]

Description: Draws a line on the TFT display or a specified sprite.

Arguments:

   -   spriteNum: Sprite number.
   -   x1: Starting X-coordinate.
   -   y1: Starting Y-coordinate.
   -   x2: Ending X-coordinate.
   -   y2: Ending Y-coordinate.
   -   col: Line color.
   -   radius (optional): Radius for line width or smoothness. (-1 = aliased, >1 thickness)

Return: None

TFT Command: doTftLine()

LovyanGFX Command: drawLine(), drawSmoothLine(), drawWideLine()

TFT.WEDGELINE x1, y1, x2, y2, col, radius1, radius2

Description: Draws a wedge line on the TFT display.

Arguments:

   -   x1: Starting X-coordinate.
   -   y1: Starting Y-coordinate.
   -   x2: Ending X-coordinate.
   -   y2: Ending Y-coordinate.
   -   col: Line color.
   -   radius1: Starting radius. (thickness)
   -   radius2: Ending radius. (thickness)

Return: None

TFT Command: doTftWedgeLine()

LovyanGFX Command: drawWedgeLine()

TFT.SPRITE.WEDGELINE spriteNum, x1, y1, x2, y2, col, radius1, radius2

Description: Draws a wedge line on the specified sprite.

Arguments:

   - spriteNum: Sprite number.
   - x1: Starting X-coordinate.

   -   y1: Starting Y-coordinate.
   -   x2: Ending X-coordinate.
   -   y2: Ending Y-coordinate.
   -   col: Line color.
   -   radius1: Starting radius. (thickness)
   -   radius2: Ending radius. (thickness)

Return: None

TFT Command: doTftWedgeLine()

LovyanGFX Command: drawWedgeLine()

TFT.RECT x, y, w, h, col [, fill] [, radius]

Description: Draws a rectangle on the TFT display.

Arguments:

   -   x: X-coordinate for the rectangle.
   -   y: Y-coordinate for the rectangle.
   -   w: Width of the rectangle.
   -   h: Height of the rectangle.
   -   col: Rectangle color.
   -   fill (optional): Fill option (1 for filled, 2 for smooth filled).
   -   radius (optional): Corner radius for rounded rectangles.

Return: None

TFT Command: doTftRect()

LovyanGFX Command: drawRect(), fillRect(), drawRoundRect(), fillRoundRect(), fillSmoothRoundRect()

TFT.SPRITE.RECT spriteNum, x, y, w, h, col [, fill] [, radius]

Description: Draws a rectangle on the specified sprite.

Arguments:

   -   spriteNum: Sprite number.
   -   x: X-coordinate for the rectangle.
   -   y: Y-coordinate for the rectangle.
   -   w: Width of the rectangle.
   -   h: Height of the rectangle.
   -   col: Rectangle color.
   -   fill (optional): Fill option (1 for filled, 2 for smooth filled).
   -   radius (optional): Corner radius for rounded rectangles.

Return: None

TFT Command: doTftRect()

LovyanGFX Command: drawRect(), fillRect(), drawRoundRect(), fillRoundRect(), fillSmoothRoundRect()

TFT.CIRCLE x, y, radius, col [, fill]

Description: Draws a circle on the TFT display.

Arguments:

   -   x: X-coordinate for the circle center.
   -   y: Y-coordinate for the circle center.
   -   radius: Radius of the circle.
   -   col: Circle color.
   -   fill (optional): Fill option (1 for filled, 2 for smooth filled).

Return: None

TFT Command: doTftCircle()

LovyanGFX Command: drawCircle(), fillCircle(), fillSmoothCircle()

TFT.SPRITE.CIRCLE spriteNum, x, y, radius, col [, fill]
Description: Draws a circle on the specified sprite.

Arguments:

   -   spriteNum: Sprite number.
   -   x: X-coordinate for the circle center.
   -   y: Y-coordinate for the circle center.
   -   radius: Radius of the circle.
   -   col: Circle color.
   -   fill (optional): Fill option (1 for filled, 2 for smooth filled).

Return: None

TFT Command: doTftCircle()

LovyanGFX Command: drawCircle(), fillCircle(), fillSmoothCircle()

TFT.ELLIPSE x, y, radius1, radius2, col [, fill]

Description: Draws an ellipse on the TFT display.

Arguments:

   -   x: X-coordinate for the ellipse center.
   -   y: Y-coordinate for the ellipse center.
   -   radius1: Horizontal radius of the ellipse.
   -   radius2: Vertical radius of the ellipse.
   -   col: Ellipse color.
   -   fill (optional): Fill option (1 for filled).

Return: None

TFT Command: doTftEllipse()

LovyanGFX Command: drawEllipse(), fillEllipse()

TFT.SPRITE.ELLIPSE spriteNum, x, y, radius1, radius2, col [, fill]

Description: Draws an ellipse on the specified sprite.

Arguments:

   -   spriteNum: Sprite number.
   -   x: X-coordinate for the ellipse center.
   -   y: Y-coordinate for the ellipse center.
   -   radius1: Horizontal radius of the ellipse.
   -   radius2: Vertical radius of the ellipse.
   -   col: Ellipse color.
   -   fill (optional): Fill option (1 for filled).

Return: None

TFT Command: doTftEllipse()

LovyanGFX Command: drawEllipse(), fillEllipse()

TFT.ARC x, y, radius1, radius2, angle1, angle2, col [, fill]

Description: Draws an arc on the TFT display or a specified sprite.

Arguments:

   -   x: X-coordinate for the arc center.
   -   y: Y-coordinate for the arc center.
   -   radius1: Horizontal radius of the arc.
   -   radius2: Vertical radius of the arc.
   -   angle1: Starting angle of the arc.
   -   angle2: Ending angle of the arc.
   -   col: Arc color.
   -   fill (optional): Fill option (1 for filled).

Return: None

TFT Command: doTftArc()

LovyanGFX Command: drawArc(), fillArc()

TFT.SPRITE.ARC spriteNum, x, y, radius1, radius2, angle1, angle2, col [, fill]

Description: Draws an arc on the specified sprite.

Arguments:

   -   spriteNum: Sprite number.
   -   x: X-coordinate for the arc center.
   -   y: Y-coordinate for the arc center.
   -   radius1: Horizontal radius of the arc.
   -   radius2: Vertical radius of the arc.
   -   angle1: Starting angle of the arc.
   -   angle2: Ending angle of the arc.
   -   col: Arc color.
   -   fill (optional): Fill option (1 for filled).

Return: None

TFT Command: doTftArc()

LovyanGFX Command: drawArc(), fillArc()

TFT.TRIANGLE x1, y1, x2, y2, x3, y3, col [, fill]

Description: Draws a triangle on the TFT display.

Arguments:

   -   x1: X-coordinate of the first vertex.
   -   y1: Y-coordinate of the first vertex.
   -   x2: X-coordinate of the second vertex.
   -   y2: Y-coordinate of the second vertex.
   -   x3: X-coordinate of the third vertex.
   -   y3: Y-coordinate of the third vertex.
   -   col: Triangle color.
   -   fill (optional): Fill option (1 for filled).

Return: None

TFT Command: doTftTriangle()

LovyanGFX Command: drawTriangle(), fillTriangle()

TFT.SPRITE.TRIANGLE spriteNum, x1, y1, x2, y2, x3, y3, col [, fill]

Description: Draws a triangle on the specified sprite.

Arguments:

   -   spriteNum: Sprite number.
   -   x1: X-coordinate of the first vertex.
   -   y1: Y-coordinate of the first vertex.
   -   x2: X-coordinate of the second vertex.
   -   y2: Y-coordinate of the second vertex.
   -   x3: X-coordinate of the third vertex.
   -   y3: Y-coordinate of the third vertex.
   -   col: Triangle color.
   -   fill (optional): Fill option (1 for filled).

Return: None

TFT Command: doTftTriangle()

LovyanGFX Command: drawTriangle(), fillTriangle()

TFT.PIXEL x, y, col

Description: Draws a pixel on the TFT display.

Arguments:

   - x: X-coordinate for the pixel.
   - y: Y-coordinate for the pixel.
   - col: Pixel color.

Return: None

TFT Command: doTftPixel()

LovyanGFX Command: drawPixel()

TFT.SPRITE.PIXEL spriteNum, x, y, col

Description: Draws a pixel on the specified sprite.

Arguments:

   -   spriteNum: Sprite number.
   -   x: X-coordinate for the pixel.
   -   y: Y-coordinate for the pixel.
   -   col: Pixel color.

Return: None

TFT Command: doTftPixel()

LovyanGFX Command: drawPixel()

TFT.FILL col

Description: Fills the entire TFT screen with a specified color.

Arguments:

   - col: Fill color.

Return: None

TFT Command: doTftFill()

LovyanGFX Command: fillScreen()

TFT.SPRITE.FILL spriteNum, col
Description: Fills a specified sprite with a specified color.

Arguments:

   - spriteNum: Sprite number to fill.
   - col: Fill color.

Return: None

TFT Command: LovyanSprite[spriteNum].fillSprite()

LovyanGFX Command: fillSprite()

TFT.AAC
Description: Prints the pivot coordinates of the TFT display.

Arguments: None

Return: None

TFT Command: Serial.printf()

LovyanGFX Command: getPivotX(), getPivotY()

TFT.SAVE filename$ [, spriteDest]

Description: Saves the content of the TFT display or a specified sprite to a BMP file.

Arguments:

   - filename$: Path to save the BMP file.
   - spriteDest (optional): Sprite number to save.

Return: None

TFT Command: saveToBMP()

LovyanGFX Command: readRectRGB()

TFT.PIVOT xf, yf

Description: Sets the pivot point for rotation and scaling on the TFT display .

Arguments:

   - xf: X-coordinate for the pivot.
   - yf: Y-coordinate for the pivot.

Return: None

TFT Command: doTftPivot()

LovyanGFX Command: setPivot()

TFT.SPRITE.PIVOT spriteNum, xf, yf

Description: Sets the pivot point for rotation and scaling on the specified sprite.

Arguments:

   - spriteNum: Sprite number to fill.
   - xf: X-coordinate for the pivot.
   - yf: Y-coordinate for the pivot.

Return: None

TFT Command: doTftPivot()

LovyanGFX Command: setPivot()

TFT.SPRITE.COPY spriteNum, spriteDest, x, y, w, h, x1, y1 [,col] [,angle] [,zoom]

Description: Copies a portion of one sprite to another with optional rotation and scaling.

Arguments:

   -   spriteNum: Source sprite number; If the value is -1, the source will be the screen
   -   spriteDest: Destination sprite number.
   -   x, y: Source coordinates.
   -   w, h: Width and height of the area to copy.
   -   x1, y1: Destination coordinates.
   -   col (optional): Color key for transparency.
   -   angle (optional): Rotation angle.
   -   zoom (optional): Zoom factor.

Return: None

TFT Command: doTftSpriteCopy()

LovyanGFX Command: readRect(), pushImageRotateZoom()

TFT.PUSH spriteNum, xf, yf [, col] [, angle] [, zoom]

Description: Pushes a sprite to the TFT display at specified coordinates with optional rotation and scaling.

Arguments:

   -   spriteNum: Sprite number to push.
   -   xf, yf: Coordinates to push the sprite.
   -   col (optional): Color key for transparency.
   -   angle (optional): Rotation angle.
   -   zoom (optional): Zoom factor.

Return: None

TFT Command: LovyanSprite[spriteNum].pushSprite()

LovyanGFX Command: pushSprite()

TFT.SPRITE.PUSH spriteNum [, spriteDest] [, xf] [, yf] [, col] [, angle] [, zoom]
Description: Pushes a sprite to the TFT display or another sprite with optional parameters.

Arguments:

   -   spriteNum: Sprite number to push.
   -   spriteDest (optional): Destination sprite number; if the value is -1 or not specified, the destination will be the screen
   -   xf, yf (optional): Coordinates to push the sprite.
   -   col (optional): Color key for transparency.
   -   angle (optional): Rotation angle.
   -   zoom (optional): Zoom factor.

Return: None

TFT Command: LovyanSprite[spriteNum].pushRotateZoom()

LovyanGFX Command: pushRotateZoom()

TFT.SPRITE.PUSHAA spriteNum [, spriteDest] [, xf] [, yf] [, col] [, angle] [, zoom]

Description: Pushes a sprite to the TFT display or another sprite with anti-aliasing and optional parameters.

Arguments:

   -   spriteNum: Sprite number to push.
   -   spriteDest (optional): Destination sprite number.
   -   xf, yf (optional): Coordinates to push the sprite.
   -   col (optional): Color key for transparency.
   -   angle (optional): Rotation angle.
   -   zoom (optional): Zoom factor.

Return: None

TFT Command: LovyanSprite[spriteNum].pushRotateZoomWithAA()

LovyanGFX Command: pushRotateZoomWithAA()

TFT.LOADGIF path$ [, x, y]

Description: Loads a GIF file. It must be animated using the function TFT.FRAMEGIF

Arguments:

   - path$: Path for the file .gif containing the animation.
   - x, y (optional): Coordinates for the position of the animation; by default 0,0

Return: None

TFT Command: gif->open()

LovyanGFX Command: N/A

TFT.PLAYGIF path$ [, x , y] [, repeat=1]

Description: Loads a GIF file. The animation will be played until the end (blocking function)

Arguments:

   - path$: Path for the file .gif containing the animation.
   - x, y (optional): Coordinates for the position of the animation; by default 0,0
   - repeat (optional) : Nb of repetition of the animation; by default is 1

Return: None

TFT Command: gif->open(), gif->playFrame()

TFT.WRITE_IOBUFF(bufnum) [, x , y] [, zoom=1]

Description: Draws a JPEG image from the iobuffer on the TFT

Arguments:

   - bufnum: iobuffer containing the image (in JPEG format)
   - x, y (optional): Coordinates for the position of the image; by default 0,0
   - zoom(optional) : Zoom factor; by default is 1

Return: None

TFT Command: N/A

LovyanGFX Command: N/A
