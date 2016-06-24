tell application "iTunes"
	
	set apNames to (get name of AirPlay devices)
	set apDevices to (get a reference to AirPlay devices)
	log (get name of apDevices)
	
	set rez to "Kinderzimmer"
	if rez is false then return
		
	set apPlays to {}
	repeat with i from 1 to length of apNames
		if item i of apNames is in rez then set end of apPlays to item i of apDevices
	end repeat
	set current AirPlay devices to apPlays
	
	set sound volume to 40
	play (track (random number from 1 to 22) of playlist "Sofia Karlberg")
end tell