<!-- Annex32 manuale 2.99.29, sezione "LVGL.LOAD_FONT path$, fontnum" (testo verbatim, immagini omesse) -->

LVGL.LOAD_FONT path$, fontnum

Description: Loads a font from a file.

Arguments:

   - path$: File path of the font.
   - fontnum: Font index (from 100 to 103).

Return: None.

LVGL Command: lv_binfont_create()

Notes: The fonts are loaded from file and must be in .bin format converted using the LVGL Online Font Converter

LVGL.SET_FONT obj, fontnum [,style_selector]
Description: Sets the font of an object.

Arguments:

   - obj: Object to set font for.
   - fontnum: Font number.
   - style_selector: Optional state to set font for. (lv_state_t) and (lv_part_t)

Font Numbers:

   -   1 : unascii 8px
   -   2 : unascii 16px
   -   8 : montserrat 8
   -   10 : montserrat 10
   -   12 : montserrat 12
   -   14 : montserrat 14
   -   16 : montserrat 16
   -   18 : montserrat 18
   -   20 : montserrat 20
   -   30 : montserrat 30
   -   100 : loaded font 100
   -   101 : loaded font 101
   -   102 : loaded font 102
   -   103 : loaded font 103

Return: None.

LVGL Command: lv_obj_set_style_text_font()

LVGL.SET_BG_ANGLES obj, start, end

Description: Sets the background angles of an arc object.

Arguments:

   - obj: Arc object.
   - start: Start angle.
   - end: End angle.

Return: Object type.

LVGL Command: lv_arc_set_bg_angles()

LVGL.SET_BG_COLOR obj, col_bg [, style_selector]
Description: Sets the background color of an object.

Arguments:

   - obj: Object to set background color for.
   - col_bg: Background color.
   - style_selector: Optional state to set background color for. (lv_state_t) and (lv_part_t)

Return: None.

LVGL Command: lv_obj_set_style_bg_color()

LVGL.SET_BG_OPA obj, val [, style_selector]

Description: Sets the background opacity of an object.

Arguments:

   - obj: Object to set background opacity for.
   - val: Background opacity value (from 0=transparent to 255=cover).
   - style_selector: Optional state to set background opacity for. (lv_state_t) and (lv_part_t)

Return: None.

LVGL Command: lv_obj_set_style_bg_opa()

LVGL.SET_BG_COLOR_GRADIENT obj, col_start, col_end, dir [, style_selector] [, start_gradiant] [, end_gradiant]

Description: Sets a background color gradient for an object. The gradient smoothly transitions from the starting color (col_start) to the ending color (col_end), according to the specified direction and
gradient stop positions.

Arguments:

   - obj: Object to set the background gradient for.
   - col_start: The starting color of the gradient.
   - col_end : The ending color of the gradient.
   - dir : Gradient direction
             - 0 = none (no gradient, solid background only)
             - 1 = vertical (top → bottom)
             - 2 = horizontal (left → right)
   - style_selector: Optional state to set background color for. (lv_state_t) and (lv_part_t).
   - start_gradient (optional, default = 0): Position of the starting point of the gradient (in percentage of the fill area). Defines where the col_start color begins (0 = at the very beginning of the fill, 255 =
     end).
   - end_gradient (optional, default = 255): Position of the ending point of the gradient (in percentage of the fill area). Defines where the col_end color is fully reached.

Return: None.

LVGL Command: lv_obj_set_style_bg_color(), lv_obj_set_style_bg_grad_color(), lv_obj_set_style_bg_grad_dir(), lv_obj_set_style_bg_main_stop(), lv_obj_set_style_bg_grad_stop

LVGL.SET_BG_OPA_GRADIENT    obj, opa_start, opa_end, dir [, style_selector]

Description: Sets a background opacity gradient for an object.

Arguments:

   -   obj: The object to set the background opacity gradient for.
   -   opa_start: The starting opacity value (from 0=transparent to 255=cover).
   -   opa_end: The ending opacity value (from 0=transparent to 255=cover).
   -   dir : Gradient direction (0 = none, 1 = vertical, 2 = horizontal)
   -   style_selector: Optional state to set background opacity for. (lv_state_t) and (lv_part_t)

Return: None.

LVGL Command: lv_obj_set_style_bg_opa(), lv_obj_set_style_bg_grad_opa(), lv_obj_set_style_bg_grad_dir()

LVGL.SET_BORDER_COLOR obj, color [, style_selector]

Description: Sets the border color of an object.

Arguments:

   - obj: Object to set border color for.
   - color: Border color.
   - style_selector: Optional state to set border color for. (lv_state_t) and (lv_part_t)

Return: None.

LVGL Command: lv_obj_set_style_border_color()

LVGL.SET_BORDER_SIDE obj, side [, style_selector]

Description: Sets the border side for an object.

Arguments:

   - obj: Object to set border side for.
   - side: Border side value (lv_border_side_t).
   - style_selector: Optional state to set border side for. (lv_state_t) and (lv_part_t)

Return: None.

LVGL Command: lv_obj_set_style_border_side()

LVGL.SET_BORDER_WIDTH obj, width [, style_selector]

Description: Sets the border width for an object.

Arguments:

   - obj: Object to set border width for.
   - width: Border width value.
   - style_selector: Optional state to set border width for. (lv_state_t) and (lv_part_t)

Return: None.

LVGL Command: lv_obj_set_style_border_width()

LVGL.SET_OUTLINE_COLOR obj, color [, style_selector]

Description: Sets the outline color of an object; the outline is drawn around the object, outside its border.

Arguments:

   - obj: Object to set outline color for.
   - color: Outline color.
   - style_selector: Optional state to set border color for. (lv_state_t) and (lv_part_t)

Return: None.

LVGL Command: lv_obj_set_style_outline_color()

LVGL.SET_OUTLINE_WIDTH obj, width [, style_selector]

Description: Sets the outline width (thickness) of an object

Arguments:

   - obj: Object to set outline width for.
   - width: Outline width value in pixels.
   - style_selector: Optional state to set border width for. (lv_state_t) and (lv_part_t)

Return: None.

LVGL Command: lv_obj_set_style_outline_width()

LVGL.SET_OUTLINE_PAD obj, pad [, style_selector]

Description: Sets the outline pad of an object.

Arguments:

   - obj: Object to set border width for.
   - pad: Outline padding value in pixels.
   - style_selector: Optional state to set border width for. (lv_state_t) and (lv_part_t)

Return: None.

LVGL Command: lv_obj_set_style_outline_pad()

LVGL.SET_CLIP_CORNER obj, val [, style_selector]

Description: Sets the clip corner for an object.

Arguments:

   - obj: Object to set clip corner for.
   - val: Clip corner flag (1 for true, 0 for false).
   - style_selector: Optional state to set clip corner for. (lv_state_t) and (lv_part_t)

Return: None.

LVGL Command: lv_obj_set_style_clip_corner()

Note: Enable to clip the overflowed content on the rounded corner. Can be true (1) or false (0).

LVGL.SET_ARC_COLOR obj, color [, style_selector]
Description: Sets the color of an ARC object. This command is oriented for ARC, SPINNER, and SCALE objects.

Arguments:

   - obj: Object to set arc color for.
   - color: Arc color.
   - style_selector: Optional state to set arc color for. (lv_state_t) and (lv_part_t)

Return: None.

LVGL Command: lv_obj_set_style_arc_color()

LVGL.SET_ARC_OPA obj, val [, style_selector]
Description: Sets the opacity of an ARC object. This command is oriented for ARC, SPINNER, and SCALE objects.

Arguments:

   - obj: Object to set arc opacity for.
   - val: Opacity value (from 0=transparent to 255=cover).
   - style_selector: Optional state to set arc opacity for. (lv_state_t) and (lv_part_t)

Return: None.

LVGL Command: lv_obj_set_style_arc_opa()

LVGL.SET_LINE_COLOR obj, color [, style_selector]

Description: Sets the color of an object. This command tries to be generic and should cover all objects, including LED.

Arguments:

   - obj: Object to set color for.
   - color: Color value. The effect depends on the object type:
            - For LED: Sets the color of the LED (lv_led_set_color()).
            - For other objects: Sets the lv_obj_set_style_line_color property.
   - style_selector: Optional state to set color for. (lv_state_t) and (lv_part_t)

Return: Object type.

LVGL Commands: lv_obj_set_style_arc_color(), lv_obj_set_style_line_color(), lv_led_set_color()

LVGL.SET_LINE_OPA obj, val [, style_selector]

Description: Sets the opacity of an object. This command tries to be generic and should cover all objects.

Arguments:

   - obj: Object to set opacity for.
   - val: Opacity value (from 0=transparent to 255=cover).

   - style_selector: Optional state to set opacity for. (lv_state_t) and (lv_part_t)

Return: Object type.

LVGL Commands: lv_obj_set_style_line_opa()

LVGL.SET_OUTLINE_COLOR obj, color [, style_selector]

Description: Sets the outline color of an object

Arguments:

   - obj: Object to set outline color for.
   - color: Outline color.
   - style_selector: Optional state to set opacity for. (lv_state_t) and (lv_part_t)

Return: None.

LVGL Command: lv_obj_set_style_outline_color()

LVGL.SET_OUTLINE_WIDTH obj, width[, style_selector]

Description: Sets the outline thickness (in pixels) for an object.

Arguments:

   - obj: Object to set outline color for.
   - width: Outline thickness in pixels.
   - style_selector: Optional state to set opacity for. (lv_state_t) and (lv_part_t)

Return: None.

LVGL Command: lv_obj_set_style_outline_width()

LVGL.SET_OUTLINE_PAD obj, pad[, style_selector]

Description: Sets the outline padding (in pixels) for an object. Padding defines the distance between the object’s bounding box and the outline rectangle.

Arguments:

   - obj: Object to set outline color for.
   - pad: Padding in pixels between the object and its outline.
   - style_selector: Optional state to set opacity for. (lv_state_t) and (lv_part_t)

Return: None.

LVGL Command: lv_obj_set_style_outline_pad()

LVGL.SET_FLEX_ALIGN obj, main, cross, track_cross

Description: Sets the flex alignment for an object.

Arguments:

   -   obj: Object to set flex alignment for.
   -   main: Alignment for the main axis (lv_flex_align_t).
   -   cross: Alignment for the cross axis (lv_flex_align_t).
   -   track_cross: Alignment for the track cross (lv_flex_align_t).

Return: None.

LVGL Command: lv_obj_set_flex_align()

Link to LVGL Official DOC

LVGL.SET_FLEX_FLOW obj, flex_flow

Description: Sets the flex flow for an object.

Arguments:

   - obj: Object to set flex flow for.
   - flex_flow: Flex flow value (lv_flex_flow_t).

Return: None.

LVGL Command: lv_obj_set_flex_flow()

Link to LVGL Official DOC

LVGL.SET_HEIGHT obj, h [, style_selector]

Description: Sets the height of an object.

Arguments:

   - obj: Object to set height for.
   - h: Height.
   - style_selector: Optional state to set background color for. (lv_state_t) and (lv_part_t)

Return: None.

LVGL Command: lv_obj_set_style_height()

LVGL.SET_IMAGE_OPA obj, val [, style_selector]

Description: Sets the opacity of an image.

Arguments:

   - obj: Image to set opacity for.
   - val: Opacity value (from 0=transparent to 255=cover).
   - style_selector: Optional state to set image opacity for. (lv_state_t) and (lv_part_t)

Return: None.

LVGL Command: lv_obj_set_style_img_opa()

LVGL.SET_IMAGE_RECOLOR obj, color [, style_selector]

Description: Sets the image recolor of an object.

Arguments:

   - obj: Object to set image recolor for.
   - color: Recolor value.
   - style_selector: Optional state to set image recolor for. (lv_state_t) and (lv_part_t)

Return: None.

LVGL Command: lv_obj_set_style_image_recolor()

LVGL.SET_IMAGE_RECOLOR_OPA obj, val [, style_selector]

Description: Sets the image recolor opacity of an object.

Arguments:

   - obj: Object to set image recolor opacity for.
   - val: Recolor opacity value (from 0=transparent to 255=cover).
   - style_selector: Optional state to set image recolor opacity for. (lv_state_t) and (lv_part_t)

Return: None.

LVGL Command: lv_obj_set_style_image_recolor_opa()

LVGL.SET_LAYER obj, layer
Description: Moves an object to a specified layer.

Arguments:

   - obj: Object to move.
   - layer: Layer index or special value:
            - 1000 for foreground
            - -1000 for background
            - -9999 bottom layer
            - 9999 top layer
            - 10000 sys layer

Return: None.

LVGL Commands: lv_obj_move_foreground(), lv_obj_move_background(), lv_obj_move_to_index(), lv_obj_set_parent()

LVGL.SET_LENGTH obj, val [, style_selector]

Description: Sets the length for an object.

Arguments:

   - obj: Object to set length for.
   - val: Length value.
   - style_selector: Optional state to set length for. (lv_state_t) and (lv_part_t)

Return: None.

LVGL Command: lv_obj_set_style_length()

LVGL.SET_LINE_ROUNDED obj, val [, style_selector]
Description: Sets whether the line is rounded for an object.

Arguments:

   - obj: Object to set line rounded for.
   - val: Line rounded flag (1 for true, 0 for false).
   - style_selector: Optional state to set line rounded for. (lv_state_t) and (lv_part_t)

Return: None.

LVGL Command: lv_obj_set_style_line_rounded()

LVGL.SET_LINE_WIDTH obj, val [, style_selector]
Description: Sets the line width for an object.

Arguments:

   - obj: Object to set line width for.
   - val: Line width value.
   - style_selector: Optional state to set line width for. (lv_state_t) and (lv_part_t)

Return: None.

LVGL Command: lv_obj_set_style_line_width()

LVGL.SET_MARGIN obj, top, [,bottom [,left [,right [,vert [,horiz [, style_selector]]]]]]

Description: Sets the margin for an object.

Arguments:

   -   obj: Object to set margin for.
   -   top: Top margin value.
   -   bottom: Optional bottom margin value.
   -   left: Optional left margin value.
   -   right: Optional right margin value.
   -   vert: Optional vertical margin value.

   - horiz: Optional horizontal margin value.
   - style_selector: Optional state to set margin for. (lv_state_t) and (lv_part_t)

Return: None.

LVGL Commands: lv_obj_set_style_margin_top(), lv_obj_set_style_margin_bottom(), lv_obj_set_style_margin_left(), lv_obj_set_style_margin_right(), lv_obj_set_style_margin_ver(), lv_obj_set_style_margin_hor()

Link to LVGL Official DOC

LVGL.SET_MODE obj, val

Description: Sets the mode for an object. The mode can vary depending on the type of the object.

Arguments:

   - obj: Object to set mode for.
   - val: Mode value. The acceptable values depend on the object type:
            - For Scale: Set how the scale is shown (lv_scale_mode_t):
■ 0x00: The scale will be horizontal and the labels text aligned to the top.
■ 0x01: The scale will be horizontal and the labels text aligned to the bottom.
■ 0x02: The scale will be vertical and the labels text aligned to the left.
■ 0x04: The scale will be vertical and the labels text aligned to the right.
■ 0x08: The scale will be round and the labels text aligned to the inner side.
■ 0x10: The scale will be round and the labels text aligned to the outer side.
            - For Keyboard: Set how the keyboard is shown (lv_keyboard_mode_t):
■ 0: Lowercase text input mode.
■ 1: Uppercase text input mode.
■ 2: Special characters input mode.
■ 3: Numeric input mode.
            - For Label: Set the long mode (lv_label_long_mode_t):
■ 0: Wrap lines longer than the object width and expand the object height.
■ 1: Write dots at the end if the text is too long.
■ 2: Roll the text back and forth.
■ 3: Roll the text circularly.
■ 4: Clip the text out of the object's size.
            - For Text Area: Set the line mode:
■ 0: Multi-line text input mode.
■ 1: Single-line text input mode.
            - For Spinbox: Set spinbox rollover function:
■ 0: Disable the rollover mode.
■ 1: Enable the rollover mode.

Return: Object type.

LVGL Commands: lv_scale_set_mode(), lv_keyboard_set_mode(), lv_label_set_long_mode(), lv_textarea_set_one_line(), lv_spinbox_set_rollover()

LVGL.SET_PAD obj, top, [,bottom [,left [,right [,vert [,horiz [,row [,column [, style_selector]]]]]]]]

Description: Sets the padding for an object.

Arguments:

   -   obj: Object to set padding for.
   -   top: Top padding value.
   -   bottom: Optional bottom padding value.
   -   left: Optional left padding value.
   -   right: Optional right padding value.
   -   vert: Optional vertical padding value.
   -   horiz: Optional horizontal padding value.
   -   row: Optional row padding value.
   -   column: Optional column padding value.
   -   style_selector: Optional state to set padding for. (lv_state_t) and (lv_part_t)

Return: None.

LVGL Commands: lv_obj_set_style_pad_top(), lv_obj_set_style_pad_bottom(), lv_obj_set_style_pad_left(), lv_obj_set_style_pad_right(), lv_obj_set_style_pad_ver(), lv_obj_set_style_pad_hor(),
lv_obj_set_style_pad_row(), lv_obj_set_style_pad_column()

Link to LVGL Official DOC

LVGL.SET_PAD_GAP obj, val [, style_selector]

Description: Sets the padding gap for an object.

Arguments:

   - obj: Object to set padding gap for.
   - val: Padding gap value.
   - style_selector: Optional state to set padding gap for. (lv_state_t) and (lv_part_t)

Return: None.

LVGL Command: lv_obj_set_style_pad_gap()

LVGL.SET_POS obj, x, y

Description: Sets the position of an object.

Arguments:

   - obj: Object to set position for.
   - x: X position.
   - y: Y position.

Return: None.

LVGL Command: lv_obj_set_pos()

Link to LVGL Official DOC

LVGL.GET_X [(] obj [)]

Description: Returns the X position of an object.

Arguments:

   - obj: Object to get position for.

Return: None.

LVGL Command: lv_obj_get_x_aligned()

LVGL.GET_Y [(] obj [)]

Description: Returns the Y position of an object.

Arguments:

   - obj: Object to get position for.

Return: None.

LVGL Command: lv_obj_get_y_aligned()

LVGL.GET_WIDTH [(] obj [)]

Description: Returns the width of an object.

Arguments:

   - obj: Object to get width for.

Return: None.

LVGL Command: lv_obj_get_width()

LVGL.GET_HEIGHT [(] obj [)]

Description: Returns the height of an object.

Arguments:

   - obj: Object to get height for.

Return: None.

LVGL Command: lv_obj_get_height()

LVGL.PCT [(] val [)]

Description: Encodes a percentage value so LVGL knows to interpret it as a relative size or position rather than an absolute pixel value. This allows UI elements to scale dynamically based on the size of
their parent container.

Arguments:

   - val: A non-negative integer value representing the percentage (e.g., 50 = 50%). Values greater than 100 are allowed and indicate that the object should be larger than its parent (e.g., 150 = 150% of
     the parent size).

Return: Returns an encoded number that stores the percentage value. LVGL recognizes and processes it as a percentage of the parent object's size.

LVGL Command: lv_pct()

LVGL.SET_RANGE obj, start, end

Description: Sets the range of an object. This command covers the following objects: Arc, Slider, Bar, Scale, Chart, Spinbox.

Arguments:

   - obj: Object to set range for.
   - start: Start value.
   - end: End value.

Return: Object type.

LVGL Commands: lv_arc_set_range(), lv_slider_set_range(), lv_bar_set_range(), lv_scale_set_range()

LVGL.SET_RADIUS obj, val [, style_selector]

Description: Sets the radius for an object.

Arguments:

   - obj: Object to set radius for.
   - val: Radius value.
   - style_selector: Optional state to set radius for. (lv_state_t) and (lv_part_t)

Return: None.

LVGL Command: lv_obj_set_style_radius()

LVGL.SET_ROTATION obj, angle

Description: Sets the offset rotation of an ARC or SCALE object.

Arguments:

   - obj: Object to set rotation for.
   - angle: Rotation value (°). The angular offset from the 3 o'clock position (clockwise).

Return: Object type.

LVGL Commands: lv_arc_set_rotation(), lv_scale_set_rotation()

LVGL.SET_SCROLL_DIR obj, scroll_dir

Description: Sets the scroll direction for an object.

Arguments:

   - obj: Object to set scroll direction for.
   - scroll_dir: Scroll direction (1 for vertical, 2 for horizontal, 3 for all, 0 for none).

Return: None.

LVGL Command: lv_obj_set_scroll_dir()

LVGL.SET_SIZE obj, w, h

Description: Sets the actual size (width and height) of an object. This directly changes the object’s bounding box in the layout.

Arguments:

   - obj: Object to set size for.
   - w: Width.
   - h: Height.

Return: None.

LVGL Command: lv_obj_set_size()

Notes:

   - This defines the explicit, physical size of the object.
   - Overrides auto-sizing behavior (e.g., if the object normally adjusts to its content, this forces it to fixed dimensions).
   - Useful when you want to fully control an object’s geometry.

Link to LVGL Official DOC

LVGL.SET_STYLE_SIZE obj, w, h [, style_selector]
Description: Sets the style-based size of an object. Unlike SET_SIZE, this doesn’t directly resize the object, but applies a style property that can adjust its width/height depending on the part/state
defined.

Arguments:

   -   obj: Object to set size for.
   -   w: Width.
   -   h: Height.
   -   style_selector: Optional state to set size for. (lv_state_t) and (lv_part_t)

Return: None.

LVGL Command: lv_obj_set_style_size()

Notes:

   - Used when you want sizes to be theme- or state-dependent (e.g., different widget part sizes in pressed vs. released states).
   - Typically applied to internal parts of complex widgets (like a LV_BTN indicator, scrollbar width, or knob size on a slider).
   - Since this is style-driven, the value can be overridden by other style layers or themes.

LVGL.SET_TEXT obj, str$

Description: Sets the text of an object. It works for the following objects:

   -   Button (including the buttons in the LIST)
   -   Checkbox / Radio
   -   Label (including the text in the LIST
   -   Textarea
   -   Dropdown : set the text of the options (text separated by ‘\n’ )
   -   Roller : set the text of the options (text separated by ‘\n’ )
   -   Scale : set the text of the scale labels (texts separated by ‘,’ )

Arguments:

   - obj: Object to set text for.
   - str$: Text to set.

Return: Object type.

LVGL Commands: lv_label_set_text(), lv_checkbox_set_text(), lv_textarea_set_text(), lv_dropdown_set_options(), lv_roller_set_options(), lv_scale_set_text_src()

LVGL.SET_TEXT_ALIGN obj, align

Description: Sets the text alignment of an object.

Arguments:

   - obj: Object to set text alignment for.
   - align: Text alignment value (lv_text_align).

Return: None.

LVGL Command: lv_obj_set_style_text_align()

LVGL.SET_TEXT_COLOR obj, color [, style_selector]

Description: Sets the text color of an object.

Arguments:

   - obj: Object to set text color for.
   - color: Text color.
   - style_selector: Optional state to set text color for. (lv_state_t) and (lv_part_t)

Return: None.

LVGL Command: lv_obj_set_style_text_color()

LVGL.SET_TRANSFORM_PIVOT obj, x, y [, style_selector]

Description: Sets the transformation pivot of an object.

Arguments:

   -   obj: Object to set transformation pivot for.
   -   x: X pivot value.
   -   y: Y pivot value.
   -   style_selector: Optional state to set transformation pivot for. (lv_state_t) and (lv_part_t)

Return: None.

LVGL Commands: lv_obj_set_style_transform_pivot_x(), lv_obj_set_style_transform_pivot_y()

LVGL.SET_IMAGE_PIVOT obj, x, y

Description: Set the rotation center of the image.

Arguments:

   - obj: Image object to set the rotation center for.
   - x: X pivot value.
   - y: Y pivot value.

Return: None.

LVGL Commands: lv_image_set_pivot()

LVGL.SET_TRANSFORM_ROTATION obj, angle [, style_selector]

Description: Sets the transformation angle of an object.

Arguments:

   - obj: Object to set transformation angle for.
   - angle: Angle value (resolution 0.1°).
   - style_selector: Optional state to set transformation angle for. (lv_state_t) and (lv_part_t)

Return: None.

LVGL Command: lv_obj_set_style_transform_rotation()

LVGL.SET_TRANSFORM_SCALE obj, x, y [, style_selector]
Description: Sets the transformation scale of an object.

Arguments:

   -   obj: Object to set transformation scale for.
   -   x: X scale value.
   -   y: Y scale value.
   -   style_selector: Optional state to set transformation scale for. (lv_state_t) and (lv_part_t)

Return: None.

LVGL Commands: lv_obj_set_style_transform_scale_x(), lv_obj_set_style_transform_scale_y()

Notes: The value 256 (or LV_SCALE_NONE) means normal size, 128 half size, 512 double size, and so on.

LVGL.SET_VALUE obj, val [, anim = 1]

Description: Sets the value of an object. The value can vary depending on the type of the object.

Arguments:

   - obj: Object to set value for.
   - val: Value to set.
   - anim: Optional animation flag (1 for animated, 0 for immediate); defaults to 1

For specific objects:

   -   Slider: Set the value with the optional animation flag.
   -   Arc: Set the value.
   -   Bar: Set the value with the optional animation flag.
   -   LED:
             - 0: LED off.
             - 1: LED on.
             - 2: LED toggle.
             - Other values: Set luminosity (from 3 to 255).
   -   Roller: Set the selected option with the optional animation flag.
   -   Dropdown: Set the selected option.
   -   ImageButton: Set the state.
   -   Spinbox: Set the value.
   -   Checkbox: Set the value.
   -   Radio: Set the value.
   -   Switch: Set the value.

Return: Object type.

LVGL Commands: lv_slider_set_value(), lv_arc_set_value(), lv_bar_set_value(), lv_led_on(), lv_led_off(), lv_led_toggle(), lv_led_set_brightness(), lv_roller_set_selected(), lv_dropdown_set_selected(),
lv_imagebutton_set_state()

LVGL.SET_WIDTH obj, w [, style_selector]

Description: Sets the width of an object.

Arguments:

   - obj: Object to set width for.
   - w: Width.
   - style_selector: Optional state to set background color for. (lv_state_t) and (lv_part_t)

Return: None.

LVGL Command: lv_obj_set_style_width()

LVGL.SPRITE.PUSH canvas_obj, sprite_num [, x [, y]]
Description: Push (copy) a sprite object, defined in the TFT library, into a canvas object. If the dimensions of the canvas and the sprite differ, only the overlapping portion (relative size) will be copied. By
default, the sprite is copied starting from the top-left corner of the canvas. However, this behavior can be modified using the optional x and y arguments to specify the starting position.
This command allows you to draw graphics (such as lines, circles, etc.) using TFT.xxx functions within sprites and then transfer the resulting image into LVGL.

Arguments:

   - canvas_obj: Canvas object where the sprite will be copied

   - sprite_num : Sprite object number (from 0 to 9) as defined in the TFT library.
   - [x]: Optional X position.
   - [y]: Optional Y position.

Return: None.

LVGL Commands: lv_canvas_get_image(),lv_obj_invalidate()

LVGL.SWAP obj, obj_base

Description: Swaps the positions of two objects.

Arguments:

   - obj: First object.
   - obj_base: Second object.

Return: None.

LVGL Command: lv_obj_swap()

LVGL.VISIBLE obj, vis
Description: Sets the visibility of an object.

Arguments:

   - obj: Object to set visibility for.
   - vis: Visibility flag (1 for visible, 0 for hidden).

Return: None.

LVGL Command: lv_obj_update_flag()

LVGL.RGB [(] red, green, blue) [)]

Description: Combines the RGB components into a single value.

Arguments:

   - red: Red color component (from 0 to 255).
   - green: Green color component (from 0 to 255).
   - blue: Blue color component (from 0 to 255).

Return: Combined RGB888 color.

LVGL Command: N/A

LVGL.MOUSE_ENABLE

Description: Creates a mouse pointer object. The mouse pointer is actually a purple arrow. The “mouse” position and status can then be set using the commands LVGL.MOUSEMOVE

Arguments: None.

Return: None.

LVGL Commands: lv_indev_create(), lv_indev_set_type(), lv_indev_set_cursor(), lv_indev_set_read_cb()

LVGL.MOUSEMOVE mouse_x, mouse_y, mouse_z

Description: Sets the position of the “mouse”.

Arguments: None.m

   - mouse_x: X position of the mouse.
   - mouse_y: Y position of the mouse.
   - mouse_z: button of the mouse (0 = released, 1 = pressed)

Return: None.

LVGL Command: None.

LVGL.MOUSE_CURSOR

Description: Returns the mouse cursor object. Can be used to hide / show or modify the default mouse pointer.

Arguments: None

Return: Mouse cursor object.

LVGL Command: N/A

LVGL.KEYBOARD_ENABLE

Description: Initializes a keyboard functionality permitting to send keystrokes from an external hardware keyboard to LVGL objects. The keystrokes can be sent using the command
LVGL.SET_KEYBOARD_KEY.

Arguments: None.

Return: None.

LVGL Commands: lv_indev_create(), lv_indev_set_type(), lv_indev_set_cursor(), lv_indev_set_read_cb()

LVGL.SET_KEYBOARD_KEY key

Description: Sends a keystroke to the active object.

Arguments:

   - key: ASCII code of the key to be sent; 0 means no key pressed.

Return: None.

LVGL Command: None.

LVGL.SET_KEYBOARD_GROUP group

Description: Sets the group of objects that will receive keystrokes sent using the command LVGL.SET_KEYBOARD_KEY. The active object in the group will receive the keystrokes.

Arguments: None.

Return: None.

LVGL Command: lv_indev_set_group()

LVGL.ENCODER_ENABLE

Description: Enables the encoder input functionality, allowing pulses from an external rotary encoder to be forwarded to LVGL for use with focusable objects and groups. The pulses are typically injected
using the LVGL.SET_ENCODER_PULSES command. Internally initializes the encoder input handling so that subsequent encoder pulses can drive focus/navigation in LVGL widgets.

Arguments: None.

Return: None.

LVGL Commands: TBD

LVGL.SET_ENCODER_PULSES nb_pulses

Description: Sends a relative encoder movement to the currently active LVGL group or focused object, simulating pulses coming from a rotary encoder. A positive value simulates clockwise (next)
movement, and a negative value simulates counter‑clockwise (previous) movement.

Arguments:

     - nb_pulses: Signed integer indicating how many encoder pulses to inject; positive for forward/next navigation, negative for backward/previous navigation, 0 means no movement.

Return: None.

LVGL Command: None.

LVGL.SET_ENCODER_GROUP group

Description: Sets the encoder input target group, so that encoder pulses sent with LVGL.SET_ENCODER_PULSES are routed to the focusable objects inside this group. The currently focused object in the
selected group will receive and react to the encoder navigation events.

Arguments: None.

Return: None.

LVGL Command: lv_indev_set_group()

LVGL.SET_IMAGE_SRC obj, src$
Or

LVGL.SET_IMAGE_SRC obj, ref

Description: Sets the source of an image object (obj) to display either an icon or an image.

Arguments:

     - obj: Object to set icon for.
     - Src: The source of the image
         - If src is a string, it sets
            ■ An icon code (e.g., LV_SYMBOL_OK) or
            ■ A file path to load an external image (e.g., "/:image.bmp").
            ■ P.S. : image loaded in this way are very slow because are loaded dynamically
         - If src is a reference (memory address), it sets:
            ■ A pointer to an image descriptor (lv_img_dsc_t) stored in memory, generally shared with another image already loaded and get with LVGL.GET_IMAGE_SRC

Return: None.

LVGL Command: lv_image_set_src()

LVGL.GET_IMAGE_SRC [(] obj [)]

Description: Gets the reference of the image source (memory address)

Arguments:

     - obj: Object to get image source for.

Return: The image source .

LVGL Command: lv_image_get_src()

LVGL.GET_CLASS_NAME$ [(] obj [)]

Description: Returns the class name of an object.

Arguments:

     - obj: Object to get class name for.

Return: Class name of the object (string).

LVGL Command: lv_obj_get_class()

Notes: Useful to determine the type of object (same as GET_CLASS_ID but with a text output).

LVGL.GET_TEXT$ [(] obj [)]

Description: Returns the text of an object. Covers the following objects: Button, Checkbox / Radio, Label, Textarea, Keyboard (the key pressed), Roller, Dropdown, ButtonMatrix (the button pressed), and
the buttons/text in the LIST.

Arguments:

     - obj: Object to get text for (string).

Return: Text of the object.

LVGL Commands: lv_label_get_text(), lv_checkbox_get_text(), lv_textarea_get_text(), lv_roller_get_selected_str(), lv_dropdown_get_selected_str(), lv_keyboard_get_button_text()

LVGL.INVALIDATE [(] obj [)]
Description: Marks the given object as invalid (dirty), which means it will be redrawn during the next LVGL refresh cycle. This is useful to force updates on a widget after custom drawing, style changes, or
external modifications that LVGL might not automatically track.

Arguments:

   -     obj: The object to invalidate (force redraw). If obj is not provided, nothing is done.

Return: None.

LVGL Commands: lv_obj_invalidate()

Notes:

   -     Invalidation does not immediately redraw; it only schedules the object to be repainted at the next LVGL rendering phase.
   -     Useful when:
            - You manually update internal states or external graphics buffers.
            - The object must refresh even if LVGL didn’t detect a style/state change.
   -     Overusing LVGL.INVALIDATE can reduce performance (too many refreshes).

LVGL.GET_INACTIVE_TIME

Description: Get elapsed time since last user activity on a display (e.g. click)

Arguments: None

Return: The elapsed time(milliseconds) since the last activity.

LVGL Command: lv_display_get_inactive_time()
