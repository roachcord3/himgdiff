# himgdiff

I use the code enclosed in this repo to assist myself with image comparisons
when using [Hydrus](https://github.com/hydrusnetwork/hydrus)' duplicate filter.
It can be used outside of that context, of course.

Note: the script is named `imgdiff` but this project is named `himgdiff` to
differentiate itself from similarly named projects. I recommend symlinking
it as whatever name you want in your `~/.local/bin/` folder.

## Features

- Compares two images' metadata side-by-side
- If the images are not pixel-perfect duplicates, generates and automatically
  opens an image that shows where the different pixels are
- Displays a small version of each image in the terminal so you can remind
  yourself which is which
- Other stuff, see the help flags
- Contains lots of TODO comments that will probably never get addressed. It's
  like enterprise-level software in that regard

## Dependencies

- [zsh](https://www.zsh.org)
- [imagemagick](https://imagemagick.org/)
- [exiftool](https://exiftool.org/)
- [docopts](https://github.com/docopt/docopts)
- [colordiff](https://www.colordiff.org/)
- [boxes](https://boxes.thomasjensen.com/)
- [viu](https://github.com/atanunq/viu)
- [qView](https://interversehq.com/qview/)
- [GNU coreutils](https://www.gnu.org/software/coreutils/)
- [GNU grep](https://www.gnu.org/software/grep/)
- [iTerm2](https://iterm2.com/) (for the inline images protocol)
- macOS (for the `open` command) 

Like most macOS users, I use [homebrew](https://brew.sh) to manage these
dependencies, with the exception of `docopts`, which I built the binary for
myself. I use the g-prefixed versions of all GNU commands rather than
aliasing the system binaries.

For Linux users, you can probably find a suitable replacement for anything
above that you can't install. I believe some terminal emulators support
iTerm's inline images protocol.

## Contributions

This repo will always be tuned to work on *my* machine specifically.

As such, contributions will most likely be rejected unless they don't break
the script for me. However, they are welcome, provided they're not vibecoded
(since I don't want people [damaging their
brains](https://publichealthpolicyjournal.com/mit-study-finds-artificial-intelligence-use-reprograms-the-brain-leading-to-cognitive-decline/).)

## License

himgdiff is non-violent software: you can use, redistribute,
and/or modify it under the terms of the CNPL-NAv8+ as found
in the LICENSE file in the source code root directory or
at https://git.pixie.town/thufie/npl-builder.

For more info about the Nonviolent Public License Family, visit
https://thufie.lain.haus/NPL.html.
