# Welcome to the Spotpear C3 Keychain Scratch programming wiki!


🚧🚧🚧 **Under Construction** 🚧🚧🚧

Folks I am still putting this together so a few things are missing but over this week it will all be uploaded.


🌟 What Is OpenBlocks Scratch?
Imagine building your own video game or toy by snapping together colorful puzzle pieces. That’s what OpenBlocks Scratch lets you do! It’s a special kind of computer language made just for kids and beginners. Instead of typing tricky code, you drag and drop blocks that tell your toy what to do—like “move forward,” “make a sound,” or “change color.”

It’s like giving your toy a set of instructions using building blocks!

🧸 How Can You Use It With a Small Board and Screen?
You have a tiny computer board with a little screen. You can use OpenBlocks Scratch to make that board do fun things! 

For example:
* Make a dancing robot: Use blocks to tell it when to wiggle or spin.
* Create a talking pet: Program it to say “Hello!” when you press a button.
* Build a mini game: Show a maze on the screen and move a character with arrow keys.
* Design a mood lamp: Change colors based on how you feel—just tap a sensor!

You connect your board to your computer, build your project with blocks, and then send the instructions to the board. Ta-da! Your toy comes to life!


# How to assemble your Spotpear C3 Keychain

You can watch the video on how to put your Spotpear C3 MiniTV keychain together.  Its not difficult and can be quite fun.
[![IMAGE ALT TEXT](https://img.youtube.com/vi/X21ge7wp248/0.jpg)](https://www.youtube.com/watch?v=X21ge7wp248)


# How to use OpenBlocks with the Spotpear C3 Keychain

The OpenBlocks Scratch UI is specially tailored for the Spotpear C3 MiniTV Keychain device, and the device must load special software first in order to use this tool.  The devices handed out in class ALREADY have all this setup so you dont need to worry.

Android and iPAD probably wont be able to see the device to program it, you will need Windows PC.  I didnt try MacOS but if someone with a machine can let me know it would be nice.

Basically you will need a USB Micro-C connector cable to charge and program the device.  Once you plug it in it will show up as a serial port which the most modern web browsers can talk to and this is how we send the program to the device.  The OpenBlocks Scratch editor has an "UPLOAD" button that automatically loads in the program.

# My Spotpear C3 Keychain wont show up

Power on the spotpear device, press the top two buttons and whilst holding them both down press the reset button.  This wipes any program that might have been uploaded and puts it back to an idle state.

# Opening the editor

Click the [spotpear-scratch.github.io](https://spotpear-scratch.github.io/) link to open the Scratch Editor in your browser, we used Chrome but it should work in Safari, and Microsoft Edge.

## Step 1
Then click the "No Device Selected" button and click the obvious keychain device.

<img width="160" height="46" alt="image" src="https://github.com/user-attachments/assets/2a2d2840-98d9-49e6-a1aa-7b9f87ecf50d" />

## Step 2
Its going to ask to connect to the serial port, it should show up in the list, and then click connect.

<img width="671" height="569" alt="image" src="https://github.com/user-attachments/assets/fec88eb0-8197-437f-9910-ecee101a61e9" />

Then choose the serial port connected to the JTAG/DEBUG

<img width="467" height="463" alt="image" src="https://github.com/user-attachments/assets/e32f1ed1-118c-4e6b-ae6c-67884570efbd" />


Then wait for it to show up in the scan list.  If it doesnt unplug your board, press reset, wait 5s, reload your web browser and plug it back in.

<img width="509" height="420" alt="image" src="https://github.com/user-attachments/assets/2a6c65d4-e67e-431d-9eb8-2eb298d7dc86" />



# My first design

## Step 1 
Drag the blocks from the left into the middle panel and create your master piece

<img width="708" height="369" alt="image" src="https://github.com/user-attachments/assets/02dc2f78-80d5-4b10-8a16-73238f9e67c9" />


## Step 2

Upload it

<img width="361" height="292" alt="image" src="https://github.com/user-attachments/assets/47bbd687-05df-42f0-8147-0b709dacc158" />


## Step 3

Now press the reset button and watch it work!



# Problems?

## Sometimes the web browser cant see the device

If it doesnt unplug your board, press reset, wait 5s, reload your web browser and plug it back in.

## Sometimes the scratch program has crashed or bugged out the device

Press the two top buttons, keep them pressed, then press and release just the reset button.  Now the program has been wiped away and it should start up normally.



## Still having problems...
email me or file and [issue with us](https://github.com/Spotpear-Scratch/spotpear-scratch.github.io/issues/new)

