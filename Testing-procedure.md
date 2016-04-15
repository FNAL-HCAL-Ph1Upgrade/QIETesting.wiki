### Main procedure

- Remove previous set of trays
- Exchange clam shell for a clean one
- Reboot computer to avoid it getting very slow and unworkable.
- Physically load new set of trays, see instructions above
- Open up the Robot software and the Robot video
- Do the robot alignment for the new trays, then park the robot again and close the Robot video 
- Enter tray number information into the Robot software, see instructions above for loading new trays. 
- Make sure the robot software has been configured properly:
	- Click "Normal Running” at top left to change to “Stop at Tray:Chip” where you can tell it stop by hand, otherwise there is funky behavior at the end
	- Under Run button on Main Window, click "Normal Drop Mode" Button, so it says “Double Drop Mode”. (you might need to pull down the window to see these buttons). You will see an extra loop in the Robot Motors Flow window.
	- Click on "Now testing and sorting" so that it says "Now testing, sorting later"
- Double check that the pointers are set properly
- Clean up the output area C:\ChipData\qie10 (or qie11):
	- Must keep file QIE11ChipCntr.txt (or QIE10) at all times
	- Copy all other files (qie11.dat.cuts_all etc) to their storage location, e.g. C:\ChipData\qie11\April2016\vWafer0N
	- Can remove files at this point (except for ChipCntr file
- Start ParserQIE10 or ParserQIE11
	- Click OK for "QIE10" or "QIE11" as name for chip
	- It will complain that variable 00 is empty, just acknowledge or close
	- This will open the main ParserQIE10/11 window, along with "List Parser" and USB I/O (check that there are numbers in top two entries, if not unplug black USB underneath the table and attached to the small white usb strip, replug, try again, close Parser with X to exit USB gracefully)
	- Click "Cuts Watch” and “Status" and move windows to a reasonable spot
- ParserQIE11: Click “Start QIE11 Test” 
	- Important to do this first, the parser will wait until robot starts
- Double check that clam is open and all chips are laying flat in the trays
- Main Robot window: Click "Auto Restart", this will effectively click “Run"
- If you need to pause the robot: Press “Pause”, don’t use HALT. If part is being tested, it will finish that part, put It back and then it will park itself.
- Output files will appear at:
	- C:\ChipData\qie11
	- Key files are ChipLocationInfo.txt (Format Chip-Tray-Row-Column) and qie11.dat.cuts_all

### Handling dirty clam shell

- If robot detects 6 bad chips (determined with very loose cuts file for now, basically only hard failures), it goes back to last good one and retests it
- If it tests as bad, the robot will stop and send an email
	- Exchange clam shell
	- Reset pointers to retest from first bad one and reset chip id
	- Go through cuts_all and raw file to remove data from the bad chips 
	- Remove bad chips from the ChipLocationInfo file

### Handling other failures
- Check pointers!
- Check cuts_all and raw data file
	- NO blank line at the end of the file allowed!
- Check ChipLocationInfo.txt file
	- Needs to have blank line at the end of the file!
- If part is stuck in the clam, do
	- UP in Servo screen
	- Put paper underneath pickup head and press Air
	- Put chip back where it came from
	- Park
	- Then you can update pointers and fix files
