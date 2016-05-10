## Sorting chips procedure

### Getting the Sorting file

#### New procedure

- Sorting files can be produced using the `getSorting.py` script
- **For this round of testing, all sorting files have been prepared and are located in C:\ChipData\QIE11\SortingFiles.** They are called `Sorting_<list of tray numbers>.txt`

#### Old procedure

- Use CutsMaker to make cuts or make cutsfile with other software
- In CutsMaker, load the data for the vWafer you want to sort, and load the cutsfile
- Then "Create output"
- This will create file "Sorting.txt", which needs to be moved to the robot computer. 

### Loading the Sorting file

- Copy your selected `Sorting_<tray numbers>.txt` file 
- Remove existing Sorting.txt file in C:\Sorter
- Paste `Sorting_<tray numbers>.txt` in C:\Sorter and rename it to Sorting.txt
- Format is ChipID - tray - row - column - status, where status = 0,1,2 for bad, good, marginal

### Moving the SortedChipLocationInfo file

- After a round of sorting has been completed, move the C:\ChipData\QIE11/SortedChipLocationInfo.txt file to its storage area: 
C:\ChipData\QIE11\SortedChipLocationInfo/ 
and rename it to SortedChipLocationInfo_<list of tray numbers>.txt

### Prepare physical setup

- Unload any trays that are in the robot. Sorted trays go to the back table, and placed in piles marked "Good" or "Bad". 
- Load new trays, make sure to match this with the sorting file you loaded.
- Always have empty tray(s) on the right side to put the bad (and marginal) chips, give them a tray number as well. 
- Update the spreadsheet to mark the current location of the trays, insert extra line(s) as necessary for the empty trays. 
- Move the corner chips and turn on the camera
- Do the alignment procedure
- Turn off camera and put corner chips back

### Sorting

- Open Sorter.exe application if not open
- Press "Change trays", **NEW INSTRUCTIONS**
     - Click "New Tray" on all instances (**NEW: do this first**)
     - Update the tray numbers
     - Make sure the type of tray is set to "Untested/Good" for filled trays and "Bad" (or "Marginal") for empty trays". If this is not the case, try using "File->Redefine trays" or exit the program, open it up and press change trays. 
     - Click "Trays Done"
- When at this point the chips change color to green and red to indicate Good/Bad, you can move on to the next step. If not, follow these steps:
     - Check that the Sorting.txt file contains the tray numbers you just put in; if not, put correct Sorting.txt file in place
     - do File->Save, put in a number and save it
     - Close Sorter.exe application
     - Open Sorter.exe application
     - Do File->Restore and put in the number you used to save it
     - If the green/red colors appear, you are good to go to the next step, if not continue here
     - Close and open Sorter.exe
     - Press "Change trays" again
     - Press "New tray" for all instances again (after making sure the tray numbers and type are set correctly)
     - Probably the display will have black boxes. 
     - If it does, do File->Save, put in a number and save it.
     - Close the Sorter.exe and open it again
     - Do File->Restore and put in the number you used to save it
     - Now, the green/red colors should appear. You can double check with the Sorting.txt file that things make sense. 
     - If the green/red colors still do not appear, retry these steps. 
- Set the pointers, make sure to update iBad and iGood; ChipID can be put to 0; an example would be iBad to 960 and everything else put to 0. 
- Put ReTest Fail to a high number, e.g. 500 to avoid weird behavior when encountering many bad chips
- Don't use Normal Running, but change to StopAtTrayChip and put in the last chip location (e.g. tray 6, chip 160)
- Double check everything and start sorting by pressing "Run"
- Output is a new location file: C:\ChipData\QIE11\SortedChipLocationInfo.txt


### For usual sorting mode - can be ignored for this round

- When first batch of trays is done:
        - Robot should park itself
	- Remove full sorted trays, mark them and update spreadsheet with status and location
	- Put back new trays. Do not change location of the partially filled trays used to store good/bad/marginal chips. 
	- "Load trays" and update tray numbers
	- Reset pointers
	- Start sorting again
- At some point trays might get filled up. The robot will park itself, and then you can exchange that tray for a new empty one. To avoid confusion, it is best to not use a now-empty tray number from that vWafer. 