### Standard alignment procedure

- Take chips out of 4 corners of each tray
- Turn on LED on the pickup head (lever on right side of the battery)
- Open Robot Video in short cut, and do
	- Recall -> New Tray
	- Check input buttons “1" “2" “3" to video card (source, tuner, composite)
	- Settings 1: composite
	- If no video, check camera connection to PC
- In Jogger: 
	- Click “Normal Go To” to change to “Camera Go To" so that camera offsets are included
	- Click "GoTo In" with settings 36.25, 2 (for reference chip)
	- In the Servo screen: Click SE (Servo Enable) (Parking turns the servo off)
	- Click Tray Video (to bring robot arm down)
	- Click “E” for extra fine.
	- Use up/down, left/right buttons to align chip in center of cross hairs of the video view (rotation is not important)
	- Pull jogger window open more to the right to reveal “Calc Camera"
	- Click “Calc Camera” to compute camera offsets, which appear in "X Offset” and “Y Offset”
		- Camera  is 2” left and 0.25” forward of the pickup head
		- Compare to "X Offset” and “Y Offset” which are “counts” = 0.1 mil
	- Click “BL” of Tray1 (notice “Learn 1 BL” appears on button below)
	- Align with arrow keys (use V and E step sizes)
	- Click “Learn BL 1"
	- Repeat for all 7x4 corners
- In Robot Motors Flow: Click “Park” 
- In Jogger: Click “Camera Go To” to change to “Normal Go To"
- Turn-on vacuum motor under table (left power strip) if not on (i.e. room is quiet)
- Test picking up some chips:
	- Jogger: GoTo Middle 1
	- Servo: Click Pick Up, check that it looks OK, Click Put Down
	- Repeat for each tray
- Park 
- Put corner chips back in place and turn off the LED

### To check clamshell location (not usually needed):

- Might need paper to block optical sensor
- Jogger: Put on "Camera Go To”, Click "Clam Video." Click “Go To Clam"
- Servo: Click  DC (Down to Clam), jog+DC until head clunks, head will be quiet when hitting clam correctly.
- If clamshell is aligned it will be very quiet when you drop chip (can use old part for testing)
- Keeping jogging  (move around with arrows) and testing until it’s quiet
- Then click "Learn Clamshell" from the "Learn" menu in Jogger
	