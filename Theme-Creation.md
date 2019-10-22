## General

Themes are located in `base/themes` and can be changed by selecting them from the Settings option, or by editing your `base/config.ini` manually.

The process of theme making is somewhat of a tedious one, though it is not incredibly difficult. All of the UI elements in your theme are positioned and resized according to their x, y, w, h coordinates, where x is the horizontal position with 0 being the left side of the screen and the positive number offsets from that (e.g. in a `800x600` resolution, the `x` coordinate would be `400` pixels from the left of the screen, aka the center). `y` position is similar, with top of the screen being `0`.

So, in a `800x600` resolution, `x = 0, y = 0` would be the top-left corner of the screen, while `x = 800, y = 600 `would be the bottom-right.

Next is the width-height argument. The width is the horizontal size in pixels from the x coordinate, so an element with `x = 0` and `width = 32` would be `32` pixels long from the `x` coordinate. Height is the similar way.

So if you wanted to center a hypothetical `64x64 ui_button` on the screen, you can calculate it as such:

Our screen resolution is `800x600`.

Our button size is `64x64`.

Therefore, to center the button, we do it this way: `x = 800/2 - 64/2, y = 600/2 - 64/2`. And the result is:

`ui_button = 368, 268, 64, 64`

It is recommended to create a mock-up of how you want your theme to look like in a graphics editing program, as you can later region-select various elements to gather their `x, y` coordinates and `width, height`.

## Lobby
### h

## Courtroom

You change the positioning and size of the ui elements in `courtroom_design.ini` of your theme.

### h
