<!-- Annex32 manuale 2.99.29, sezione "GRAPHIC GUI for TFT" (testo verbatim, immagini omesse) -->

GRAPHIC GUI for TFT
A full set of graphical objects has been included in Annex32.

There are several objects that can be defined using a specific GUI.xxxx function.
When defining the object, each function returns a handler that must be stored into a variable to gain access to this object later in the code.

All these graphical objects are strongly associated with the touchscreen that must be calibrated before with the command TOUCH.CALIB.

At the beginning, the command GUI.INIT Nb_objects, back_color is required to define how many objects will be declared and the initial background color.
Nb_objects defines the max number of objects present on the screen at the same time but the program can contain more objects.

The objects created using the functions defined below, will not be drawn directly on the screen but will be held in memory until the command GUI.REFRESH is executed.
This permits us to update all the objects at the same time.

Here is a simple example that will create two GUI items, a textline and a button. When the button is clicked , or the left button on M5stack is pressed, the textline changes.

 'simple GUI example
 gui.init 20, black 'reserve memory for 20 GUI objects. clears screen to
 black

 txt = GUI.Textline(10,50,190,20, "Text Line Here", 2) 'x,y,w,h,text,fontsize
 but = GUI.Button(20, 200, 100, 20, "BUTTON!",2 ) 'x,y,w,h,text,fontsize

 gui.setevent but, TOUCH, buttonclick 'set touched event, jump to buttonclick
 interrupt 39, buttonclick 'if using M5stack can't click screen- so use left
 button
 gui.autorefresh 30, 1 'display gui items automatically each 30ms including
 touch
 wait

 buttonclick:
 gui.settext txt,"Button Pressed" 'change text line.
 return

For example, defining a textline with:
TXT1 = GUI.Textline(10, 10, 100, 20, "Hello World!")
The variable txt1 will contain a handler permitting to modify the properties of the textline; for example the following line :
GUI.SetText TXT1, "Text changed!"
Will change the text of the object previously defined.

If it is not required to hold the handler of the object into the code (for example if it never changes), it is possible to ignore the handler and define the object using a command syntax without parentheses:
GUI.Textline 10, 10, 100, 20, "Hello World!"

GUI Objects

gui.TextLine
Txt1 = GUI.Textline(x, y, width, height, "text" [,font] [,color_text] [,color_back] [,color_frame] [,alignment] [,margin] )
Font is the number of the font.

gui.Button
But1 = GUI.Button(x, y, width, height, "text" [,font] [,radius] [,toggle] [,group] [,color_text] [,color_pressed] [,color_released] [,color_frame] )
Font is the number of the font.
Radius is the radius of the rounded part of the button (0 by default is not rounded).
Toggle is 0 for momentary (default) or 1 for toggle.
Toggle can also be expressed directly using the keywords MOMENTARY or TOGGLE.
Group is a number that permits to associate interactive buttons together; this permits to deactivate a toggle button when selecting another in the group (like a group of radio buttons).

gui.Image
       Img1 = GUI.Image(x, y, width, height, fname$ [,background] [,background_on] [,toggle] [,group] )
The width and the height are just used to define the touch area, because the size of the image will be defined by the image file content.
The file can be BMP or JPG format.
The BMP can be also with 32bits permitting to define a color background that can be eventually changed with the command gui.setcolor.
Toggle is 0 for momentary (default) or 1 for toggle.
Toggle can also be expressed directly using the keywords MOMENTARY or TOGGLE.
Background defines the normal background color of the image and background_on defines the background color when the image is set to 1.
Defining 2 different colors, it is possible to use the image as a kind of “buttonImage” where the background color changes as a function of the button state.
Optionally the background color can be controlled from the code using the function Gui.SetColor.
NEW: if the background is -1, the background around the image will be transparent

gui.ButtonImage
A combination of a button with 2 images
       Img2 = GUI.ButtonImage(x, y, width, height, image1$, image2$ [,toggle], [group] , [background] )

The width and the height are just used to define the touch area, because the size of the image will be defined by the image file content.
The files can be BMP or JPG format.
The BMP can also be 32bits permitting to define a color background with the command gui.setcolor.
Toggle is 0 for temporary (default) or 1 for toggle.
Toggle can also be expressed directly using the keywords MOMENTARY or TOGGLE.
Group is a number that permits to associate interactive buttons together; this permits to deactivate a toggle button when selecting another in the group (like a group of radio buttons).
Background is the background color (for transparent images)
NEW: if the background is -1, the background around the image will be transparent

gui.CheckBox
       Chk1 = GUI.CheckBox(x, y, width, height, value [, style] [,group] [,color_set] [,color_back] [,color_frame] )
Font is the size of the font.
Value is the initial value of the checkbox (0 or 1.)
Style is : 0 for squared checkbox, 1 for crossed checkbox, 2 for circular checkbox (radio button).
Style can also be expressed directly using the keywords SQUARED , CROSSED or RADIO.
By default the style is SQUARED.
Group is a number that permits to associate interactive checkboxes together; this permits to deactivate a checkbox when selecting another in the group (like a group of radio buttons).

gui.Slider
       Sld1 = GUI.Slider(x, y, width, height, value [,orientation] [,color_cursor] [,color_back] )
The slider has by default a range from 0 to 100.
Value permits to define the default value.
Orientation can be 0 (default) for horizontal and 1 for vertical.
Orientation can also be expressed directly using the keywords HORIZONTAL or VERTICAL.

gui.ProgressBar
       Prg1 = GUI.ProgressBar(x, y, width, height, value [,orientation]    [,color_set] [,color_back] [,color_frame] )

The progressBar has by default a range from 0 to 100.
Value permits to define the default value.
Orientation can be 0 (default) for horizontal and 1 for vertical.
Orientation can also be expressed directly using the keywords HORIZONTAL or VERTICAL.

gui.Ramp
       Rmp1 = GUI.Ramp(x, y, width, height, value)
The ramp has by default a range from 0 to 100.

gui.Gauge
       Gau1 = GUI.Gauge(x, y, width, height, value [,color_needle] [,color_back] [,color_frame] [,color_ticks] )
The gauge has by default a range from 0 to 100.

gui.Box
       Box1 = GUI.Box(x, y, width, height, color1 [,frame_color [,color2]])
The box has by default a unique color with a white frame around.
The optional parameter ‘frame_color’ defines the color of the frame.
The optional parameter ‘color2’ allows the color of the box to be swapped between the 2 colors using the command gui.setvalue (example for a squared led).
By default color2 is black

gui.Circle
       Cir1 = GUI.Circle(x, y, radius, color1 [,frame_color [,color2]])
The circle has by default a unique color with a white frame around.
The optional parameter ‘frame_color” defines the color of the frame.
The optional parameter ‘color2’ allows the color of the circle to be swapped between the 2 colors using the command gui.setvalue (example for a circular led).
By default color2 is black.

gui.Rect
       Rect1 = GUI.Rect(x, y, width, height, color,[,color2])
The optional parameter ‘color2’ allows the color of the circle to be swapped between the 2 colors using the command gui.setvalue (example for a squared led).
By default color2 is black.
This draws a simple rectangle.

gui.Line
       Line1 = GUI.Line (x1, y1 x2, y2, color)
This draws a simple line.

Creates a text area on a graphical user interface within the
GUI.TEXTAREA(x, y, width,    TFTdisplay. This function facilitates the display of text,
height, "text", [,font]    automatically formatting it into multiple lines. The string can
[,alignment] [,color_text]    be split either by the newline character `chr$(10)` or
automatically wrapped by word.
[,color_back] [,color_frame]
[,margin] )    Parameters
- x: The x-coordinate position of the text area on the
TFT display.
- y: The y-coordinate position of the text area on the
TFT display.
- width: The width of the text area in pixels.
- height: The height of the text area in pixels.
- "text": The text string to be displayed within the text
area.
- font (Optional): An optional parameter specifying the
font to be used for the text. Default font may be used
if not specified.
- alignment (Optional): An optional parameter
specifying the alignment of the text within the text
area.
- color_text (Optional): An optional parameter
specifying the color of the text. Default color may be
used if not specified.
- color_back (Optional): An optional parameter
specifying the background color of the text area.
Default color may be used if not specified.
- color_frame (Optional): An optional parameter
specifying the color of the text area's frame. Default

color may be used if not specified.
- margin (Optional): An optional parameter specifying
the margin around the text within the text area.

Return Value
- A variable representing the created text area. This
variable can be used to manipulate the text area in
subsequent commands.

Parameters
GUI.GETTEXT obj, var$    - obj: The object from which to retrieve the text.
- var$: The variable to store the retrieved text.

Parameters
GUI.VISIBLE obj, visible    - obj: The object from which to retrieve the text.
- visible: 0=hidden, 1=visible.

GUI Functions

gui.GetValue
        Value = GUI.GetValue(obj)

Returns the current value from any object.
Works for button, Imagebutton, checkbox, slider, ….

gui.Target
        Id = GUI.Target
Returns the ID of the object that generated the event.
Useful for having a common event handler routine for several objects.

GUI Commands

gui.INIT
        Gui.Init nb_elements [, back_color]
Initialise the graphical GUI interface.
Nb_elements define how many graphical elements can be defined.
This is just for memory reasons, if more objects are defined, they will be ignored.
Back_color defines the background color (by default is black).

gui.REDRAW
        Gui.Redraw
Redraw all the content of the GUI.
All the objects will be redrawn, even those that have not changed since the last refresh.

gui.REFRESH
        Gui.Refresh [touch]
Refresh the content of the GUI.
If ‘touch’ is 1, the touchscreen will also be refreshed. This is useful if the module doesn’t have a touchscreen (like the m5stack).

gui.AUTOREFRESH
        Gui.AutoRefresh interval [, touch]
Refresh the content of the GUI at regular intervals.
‘Interval’ defines the time interval in milliseconds.
If ‘touch’ is 1, the touchscreen will also be refreshed. This is useful if the module doesn’t have a touchscreen (like the m5stack).

gui.SETVALUE
        Gui.SetValue object, value [, no_event]
Set the value for any valid object.
If no_event is 1, the event associated with the object will not be raised

gui.SETTEXT
        Gui.SetText object, text$
Set the text for textline and for buttons.

gui.SETIMAGE
        Gui.SetImage object, image1$ [,image2$]
Defines the image(s) for the IMAGE object and the ImageButton Object.

gui.SETCOLOR
        Gui.SetColor object, col1 [,col2 [,col3 [,col4]]]
Set the colors for all the objects.
This command is valid for all the objects, but the syntax is different for each object.
The detail is :

   Object    Format
  TextLine    Gui.SetColor object, color_text [,color_back [,color_frame]]
   Button    Gui.SetColor object, color_text [,color_pressed [,color_released
[,color_frame]]]
 Checkbox    Gui.SetColor object, color_set [, color_back [, color_frame]]
ProgressBar     Gui.SetColor object, color_set [, color_back [, color_frame]]
   Slider    Gui.SetColor object, color_cursor [, color_back [, color_frame [,
color_ticks]]]
  Gauge    Gui.SetColor object, color_needle [, color_back [, color_frame [,
color_ticks]]]
    Box    Gui.SetColor object, color_set [, color_back [, color_frame [,
color_released]]]
   Circle    Gui.SetColor object, color_set [, color_back [, color_frame [,
color_released]]]

 Rectangle    Gui.SetColor object, color
    Line    Gui.SetColor object, color
   Image    Gui.SetColor object, color_back    ( this works only with bmp with
transparency)
ButtonImage     Gui.SetColor object, color_back1, color_back2

gui.SETRANGE
          Gui.SetRange object, value_mini, value_maxi
Define the range for the slider, the progressbar, the ramp and the gauge.

gui.SETEVENT
          Gui.SetEvent object, event_type [, label]
Define an event for any object.

Event    Value    Meaning
NONE    0    Disable the event
TOUCH    1    Triggered when touching on the object
LEAVE    2    Triggered when leaving the touch from the object
CHANGE    3    Triggered when the value of the object changes

Label is the place where it will jump; it is not required if the event is NONE.
The events can be defined for button, checkbox, slider, image and imagebutton.

          ID = Gui.Target
Returns the ID of the object that generated the event.
Useful for having a common event handler routine for several objects

gui.SETSTYLE
Set the style for all the objects.
This command is valid for all the objects, but the syntax is different for each object.
The detail is :

 Object    Format
 Slider     Gui.SetStyle object, size_cursor [, number_of_ticks [, tick_length]]
 Gauge    Gui.SetStyle object, needle_length [, needle_width    [, number_of_ticks
            [, tick_length]]]
TextLine    Gui.SetStyle object, alignment [, text_margin]

alignment can be :

Keyword    Value    Alignement

ALIGN_TOP_LEFT    0    Top left
ALIGN_TOP_MID    1    Middle of top

ALIGN_TOP_RIGHT    2    Top right
ALIGN_MID_LEFT    3    Middle of left side
ALIGN_MID_MID    4    Center

ALIGN_MID_RIGHT    5    Middle of the right side
ALIGN_BOT_LEFT    6    Bottom left

ALIGN_BOT_MID    7    Middle of bottom
ALIGN_BOT_RIGHT    8    Bottom right

Text_margin defines the margin in pixels.
