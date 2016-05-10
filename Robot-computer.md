Steps to set up the robot computer:

- Boot computer if needed
- Login user: administrator, pwd : NONE, just click enter
- If control box has been power cycled, you need to reload the Z80 RAM from flash memory:
	- Open TERM_eZ80     
	- enter comm port “11” for the “Z80 robot parser box” (opens Dumb Terminal)
	- Click OK for whatever comes up next
	- hit reset button (upper left) on upper left module of eZ80 robot parser box 
	- Terminal will prompt: FLASH BLOCK TO BOOT FROM Booter V1.0 
	- Enter E
	- Enter P (Start Parser)
	- Says "PARSER ACTIVE” , then kill window with X
- If fully new setup, Check C:\ParserQIE10\QIE10test.txt (ASIC tester control language) or equivalent for QIE11, to make sure that "test,65" is not commented out. This makes all chips good, so that we can run in test-only/no-sort mode
- When switching between qie10 and qie11: My Computer -> Local Disk C:\Parser\ -> Edit parser.ini for qie10 or qie11 (at least I think it's the version in C:\Parser and not the version in C:\)
- If you want to switch between running test via robot or manually:
	- uncomment "waitrobot" in  C:\ParserQIE10\QIE10test.txt, save, Reload in "ASIC Test System / ParserQIE10" (or QIE11 equivalent)
	- comment "waitrobot" to run test without waiting for robot
