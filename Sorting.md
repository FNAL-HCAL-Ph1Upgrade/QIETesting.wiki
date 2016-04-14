## Sorting chips procedure

### Getting the Sorting file

- Use CutsMaker to make cuts or make cutsfile with other software
- In CutsMaker, load the data for the vWafer you want to sort, and load the cutsfile
- Then "Create output"
- This will create file "Sorting.txt", which needs to be moved to the robot computer. 

### Loading the Sorting file
- Put Sorting.txt in C:\Sorter
- Format is ChipID - tray - row - column - status, where status = 0,1,2 for bad, good, marginal

### Actual sorting
- Open Sorter.exe application
- Change trays, make sure to have some empty trays (on the right side) for bad and marginal chips
- Set the pointers, make sure to update iBad and iGood; ChipID can be put to 0
- Put ReTest Fail to a high number, e.g. 500 to avoid weird behavior when encountering many bad chips
- Do the tray alignment
- Double check everything and start sorting
- Output is a new location file: C:\ChipData\QIE11\SortedChipLocationInfo.txt
- When first batch of trays is done:
        - Robot parks itself
	- Remove full sorted trays, mark them and update spreadsheet with status and location
	- Put back new trays. Do not change location of the partially filled trays used to store good/bad/marginal chips. 
	- "Load trays" and update tray numbers
	- Reset pointers
	- Start sorting again
- At some point trays might get filled up. The robot will park itself, and then you can exchange that tray for a new empty one. To avoid confusion, it is best to not use a now-empty tray number from that vWafer. 
