<!-- Annex32 manuale 2.99.29, sezione "LVGL Tables" (testo verbatim, immagini omesse) -->

LVGL Tables
The LVGL library provides a rich and versatile set of predefined enums, states, flags, and modes to manage and customize graphical user interface (GUI) elements. These tables serve as a comprehensive
reference for developers, enabling them to understand and utilize the framework's capabilities effectively. Below, all the tables available in LVGL are listed with a brief explanation or introduction for each:
            1. Widget States
This table summarizes the possible states of a widget, such as LV_STATE_CHECKED or LV_STATE_PRESSED. Each state is represented by a hexadecimal value and can be combined using
bitwise operations to represent multiple states simultaneously.
            2. Widget Parts
Describes the internal components of widgets, such as scrollbars, indicators, knobs, and custom parts. These parts contribute to the widget's appearance and functionality.
            3. Object Flags
Lists on/off features that control object behavior in the GUI. Flags like LV_OBJ_FLAG_CLICKABLE or LV_OBJ_FLAG_SCROLLABLE determine how objects respond to user interactions and layout
management.
            4. Image Button States
Defines the visual and interactive states of image buttons, such as pressed, released, disabled, or checked.
            5. Alignment Enums
Specifies alignment options for objects relative to their parent containers or other objects (e.g., LV_ALIGN_CENTER, LV_ALIGN_TOP_LEFT).
            6. Text Alignment Enums
Defines how text is aligned within its container, offering options like left-aligned (LV_TEXT_ALIGN_LEFT) or center-aligned (LV_TEXT_ALIGN_CENTER).
            7. Direction Enums
Enumerates possible directions for scrolling or other operations, such as horizontal (LV_DIR_HOR) or vertical (LV_DIR_VER).
            8. Border Side Enums
Specifies which sides of an object should have borders (e.g., LV_BORDER_SIDE_FULL, LV_BORDER_SIDE_BOTTOM).
            9. Flexbox Layout Options and Enumerations
Includes flexbox layout options (e.g., LV_FLEX_FLOW_ROW, LV_FLEX_ALIGN_CENTER) for arranging items in flexible and responsive layouts.
           10. Scale Modes
Describes how scales are displayed in objects like sliders or arcs (e.g., horizontal top-aligned or round outer-aligned).
           11. Label Long Mode Options
Specifies how labels handle text that exceeds their width, such as wrapping (LV_LABEL_LONG_WRAP) or scrolling circularly (LV_LABEL_LONG_SCROLL_CIRCULAR).
           12. Keyboard Modes and Keys
Provides modes for keyboard input (e.g., numeric mode: LV_KEYBOARD_MODE_NUMBER) and key enums for navigation (e.g., arrow keys: LV_KEY_UP, LV_KEY_DOWN).
           13. Event Codes
Lists event codes representing interactions like clicks (LV_EVENT_CLICKED) or presses (LV_EVENT_PRESSED)
           14. Symbol Definitions (unicode from FontAwesome)
This table lists LVGL's built-in symbols derived from FontAwesome icons, represented as UTF-8 encoded strings for consistent UI elements:
These tables provide developers with structured information to configure widgets, manage object behavior, and implement advanced GUI features in LVGL applications efficiently.

Widget States (lv_state_t)
This table summarizes the possible states of a widget, with each state represented by a hexadecimal value. The states can be combined using bitwise OR operations to represent multiple states
simultaneously.
State    Value (Hex) Description

LV_STATE_DEFAULT    0x0000    Default state.

LV_STATE_CHECKED    0x0001    Widget is checked.

LV_STATE_FOCUSED    0x0002    Widget is focused.

LV_STATE_FOCUS_KEY    0x0004    Widget is focused via keyboard.

LV_STATE_EDITED    0x0008    Widget is being edited.

LV_STATE_HOVERED    0x0010    Widget is hovered over.

LV_STATE_PRESSED    0x0020    Widget is pressed.

LV_STATE_SCROLLED    0x0040    Widget is scrolled.

LV_STATE_DISABLED    0x0080    Widget is disabled.

LV_STATE_USER_1    0x1000    Custom user state 1.

LV_STATE_USER_2    0x2000    Custom user state 2.

LV_STATE_USER_3    0x4000    Custom user state 3.

LV_STATE_USER_4    0x8000    Custom user state 4.

LV_STATE_ANY    0xFFFF    Special value to target all states in some functions.

Widget Parts (lv_part_t)
The following table describes the possible parts of widgets in a graphical user interface (GUI) framework. These parts are the internal building blocks of widgets, such as sliders, buttons, and checkboxes.
Each part serves a specific function within the widget, contributing to its overall appearance and behavior.
Part    Value    Description
(Hex)

LV_PART_MAIN    0x000000    A background-like rectangle.

LV_PART_SCROLLBAR    0x010000    The scrollbar(s).

LV_PART_INDICATOR    0x020000    Indicator, e.g., for slider, bar, switch, or the tick
box of the checkbox.

LV_PART_KNOB    0x030000    Like handle to grab to adjust the value.

LV_PART_SELECTED    0x040000    Indicate the currently selected option or section.

LV_PART_ITEMS    0x050000    Used if the widget has multiple similar elements
(e.g., table cells).

LV_PART_CURSOR    0x060000    Mark a specific place, e.g., for text area's cursor
or on a chart.

LV_PART_CUSTOM_FIRST    0x080000    Extension point for custom widgets.

LV_PART_ANY    0x0F0000    Special value to target all parts in some
functions.

Object Flags (lv_obj_flag_t)
The following table lists the on/off features that control an object's behavior in a GUI framework. These flags can be combined using bitwise OR operations to enable multiple behaviors simultaneously. They
determine how an object responds to user interactions and how it is managed within the layout.
Flag    Value (Hex)    Description

LV_OBJ_FLAG_HIDDEN    0x000001    Make the object hidden.

LV_OBJ_FLAG_CLICKABLE    0x000002    Make the object clickable by
the input devices.

LV_OBJ_FLAG_CLICK_FOCUSABLE    0x000004    Add focused state to the object
when clicked.

LV_OBJ_FLAG_CHECKABLE    0x000008    Toggle checked state when the
object is clicked.

LV_OBJ_FLAG_SCROLLABLE    0x000010    Make the object scrollable.

LV_OBJ_FLAG_SCROLL_ELASTIC    0x000020    Allow scrolling inside but with
slower speed.

LV_OBJ_FLAG_SCROLL_MOMENTUM    0x000040    Make the object scroll further
when "thrown".

LV_OBJ_FLAG_SCROLL_ONE    0x000080    Allow scrolling only one
snappable children.

LV_OBJ_FLAG_SCROLL_CHAIN_HOR    0x000100    Allow propagating the
horizontal scroll to a parent.

LV_OBJ_FLAG_SCROLL_CHAIN_VER    0x000200    Allow propagating the vertical
scroll to a parent.

LV_OBJ_FLAG_SCROLL_CHAIN    0x000300    Combination of horizontal and
vertical scroll chain.

LV_OBJ_FLAG_SCROLL_ON_FOCUS    0x000400    Automatically scroll object to
make it visible when focused.

LV_OBJ_FLAG_SCROLL_WITH_ARROW    0x000800    Allow scrolling the focused
object with arrow keys.

LV_OBJ_FLAG_SNAPPABLE    0x001000    If scroll snap is enabled on the
parent it can snap to this
object.

LV_OBJ_FLAG_PRESS_LOCK    0x002000    Keep the object pressed even
if the press slid from the object.

LV_OBJ_FLAG_EVENT_BUBBLE    0x004000    Propagate the events to the
parent too.

LV_OBJ_FLAG_GESTURE_BUBBLE    0x008000    Propagate the gestures to the
parent.

LV_OBJ_FLAG_ADV_HITTEST    0x010000    Allow performing more
accurate hit (click) test.

LV_OBJ_FLAG_IGNORE_LAYOUT    0x020000    Make the object not positioned
by the layouts.

LV_OBJ_FLAG_FLOATING    0x040000    Do not scroll the object when
the parent scrolls and ignore
layout.

LV_OBJ_FLAG_SEND_DRAW_TASK_EVENTS    0x080000    Send
LV_EVENT_DRAW_TASK_ADDED
events.

LV_OBJ_FLAG_OVERFLOW_VISIBLE    0x100000    Do not clip the children to the
parent's ext draw size.

LV_OBJ_FLAG_FLEX_IN_NEW_TRACK    0x200000    Start a new flex track on this
item.

Flag    Value (Hex)    Description

LV_OBJ_FLAG_LAYOUT_1    0x800000    Custom flag, free to use by
layouts.

LV_OBJ_FLAG_LAYOUT_2    0x1000000    Custom flag, free to use by
layouts.

LV_OBJ_FLAG_WIDGET_1    0x2000000    Custom flag, free to use by
widget.

LV_OBJ_FLAG_WIDGET_2    0x4000000    Custom flag, free to use by
widget.

LV_OBJ_FLAG_USER_1    0x8000000    Custom flag, free to use by
user.

LV_OBJ_FLAG_USER_2    0x10000000 Custom flag, free to use by
user.

LV_OBJ_FLAG_USER_3    0x20000000 Custom flag, free to use by
user.

LV_OBJ_FLAG_USER_4    0x40000000 Custom flag, free to use by
user.

Image Button States (lv_imagebutton_state_t)
The following table describes the possible states of an image button in a graphical user interface (GUI) framework. These states define the visual and interactive behavior of the image button, such as
whether it is pressed, released, disabled, or checked. Each state can be used to customize the appearance and functionality of the button in different scenarios.

State    Value    Description
(Hex)

LV_IMAGEBUTTON_STATE_RELEASED    0x00    The button is in its default,
unpressed state.

LV_IMAGEBUTTON_STATE_PRESSED    0x01    The button is currently being
pressed by the user.

LV_IMAGEBUTTON_STATE_DISABLED    0x02    The button is disabled and
does not respond to user
interactions.

LV_IMAGEBUTTON_STATE_CHECKED_RELEASED    0x03    The button is checked
(toggled on) and in its default,
unpressed state.

LV_IMAGEBUTTON_STATE_CHECKED_PRESSED    0x04    The button is checked and
currently being pressed by the
user.

LV_IMAGEBUTTON_STATE_CHECKED_DISABLED    0x05    The button is checked but
disabled, not responding to
interactions.

LV_IMAGEBUTTON_STATE_NUM    0x06    Represents the total number
of states available for the
image button.

LVGL Alignment Enums (lv_align_t)
The following table describes the alignment options available in the LVGL framework. These enums define how objects can be aligned relative to each other or to their parent containers. Each alignment
option specifies a particular position or orientation for an object within its layout.
Alignment Option    Value    Description

LV_ALIGN_DEFAULT    0    Default alignment

LV_ALIGN_TOP_LEFT    1    Align to the top-left corner

LV_ALIGN_TOP_MID    2    Align to the top-middle

LV_ALIGN_TOP_RIGHT    3    Align to the top-right corner

LV_ALIGN_BOTTOM_LEFT    4    Align to the bottom-left corner

LV_ALIGN_BOTTOM_MID    5    Align to the bottom-middle

LV_ALIGN_BOTTOM_RIGHT    6    Align to the bottom-right corner

LV_ALIGN_LEFT_MID    7    Align to the middle of the left side

LV_ALIGN_RIGHT_MID    8    Align to the middle of the right side

LV_ALIGN_CENTER    9    Align to the center

LV_ALIGN_OUT_TOP_LEFT    10    Align outside the top-left corner

LV_ALIGN_OUT_TOP_MID    11    Align outside the top-middle

LV_ALIGN_OUT_TOP_RIGHT    12    Align outside the top-right corner

LV_ALIGN_OUT_BOTTOM_LEFT    13    Align outside the bottom-left corner

LV_ALIGN_OUT_BOTTOM_MID    14    Align outside the bottom-middle

LV_ALIGN_OUT_BOTTOM_RIGHT    15    Align outside the bottom-right corner

LV_ALIGN_OUT_LEFT_TOP    16    Align outside the top of the left side

LV_ALIGN_OUT_LEFT_MID    17    Align outside the middle of the left side

LV_ALIGN_OUT_LEFT_BOTTOM    18    Align outside the bottom of the left side

LV_ALIGN_OUT_RIGHT_TOP    19    Align outside the top of the right side

LV_ALIGN_OUT_RIGHT_MID    20    Align outside the middle of the right side

Alignment Option    Value    Description

LV_ALIGN_OUT_RIGHT_BOTTOM    21    Align outside the bottom of the right side

LVGL Text Alignment Enums (lv_text_align_t)
The following table describes the text alignment options available in the LVGL framework. These enums define how text is aligned within its container, allowing for precise control over the text layout and
appearance.
Text Alignment Option    Value    Description

LV_TEXT_ALIGN_AUTO    0    Align text automatically

LV_TEXT_ALIGN_LEFT    1    Align text to the left

LV_TEXT_ALIGN_CENTER    2    Align text to the center

LV_TEXT_ALIGN_RIGHT    3    Align text to the right

LVGL Direction Enums (lv_dir_t)
The following table describes the direction enums available in the LVGL framework. These enums define the possible directions for scrolling or other directional operations within a graphical user interface.
Enum    Value (Hex)    Description

LV_DIR_NONE    0x00    No direction specified.

LV_DIR_LEFT    0x01    Direction is left.

LV_DIR_RIGHT    0x02    Direction is right.

LV_DIR_TOP    0x04    Direction is top.

LV_DIR_BOTTOM    0x08    Direction is bottom.

LV_DIR_HOR    0x03    Horizontal direction (left or right).

LV_DIR_VER    0x0C    Vertical direction (top or bottom).

LV_DIR_ALL    0x0F    All directions (horizontal and vertical).

LVGL Border Side Enums (lv_border_side_t)
The following table describes the border side enums available in the LVGL framework.
These enums define which sides a border should be drawn on. Values can be combined using bitwise OR.

Enum    Value    Description
(Hex)

LV_BORDER_SIDE_NONE    0x00    No border.

LV_BORDER_SIDE_BOTTOM    0x01    Border on the bottom side.

LV_BORDER_SIDE_TOP    0x02    Border on the top side.

LV_BORDER_SIDE_LEFT    0x04    Border on the left side.

LV_BORDER_SIDE_RIGHT    0x08    Border on the right side.

LV_BORDER_SIDE_FULL    0x0F    Borders on all sides (top, bottom, left, right).

LV_BORDER_SIDE_INTERNAL    0x10    Used for matrix-like objects (e.g., Button
matrix).

Flexbox Layout Options and Enumerations
The following tables describe various flexbox layout options and enumerations in a graphical user interface (GUI) framework. These options and enumerations control the arrangement, alignment, and
behavior of elements within a flex container, allowing for flexible and responsive layouts.

Flexbox Layout Options
The following table describes the flexbox layout options available in the LVGL framework. These options define how flex items are arranged within a flex container, providing control over the layout direction,
wrapping behavior, and alignment.
Option    Value    Description
(Hex)

LV_FLEX_COLUMN    0x01    Arrange the flex items in a column, stacking them
vertically.

LV_FLEX_WRAP    0x04    Allow the flex items to wrap onto multiple lines if there isn't
enough space.

LV_FLEX_REVERSE    0x08    Reverse the direction of the flex items within the container.

Flex Alignment Options (lv_flex_align_t)
The following table describes the flex alignment options available in the LVGL framework. These options define how flex items are aligned within their container, providing control over the distribution and
spacing of items.
Alignment    Value    Description
(Hex)

LV_FLEX_ALIGN_START    0x00    Align items to the start of the container.

LV_FLEX_ALIGN_END    0x01    Align items to the end of the container.

LV_FLEX_ALIGN_CENTER    0x02    Center items within the container.

LV_FLEX_ALIGN_SPACE_EVENLY    0x03    Distribute items evenly with equal space
around them.

Alignment    Value    Description
(Hex)

LV_FLEX_ALIGN_SPACE_AROUND    0x04    Distribute items evenly with equal space
around the outer edges.

LV_FLEX_ALIGN_SPACE_BETWEEN    0x05    Distribute items evenly with space only
between them.

Flex Flow Options (lv_flex_flow_t)
The following table describes the flex flow options available in the LVGL framework. These options define the direction in which flex items are arranged within a flex container, including row and column
layouts, as well as wrapping and reversing behaviors.
Flow    Value    Description
(Hex)

LV_FLEX_FLOW_ROW    0x00    Arrange items in a row.

LV_FLEX_FLOW_COLUMN    0x01    Arrange items in a column.

LV_FLEX_FLOW_ROW_WRAP    0x04    Arrange items in a row with wrapping.

LV_FLEX_FLOW_ROW_REVERSE    0x08    Arrange items in a reversed row.

LV_FLEX_FLOW_ROW_WRAP_REVERSE    0x0C    Arrange items in a reversed row with
wrapping.

LV_FLEX_FLOW_COLUMN_WRAP    0x05    Arrange items in a column with wrapping.

LV_FLEX_FLOW_COLUMN_REVERSE    0x09    Arrange items in a reversed column.

LV_FLEX_FLOW_COLUMN_WRAP_REVERSE    0x0D    Arrange items in a reversed column with
wrapping.

Scale modes (lv_scale_mode_t)
The following table describes the mode options available for Scale objects in LVGL.
Mode    Value    Description
(Hex)

LV_SCALE_MODE_HORIZONTAL_TOP
0x00    The scale will be horizontal and the
labels text aligned to the top.

LV_SCALE_MODE_HORIZONTAL_BOTTOM    0x01    The scale will be horizontal and the
labels text aligned to the bottom.

LV_SCALE_MODE_VERTICAL_LEFT    0x02    The scale will be vertical and the labels
text aligned to the left.

LV_SCALE_MODE_VERTICAL_RIGHT    0x04    The scale will be vertical and the labels
text aligned to the right.

LV_SCALE_MODE_ROUND_INNER    0x08    The scale will be round and the labels
text aligned to the inner side.

LV_SCALE_MODE_ROUND_OUTER    0x10    The scale will be round and the labels
text aligned to the outer side.

Label Long Mode Options (lv_label_long_mode_t)
The following table describes the long mode options available for labels in the LVGL framework. These options define how text that exceeds the label's width is handled, providing various ways to manage
and display long text content.
Mode    Value    Description
(Hex)

LV_LABEL_LONG_WRAP    0x00    Wrap lines longer than the object width
and expand the object height.

LV_LABEL_LONG_DOT    0x01    Write dots at the end if the text is too long.

LV_LABEL_LONG_SCROLL    0x02    Roll the text back and forth.

LV_LABEL_LONG_SCROLL_CIRCULAR    0x03    Roll the text circularly.

LV_LABEL_LONG_CLIP    0x04    Clip the text out of the object's size.

Keyboard Mode Enums (lv_keyboard_mode_t)
The following table describes the keyboard mode enums available in the LVGL framework. These enums define the different modes that a keyboard object can operate in, such as text input, special
characters, numeric input, and user-defined modes.
Keyboard Mode    Value Description

LV_KEYBOARD_MODE_TEXT_LOWER    0    Standard text input mode with lowercase
letters.

LV_KEYBOARD_MODE_TEXT_UPPER    1    Text input mode with uppercase letters.

LV_KEYBOARD_MODE_SPECIAL    2    Mode for inputting special characters.

LV_KEYBOARD_MODE_NUMBER    3    Numeric input mode.

LV_KEYBOARD_MODE_USER_1    4    User-defined mode 1.

LV_KEYBOARD_MODE_USER_2    5    User-defined mode 2.

LV_KEYBOARD_MODE_USER_3    6    User-defined mode 3.

LV_KEYBOARD_MODE_USER_4    7    User-defined mode 4.

Keyboard Key Enums (lv_key_t)
The following table describes the keyboard key enums available in the LVGL framework. These enums represent various keys that can be used to control a focused object via the lv_group_send function.
Each enum corresponds to a specific key, such as arrow keys, escape, delete, and other functional keys, allowing for navigation and interaction within the graphical user interface.
Enum Value    Value    Description

LV_KEY_UP    17    Up arrow key

LV_KEY_DOWN    18    Down arrow key

LV_KEY_RIGHT    19    Right arrow key

LV_KEY_LEFT    20    Left arrow key

LV_KEY_ESC    27    Escape key

LV_KEY_DEL    127    Delete key

LV_KEY_BACKSPACE    8    Backspace key

LV_KEY_ENTER    10    Enter key

LV_KEY_NEXT    9    Next key (Tab)

LV_KEY_PREV    11    Previous key

LV_KEY_HOME    2    Home key

LV_KEY_END    3    End key

Event Codes (lv_event_code_t)
The following table describes the event codes available in the LVGL framework. These codes represent various events that can occur within the graphical user interface, such as clicks, presses, releases,
and other interactions.
Event    Value    Description
(Hex)

LV_EVENT_ALL    0x00    Represents all events.

LV_EVENT_PRESSED    0x01    The object has been pressed.

LV_EVENT_PRESSING    0x02    The object is being pressed
continuously.

LV_EVENT_PRESS_LOST    0x03    The object is still pressed but the
cursor/finger slid off.

LV_EVENT_SHORT_CLICKED    0x04    The object was pressed for a short
period and released.

LV_EVENT_LONG_PRESSED    0x05    The object has been pressed for at
least long_press_time.

LV_EVENT_LONG_PRESSED_REPEAT    0x06    Called repeatedly after long_press_time.

LV_EVENT_CLICKED    0x07    Called on release if not scrolled.

LV_EVENT_RELEASED    0x08    Called when the object has been
released.

LV_EVENT_SCROLL_BEGIN    0x09    Scrolling begins.

LV_EVENT_SCROLL_THROW_BEGIN    0x0A    Scroll throw begins.

LV_EVENT_SCROLL_END    0x0B    Scrolling ends.

LV_EVENT_SCROLL    0x0C    Scrolling is in progress.

LV_EVENT_GESTURE    0x0D    A gesture is detected.

LV_EVENT_KEY    0x0E    A key is sent to the object.

LV_EVENT_ROTARY    0x0F    An encoder or wheel was rotated.

LV_EVENT_FOCUSED    0x10    The object is focused.

LV_EVENT_DEFOCUSED    0x11    The object is defocused.

LV_EVENT_LEAVE    0x12    The object is defocused but still
selected.

LV_EVENT_HIT_TEST    0x13    Perform advanced hit-testing.

LV_EVENT_INDEV_RESET    0x14    Input device has been reset.

LV_EVENT_HOVER_OVER    0x15    Input device hover over object.

LV_EVENT_HOVER_LEAVE    0x16    Input device hover leave object.

LV_EVENT_COVER_CHECK    0x17    Check if the object fully covers an
area.

LV_EVENT_REFR_EXT_DRAW_SIZE    0x18    Get the required extra draw area
around the object.

LV_EVENT_DRAW_MAIN_BEGIN    0x19    Starting the main drawing phase.

LV_EVENT_DRAW_MAIN    0x1A    Perform the main drawing.

LV_EVENT_DRAW_MAIN_END    0x1B    Finishing the main drawing phase.

LV_EVENT_DRAW_POST_BEGIN    0x1C    Starting the post draw phase.

LV_EVENT_DRAW_POST    0x1D    Perform the post draw phase.

LV_EVENT_DRAW_POST_END    0x1E    Finishing the post draw phase.

LV_EVENT_DRAW_TASK_ADDED    0x1F    Adding a draw task.

LV_EVENT_VALUE_CHANGED    0x20    The object's value has changed.

Event    Value    Description
(Hex)

LV_EVENT_INSERT    0x21    A text is inserted to the object.

LV_EVENT_REFRESH    0x22    Notify the object to refresh something.

LV_EVENT_READY    0x23    A process has finished.

LV_EVENT_CANCEL    0x24    A process has been cancelled.

LV_EVENT_CREATE    0x25    Object is being created.

LV_EVENT_DELETE    0x26    Object is being deleted.

LV_EVENT_CHILD_CHANGED    0x27    Child was removed, added, or its
size/position changed.

LV_EVENT_CHILD_CREATED    0x28    Child was created.

LV_EVENT_CHILD_DELETED    0x29    Child was deleted.

LV_EVENT_SCREEN_UNLOAD_START    0x2A    A screen unload started.

LV_EVENT_SCREEN_LOAD_START    0x2B    A screen load started.

LV_EVENT_SCREEN_LOADED    0x2C    A screen was loaded.

LV_EVENT_SCREEN_UNLOADED    0x2D    A screen was unloaded.

LV_EVENT_SIZE_CHANGED    0x2E    Object coordinates/size have changed.

LV_EVENT_STYLE_CHANGED    0x2F    Object's style has changed.

LV_EVENT_LAYOUT_CHANGED    0x30    The children position has changed due
to a layout recalculation.

LV_EVENT_GET_SELF_SIZE    0x31    Get the internal size of a widget.

LV_EVENT_INVALIDATE_AREA    0x32    Invalidate an area.

LV_EVENT_RESOLUTION_CHANGED    0x33    Resolution has changed.

LV_EVENT_COLOR_FORMAT_CHANGED    0x34    Color format has changed.

LV_EVENT_REFR_REQUEST    0x35    Refresh request.

LV_EVENT_REFR_START    0x36    Refresh start.

LV_EVENT_REFR_READY    0x37    Refresh ready.

LV_EVENT_RENDER_START    0x38    Render start.

LV_EVENT_RENDER_READY    0x39    Render ready.

LV_EVENT_FLUSH_START    0x3A    Flush start.

LV_EVENT_FLUSH_FINISH    0x3B    Flush finish.

LV_EVENT_FLUSH_WAIT_START    0x3C    Flush wait start.

LV_EVENT_FLUSH_WAIT_FINISH    0x3D    Flush wait finish.

LV_EVENT_VSYNC    0x3E    Vertical sync event.

LV_EVENT_LAST    0x3F    Number of default events.

LV_EVENT_PREPROCESS    0x8000    Process event before the class default
event processing.

Symbol Definitions (unicode from FontAwesome)
This table lists LVGL's built-in symbols derived from FontAwesome icons, represented as UTF-8 encoded strings for consistent UI elements:
Symbol    Unicode Sequence    Icon

LV_SYMBOL_AUDIO    "\xEF\x80\x81"

LV_SYMBOL_VIDEO    "\xEF\x80\x88"

LV_SYMBOL_LIST    "\xEF\x80\x8B"

LV_SYMBOL_OK    "\xEF\x80\x8C"

LV_SYMBOL_CLOSE    "\xEF\x80\x8D"

LV_SYMBOL_POWER    "\xEF\x80\x91"

LV_SYMBOL_SETTINGS    "\xEF\x80\x93"

LV_SYMBOL_HOME    "\xEF\x80\x95"

LV_SYMBOL_DOWNLOAD    "\xEF\x80\x99"

LV_SYMBOL_DRIVE    "\xEF\x80\x9C"

LV_SYMBOL_REFRESH    "\xEF\x80\xA1"

LV_SYMBOL_MUTE    "\xEF\x80\xA6"

LV_SYMBOL_VOLUME_MID    "\xEF\x80\xA7"

LV_SYMBOL_VOLUME_MAX    "\xEF\x80\xA8"

LV_SYMBOL_IMAGE    "\xEF\x80\xBE"

LV_SYMBOL_TINT    "\xEF\x81\x83"

LV_SYMBOL_PREV    "\xEF\x81\x88"

Symbol    Unicode Sequence    Icon

LV_SYMBOL_PLAY    "\xEF\x81\x8B"

LV_SYMBOL_PAUSE    "\xEF\x81\x8C"

LV_SYMBOL_STOP    "\xEF\x81\x8D"

LV_SYMBOL_NEXT    "\xEF\x81\x91"

LV_SYMBOL_EJECT    "\xEF\x81\x92"

LV_SYMBOL_LEFT    "\xEF\x81\x93"

LV_SYMBOL_RIGHT    "\xEF\x81\x94"

LV_SYMBOL_PLUS    "\xEF\x81\xA7"

LV_SYMBOL_MINUS    "\xEF\x81\xA8"

LV_SYMBOL_EYE_OPEN    "\xEF\x81\xAE"

LV_SYMBOL_EYE_CLOSE    "\xEF\x81\xB0"

LV_SYMBOL_WARNING    "\xEF\x81\xB1"

LV_SYMBOL_SHUFFLE    "\xEF\x81\xB4"

LV_SYMBOL_UP    "\xEF\x81\xB7"

LV_SYMBOL_DOWN    "\xEF\x81\xB8"

LV_SYMBOL_LOOP    "\xEF\x81\xB9"

LV_SYMBOL_DIRECTORY    "\xEF\x81\xBB"

LV_SYMBOL_UPLOAD    "\xEF\x82\x93"

LV_SYMBOL_CALL    "\xEF\x82\x95"

LV_SYMBOL_CUT    "\xEF\x83\x84"

LV_SYMBOL_COPY    "\xEF\x83\x85"

LV_SYMBOL_SAVE    "\xEF\x83\x87"

LV_SYMBOL_BARS    "\xEF\x83\x89"

LV_SYMBOL_ENVELOPE    "\xEF\x83\xA0"

LV_SYMBOL_CHARGE    "\xEF\x83\xA7"

LV_SYMBOL_PASTE    "\xEF\x83\xAA"

LV_SYMBOL_BELL    "\xEF\x83\xB3"

LV_SYMBOL_KEYBOARD    "\xEF\x84\x9C"

LV_SYMBOL_GPS    "\xEF\x84\xA4"

LV_SYMBOL_FILE    "\xEF\x85\x9B"

LV_SYMBOL_WIFI    "\xEF\x87\xAB"

LV_SYMBOL_BATTERY_FULL    "\xEF\x89\x80"

LV_SYMBOL_BATTERY_3    "\xEF\x89\x81"

LV_SYMBOL_BATTERY_2    "\xEF\x89\x82"

LV_SYMBOL_BATTERY_1    "\xEF\x89\x83"

LV_SYMBOL_BATTERY_EMPTY    "\xEF\x89\x84"

LV_SYMBOL_USB    "\xEF\x8A\x87"

LV_SYMBOL_BLUETOOTH    "\xEF\x8A\x93"

LV_SYMBOL_TRASH    "\xEF\x8B\xAD"

LV_SYMBOL_EDIT    "\xEF\x8C\x84"

LV_SYMBOL_BACKSPACE    "\xEF\x95\x9A"

LV_SYMBOL_SD_CARD    "\xEF\x9F\x82"

LV_SYMBOL_NEW_LINE    "\xEF\xA2\xA2"

LV_SYMBOL_DUMMY    "\xEF\xA3\xBF"
