# Better Max

### Installing
Install the script with the following link:  
https://github.com/VivianVerdant/service-now-userscripts/raw/refs/heads/main/max_timer_alerts.user.js

There is no special options page, you will need to configure your settings by directly editing the script itself.  
The variables are all at the top, under the comment "set your desired values here."  
Each one has a comment describing what it does and how to set it, but I'll also put that information here.

### Options

`const use_alternate_layout = true;`  
Applies an alternate layout to the Max window. This layout is intended to have Max be in it's own window as small as possible, and will move the agent state and timer to the bottom of the windows so it remains visible.

// Notification volume (decimal value 0.0-1.0)
const notification_volume = 0.1;

// Will flash the agent state UI element when the timer is above the set value
// format your desired time to be HHMMSS
const state_times = {
	"Assisting Analyst": 999999,
	"Board Mgmt": 999999,
	"Break": 940,
	"Lunch": 5940,
	"Meeting": 999999,
	"Outbound": 59,
	"Priority 1": 200,
	"Project": 999999,
	"Remote Assistance": 999999,
	"Training": 999999,
	"Unscheduled": 30,
	"Wrap-up Research": 200,
	"WORKING": 999999,
	"After Call Work": 10 // <-- "After Call Work" timer counts down instead of up
}

// do you want an audio alert to sound when the timer exceeds the value set above?
const state_audio_alert = {
	"Assisting Analyst": false,
	"Board Mgmt": false,
	"Break": true,
	"Lunch": true,
	"Meeting": false,
	"Outbound": true,
	"Priority 1": false,
	"Project": false,
	"Remote Assistance": false,
	"Training": false,
	"Unscheduled": true,
	"Wrap-up Research": true,
	"WORKING": false,
	"After Call Work": false
}

// set audio alerts to sound at arbitrary times
// format your desired times to be HHMMSS
const time_alarms = [ "993000", "993300"];

// list of available, built-in audio alerts
const audio_alerts = {
	none: null,
	contact: '/styles/audio/new-contact.wav',
	ring1: '/styles/audio/ring1.wav',
	ring2: '/styles/audio/ring2.wav',
	ring3: '/styles/audio/ring3.wav'
}

const selected_audio_alert = audio_alerts.contact; // chose which audio alert you want, or none
