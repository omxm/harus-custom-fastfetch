# haru's custom fastfetch

A `fastfetch` config built for Artix Linux + [Noctalia](https://github.com/noctalia-dev/noctalia-shell) shell.

The main thing this config does differently: the logo isn't a static ASCII file with hardcoded colors. It's a shell script that reads Noctalia's live color palette (the same file kitty, btop, and cava all pull from) and paints the logo with a smooth 24-bit gradient every time you run `fastfetch`. Change your wallpaper, Noctalia regenerates the palette, and the next `fastfetch` you run just... matches. No hooks, no manual re-theming.

<!-- Add a screenshot here once you drop one in an assets/ folder:
![screenshot](assets/screenshot.png) -->

## Example
![examples](assets/1.png)
![examples](assets/2.png)
![examples](assets/3.png)
![examples](assets/4.png)


## Why

I wanted my terminal fetch to look like it belongs with the rest of my setup — same palette as btop, same palette as the cava visualizer — instead of being the one static, off-color thing on the screen every time I switched themes.

## How it works

- `config.jsonc` — the fastfetch config itself. Module list, layout, key widths, etc.
- `logo.sh` — generates the logo. It reads `~/.config/kitty/themes/noctalia.conf`, picks two colors out of it, and interpolates a gradient across the ASCII art line by line, printing each line with a raw `\033[38;2;r;g;b]m` escape.

`config.jsonc` calls it like this:

```jsonc
"logo": {
  "type": "command-raw",
  "source": "bash $HOME/.config/fastfetch/logo.sh"
}
```

`command-raw` just means "run this command and print whatever it outputs, ANSI codes and all." That's the whole trick.

### Why not just hardcode 16 ANSI colors?

I tried that first. The problem is ANSI color 1 is reserved by convention for "error red," and most theme generators (Noctalia included) respect that convention no matter what the wallpaper's actual hue is. So a 16-color gradient built from the palette always has one red rung in it, even under a blue or green theme. It looked wrong.

Reading the hex values directly and interpolating in RGB space sidesteps that entirely — the gradient only uses colors the theme actually intends to be used for text/UI, and color1 is skipped on purpose.

## Requirements

- [fastfetch](https://github.com/fastfetch-cli/fastfetch) (recent version — `command-raw` logo type needs it)
- `bash`
- A Noctalia install, or any setup that writes a kitty-style theme file with `colorN #rrggbb` lines

If the theme file isn't found, `logo.sh` falls back to a fixed pink gradient instead of crashing.

## Install

```bash
mkdir -p ~/.config/fastfetch
cp config.jsonc logo.sh ~/.config/fastfetch/
fastfetch
```

That's it — no `chmod +x` needed, since the config invokes the script through `bash` directly.

## Using your own ASCII art

You don't have to use my logo. Two ways to change it:

**Just change the art, keep the gradient script.**
Open `logo.sh` and find the block that looks like this:

```bash
ART=$(cat <<'ASCIIART'
                         .@$$$$@.
                         $$$$$$$$
                         ...
ASCIIART
)
```

Replace everything between the two `ASCIIART` markers with your own art. A few things matter:

- Keep it wrapped in `<<'ASCIIART'` (quoted heredoc) — that's what stops bash from trying to expand `$` or backticks that show up in ASCII art.
- The gradient is spread evenly across however many lines your art has, top to bottom, so it works with any line count.
- If your art is a different width, you'll want to adjust `padding.right` in `config.jsonc` so the info columns line up next to it instead of overlapping.

**Change the colors, keep the art.**
Near the top of `logo.sh`:

```bash
STOPS=(color7 color2)
FALLBACK=(f3f2f2 c18b9a)
```

`STOPS` is a list of kitty color names to pull from your theme file, in order from top of the logo to bottom. Add more entries for a multi-stop gradient, reorder them to flip the direction, or swap in different color names entirely. `FALLBACK` just needs to be the same length, as a safety net for when the theme file isn't there.

**Skip the gradient entirely.**
If you'd rather have a plain static logo, you can point `config.jsonc`'s `logo` block at a normal ASCII file instead of `command-raw` — see the [fastfetch logo docs](https://github.com/fastfetch-cli/fastfetch/wiki/Logo-options) for that setup.

## Notes

- Module list is intentionally trimmed down (OS, kernel, WM, IP, uptime, disk age, CPU, GPU, mem, swap, disk, display, terminal, shell) — pull from `config.jsonc` if you want to add more back in.
- `AGE` uses the disk module's `{days}` field pointed at `/`, since fastfetch doesn't have a dedicated "OS age" module.
- Color of the "keys" (the OS / KR / WM labels etc.) is set separately from the logo gradient, in `display.color.keys`.

## License

MIT
