# Crayonboard:

![The original crayon case from which the Crayonboard was made](https://github.com/escaped-echidna/StenoFW/blob/master/crayonboard_pics/color_box_original.jpg)

![The finished, operational Crayonboard](https://github.com/escaped-echidna/StenoFW/blob/master/crayonboard_pics/crayonboard_overall.jpg)

This is a stenography keyboard made out of a plastic crayon case, using open source software (Plover - [http://www.openstenoproject.org/](http://www.openstenoproject.org/)) on a mechanical N-key-rollover (NKRO) layout. The software included here was forked from the [Volksboard repository](https://github.com/chauser/StenoFW) and the idea is pretty similar to the Volksboard. 

Here's a description of how I made this:

## Keys and layout:

To figure out the size and shape of the keys themselves, I downloaded and modified the Stenoboard open-source files. I mirrored one of the right-hand assemblies to form the left hand, removing the keys furthest from the center (on the left). I also added a number key to the right of the vowel keys.

I made the key tops out of epoxy resin, by first sculpting a key out of modeling clay and then creating a mold of that key and casting it using a two-part epoxy resin. This is pretty time-consuming and requires a molding material (I used 'Blue Stuff') and an epoxy resin. 

![Some of the clay sculpted keys](https://github.com/escaped-echidna/StenoFW/blob/master/crayonboard_pics/clay_key_blanks.jpg)

![Some of the clay sculpted keys being molded using 'Blue Stuff'](https://github.com/escaped-echidna/StenoFW/blob/master/crayonboard_pics/blue_stuff.jpg)

Another way to make keys would be to order some steno key-toppers (link) and use those. 

I know from experience that it is nearly impossible to cast a perfect fit for the key stem. The little bit of the key that goes into the key-switch itself must be just exactly the right size - too big and the key won't fit, too small and the key will pop out. So I just ordered a set of 3D-printed keys specifically designed for the Alps/Matias key switches (link). 

![Picture of the 3D-printed key stems](https://github.com/escaped-echidna/StenoFW/blob/master/crayonboard_pics/3D_printed_parts.jpg)

Then I used a Dremel tool to shave off some of the material around the edges so I could just glue these key stems to the bottom of my custom-made keys. Here is a picture of the 3D-printed parts mounted on the Crayonboard:

![3D-printed parts mounted on the Crayonboard](https://github.com/escaped-echidna/StenoFW/blob/master/crayonboard_pics/ready_to_glue_keys.jpg)

## Key switches and keyboard case

I used a set of Matias linear key-switches. I have previously found these keys-witches to work really well but they require a lot of force to depress, especially if you are typing a really complicated cord. To address this, I opened up the keys and cut the springs inside them to about 3/4th of their original length. This seemed to help a little.

To put the key-switches on the crayon box, I used a scissors to punch a set of holes for the pegs in the top of the box - it was helpful to first draw a set of guides based on my key outlines. 

![3D-printed parts mounted on the Crayonboard](https://github.com/escaped-echidna/StenoFW/blob/master/crayonboard_pics/switch_location_template.jpg)

Most of the switches rest on top of the plastic case, with only the contact pegs (small metal bits) pushed through to the other side of the plastic. However, I wanted the thumb keys lowered compared to the other keys. I drilled a set 5 of holes in the plastic just wide enough for the sliding bit of the key-switch to fit through - 4 of these holes were for the regular vowel keys and one was for the number key, just to the right of the E and U keys. Here is what the holes looked like before the switches were added:

![crayon case with holes drilled for switches](https://github.com/escaped-echidna/StenoFW/blob/master/crayonboard_pics/holes_for_switches.jpg)

And this is what it looked like after the switches were added (plus a paint job to make it look a little nicer):

![Matias switches attached to the case](https://github.com/escaped-echidna/StenoFW/blob/master/crayonboard_pics/crayonboard_with_switches.jpg)

On the other side, you can see that for most of the switches, just the metal leads poke through. This is just enough clearance to solder onto the wires/diodes.

![Matias switches attached to the case, viewed from the underside](https://github.com/escaped-echidna/StenoFW/blob/master/crayonboard_pics/switches_attached.jpg)

## Wiring

There is a pretty good description of how to wire a NKRO keyboard here (link). The fundamentals seem to be the same no matter what the specific key layout happens to be.

As is described in the Volksboard documentation (link), you have to connect one diode per switch all on the same side of the switch (I attached the diode to the duller, bronze-colored peg rather than the shinier, gold-colored peg). The side of the doide with the dark stripe should face away from the switch. So the lighter-colored side of the diode needs to be closer to the switch.

![Wiring for just the rows of the Crayonboard](https://github.com/escaped-echidna/StenoFW/blob/master/crayonboard_pics/row_wiring.jpg)

All the diodes in a given row are connected to each other on the dark side of the diode - i.e. put the solder joint connecting the first and second diode so that the dark side of the first has a direct connection with the dark side of the second. Repeat to connect the second to the third and so on until the end of the row. Don’t connect the rows together. I connected the diodes just by bending the wire leading away from one diode and soldering it to the next diode.

I found it was easiest to do the diodes first, then to thread the ‘column’ wires underneath them. You could put the columns on top or do them first though if you want. For each column, connect the non-diode pegs. My setup has only three rows, and I only needed to hook up a switch in the third row (the vowels) for 5 of the columns.

![Wiring for just the rows and columns the Crayonboard](https://github.com/escaped-echidna/StenoFW/blob/master/crayonboard_pics/wiring_detail_4.jpg)

Solder each of the column wires to a pin location in the Teensy (or whatever board you are using). Also, connect each of the rows to a pin location of its own. I had 10 columns plus 3 rows, for a total of 13 pins needed.

![Zoomed-out wiring picture](https://github.com/escaped-echidna/StenoFW/blob/master/crayonboard_pics/wiring_detail_larger.jpg)

I’m using a teensy 2+. As far as I can tell, you can use almost any teensy board as long as you remember which pin location is for the LED (on mine it is 11), and as long as you can figure out which pin location is for pin 1, pin 2, pin 3 (etc.). There is a handy chart here (link). You have to use the numbering system which is labeled ‘Arduino,’ and keep track of which pin is attached to which row and column.

Of course I didn’t use different colors of wires, nor did I solder the rows and columns onto my teensy board in sequential order or anything useful like that.

## Software:

I’m using the StenoFW software modified for Volksboard, and further modifying for my setup. Primarily I had to modify the .py file defining the physical layout. There are a couple different layouts already included when you download the software - Volksboard_2.py, Stenoboard.py etc. I created a new one and called it ‘Crayonboard.py.’

After I got this new keyboard layout done, I had to make a companion .h file using a python script called genHeader.py. But first it is important to remember to modify the relevant line near the head of genHeader.py to read ‘board = __import__(“Crayonboard”)__’ rather than “Volksboard” or “Stenoboard” (or something similar). This process of creating a new .h file is described in the ReadMe file for StenoFW. The command I used was:

`python3 genheader.py >Crayonboard.h`

I used the python3 command because my default python version is 2.7 and you need python 3 for this.

I used the Arduino IDE to compile StenoFW.ino. You can install Arduino here (link) if you haven’t used it before. 

Make sure before installation to change the line in ‘stenoFW.ino’ that says ‘include Volksboard.h’ (or Stenoboard.h or whatever) so it reads ‘include Crayonboard.h’ (or whatever was the name of the .h file just created)

For my setup I just wanted NKRO protocol only - no gemini or anything. So I just commented out all of the contents of the function labeled ‘void fn1(){}’ and the contents of the functions labeled ‘void fn2’ and ’void fn1fn2’. This keyboard doesn’t have function keys anyway.  

To upload to the teensy, you need a little application called teensy loader (link). If it doesn’t work the first time and you get an error message, you may need to press the little button on the teensy controller itself to make it ready to upload.

## Possible improvements

One problem with this setup is that it is really easy to hit the wrong thumb key because they are really close together. I would recommend making sure that the left and right thumb keys are separated a little, and make sure not to make the thumb keys too small. It is also easy to accidentally hit the number key, so make sure to offset that key slightly to the right.

I made this out of a plastic case, but it would also be really cool to make out of a wooden box, maybe with wooden keys. 