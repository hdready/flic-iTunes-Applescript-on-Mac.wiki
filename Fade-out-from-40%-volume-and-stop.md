tell application "iTunes"
	
	set i to 39
	repeat while i > 0
		set sound volume to i
		set i to i - 1
		delay 1
	end repeat
	
	stop
end tell