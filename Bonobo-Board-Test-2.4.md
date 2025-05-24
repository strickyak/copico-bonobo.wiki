These instructions are for Linux, on Intel or AMD laptop, or on a Raspberry Pi (ARM). 

## Download the nebo zip file

On the Linux box, download the latest "nebo" zip file from 
http://pizga.net/releases/nekot-bonobo-quick-release/ 
to your /tmp/ directory.   Unzip it with the commands (fix the numbers in the filename)

    cd /tmp/
    unzip nebo-2025-05-18-002125.zip
    cd nebo-2025-05-18-002125

Now if you type `ls` you'll see some `tether.*.exe` files.
One of them is right for you -- probably `tether.linux-amd64.exe`
for an Intel or AMD laptop, or `tether.linux-arm64.exe` for a 
Raspberry Pi.  Below we'll just call it `tether` but you'll
have to substitute the correct one.

## Flash the firmware

Power off your Coco 1 or 2 or 3.   Don't use an MPI.  Don't use a 2MB card. 

Insert the Bonobo card into the side of the Coco, busy side up.
Don't use a USB cable yet.

Power on the Coco.  It should behave normally.  
Type the command `?MEM` to verify it's working.

Now add the USB cable to the Bonobo card.
Hold down the white pushbutton on the Pi Pico
(near the USB cable) while you plug it into the Linux PC.
After a moment, you may hear a "boop" from the Linux,
as it mounts the Pi Pico as a filesystem with a name like

    /media/strick/RPI-something

Type `df` to see that the `/media/*` name
is at the bottom of the filesystems.

Copy the file `bonobo.uf2` to that directory:

    cp bonobo.uf2 /media/strick/RPI-something

## Run the tether

Now run the correct `tether` program.
Usually only one option is mandatory, the MCP server's IP address.
Use the cloud server address like this:

    ./tether -mcp pizga.net:2321

But if your USB port is not `/dev/ttyACM0`,
specify it with the -wire option like this:

    ./tether -mcp pizga.net:2321 -wire COM5

Leave it running during the rest.
Eventually kill it with ^C. 
If something doesn't work below, try killing and restarting the `tether`.

If you like, you can also provide options for
-handle, -name, and -airport.   (Don't use a long name.)

And use -help for help on all options.

## Booting NekotOS

If you unplug, wait 5 seconds, and re-plugin the USB cable
while the Coco is powered on, you should see the LED flashing
quickly (10 Hz).  This means the Bonobo is HALTing the Coco
and waiting for you to RESET the Coco.  

So do that, and then reset the Coco with the reset button.
You should see "LOADOS" running, and then NekotOS loads and
runs.  If this succeeds, you will see the last 4 lines
on the green text screen to be AIRPORT, NAME, HANDLE,
and (HASH) lines. 

## Trying a few Games

First type `L` and hit ENTER. In a second or two, it should
start playing Conway's Life.

Hit BREAK.  You should get an orange text screen.

Type `0` and hit ENTER (that was digit zero).  
The screen should turn Green.

Type `C` and hit ENTER.  You should get a clock.
(The `-airport` option is for specifying a nearby commercial
airport, and it also sets the time zone.) 

Hit BREAK.  Type `/R MUSIC` and hit ENTER.
You should hear some tones and scales and eventually the "Ode to Joy".  
(This tests that the NMI line is working.)

## Resetting the Bonobo

To reset the Bonobo, unplug the USB cable for 5 seconds,
and plug it back in, while the Coco is still on.
The LED should flash quickly.  Reset the coco.

If that doesn't work, kill the tether with ^C and 
restart it, and try again. 




