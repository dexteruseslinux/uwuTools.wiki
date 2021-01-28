Welcome to the uwuTools wiki!
The installation guide is here. As more information is added, more pages will be added & linked.

### How do i install Term?
On arch: `makepkg -si`

On diffrent distros: put the `Term` binary into /usr/bin, or see **compiling**

## Compiling

to compile Term, download the source run this command:
`gcc -O2 -Wall $(pkg-config --cflags vte-2.91) main.c -o term $(pkg-config --libs vte-2.91)` and then put the `term` binary into into /usr/bin, thats it!

