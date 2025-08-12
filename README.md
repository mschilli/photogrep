# Photogrep

Photogrep is *grep* for photos. It takes photo file names from STDIN, displays them
for selection in a Fyne GUI, and prints selected photos on STDOUT upon exit. It
works as a filter resembling the Unix *grep* utility, but instead of automated
pattern matching, it uses human decisions to filter line based input.

Just like *grep*, photogrep takes input either from STDIN or as file names as
command line arguments. If you don't provide either, it'll block just like
*grep* does.

<img src=fig/photogrep.png width=300>

By left-clicking on a photo in the grid, the photo gets selected, as indicated 
by the checkbox next to the photo. By right-clicking on a photo, an inspector
window pops up, which allows for panning around in the enlarged photo. To
close the inspector, simply close the pop-up window. By pressing
the "Submit" button at the bottom of the grid, photogrep exits and prints
the names of all selected files on STDOUT.

<img src=fig/enlarge.png width=300>

It works on Linux and on the Mac (and possibly other platforms supported by the
Fyne framework).

## Installation

To fetch, compile and install the photogrep utility, simply run

```
go install github.com/mschilli/photogrep@latest
```

## Author

Mike Schilli, m@perlmeister.com 2024

## License

Released under the [Apache 2.0](LICENSE)
