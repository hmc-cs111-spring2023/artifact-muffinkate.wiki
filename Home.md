# Welcome to the wiki for PantoDraw!

## How to download PantoDraw
1. Go to the "code" section for the github repository. 
2. Click on the green button that says `Code`. 
3. On the drop-down that appears, click `Download ZIP`
4. Once that has downloaded, unzip the file to the location of your choice on your computer.

## How to write a program for PantoDraw
There are more extensive instructions in the other pages! But for a quick start, there are two main sections. the "propagation" and the "design" section. 
You will need to start every program by writing in a text file:
`propagation:

design:`

And then putting the code underneath those section headers. Included with PantoDraw is two sample programs that you can use to get started: `sample_panto.txt` and `curve_panto.txt`.

## How to run PantoDraw
_At this point, I assume you have a way to run python installed. If you don't - on a mac, this is already installed for you. On Windows, download and install a program called Anaconda and then search "anaconda prompt" in the search bar, and open the window._

Run the program by opening a command prompt (mac terminal or anaconda prompt) and then typing 

`cd <FILE PATH>` 

where FILEPATH is the path to where you've unzipping PantoDraw. If you're not sure what that is, you can open your file explorer to PantoDraw, main, and then panto, and copy the text at the top of the file explorer (Right-click and choose copy as text). Then you can run the file `pantograph.py` and typing the file name of your program after into the command prompt.

For mac:

`python3 pantograph.py sample_panto.txt`

For Windows (with anaconda)

`conda run pantograph.py sample_panto.txt`

A window should appear with your design. If it crashes, something might be wrong! Check the command prompt and the error section below to figure out what's wrong and fix it.

## Common errors that might occur
- Make sure that you have pressed enter after every command. It won't understand you if you've put more than one instruction on a single line.
- Make sure that you only have one argument for every instruction, and that it's a whole number. So instead of `turn right ninety` or `turn right 90.5` it must be `turn right 90`.
- If it is drawing but the scale doesn't seem right, try putting your `scale` instruction first in the propagation list of instructions.
- If it is drawing and you can't see anything, make the scale bigger. Your design will stay the same size, but it will appear smaller on the screen as if the quilt it's drawing on is bigger while keeping the screen the same size.
- You may get a warning when it's done drawing that the entrance and exit points are not the same. You may consider fixing this by editing the design so that you don't get the warning, otherwise it won't be a perfectly horizontal design.
