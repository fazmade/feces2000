BIG ENDIAN

# registers
## register A (accumulator) (in/out)
general regitsaer for opertatorins.
## register S (supplemental) (in/out)
general register for values that you do to reg A.
## register H (helper) (in/out)
general register for more technical shit

## ALU result (out)
gets its value set to the output of the current ALU operation
## value bit
gets set/reset depending on if any bit in the alu result isn't 1 (or them together)
## carry bit
works like da nes one

## memory cell (in/out)
not actually a register but a passthrough for memory operations (using takes 1 cycles)
## memory page (6bit in)
## memory pos (in)
changes which memory locaiton gets got from
## stored page (6bit in/out)
a stored value for some operations that access memory
## pointer page (6bit in)
## pointer pos (in)
current location of the program pointer

# ALU
alu has 4 operations that use the values from register A and the bus: add, and, or, xor

it also has a 5th operation that only uses reg A: rotate right

the input from register A can be toggled (off works like value 0) and the bus value can be inverted (for subtracting)

subtraction: invert bus and do add

rotate left A: send A to bus and do add (A+A = A*2 and it also adds carrys)

shift A: roatte but reset carry first

not register: disable A and invert bus, send register to bus and do or so you get the inverse and then send that back through the bus into the register

# instructions
## ALU ops
add/and/or/xor/sub (constant/reg S) (out A/no): does an ALU operation using either a constant parameter after the instruction or the value in reg S. there are also instructions that do the same thing except it doesn't change the value in reg A, but does affect the bits, which you can use for comparisons.

rot/shift l/r A: rotates or shifts the value in A. rot uses the carry as a 9th bit (like nes) and shifting always resets the carry.

not (reg A/reg S/reg H): inverts the value in the registers.

inc/dec (reg A/reg S/reg H/stored page): increments or decrements the values in the registers. not sure how dec would be implemented yet tho

check (reg A/reg S/reg H): disables the A in and does an or on the bus which updates the value bit

set/reset carry:

## changing values or somehtign
(reg A/reg S/reg H) into (reg A/reg S/reg H/stored page): just changes the values in the registers.

constant: just uses the parameter after it

absolute: 2 parameters denoting the page and location

paged location: uses the stoared page as the page location and the parameter as the location in the page

page H: uses the stored page and the value in reg H as the location in the page

load (constant/absolute/paged location/page H) into (reg A/reg S/reg H/stored page): gets a value from memory (except when u use constant)

save (reg A/reg S/reg H) to (absolute/paged location/page H): sets a value in memory

## program control
branch if (not) (carry/value): branchez

wait for next scanline: waits until the next scanline starts (hblank or vblank if inbetween frames)

goto (absolute/constant H/S H): gets program pointer to an absolute location, a constant (parameter) page with H location in page, or the page of value in reg S and location in value reg H

# memry
there is a special page for like system stuff like the graphics and audio and controllers and stuff

# controller
the controller is like a pong paddle with a thing you can rotate!! it also has an action button at the top right and a menu button at the top left.  
in memory there is one byte per controller. the first 2 bits are menu and action and the last 6 bits are its rotation. 0 rotation is facing downwards and it increases going clockwise so 32 would be facing upwards.  
there are 4 bytes for 4 controllers but only 2 bytes are used bc it only supports 2 controllers so there are 2 unused ones. the controller can map to the mouse with the mouse buttons and scroll wheel.

# graphics
the screen is 128x192 pixels, stretched to 256x192 for them wide pixels
## colors
colors are defined using a single byte with one nibble for the shade and one nibble for the hue. there are 15 colors of hsv hue and one gray. for the shade it goes from light to dark with the shades in the middle having more color.
## the board
the board consists of 8 bytes of 2 bits per color and 4 bytes of color choice, giving 32 pixels with 4 color options. these get stretched across to fit the width of the screen.
## sprite and block data
3 sprites consist of 1 byte for the x position, 2 bytes for the color options and 2 bytes for 8 pixels of 3 color options. 00 shows the background, 10 is the 1st color and 11 is the 2nd color. 01 is unused  
3 blocks consist of 1 byte for the x position, 1 byte for the color and 1 byte for the width.  
## rendering
the ppu can only render one sprite/block at a time. when the horizontal position of a sprite/block gets reached, it will replace the render data and start rendering the new thing. this causes overlapping sprites to get cut off.

# audio
there are 2 wave channels and a noise channel. the wave channels can have their pitch and amplitude changed, and the noise only the amplitude.  
the wave could maybe be a sawtooth instead of a normal square wave? that'd give it a more unique sound methinks.  
how does the audio get work?? how edit audio?? IDK HELP

# software console
there is a difference between a feces 2000 SOFTWARE CONSOLE and an EMULATOR...  
for a program to be a software console it must adhere to certain guidelines.  
* roms must be loaded off an external portable storage unit (like a usb drive)  
* the program must run every part of the instruction discretely (for example add cannot just do rega += regs it must do all the bus stuff and so)
* the program must have console variation  
emulators are just feces 2000 runners that don't adhere to these (which is not automatically a bad thing eg they could be more optimized)
## console variation
each software console has a unique number (could be obtained by hashing the pc username) that is used as a seed for various randomizations.  
* hue and shade have minor variation  
* resting ram values
