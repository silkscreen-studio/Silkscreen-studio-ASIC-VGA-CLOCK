## How it works

A monochrome VGA digital clock, 640x480, with stylized segmented digits. The time is displayed in the `HH:MM` or `HH:MM:SS` format (24h), can be set using 3 buttons (hold to increment), and multiple configuration options are available, both for functionality and style. It either works in standalone mode (time obtained from the `25.175 MHz` core frequency) or with an external `1 Hz` clock (to get more precision with an RTC)

![Rendered preview of the segmented clock on a VGA monitor](render_monitor.jpg)

The `px_x` and `px_y` counters in the VGA timing generation for Hsync and Vsync are the screen coordinates the procedural segment construction uses to draw the segments pixel after pixel. Each digit is decided with the current `HH:MM` values, and the `1 Hz` tick that updates the time is either derived from the `25.175 MHz` clock or from an edge-detected external clock.

Multiple layers modify the `BW_out` pixel output depending on the input pins configurations (`ui_in` and `uio_in`) to get different styling effects, such as inverted clock, flipped picture, HH:MM:SS format, _true_ Seamless font, styling modes, etc.

## How to test

After hooking up a VGA monitor and the few additional components, with the chip running at `25.175 MHz`, the monitor should show `00:00` upon reset. Holding the buttons `HOUR++` (`ui_in[4]`) or `MIN++` (`ui_in[3]`) increments the hours or minutes every `500 ms`. Same applies for `SEC++` (`ui_in[2]`). Release to set the time. Toggling the invert pin (`ui_in[6]`) inverts the B&W image. To run in standalone mode (`1 Hz` tick derived from the `25.175 MHz` clock), the `CLK_SEL` pin needs to be set to `LOW` (`ui_in[1]`), and when using an external clock (`CLK_SEL` to `HIGH`), a `1 Hz` clock needs to be provided on `ui_in[0]`.

Different configurable modes change the displayed clock: from image distortion (invert, flip up and down, right and left, all white/black, stretch (for 4:3 to 16:9 compensation)) to styling effects (set `STYLE` to `HIGH` to cycle through different styles, like edge blur or mini led effect, at different levels, `SHADOW_EN` for keeping semi lit (gray) each 'off' segments) and clock designs (`TRUE_SEAMLESS` or/and `SEAMLESS_GAP_FILL` to change the Seamless font style, `BLANK_FIRST_ZERO` to blank out the first zero from 00:00 to 09:59)

## External hardware

The VGA pinout is the same as the Tiny VGA PMOD for compatibility, even though only 4 signals are required: `Hsync`, `Vsync`, `BW_out` and `BW_out_faint`. Thus `BW_out` is directly outputted on all color channels (MSB) and `BW_out_faint` on all LSB color bits. 3 buttons for setting the time are required too, as well as optional DIP switches for the clock configuratio. A `1 Hz` external clock (from an RTC for example) is optional. 
