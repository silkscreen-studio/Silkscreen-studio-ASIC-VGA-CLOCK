# VGA clock with monochrome stylized segments


___

> ## Description
___

An ASIC design that displays a digital clock on a VGA screen, HH:MM or HH:MM:SS format, with stylized 7 segments (custom angular variant of the [_Seamless_](https://michieldb.nl/other/segments/) segment design by Posy (Michiel de Boer)). The monochrome segments make it particularly suited for modded transparent LCD panels, to get opaque (black) and transparent (white) pixels.

![Render preview](docs/render_monitor.jpg)

<br>

> ## Tile preview
___

Navigate through the 3D tile preview [here](https://gds-viewer.tinytapeout.com/?model=https://silkscreen-studio.github.io/Silkscreen-studio-ASIC-VGA-CLOCK/tinytapeout.oas&pdk=gf180mcuD) and watch the GDS 3D simulation [here](https://gds-explorer.tinytapeout.com/viewer?file=https://silkscreen-studio.github.io/Silkscreen-studio-ASIC-VGA-CLOCK/tinytapeout.oas&pdk=gf180mcuD): Enable the VGA monitor to see each line being drawn one after another. For a more accurate simulation (time-wise) try the verilog code on [VGA Playground](https://vga-playground.com/?repo=https://github.com/silkscreen-studio/Silkscreen-studio-ASIC-VGA-CLOCK)

1x1 tile, 76% usage

![GDS image](docs/GDS_preview.png)



<br>

> ## Extended Description
___

This ASIC design displays a monochrome digital clock on a VGA monitor, with a 640x480 resolution. The time is displayed in the `HH:MM` or `HH:MM:SS` format (selectable) in 24h, with stylized segmented digits, and can be set using 3 buttons (hold to increment). The clock can either work in standalone mode (time obtained from the `25.175 MHz` core frequency) or with an external `1 Hz` clock (to get more precision with an RTC)

**How it works:** The `px_x` and `px_y` counters in the VGA timing generation for Hsync and Vsync are the screen coordinates the procedural segment construction uses to draw the segments pixel after pixel. Each digit is decided with the current `HH:MM` values, and the `1 Hz` tick that updates the time is either derived from the `25.175 MHz` clock or from an edge-detected external clock. Multiple layers modify the `BW_out` pixel output depending on the input pins configurations (`ui_in` and `uio_in`) to get different styling effects, such as inverted clock, flipped picture, HH:MM:SS format, _true_ Seamless font, styling modes, etc.

Learn more about how the project was made on my [write up](https://futuristic-vga-clock-on-asic.vercel.app)

<br>

> ## How to test
___

After hooking up a VGA monitor and the few additional components, with the chip running at `25.175 MHz`, the monitor should show `00:00` upon reset. Holding the buttons `HOUR++` (`ui_in[4]`) or `MIN++` (`ui_in[3]`) increments the hours or minutes every `500 ms`. Same applies for `SEC++` (`ui_in[2]`). Release to set the time. Toggling the invert pin (`ui_in[6]`) inverts the B&W image. To run in standalone mode (`1 Hz` tick derived from the `25.175 MHz` clock), the `CLK_SEL` pin needs to be set to `LOW` (`ui_in[1]`), and when using an external clock (`CLK_SEL` to `HIGH`), a `1 Hz` clock needs to be provided on `ui_in[0]`.

Different configurable modes change the displayed clock: from image distortion (invert, flip up and down, right and left, all white/black, stretch (for 4:3 to 16:9 compensation)) to styling effects (set `STYLE` to `HIGH` to cycle through different styles, like edge blur or mini led effect, at different levels, `SHADOW_EN` for keeping semi lit (gray) each 'off' segments) and clock designs (`TRUE_SEAMLESS` or/and `SEAMLESS_GAP_FILL` to change the Seamless font style, `BLANK_FIRST_ZERO` to blank out the first zero from 00:00 to 09:59)


<br>

> ## External hardware
___

The VGA pinout is the same as the Tiny VGA PMOD for compatibility, even though only 4 signals are required: `Hsync`, `Vsync`, `BW_out` and `BW_out_faint`. Thus `BW_out` is directly outputted on all color channels (MSB) and `BW_out_faint` on all LSB color bits. 3 buttons for setting the time are required too, as well as optional DIP switches for the clock configuratio. A `1 Hz` external clock (from an RTC for example) is optional. 

Planned: a custom PCB that includes everything required to get a clock up and running: mezzanine connector for the COB ASIC, VGA connector with signals attenuated down to 0.7V on each color channel, 25.175 MHz oscillator, buttons, RTC...

<br>

> ## Testbench & waveforms
___

Both testbenches (presynthesis and gate level) covers the Hsync and Vsync timing, line and frame width, pixel off when video not active (outside of the 640x480 area), white screen (when inverted). For the pre synthesis test only (as it uses internal variables like `user_project.min_d.value`), the testbench tests the clock for 2 simulated days straight (`EXT_CLK` toggled every 5 clock cycles to speed up the process) and ensures it lands on 2880 elapsed minutes. It also checks for potential digits overflows (like 25:63 for example).

More info on the related section on my [write up](https://futuristic-vga-clock-on-asic.vercel.app)

![waveform global view](docs/tb_global.png)
![waveform zoomed on the clock simulation](docs/tb_zoom_clock_sim.png)

<br>

> ## Testing on an FPGA
___

I tested the verilog code on an IcePi zero FPGA, with 2 monitors, my main desk monitor as well as the AOC e943Fws I'll use to build the transparent clock. I tested the different configurable features, and everything seemed to work perfectly fine, even the 4:3 to 16:9 stretch compensation.

![FPGA tests](docs/FPGA_tests.png)

Here are the different clock styles this design provides, photos of the actual monitor:

![Different clock styles](docs/clock_faces.jpg)

