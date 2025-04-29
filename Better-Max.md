# Better Max

## Installing
Install the script with the following link:  
https://github.com/VivianVerdant/service-now-userscripts/raw/refs/heads/main/max_timer_alerts.user.js

## Features

### No auto resizing
This script disables Max's auto resizing module that prevents it from going under a certain width and height.  
The app works just fine at lower sizes, so I have no idea why they have this annoying "feature."

### Larger Skill dropdown
The dropdown for selecting outbound skills when making a call is laughably tiny, I made it much bigger.

### Chat inbox alerts
The default notification for telling you about an incoming support chat in Nice is just a single digit changing.  
I made it both flash the inbox and sound an audible alert.

## Options
There is no special options page, you will need to configure your settings by directly editing the script itself.  
The variables are all at the top, under the comment `set your desired values here.`  
Each one has a comment describing what it does and how to set it, but I'll also put that information here.

### Alternate layout
`const use_alternate_layout = true;`  
Applies an alternate layout to the Max window. This layout is intended to have Max be in it's own window as small as possible, and will move the agent state and timer to the bottom of the windows so it remains visible.  

### Notification volume
`const notification_volume = 1.0;`  
Volume for notifications and ringtones, separate from voice volume. 0.0 is muted, 1.0 is normal volume.  
Affects both these custom notifications and Max's built in notifications.

### Notification times
`const state_times = {`  
`	"Assisting Analyst": 999999,`  
`	"Board Mgmt": 999999,`  
`	"Break": 940,`  
`	"Lunch": 5940,`  
`	"Meeting": 999999,`  
`	"Outbound": 59,`  
`	"Priority 1": 200,`  
`	"Project": 999999,`  
`	"Remote Assistance": 999999,`  
`	"Training": 999999,`  
`	"Unscheduled": 30,`  
`	"Wrap-up Research": 200,`  
`	"WORKING": 999999,`  
`	"After Call Work": 10`  
`}`  
This is how long you have to be in a certain state before it starts flashing the agent status timer at you.  
The time is in HHMMSS, so 1 hours would be `10000`, 9 minutes and 40 seconds would be `940`, and so on.
The exception is the "After Call Work" timer, because that one counts down instead of up, the time should be how many seconds before the timer runs out that it starts flashing at you.

### Audio alerts
`const state_audio_alert = {`  
`	"Assisting Analyst": false,`  
`	"Board Mgmt": false,`  
`	"Break": true,`  
`	"Lunch": true,`  
`	"Meeting": false,`  
`	"Outbound": true,`  
`	"Priority 1": false,`  
`	"Project": false,`  
`	"Remote Assistance": false,`  
`	"Training": false,`  
`	"Unscheduled": true,`  
`	"Wrap-up Research": true,`  
`	"WORKING": false,`  
`	"After Call Work": false`  
`}`  
If, in addition to flashing at you, you want Max to make an audio alert, set the corresponding Agent State to `true`.

### Arbitrary time alerts
`const time_alarms = [ "993000", "993300"];`  
If there are certain times of day you want to have Max make an audio alert, you can add them to this array. Use 24 hour time in HHMMSS format.

## Alert sound selection
`const selected_audio_alert = audio_alerts.contact;`  
Select what alert sound you want for all the custom audio alerts.  
Valid choices are:  
- `audio_alerts.contact`
- `audio_alerts.ring1`
- `audio_alerts.ring2`
- `audio_alerts.ring3`

