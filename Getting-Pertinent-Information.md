# DECORATIVES
## INTRODUCTION
The decorative arts or crafts whose object is the design and manufacture of objects that are both beautiful and functional. It includes interior design, but not usually architecture. The decorative arts are often categorized in distinction to the "fine arts", namely painting, drawing, photography, and large-scale sculpture, which generally produce objects solely for their aesthetic quality and capacity to stimulate the intellect.
## DECOR ITEMS :
•	Idols & Figurines❯ Idols. Figurines.

•	Fountains❯ Small Fountains.

•	Clocks❯ Classic Clocks. Modern Clock.

•	Candles & Fragrances❯ Candles. Candle Holders. Home Fragrances.

•	Lamps & Lighting❯ Lanterns. Accent Lighting.

•	Wall Décor❯ Paintings. Wall Accents.

•	Vases & Flowers❯ Vases. Artificial Flowers.

•	Freeform Snowflake.

## 1.FREEFORM SNOWFLAKE
### BUILD
Start designing a jig that could 3D print and use to bend the hexagon shape with. The first version was quite small and hard to solder onto without the other joints melting and falling apart. This is also where one can get realized the importance of using flux to get clean and strong joints. 

Next cut all of the rods to length and began soldering everything together. The LEDs that branch of from the same point were initially a problem because one LED would move out of place or fall of when soldering the other. I realized that the other leads of the LED would eventually be connected together so I first soldered those leads together which held the other ones in the same position making it a breeze to solder both LEDs on at the same time.

After all of the LEDs were soldered to the main frame, I soldered all of the power rods to each group of LEDs that can be controlled individually. I made sure that each connection was bent in a way that once the sculpture was soldered to a protoboard, the snowflake would be displayed at a 45 degree angle. All of these connections were soldered to a protoboard that was used to make connecting each of the LEDs to the Nano easier and stronger. Next I designed and 3D printed the base of the sculpture after testing it and ensuring everything worked.
## 2.WORLD CLOCK
### BUILD
The first thing to do is to create a layout with all the letters and have it laser-cut of the right size to fit inside the picture frame and with every letter at the same distance between each others as the LEDs in the strip are.

Speaking about the LEDs, the project will both work with WS2801 and WS2812B strips. The only difference is that WS2801 LEDs will work directly with a Raspberry Pi (or other Android Things compatible board), while WS2812B LEDs will require a separate unit to control them (I used an Arduino Nano connected to the Android Things board via USB serial connection). The source code for the Android Things app in the repo will provide two variant, one for each LED format and the relative schematics.

We need to cut and re-assemble the LEDs strip so that it will form some sort of zig-zag pattern. That will be placed behind the letters layout, each LED responsible of lighting one single letter.

We need to be sure that the light from one LED will be directed towards a single letter, and not spread to adjacent ones. I solved this problem by drilling some holes in a piece of wood, one for each letter, wide enough to include the whole letter.

The LEDs are then placed inside the holes and attached using some tape.

We can now put the layout into the picture frame, so that the letters are correctly readable from the front of the frame and after that place the piece of wood with the connected LEDs.

We build the app and run it on the Android Things board, after setting the right parameter for the WiFi network. Given an active Interned connection, Android will automatically set the current time and it will start displaying it turning on the right letters forming the time sentence.
![](https://hackster.imgix.net/uploads/attachments/369643/img_20171009_125629_qpzUZCMYEc.jpg?auto=compress%2Cformat&w=900&h=675&fit=min)



