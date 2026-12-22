<!-- Annex32 manuale 2.99.29, sezione "LVGL - Light and Versatile Graphics Library" (testo verbatim, immagini omesse) -->

LVGL - Light and Versatile Graphics Library

LVGL (Light and Versatile Graphics Library) is a powerful tool for creating embedded graphical user interfaces (GUIs), and it's an integral part of the Annex development environment. It allows developers to
design visually appealing and interactive user interfaces with a minimal memory footprint, making it well-suited for resource-constrained ESP32 projects.

Core Concepts in Annex32 LVGL

Base Object

The foundation of every UI element in LVGL is the base object. Think of it as a basic rectangular building block upon which all other widgets are constructed. It manages fundamental aspects like position,
size, and parent-child relations

Parts

Widgets are often composed of multiple parts that make up their appearance and functionality. For example, a slider might have a background, an indicator, and a knob. These parts allow for fine-grained
customization of each widget

States

Widgets can exist in different states, such as "default," "pressed," "focussed," or "disabled." The state of a widget can influence its appearance and how it responds to user interactions.

Flags

Flags are used to enable or disable specific features or behaviours of an object. For instance, a flag can make an object clickable, scrollable, or hidden.

Object Relationships, Attributes, Styles, and Events Object

Hierarchy

LVGL objects within Annex are structured in a parent-child hierarchy. This hierarchy provides a way to group related UI elements and manage their layout and visibility.

Attributes and Properties

Objects have various attributes and properties that define their characteristics, such as their position, size, visibility, and opacity.

Styles

Styles define the visual appearance of objects, including colors, fonts, borders, and padding. Applying styles helps maintain a consistent look and feel across the user interface.

Events in LVGL (Annex)

LVGL is event-driven, meaning objects can respond to various events such as clicks, touches, value changes, and more. Event handlers can be attached to objects to define what happens when a particular
event occurs.

By grasping these core concepts, developers working with Annex can effectively leverage LVGL to create engaging and functional user interfaces for their ESP32-based applications.

Colors in LVGL (Annex)

LVGL provides flexible ways to manage colors. Colors are typically defined using a structure that represents Red, Green, and Blue components. Within Annex, you can set colors for various aspects of a
widget:

         - Background Color: The color of the main background of the widget.

         - Text Color: The color of the text displayed on the widget.

         - Border Color: The color of the widget's border.

- Image Color: Colors can be applied to images, allowing effects like tinting.

LVGL supports various color formats, and Annex likely leverages these to allow easy color definition using hexadecimal color codes (e.g., &hRRGGBB) or predefined color constants.

In this implementation, the colors will be always specified as 24 bits RGB, even if the final display (the TFT) only supports 16 bits colors.

As an example, the number &hFF0000 represents the RED color, &h00FF00 the GREEN color and &h0000FF the BLUE color.

Opacity in LVGL (Annex)

Opacity determines the level of transparency of an object, ranging from fully transparent to fully opaque. In LVGL, opacity is typically controlled using an 8-bit value, where:

       - 0 means fully transparent (invisible).

       - 255 means fully opaque (completely visible).

Opacity can be applied to the following elements:

       - Background: Controls the transparency of the widget's background.

       - Text: Adjusts the transparency of the text displayed on the widget.

       - Images: Controls the transparency of images.

       - Borders: Adjusts the transparency of the border.

Opacity settings are often combined with colors to create various visual effects, such as semi-transparent backgrounds, faded text, or subtle image overlays.

Usage in Annex

Within Annex, you would typically use specific commands or functions to set colors and opacity for LVGL objects. For example:

' Set background color to red with 50% opacity
LVGL.SET_BG_COLOR obj, &hff0000
LVGL.SET_BG_OPA obj, 128 ' 128 = 50% of 255

The specifics will depend on the actual API provided by Annex for interacting with LVGL. Colors and opacity are essential tools for creating visually appealing and informative user interfaces within the Annex
environment.

Widgets in LVGL (and Annex): The Building Blocks of User Interfaces

In LVGL, widgets are pre-built UI components that provide ready-to-use functionality and visual elements for creating user interfaces. They encapsulate both the appearance and behavior of common UI
elements, simplifying the development process. Widgets are built upon the core concepts of LVGL, such as objects, styles, events, and flags, allowing for customization and interaction.

Annex provides a specific set of LVGL widgets tailored for ESP32 projects. Let's explore these widgets, grouped by their general function:

Basic Display Elements:

- Base (the base object): This is the fundamental building block; a simple rectangle that serves as the foundation for all other widgets. It manages basic properties like position, size, and style. In Annex, it's
  likely used as a container or as a basis for custom widgets.

- Label: Used to display text. Labels can be customized with different fonts, colors, and alignments. Annex includes the option relevant for controlling how labels handle long texts.

 - Image: Used to display images. This allows you to incorporate graphical elements into your UI. Annex likely supports various image formats like BMP, JPG and PNG.

Buttons and Input:

- Button: A standard clickable button used to trigger actions. In Annex, you can customize the appearance and behavior of buttons using styles and event handlers.

- ImageButton: A button that uses one or two images as its visual representation. The documentation's LV_IMAGEBUTTON_STATE_* enums are specific to these buttons, allowing you to define different
  images for different button states (released, pressed, disabled, etc.).

- ImageToggle: A button toggle (2 alternating states) that uses one or two images as its visual representation. The documentation's LV_IMAGEBUTTON_STATE_* enums are specific to these buttons,
  allowing you to define different images for different button states (released, pressed, disabled, etc.).

- Switch: A toggle switch used to turn something on or off. Annex likely uses styles to customize its appearance.

- Slider: Allows the user to select a value along a continuous range. Annex uses styles to modify indicator and background

- Keyboard: Provides a virtual keyboard for text input, particularly useful on touchscreens. The LV_KEYBOARD_MODE_* enums in the documentation define the different keyboard layouts (text, number,
  special characters) available in Annex.

- Text Area: A multi-line text input field where users can enter and edit text. Often used in conjunction with the Keyboard widget.

Selectors and Indicators:

- Roller: A spinning wheel selector, allowing users to choose from a list of options. - List: Displays a scrollable list of items, allowing users to select an option from the list.

- Dropdown : A compact widget that displays a single selected value and expands to show a list of options when activated.

- Spinbox: A numeric input widget that lets users increment or decrement values within a defined range. The displayed format specifies the number of digits and optional decimal places. Internally all
  values are stored as integers, and optional navigation buttons can be attached for digit stepping.

- Tabview: Creates a tabbed interface, allowing users to switch between different panels of content.

- Window: A container object composed of a header (which can display a title and buttons) and a body (the main content area). Useful for creating framed sections of UI, dialogs, or full application
  windows. Internal parts can be accessed (header and body) for customization.

Checkboxes and Radio Buttons:

- Checkbox: A standard checkbox for toggling a boolean value.

- Radio (a customized checkbox): A checkbox that is usually grouped into multiple others, where only one of them is selected

Indicators and Visualizations:

- LED: Simulates a light-emitting diode, typically used to indicate status.

- Bar: Visually represents a value within a range, often used for progress indicators or level meters.

- Arc: Displays values on an arc.

- Canvas: A blank rectangular area that is manipulated by LVGL draw APIs.

- Scale: Used to draw a scale or a ruler with tick marks and labels.

Data Display:

- Line: Draws a line used to create the needle for a Scale widget.

- Message Box (MsgBox): Creates a pop-up window to display a message with buttons for user interaction.

- GIF: Used to display GIF animated images.

Groups:

Association of objects around a common objective (i.e. receive events from a keyboard)

By combining these widgets and leveraging LVGL's customization options, Annex allows developers to create a wide range of user interfaces for ESP32 projects, from simple status displays to complex
interactive applications.

Getting Started with Annex
Initializing LVGL and Understanding Memory Allocation

When starting an Annex project with LVGL for graphical user interfaces, understanding memory allocation is paramount. LVGL requires memory for the screen buffer and for storing the objects (widgets)
themselves.

LVGL.INIT: Configuring Memory and Display

The LVGL.INIT command in Annex sets up LVGL and allocates memory. The syntax is:

              LVGL.INIT col_fg, col_bg [, buff_size]

Arguments:

      - col_fg: The foreground color.
      - col_bg: The background color.
      - buff_size (Optional): Size of the screen buffer in bytes.

Memory Allocation Breakdown:

Screen Buffer, if not explicitly specified will be :

          - With PSRAM: If PSRAM is available, the screen buffer is allocated in PSRAM and sized at SCREEN_WIDTH * SCREEN_HEIGHT * 2 bytes.

          - Without PSRAM: If PSRAM is not available, the screen buffer is allocated in internal RAM, and sized at SCREEN_WIDTH * SCREEN_HEIGHT *2 / 10 bytes.

Object RAM: This memory is used to store the widgets (buttons, labels, etc.) and their associated data.

          - ESP32 and ESP32-S3: 1MB of RAM is allocated for objects. (TBC)

          - ESP32-S2: 256KB of RAM is allocated for objects.

          - If PSRAM is NOT Available: In all cases, if PSRAM is not available, the object RAM is allocated, and in this case, the RAM allocated will be 16K for all the devices.

Important Notes on Memory Management.

          - PSRAM Impact: The presence of PSRAM significantly impacts the available memory for the screen buffer, enabling larger and more complex displays.

          - Object RAM Limits: The amount of object RAM dictates the complexity of your UI. Exceeding the available object RAM can lead to crashes or unexpected behavior. The Documentation states
            what you can configure using the object RAM

Understanding col_fg and col_bg in LVGL.INIT

In the Annex environment, the LVGL.INIT command initializes the LVGL library and sets up the memory buffers. Among its arguments, col_fg and col_bg play a fundamental role in defining the initial color
scheme of the display.

Purpose of col_fg and col_bg:

          - col_fg (Foreground Color): This parameter specifies the primary color that will be used for elements like text, borders, and other prominent visual features in your UI. It essentially sets the "accent"
            color.

          - col_bg (Background Color): This parameter defines the base color for the background of your display and most widgets.

Why are they important?

These two color settings establish the initial visual foundation for your entire application. They determine the overall tone and contrast of the UI. Choosing appropriate col_fg and col_bg values is crucial for:

          - Readability: Ensuring suﬃcient contrast between text and background for easy reading.

          - Visual Appeal: Creating an aesthetically pleasing color scheme.

          - Branding: Aligning the UI colors with your brand identity.

Color Representation.

The specific format for specifying col_fg and col_bg will depend on the Annex implementation and the capabilities of the underlying LVGL library. Common methods include:

          - Hexadecimal Color Codes: Using a representation of the color in hexadecimal format (e.g., &hFF0000 for red).

          - Predefined Color Constants:

List of predefined colors with the corresponding RGB888 values (in hexadecimal format)

Color Name    RGB88 Value

BLACK    0x000000
NAVY    0x000080
DARKGREEN    0x006400
DARKCYAN    0x008B8B
MAROON    0x800000
PURPLE    0x800080
OLIVE    0x808000
LIGHTGREY    0xD3D3D3
DARKGREY    0xA9A9A9
BLUE    0x0000FF
GREEN    0x008000
CYAN    0x00FFFF
RED    0xFF0000
MAGENTA    0xFF00FF
YELLOW    0xFFFF00
WHITE    0xFFFFFF

ORANGE    0xFFA500
GREENYELLOW    0xADFF2F
PINK    0xFFC0CB
BROWN    0xA52A2A
GOLD    0xFFD700
SILVER    0xC0C0C0
SKYBLUE    0x87CEEB
VIOLET    0x8A2BE2

Example:

Here's an example of using LVGL.INIT with col_fg and col_bg in Annex:

' Initialize LVGL with a red foreground and a black background
LVGL.INIT RED, BLACK

LVGL.INIT &h0000FF, &hFFFFFF ' Using hexadecimal color codes

LVGL.SET_THEME : Setting the default Theme

This command sets the theme for LVGL. The theme defines the overall look and feel of the user interface, including colors, fonts, and other visual attributes. The syntax is:

            LVGL.SET_THEME col_primary, col_secondary, fontnum, dark [, theme_type]

Arguments:

   -    col_primary: Primary color used for prominent UI elements like buttons and active states.
   -    col_secondary: Secondary color used for less prominent UI elements and inactive states.
   -    fontnum: Font number to be used for text elements.
   -    dark: Dark mode flag (1 for dark mode, 0 for light mode).
   -    theme_type (Optional) : theme type:
              - 1: Simple theme.
              - 2: Mono theme.
              - 0: Default theme (default).

         - Primary Color (col_primary): This color is used for the main interactive elements such as buttons in their active or pressed state. It should contrast well with the background color to ensure
         visibility and usability.

         - Secondary Color (col_secondary): This color is used for secondary elements and inactive states. It complements the primary color and helps to create a harmonious color scheme.

         - Font Number (fontnum): Specifies the font to be used for text elements within the UI. Different fonts can be loaded and used to customize the appearance of text.

         - Dark Mode (dark): Enables or disables dark mode, which uses a darker color palette that is easier on the eyes in low-light environments.

         - Theme Type (theme_type): Allows you to choose between different predefined themes or create a custom theme. The simple and mono themes provide quick ways to apply a consistent look,
         while the default theme allows for full customization.

Examples:

          1. Set a custom theme with a blue primary color, green secondary color, font number 1, and dark mode enabled

LVGL.SET_THEME &h0000FF, &h00FF00, 1, 1

         2. Set a simple theme with a red primary color, black secondary color, font number 2, and light mode enabled

LVGL.SET_THEME &hFF0000, &h000000, 2, 0, 1

         3. Set a mono theme with a white primary color, gray secondary color, font number 3, and dark mode enabled

LVGL.SET_THEME &hFFFFFF, &h808080, 3, 1, 2

By setting the theme, you can quickly apply a consistent look and feel across your entire application, ensuring that all UI elements are visually cohesive and aesthetically pleasing.

Understanding lv_style_selector_t
lv_style_selector_t is a key feature in LVGL that enables the combination of two values to target a specific part of an object in a particular state. This allows developers to apply styles dynamically and
precisely to objects.
Components of lv_style_selector_t
   - Part (lv_part_t): Specifies which part of the object to target.
     Common parts include LV_PART_MAIN, LV_PART_SCROLLBAR, etc.
   - State (lv_state_t): Defines the state of the object, such as LV_STATE_PRESSED, LV_STATE_HOVERED, etc.

It is possible, for example, to change the color of a part of an object in a particular state.

The example below shows how change the color of a button when pressed:

' Defines the constants (taken from the tables below)

LV_PART_MAIN = 0x0
LV_STATE_PRESSED = 0x0020

' Create a button
But = LVGL.BUTTON "Button"
' Set the background color for the button when pressed
LVGL.SET_BG_COLOR But, RED, LV_PART_MAIN or LV_STATE_PRESSED

This argument is often optional and, in this case, it defaults to 0 = LV_PART_MAIN or LV_STATE_DEFAULT    that means the main part of the object in its default state.

Functions and Commands in LVGL Implementation
The current implementation provides a comprehensive set of functions designed to facilitate various operations within the library. These functions are versatile and can be utilized in two distinct ways:
           1. As Functions: When used in this manner, they return a value as specified in the documentation. This return value can be meaningful and is often used for further processing or decision-
              making within your application.
              For instance, in the case of objects such as labels, buttons, etc., the returned value typically represents a reference or ID for the created object. This ID is essential for interacting with the
              object later in your code. By using this reference, you can
           - Modify Properties: Change attributes such as colors, sizes, fonts, or alignment dynamically.
           - Update Content: Adjust the text of a label, the image of an icon, or the state of a button.
           - Add Events: Attach event handlers to respond to user interactions like clicks, drags, or gestures.
           - Perform Advanced Operations: Use the ID to group objects, animate them, or manage their visibility.
           2. As Commands: Alternatively, these functions can be invoked solely to perform an action without considering their return value. This approach is particularly useful when the result is either
              meaningless or not required for the specific use case.

The example below shows this :

' Creates a label and get its ID into the variable Lab1
Lab = LVGL.LABEL "Label" ' used as Function
' Change the text of the label
LVGL.SET_TEXT Lab, "Change Text"
' Creates a label with no use of its ID
LVGL.LABEL "Label2" ' Used as Command

LVGL Functions

LVGL.INIT col_fg, col_bg [, buff_size [, buff_count = 1]

Description: Initializes LVGL with specified colors and optional buffer size and buffer count.

Arguments:

   - col_fg: Foreground color.
   - col_bg: Background color.
   - buff_size: Optional buffer size. Default is:
       - If PSRAM is available:
           ■ Screen_width * screen_height * 2
       - If PSRAM is NOT available:
           ■ Screen_width * screen_height * 2 / 10
   - buff_count = 1: Optional buffer count. Default is 1.

Return: None

LVGL Commands: lv_init(), lv_display_create(), lv_display_set_flush_cb(), lv_display_set_buffers()

LVGL.SET_THEME col_primary, col_secondary, fontnum, dark [, theme_type = 0]

Description: Sets the theme for LVGL.

Arguments:

   -   col_primary: Primary color.
   -   col_secondary: Secondary color.
   -   fontnum: Font number.
   -   dark: Dark mode flag.
   -   theme_type = 0: Optional theme type (1 for simple, 2 for mono, 0 for default). Default is 0.

Return: None

LVGL Commands: lv_theme_simple_init(), lv_theme_mono_init(), lv_theme_default_init()

LVGL.REFRESH

Description: Refreshes the LVGL display. Must be called regularly in a loop or with a timer for the update of the screen.

Arguments: None

Return: None

LVGL Command: lv_timer_handler()

LVGL.START [memory = 8192] [, priority = 0] [, core = 0]

Description: Starts the LVGL task with customizable memory allocation, priority, and core assignment.

Arguments:

   - memory = 8192: Memory size for the task. Default is 8192.
   - priority = 0: Optional task priority. Default is 0 (lowest priority).
   - core = 0: Optional core to run the task on. Default is 0.

Return: None

RTOS Command: xTaskCreatePinnedToCore()

Notes: This command utilizes a FreeRTOS function to create a separate task for LVGL operations. The created task runs the LVGL.REFRESH function, which internally calls lv_timer_handler(). This
approach offers an alternative to manually calling LVGL.REFRESH at regular intervals. This command is available only on modules with dual core and should be used only if a PSRAM chip is present.

LVGL.STOP

Description: Stops the LVGL task.

Arguments: None

Return: None

LVGL Command: Sets lvgl_task_run to false and waits for the task to stop.

LVGL.RESET

Description: Resets the LVGL environment by stopping the task and deinitializing LVGL.

Arguments: None

Return: None

LVGL Commands: lv_deinit()

LVGL.DEBUG performance [,memory]

Description: Shows or hides the performance label, and optionally the memory label, based on the provided values.

Arguments:

   - performance: if 0, the performance label is hidden, otherwise it is shown.
   - memory (optional) : if 0, the memory label is hidden, otherwise it is shown.

Return: None

LVGL Command: N/A

LVGL.CLEAN [obj]

Description: Cleans the content of the active screen or the content of the optional object.

Arguments:

   - obj: Optional object to be cleaned; If not specified, the active screen will be cleaned..

Return: None

LVGL Command: lv_obj_clean()

LVGL.DELETE obj

Description: Deletes a specified LVGL object.

Arguments:

   - obj: Object to delete.

Return: None

LVGL Command: lv_obj_delete()

LVGL.SCREEN

Description: Returns the active screen object. The active screen represents the device where the image is shown (the display). By default it is the “father” of all the objects.

Arguments: None

Return: Active screen object.

LVGL Command: lv_screen_active()

Link to LVGL Official DOC

LVGL.CURSOR

Description: Returns the screen cursor object. Can be used to hide / show or modify the default cursor pointer.

Arguments: None

Return: Screen cursor object.

LVGL Command: N/A

LVGL.DEF_FATHER obj

Description: Sets the default parent object. If 0 is provided, the default parent will be the active screen object (LVGL.SCREEN). Each object created after this command will be a child of it.

Arguments:

   - obj: Object to set as the default parent.

Return: None

LVGL Command: Sets lv_father to the specified object.

LVGL.ARC [(] [x [, y [, w [, h]]]] [)]

Description: Creates an arc object with optional dimensions.

Arguments:

   -   [x]: Optional X position.
   -   [y]: Optional Y position.
   -   [w]: Optional width.
   -   [h]: Optional height.

Return: Created arc object.

LVGL Command: lv_arc_create()

Link to LVGL Official DOC

LVGL.ARC_ROTATE_OBJ_TO_ANGLE arc_obj, obj_to_rotate, radius_offset
Description: Rotates an object to the current value of an ARC object.

Arguments:

   - arc_obj: Arc object.
   - obj_to_rotate: Object to rotate.

   - radius_offset: Offset on the radius to be applied at the rotated object.

Return: None

LVGL Command: lv_arc_rotate_obj_to_angle()

Notes: This command enables drawing a text along the cursor of an ARC object.

LVGL.BASE [(] [x [, y [, w [, h]]]] [)]

Description: Creates a base object with optional dimensions. The “base” object can be used as a container for other objects acting like a “father” object.

Arguments:

   -   [x]: Optional X position.
   -   [y]: Optional Y position.
   -   [w]: Optional width.
   -   [h]: Optional height.

Return: Created base object.

LVGL Command: lv_obj_create()

Link to LVGL Official DOC

LVGL.BAR [(] [x [, y [, w [, h]]]] [)]

Description: Creates a bar object with optional dimensions.

Arguments:

   -   [x]: Optional X position.
   -   [y]: Optional Y position.
   -   [w]: Optional width.
   -   [h]: Optional height.

Return: Created bar object.

LVGL Command: lv_bar_create()

Link to LVGL Official DOC

LVGL.BUTTON [(] text$ [, x [, y [, w [, h]]]] [)]

Description: Creates a button with text.

Arguments:

   -   text$: Button text.
   -   [x]: Optional X position.
   -   [y]: Optional Y position.
   -   [w]: Optional width.
   -   [h]: Optional height.

Return: Created button object.

LVGL Commands: lv_button_create(), lv_label_create(), lv_label_set_text()

Link to LVGL Official DOC

LVGL.BUTTONMATRIX [(] but_map$ [, x [, y [, w [, h]]]] [)]
Description: Creates a button matrix with a specified map and optional dimensions.

Arguments:

   -   but_map$: String defining the button names.
   -   [x]: Optional X position.
   -   [y]: Optional Y position.
   -   [w]: Optional width.
   -   [h]: Optional height.

Return: Created button matrix object.

LVGL Commands: lv_buttonmatrix_create(), lv_buttonmatrix_set_map()

Button Map Composition
The but_map$ string defines the layout and labels of the buttons in the matrix. Here’s how to structure it:
           1. Button Separation: Button labels are separated by commas (,). Each comma indicates a new button within the same row.
           2. Line Breaks: To create multiple rows, use the newline character (\n). This places buttons on separate lines within the matrix.
Example
Bm1 = LVGL.BUTTONMATRIX("UP,DOWN,\n,LEFT,RIGHT")

Link to LVGL Official DOC

LVGL.CANVAS [(] [x [, y [, w [, h [, col_bg]]]]] [)]

Description: Creates a canvas object with a given dimensions. The canvas object acts as a container for sprites drawn in the TFT library.

Arguments:

   -   [x]: Optional X position.
   -   [y]: Optional Y position.
   -   [w]: Optional width. Default is 50 px.
   -   [h]: Optional height. Default is 50 px.
   -   [bg_col]: Optional background color . Default is black.

Return: Created canvas object.

LVGL Command: lv_canvas_create(),lv_canvas_set_buffer(),lv_canvas_fill_bg()

Notes: The CANVAS requires at least 2 × image width × image height bytes of RAM, so it should be used only with small images and modules with PSRAM.

Link to LVGL Official DOC

LVGL.CHART [(] type, color_series1, [, color_series2 [, x [, y [, w [, h]]]] [)]

Description: Creates a chart object, which can display one or 2 data series in different chart types (line, bar, point, etc.).

Arguments:

   -   type: type of chart (0=none, 1 = line, 2 = bar, 3 = points)
   -   color_series1: Color of the first data series.
   -   color_series2: Optional color of the second data series.
   -   [x]: Optional X position.
   -   [y]: Optional Y position.
   -   [w]: Optional width.
   -   [h]: Optional height.

Return: Created chart object.

LVGL Commands: lv_chart_create(), lv_chart_set_type(), lv_chart_add_series()

Notes:

   -   By default, the chart will fill the size of its parent container if width and height are not specified.
   -   The Y-axis range can be set using LVGL.SET_RANGE
   -   The number of horizontal points (samples per series) can be set with LVGL.CHART_SET_POINT_COUNT
   -   The grid display (horizontal/vertical lines) can be controlled with LVGL.CHART_SET_GRID
   -   Data points in each series can be added or updated using LVGL.CHART_SET_NEXT_VALUE

Link to LVGL Official DOC

LVGL.CHART_SET_POINT_COUNT obj, count, [, update_mode]

Description: Sets the number of horizontal points (samples) stored per data series in a chart.
Optionally, defines how the chart updates when new values are added.

Arguments:

   - obj: chart object
   - count: Number of data points (horizontal samples) .
   - update_mode (optional): Defines how the chart behaves when new data points are inserted:
      - 0 = shift (default) → older points are shifted left, and the new value is appended as the latest point.
      - 1 = circular → points are updated in a circular buffer style (values overwritten in a loop).

Return: None.

LVGL Commands: lv_chart_set_point_count(), lv_chart_set_update_mode()

Notes:

   -   By default, update mode is shift (scrolling effect).
   -   Changing point count clears existing data in the series.
   -   Use together with LVGL.SET_RANGE to control the Y-axis range of values.
   -   New values are fed into the chart using LVGL.CHART_SET_NEXT_VALUE.

LVGL.CHART_SET_GRID obj, horizontal, vertical [, grid_color]

Description: Configures the grid lines of a chart by setting how many horizontal and vertical division lines are drawn. Optionally, the grid color can be customized.

Arguments:

   -   obj: chart object
   -   horizontal: Number of horizontal division lines.
   -   vertical: Number of vertical division lines.
   -   grid_color (optional): Color of the grid lines. If not specified, the chart will use the default theme/style color.

Return: None.

LVGL Commands: lv_chart_set_div_line_count(), lv_obj_set_style_line_color()

Notes:

   - Setting horizontal = 0 or vertical = 0 disables that grid direction.
   - The grid improves readability of values but is optional.
   - Works together with:
           - LVGL.SET_RANGE (defines Y-axis range).
           - LVGL.CHART_SET_POINT_COUNT (defines data resolution along X-axis).
   - Grid color can be overridden later by using LVGL.SET_LINE_COLOR

LVGL.CHART_SET_NEXT_VALUE obj, [, val1] [, val2]

Description: Adds the next value(s) to one or 2 data series in a chart. When a new value is inserted, the chart updates automatically based on its update mode (shift or circular).

Arguments:

   - obj: chart object
   - val1 (optional): Value to append to the first series.
   - val2 (optional): Value to append to the second series (if defined).

Return: None.

LVGL Commands: lv_chart_get_series_next(), lv_chart_set_next_value()

Notes:

   -   Works with one or more data series defined when the chart was created.
   -   The update mode (set with LVGL.CHART_SET_POINT_COUNT) determines how new values are handled:
   -   Shift mode: older values move left; the new value is added at the right end.
   -   Circular mode: values overwrite existing slots in a loop.
   -   The Y-axis scaling is managed separately using LVGL.SET_RANGE.
   -   Calling without val1 or val2 has no effect.

LVGL.CHECKBOX [(] text$ [, x [, y [, w [, h]]]] [)]

Description: Creates a checkbox with text.

Arguments:

   - text$: Checkbox text.
   - [x]: Optional X position.

   - [y]: Optional Y position.
   - [w]: Optional width.
   - [h]: Optional height.

Return: Created checkbox object.

LVGL Commands: lv_checkbox_create(), lv_checkbox_set_text()

Link to LVGL Official DOC

LVGL.RADIO [(] text$ [, x [, y [, w [, h]]]] [)]

Description: Creates a radio button with text.

Arguments:

   -   text$: Radio button text.
   -   [x]: Optional X position.
   -   [y]: Optional Y position.
   -   [w]: Optional width.
   -   [h]: Optional height.

Return: Created radio button object.

LVGL Commands: lv_checkbox_create(), lv_checkbox_set_text(), lv_obj_set_style_radius(), lv_obj_set_style_bg_image_src()

Link to LVGL Official DOC

LVGL.DROPDOWN [(] options$ [, x [, y [, w [, h]]]] [)]

Description: Creates a dropdown with options.

Arguments:

   -   options$: Dropdown options — a string containing a list of options separated by “\n”, e.g., “First\nSecond\nLong\nShort”.
   -   [x]: Optional X position.
   -   [y]: Optional Y position.
   -   [w]: Optional width.
   -   [h]: Optional height.

Return: Created dropdown object.

LVGL Commands: lv_dropdown_create(), lv_dropdown_set_options()

Link to LVGL Official DOC

LVGL.GIF [(] path$ [, x [, y [, w [, h]]]] [)]

Description: Creates a GIF object from a file path.

Arguments:

   -   path$: File path of the GIF.
   -   [x]: Optional X position.
   -   [y]: Optional Y position.
   -   [w]: Optional width.
   -   [h]: Optional height.

Return: Created GIF object.

LVGL Commands: lv_gif_create(), lv_gif_set_src()

Notes: The GIF requires at least 4 × image width × image height bytes of RAM, so it should be used only with small animations and modules with PSRAM.

Link to LVGL Official DOC

LVGL.GIF_PLAY obj, play_control

Description: Controls the playback of a GIF.

Arguments:

   - obj: GIF object.
   - play_control: Playback control (0 to pause, 1 to resume, 2 to restart).

Return: None

LVGL Commands: lv_gif_pause(), lv_gif_resume(), lv_gif_restart()

LVGL.IMAGE [(] path$ [)]
Description: Creates an image object from a file path (supports BMP, JPEG, PNG).

Arguments:

   - path$: File path of the image.

Return: Created image object.

LVGL Commands: lv_readBmpFile(), lv_readJpgFile(), lv_readPngFile()

Notes: This command loads the images in RAM, so it should be used sparingly, especially with modules without PSRAM.

Link to LVGL Official DOC

LVGL.IMAGEBUTTON [(] img1 [, img2] [)]

Description: Creates an image button with optional images for different states. This command works like a temporary button, where the image changes when the button is pressed and reverts back when
released.

Arguments:

   - img1: Image for the pressed state.
   - [img2]: Optional image for the released state. If not specified, img1 will be used with a lower level of luminosity for the released state.

Return: Created image button object.

LVGL Commands: lv_imagebutton_create(), lv_imagebutton_set_src()

Notes: This command loads the images in RAM, so it should be used sparingly, especially with modules without PSRAM.

Link to LVGL Official DOC

LVGL.IMAGETOGGLE [(] img1 [, img2] [)]
Description: Creates an image button with optional images for different states. This command works like a toggle button, where the image changes when the button is checked or unchecked.

Arguments:

   - img1: Image for the checked state.
   - [img2]: Optional image for the unchecked state. If not specified, img1 will be used with a lower level of luminosity for the unchecked state.

Return: Created image button object.

LVGL Commands: lv_imagebutton_create(), lv_imagebutton_set_src()

Notes: This command loads the images in RAM, so it should be used sparingly, especially with modules without PSRAM.

Link to LVGL Official DOC

LVGL.KEYBOARD [(] mode [)]

Description: Creates a keyboard with an optional mode map.

Arguments:

   - mode: Mode value. (lv_keyboard_mode_t)

Return: Created keyboard object.

LVGL Commands: lv_keyboard_create(), lv_keyboard_set_mode()

Link to LVGL Official DOC

LVGL.KBD_SET_TEXTAREA kbd_obj, txt_obj

Description: Sets the text area for a keyboard object. To clarify, it designates the textarea that will receive the keys coming from the keyboard object.

Arguments:

   - kbd_obj: Keyboard object.
   - txt_obj: Text area object.

Return: None

LVGL Command: lv_keyboard_set_textarea()

LVGL.LABEL [(] text$ [, x [, y [, w [, h]]]] [)]

Description: Creates a label with text.

Arguments:

   -   text$: Label text.
   -   [x]: Optional X position.
   -   [y]: Optional Y position.
   -   [w]: Optional width.
   -   [h]: Optional height.

Return: Created label object.

LVGL Commands: lv_label_create(), lv_label_set_text()

Link to LVGL Official DOC

LVGL.LED [(] [color [, x [, y [, w [, h]]]]] [)]

Description: Creates an LED with optional color and position.

Arguments:

   -   [color]: Optional LED color.
   -   [x]: Optional X position.
   -   [y]: Optional Y position.
   -   [w]: Optional width.
   -   [h]: Optional height.

Return: Created LED object.

LVGL Commands: lv_led_create(), lv_led_set_color()

Link to LVGL Official DOC

LVGL.LIST [(] [x [, y [, w [, h]]]] [)]

Description: Creates a list object.

Arguments:

   -   [x]: Optional X position.
   -   [y]: Optional Y position.
   -   [w]: Optional width.
   -   [h]: Optional height.

Return: Created list object.

LVGL Command: lv_list_create()

Link to LVGL Official DOC

LVGL.ADD_BUTTON [(] list_obj, icon, text$ [)]

Description: Adds a button to a list object.

Arguments:

    - list_obj: List object.
    - icon$: Icon for the button (check table with the icon codes).
    - text$: Text for the button; it can contain an icon code too.

Return: Created button object.

LVGL Command: lv_list_add_button()

LVGL.ADD_BUTTON [(] list_obj, icon, width [)]

Description: Adds a button to a header of window object

Arguments:

    - win_obj: Window object.
    - icon$: Icon for the button (check table with the icon codes).
    - width: width of the button

Return: Created button object.

LVGL Command: lv_win_add_button()

Notes: The icon will be put at the right of the title

LVGL.ADD_TEXT [(] list_obj, text$ [)]

Description: Adds text to a list.

Arguments:

    - list_obj: List object.
    - text$: Text to add.

Return: Created text object.

LVGL Command: lv_list_add_text()

LVGL.MSGBOX [(] title$, msg$ [)]

Description: Creates a message box with a title and text.

Arguments:

    - title$: Title text.
    - msg$: Message text.

Return: Created message box object.

LVGL Commands: lv_msgbox_create(), lv_msgbox_add_title(), lv_msgbox_add_text(), lv_msgbox_add_close_button(), lv_msgbox_add_footer_button()

Link to LVGL Official DOC

LVGL.MSGBOX_CLOSE msgbox_obj

Description: Closes a message box.

Arguments:

    - msgbox_obj: Message box object to close.

Return: None

LVGL Command: lv_msgbox_close()

LVGL.ROLLER [(] options$ [, x [, y [, w [, h]]]] [)]

Description: Creates a roller with options. It is set in “infinite mode” by default.

Arguments:

    -   options$: Roller options — a string containing a list of options separated by “\n”, e.g., “First\nSecond\nLong\nShort”.
    -   [x]: Optional X position.
    -   [y]: Optional Y position.
    -   [w]: Optional width.
    -   [h]: Optional height.

Return: Created roller object.

LVGL Commands: lv_roller_create(), lv_roller_set_options()

Link to LVGL Official DOC

LVGL.SCALE [(] [x [, y [, w [, h]]]] [)]

Description: Creates a scale object with optional dimensions. By default, the scale is LV_SCALE_MODE_HORIZONTAL_BOTTOM with a range from 0 to 100, 21 ticks with major ticks every 2. The mode
can be changed with the command LVGL.SET_MODE.

Arguments:

    -   [x]: Optional X position.
    -   [y]: Optional Y position.
    -   [w]: Optional width.
    -   [h]: Optional height.

Return: Created scale object.

LVGL Commands: lv_scale_create(), lv_scale_set_text_src(), lv_scale_set_mode(), lv_scale_set_label_show(), lv_scale_set_total_tick_count(), lv_scale_set_major_tick_every(), lv_obj_set_style_length(),
lv_scale_set_range()

Link to LVGL Official DOC

LVGL.SET_ANGLE_RANGE obj, val

Description: Sets the angle range for a scale object.

Arguments:

   - obj: Scale object.
   - val: Angle range value.

Return: Object type.

LVGL Command: lv_scale_set_angle_range()

LVGL.SET_TICKS obj, total, interval

Description: Sets the total tick count and major tick interval for a scale object.

Arguments:

   - obj: Scale object.
   - total: Total tick count.
   - interval: Major tick interval.

Return: None.

LVGL Commands: lv_scale_set_total_tick_count(), lv_scale_set_major_tick_every()

LVGL.SET_LABEL_SHOW obj, val

Description: Sets whether to show labels on a scale object.

Arguments:

   - obj: Scale object.
   - val: Show labels flag (1 for true, 0 for false).

Return: None.

LVGL Command: lv_scale_set_label_show()

LVGL.LINE [(] [x1, y1, x2 , y2] [)]

Description: Creates a line object between the points (s1, y1) and (x2, y2)

Arguments:

   -   [x1]: Optional X1 position.
   -   [y1]: Optional Y1 position.
   -   [x2]: Optional X2 position.
   -   [y2]: Optional Y2 position.

Return: Created line object.

LVGL Command: lv_line_create()

Note: Without point parameters, the line is used only as a needle for the Scale Object.

LVGL.SET_LINE_NEEDLE_VALUE scale_obj, line_obj, length, val

Description: Sets the line needle value for a scale object.

Arguments:

   -   scale_obj: Scale object.
   -   line_obj: Needle object.
   -   length: Needle length.
   -   val: Needle value.

Return: None.

LVGL Command: lv_scale_set_line_needle_value()

LVGL.SET_IMAGE_NEEDLE_VALUE scale_obj, image_obj, val
Description: Sets the image needle value for a scale object. This allows an image to be used as the needle for the scale object. The image must be loaded beforehand and aligned with the scale object.
The functions LVGL.SET_IMAGE_PIVOT or LVGL.SET_IMAGE_PIVOT_PCT can be used to perfectly align the rotation point (the pivot) of the needle.

Arguments:

   - scale_obj: Scale object.
   - line_obj: Needle object.
   - val: Needle value.

Return: None.

LVGL Command: lv_scale_set_image_needle_value()

Notes: The image must point to the right. E.g. -O------>

LVGL.SLIDER [(] [x [, y [, w [, h]]]] [)]

Description: Creates a slider object with optional dimensions.

Arguments:

   -   [x]: Optional X position.
   -   [y]: Optional Y position.
   -   [w]: Optional width.
   -   [h]: Optional height.

Return: Created slider object.

LVGL Command: lv_slider_create()

Link to LVGL Official DOC

LVGL.SPINBOX [(] range_min, range_max, format [, x [, y [, w [, h]]]] [)]

Description: Creates a spinbox object.

Arguments:

   - range_min: Minimum allowed value.
   - range_max: Maximum allowed value.
   - format: Display format string "X.Y" where:
            - X = total number of digits (including integer + fractional part).
            - Y = number of digits after the decimal point.
            - Example: 5.2 → value is displayed using 5 digits total, with 2 decimal places.
            - Internally the value is stored as an integer.
            - The decimal point is only for display formatting (it does not change the underlying storage, which is always an integer).
            - For example, with format 5.2, the number 12345 in the spinbox is displayed as 123.45.
   - [x]: Optional X position.
   - [y]: Optional Y position.
   - [w]: Optional width.
   - [h]: Optional height.

Return: Created spinbox object.

LVGL Commands: lv_spinbox_create(), lv_spinbox_set_range(), lv_spinbox_set_digit_format()

Notes: The spinbox object can be associated with up to 4 action buttons (for increment/decrement control) using LVGL.SET_SPINBOX_BUTTONS

Link to LVGL Official DOC

LVGL.SET_SPINBOX_BUTTONS obj, but_incr, but_decr [, but_left [, but_right]]

Description: Associates up to four external buttons with a Spinbox object. These buttons allow the user to increment, decrement, and navigate between digits in the spinbox.

Arguments:

   -   range_min: Minimum allowed value.
   -   obj: The spinbox object previously created with LVGL.SPINBOX.
   -   but_incr: Object ID of the button used to increment the current digit.
   -   but_decr: Object ID of the button used to decrement the current digit.
   -   but_left: Optional Object ID of the button used to move the cursor left (to adjust the next higher digit).
   -   but_right: Optional Object ID of the button used to move the cursor right (to adjust the next lower digit).

Return: None

LVGL Commands: N/A

Notes:

   - This function does not create the spinbox — it only links existing buttons to spinbox actions.
   - At least two buttons are required (but_incr and but_decr).
   - Optionally, up to four buttons can be used to also control left/right digit navigation.

Link to LVGL Official DOC

LVGL.SPINBOX_INCREMENT obj, value

Description: Increments or decrements the value of a Spinbox object depending on the sign of the given parameter. A positive value increases the spinbox’s current value, while a negative value decreases
it. A zero value has no effect.

Arguments:

   - obj: The spinbox object previously created with LVGL.SPINBOX.
   - value: A numeric expression determining the direction of adjustment:
            - 0 → increment the spinbox value.
            - < 0 → decrement the spinbox value.
            - = 0 → no change applied.

Return: None

LVGL Commands: N/A

LVGL Commands: lv_spinbox_increment(), lv_spinbox_decrement()

LVGL.SPINBOX_SET_FORMAT obj, format
Description: Configures the numeric display format of a Spinbox object by defining the number of digits and the number of decimal places shown. The format value encodes both parameters in a single
numeric expression: the integer part specifies the total number of digits, and the fractional part (first decimal digit) specifies the number of decimals.

Arguments:

   - obj: The spinbox object previously created with LVGL.SPINBOX.
   - format: A numeric value defining the Spinbox digit configuration:
            - The integer part = total number of digits displayed.
            - The first decimal digit = number of decimal places.
            - Example: 3.1 → 3 total digits, 1 decimal place.

Return: None

LVGL Commands: N/A

LVGL Commands: lv_spinbox_increment(), lv_spinbox_decrement()

LVGL.SPINBOX_STEP_NEXT obj, value

Description: Moves the active digit selection within a Spinbox either to the next (less significant) digit or to the previous (more significant) digit, depending on the sign of the supplied parameter. This allows
manual navigation between digits for finer control during value adjustment.

Arguments:

   - obj: The spinbox object previously created with LVGL.SPINBOX.
   - value: A numeric expression determining the direction of the step:
            - 0 → move selection to the next (right) digit.
            - < 0 → move selection to the previous (left) digit.
            - = 0 → no change applied.

Return: None

LVGL Commands: N/A

LVGL Commands: lv_spinbox_increment(), lv_spinbox_decrement()

LVGL.SPINNER [(] anim, angle [, x [, y [, w [, h]]]] [)]

Description: Creates a spinner with animation parameters.

Arguments:

   -   anim: Animation time.
   -   angle: Angle increment.
   -   [x]: Optional X position.
   -   [y]: Optional Y position.
   -   [w]: Optional width.
   -   [h]: Optional height.

Return: Created spinner object.

LVGL Commands: lv_spinner_create(), lv_spinner_set_anim_params()

Link to LVGL Official DOC

LVGL.SWITCH [(] [x [, y [, w [, h]]]] [)]

Description: Creates a switch object with optional dimensions.

Arguments:

   -   [x]: Optional X position.
   -   [y]: Optional Y position.
   -   [w]: Optional width.
   -   [h]: Optional height.

Return: Created switch object.

LVGL Command: lv_switch_create()

Link to LVGL Official DOC

LVGL.TABVIEW [(] [x [, y [, w [, h]]]] [)]

Description: Creates a tab view object.

Arguments:

   -   [x]: Optional X position.
   -   [y]: Optional Y position.
   -   [w]: Optional width.
   -   [h]: Optional height.

Return: Created tab view object.

LVGL Command: lv_tabview_create()

Notes:

   ➔ By default, the TabView takes the full size of its container (e.g., full screen if placed directly on the screen object).
   ➔ Tabs can be added to the header using LVGL.ADD_TAB.
   ➔ The TabView consists of two internal parts:
        ◆ Tab buttons bar (navigation buttons for switching tabs).
        ◆ Tab content container (area that holds each tab’s content).
   ➔ You can access these internal parts using the commands
        ◆ tab_buttons = LVGL.GET_CHILD(tabview_id, 0)
        ◆ tab_content = LVGL.GET_CHILD(tabview_id, 1)

Link to LVGL Official DOC

LVGL.ADD_TAB [(] tab_view_obj, tab_name$ [)]
Description: Adds a tab to a tab view.

Arguments:

   - tab_view_obj: Tab view object.
   - tab_name$: Tab name.

Return: Created tab object.

LVGL Command: lv_tabview_add_tab()

LVGL.SET_TAB_BAR_POS tab_view_obj, tab_pos

Description: Sets the tab bar position for a tab view.

Arguments:

   - tab_view_obj: Tab view object.
   - tab_pos: Position value (lv_dir_t).

Return: None.

LVGL Command: lv_tabview_set_tab_bar_position()

LVGL.SET_ACTIVE obj, idx, [anim]
Description: Sets the active tab for a tab view object.

Arguments:

   - obj: Tab view object.
   - idx: Index of the tab to set as active.
   - [anim]: Optional animation flag (1 for animated, 0 for immediate).

Return: Object type.

LVGL Command: lv_tabview_set_active()

LVGL.TABLE [(] columns, rows [, x [, y [, w [, h]]]] [)]

Description: Creates a table object, which displays text content arranged in rows and columns. Each cell’s text, formatting, and alignment can be customized.

Arguments:

   -   columns: Number of columns in the table.
   -   rows: Number of rows in the table.
   -   [x]: Optional X position.
   -   [y]: Optional Y position.
   -   [w]: Optional width.
   -   [h]: Optional height.

Return: Created table object.

LVGL Commands: lv_table_create(), lv_table_set_column_count(), lv_table_set_row_count()

Notes:

   -     By default, the table is empty — you must fill it using LVGL.TABLE_SET_CELL_VALUE.
   -     You can change the width of the columns using LVGL.TABLE_SET_COL_WIDTH.
   -     You can also set cell alignment, formatting, colors using the value 0x050000 (LV_PART_ITEMS) in the style_selector field

Link to LVGL Official DOC

LVGL.TABLE_SET_CELL_VALUE obj, str$, row, column

Description: Sets the text value of a specific cell inside a table object. If the specified row or column is outside the current size, the table will automatically expand to include it.

Arguments:

   -   obj: The table object.
   -   str$: The string/text to write into the cell.
   -   row: The row index (starting from 0).
   -   column: The column index (starting from 0).

Return: None.

LVGL Commands: lv_table_set_cell_value()

Notes:

   - The table automatically expands its number of rows/columns when needed, so you don’t always have to predefine them with LVGL.TABLE.
   - You can later adjust column sizes and formatting as needed.
   - Table cells always contain text

LVGL.TABLE_GET_CELL_VALUE$ [(] obj [, row [, column ]] [)]

Description: Gets the text value of a specific cell inside a table object. If the specified row and column are not specified, the function returns the active cell pressed within the event “LV_EVENT_PRESSED”
(value 1)

Arguments:

   - obj: The table object.
   - [row]: Optional row index (starting from 0).
   - [column]: Optional column index (starting from 0).

Return: Value of the cell (string=.

LVGL Commands: lv_table_get_cell_value()

Notes:

   - Table cells always contain text
   - To read a value from a cell when clicked, you must add a “PRESSED” event on the table; example
           - Table = LVGL.TABLE(3,2)
           - LVGL.ADD_EVENT table, 1, table_pressed_routine

LVGL.TABLE_SET_COL_WIDTH obj, column, width

Description: Sets the width of a specific column in a table object.

Arguments:

   - obj: The table object.
   - column: Column index (starting from 0).
   - width: Width of the column in pixels.

Return: None.

LVGL Commands: lv_table_set_column_width()

Notes:

   -   Column widths are independent, so each column can have a different width.
   -   If not explicitly set, columns share the available space automatically.
   -   Changing the column width may force the table to resize and reposition its content.
   -   Especially useful for aligning tabular text neatly or when some columns need more space (e.g. labels vs numbers).

LVGL.TEXTAREA [(] text$ [, x [, y [, w [, h]]]] [)]

Description: Creates a text area with text.

Arguments:

   -   text$: Text area text.
   -   [x]: Optional X position.
   -   [y]: Optional Y position.
   -   [w]: Optional width.
   -   [h]: Optional height.

Return: Created text area object.

LVGL Commands: lv_textarea_create(), lv_textarea_set_one_line(), lv_textarea_set_text()

Notes: By default, the textarea is a single line but can be changed using the command LVGL.SET_MODE.

Link to LVGL Official DOC

LVGL.WINDOW [(] title$ [, x [, y [, w [, h]]]] [)]

Description: Creates a window object consisting of two main parts:

           -   Header bar : displays the window title and can include buttons.
           -   Body : the main content area of the window.

Arguments:

   -   title$: Text string used as the window’s title (shown in the header bar).
   -   [x]: Optional X position.
   -   [y]: Optional Y position.
   -   [w]: Optional width.
   -   [h]: Optional height.

Return: Created window object.

LVGL Commands: lv_win_create(), lv_win_add_title()

Notes:

   ➔ By default, the window fills its container (usually full screen). It is recommended to explicitly set a position and size.
   ➔ Buttons can be added to the header using LVGL.ADD_BUTTON.
   ➔ It is possible to have access to the internal parts of the Window (header and body) using the commands:
          ◆ Header = LVGL.GET_CHILD(win_id, 0)
          ◆ Body = LVGL.GET_CHILD(win_id, 1)

Link to LVGL Official DOC

LVGL.ADD_EVENT obj, event, gotoline

Description: Adds an event to an object.

Arguments:

   - obj: Object to add the event to.
   - event: Event code. (lv_event_code_t)
   - gotoline: Line number to go to when the event is triggered.

Return: None.

LVGL Command: lv_obj_add_event_cb()

Notes: This command adds an event to an object. The event code and the line number to go to when the event is triggered are specified.

Link to LVGL Official DOC

LVGL.REMOVE_EVENT obj, event
Description: Removes an event from an object.

Arguments:

   - obj: Object to remove the event from.
   - event: Event code. (lv_event_code_t)

Return: None.

LVGL Command: lv_obj_remove_event()

LVGL.ADD_FLAG obj, flag

Description: Adds one or more flags to an LVGL object.

Arguments:

   - obj: The LVGL object to add the flag(s) to.
   - flag: The flag or combination of flags to add (can use bitwise OR for multiple flags). (lv_obj_flag_t)

Return: Object type.

LVGL Command: lv_obj_add_flag()

Link to LVGL Official DOC

LVGL.REMOVE_FLAG obj, flag

Description: Removes one or more flags from an LVGL object.

Arguments:

   - obj: The LVGL object to remove the flag(s) from.
   - flag: The flag or combination of flags to remove (can use bitwise OR for multiple flags). (lv_obj_flag_t)

Return: Object type.

LVGL Command: lv_obj_remove_flag()

LVGL.UPDATE_FLAG obj, val, [flag = 1]

Description: Updates a flag for an object.

Arguments:

   - obj: Object to update flag for.
   - val: Value for the flag (can be 0 or 1).
   - [flag]: Optional Flag to update (default = 1). (lv_obj_flag_t)

Return: Object type.

LVGL Command: lv_obj_update_flag()

LVGL.GET_FLAG [(] obj [)]

Description: Returns the flags of an object. (lv_obj_flag_t)

Arguments:

   - obj: Object to get flags for.

Return: Flags of the object.

LVGL Command: Returns obj->flags.

LVGL.HAS_FLAG [(] obj, flags [)]

Description: Checks if all specified flags are set on the object.

Arguments:

   - obj: Object to check flags for.
   - flags ; The flag or combination of flags (OR-ed values from lv_obj_flag_t) to check.

Return:

   - true: All specified flags are set.
   - false: Not all specified flags are set.

LVGL Command: Returns lv_obj_has_flag().

LVGL.ADD_STATE obj, state

Description: Adds one or more states to an LVGL object.

Arguments:

   - obj: The LVGL object to add the state(s) to.
   - state: The state or combination of states to add (can use bitwise OR for multiple states). (lv_state_t)

Return: Object type.

LVGL Commands: lv_obj_add_state()

Link to LVGL Official DOC

LVGL.REMOVE_STATE obj, state

Description: Removes one or more states from an LVGL object.

Arguments:

   - obj: The LVGL object to remove the state(s) from.
   - state: The state or combination of states to remove (can use bitwise OR for multiple states). (lv_state_t)

Return: Object type.

LVGL Commands: lv_obj_remove_state()

LVGL.SET_STATE obj, val, [state = 1]

Description: Sets the state of an LVGL object.

Arguments:

   - obj: The LVGL object to set the state for.
   - val: Boolean value (1 to set the state, 0 to clear it).
   - [state]: Optional. The specific state to set or clear. (default = 1). (lv_state_t)

Return: Object type.

LVGL Commands: lv_obj_set_state()

Link to LVGL Official DOC

LVGL.GET_STATE [(] obj [)]
Description: Returns the state of an object. (lv_state_t)

Arguments:

   - obj: Object to get state for.

Return: State of the object.

LVGL Command: lv_obj_get_state()

LVGL.HAS_STATE [(] obj, state [)]

Description: Checks if the specified state (or combination of states) is set on the object.

Arguments:

   - obj: Object to check state for.
   - state: The state (or combination of states, OR-ed values from lv_state_t ) to check.

Return:

   - true: The specified state (or all specified states in a combination) is set.
   - false: The specified state (or any of the specified states in a combination) is not set..

LVGL Command: Returns lv_obj_has_state().

LVGL.ALIGN_TO obj, obj_base, align [, x [, y]]

Description: Aligns an object to another object.

Arguments:

   - obj: Object to align.
   - obj_base: The reference object to align obj to.
   - align: The alignment type, defined as (lv_align_t).
      This determines how the objects are positioned relative to each other.
   - [x]: Optional horizontal offset in pixels, applied after alignment.
   - [y]: Optional vertical offset in pixels, applied after alignment.

Return: None.

LVGL Command: lv_obj_align_to()

Notes: This command enables you to position an object (obj) relative to another object (obj_base) using predefined alignment types. The alignment types are numeric values defined in the (lv_align_t) table
(refer to the image below for details).

The optional x and y arguments allow you to fine-tune the position by shifting the aligned object horizontally and vertically by a specified number of pixels.

Link to LVGL Official DOC

LVGL.GET_CHILD [(] obj, idx [)]

Description: Returns the child object at a specific index.

Arguments:

   - obj: Parent object.
   - idx: Index of the child object.

Return: Child object at the specified index.

LVGL Command: lv_obj_get_child()

LVGL.GET_CHILD_COUNT [(] obj [)]

Description: Returns the number of child objects.

Arguments:

   - obj: Parent object.

Return: Number of child objects.

LVGL Command: lv_obj_get_child_count()

LVGL.GET_PARENT [(] obj [)]

Description: Returns the parent object.

Arguments:

   - obj: Child object.

Return: Parent object.

LVGL Command: lv_obj_get_parent()

LVGL.SET_PARENT obj, obj_parent

Description: Sets the parent of an object.

Arguments:

   - obj: Child object.
   - obj_parent: New parent object.

Return: None.

LVGL Command: lv_obj_set_parent()

LVGL.GET_CLASS_ID [(] obj [)]

Description: Returns the class ID of an object.

Arguments:

   - obj: Object to get the class ID for.

Return: Class ID of the object.

LVGL Command: get_obj_type()

LVGL.GROUP
Description: Creates a new group.

Arguments:: None.

Return:: Created group.

LVGL Command:: : lv_group_create()

LVGL.GROUP_ADD group, obj

Description: Adds an object to a group.

Arguments:

   - group: Group to add the object to.
   - obj: Object to add to the group.

Return:: Group.

LVGL Command:: : lv_group_add_obj()

LVGL.GROUP_REMOVE obj

Description:: Removes an object from its group.

Arguments:

   - obj: Object to remove from the group.

Return: None.

LVGL Command: lv_group_remove_obj()

LVGL.GROUP_DELETE group
Description: Deletes a group.

Arguments:

   - group: Group to delete.

Return: None.

LVGL Command: lv_group_delete()

LVGL.GROUP_SET_HIGHLIGHT group, color, width, pad

Description: Applies a unified focus outline style to all objects in a group, using the specified color, outline width, and outline padding when they are focused via keyboard/encoder. This allows consistent
visual feedback for navigation focus across multiple widgets in the same group.

Arguments:

   - group: The group handle previously created and populated with objects using LVGL group functions (for example LVGL.GROUP_CREATE, LVGL.GROUP_ADD).
   - ​color: The outline color applied to each object in the group when in focus key state.
   - ​width: The outline thickness in pixels used when the object is focused (focus key state).
   - ​pad: The outline padding in pixels, i.e. the distance between the object’s outer border and the outline rectangle.

Return: None.

LVGL Command: lv_group_get_obj_count(), lv_group_get_obj_by_index(), lv_obj_remove_style(), lv_obj_set_style_outline_color(), lv_obj_set_style_outline_width(), lv_obj_set_style_outline_pad()

LVGL.GROUP_SET_FOCUS obj

Description: Sets the keyboard/encoder focus to the specified object, making it the active item in its group and applying the visual focus state if configured.

Arguments:

   - obj: Object to be focused; it must belong to an LVGL group to participate in encoder/keyboard navigation.

Return: None.

LVGL Command: lv_group_focus_obj()

LVGL.GROUP_GET_FOCUS [(] group [)]

Description: Gets the object that currently has focus inside a given group,

Arguments:

   - group: Group handle whose focused object should be retrieved;

Return: Focused object or 0 if no objects selected.

LVGL Command: TBD()

LVGL.GET_GROUP [(] obj [)]

Description: Gets the group of an object.

Arguments:

   - obj: Object to get the group for.

Return: Group of the object.

LVGL Command: lv_obj_get_group()

LVGL.GET_TARGET

Description: Returns the target object who triggered the event.

Arguments: None.

Return: Target object.

LVGL Command: lv_obj_target

LVGL.GET_GESTURE

Description: Returns the gesture that triggered the event.

Arguments: None.

Return: Gesture enum (lv_dir_t).

LVGL Command: lv_obj_gesture_dir

LVGL.GET_VALUE [(] obj [)]

Description: Returns the value of an object. The value can vary depending on the type of the object.

Arguments:

   - obj: Object to get value for.
            - For Slider: Get the value.
            - For Arc: Get the value.
            - For Bar: Get the value.
            - For Led: Get the brightness.
            - For Roller: Get the index of the selected option.
            - For Dropdown: Get the index of the selected option.
            - For ImageButton: Get the state.
            - For Keyboard: Get the index of the last "activated" key by the user (pressed, released, focused, etc.).
            - For ButtonMatrix: Get the index of the last "activated" button by the user (pressed, released, focused, etc.).
            - For Spinbox: Get the value.
            - For Checkbox: Get the value.
            - For Radio: Get the value.
            - For Switch: Get the value.

Return: Value of the object.

LVGL Commands: lv_slider_get_value(), lv_arc_get_value(), lv_bar_get_value(), lv_led_get_brightness(), lv_roller_get_selected(), lv_dropdown_get_selected(), lv_obj_get_state()
