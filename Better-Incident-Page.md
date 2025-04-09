# Usage

## Better Settings Menu
To configure the Better Incidents Page settings, click on the gear icon at the far right of the header when an incident page is loaded.
The settings will be saved when you close the panel. Most settings will require reloading the page in order for you to see them applied.
***
### Custom Layout
Enable or disable the two column layout.
***
### Custom Notes
Enable of disable the custom company notes panel.
***
### Header Random Color
Enable or disable setting the page header to a random color, based on the INC number.
***
### Custom Color Theme
Will soon be depreciated, sets custom colors for specific fields, ie Company Name.
***
### Auto Open KB Search
Enable or disable automatically opening the KB search panel after page load.
***
### Background
Set a custom 8bit (0-255) RGB value for the page background. Must be in the "R, G, B" format.
***
### Primary Text
Set a custom 8bit (0-255) RGB value for the text. Must be in the "R, G, B" format.
***
### Required
Set a custom 8bit (0-255) RGB value for the background in required fields that have no value. Must be in the "R, G, B" format.
***

## Custom Company Notes
To define the HTML for the current INC's company, click on the lock icon at the right of the panel. Your edits will be saved by pressing the lock icon again to leave edit mode. Changes are rendered immediately upon save.

If you just want to display plain text, the main HTML tags to know is \<br/\> for a line break.

Supports embedded JavaScript and CSS, so you can add functionality on top of just plain text. For example here is the HTML for copying numbers to your clipboard with a single click.

>\<style type="text/css"\>.notebtn:hover{cursor:pointer;color:red;}\</style\>  
>SD Phone: \<span class="notebtn" onclick="navigator.clipboard.writeText(this.innerHTML);"\>657-555-1234\</span\>\<br/\>  
>Outside Helpdesk: \<span class="notebtn" onclick="navigator.clipboard.writeText(this.innerHTML);"\>1-888-555-1234\</span\>\<br/\>  
>Mobile Helpdesk: \<span class="notebtn" onclick="navigator.clipboard.writeText(this.innerHTML);"\>1-800-555-1234\</span\>\<br/\>

### Insert text node

You can create a button to insert dynamic text into either the work notes or comment fields.

Example:  
><text-insert  
>target="comments"  
>text="Hi ${userFN}  
>Please give us a call at XXX-XXX-XXXX so we can help you troubleshoot.  
>The service desk is open 24/7 and this will be the fastest resolution to your issue.  
>If you do not need any further assistance, please respond to my email stating that your issue has been resolved.  
>  
>Thanks,  
>${analyst}  
>${company} IT Service Desk">Button Label\</text-insert>  

the 'target' attribute can be either 'comments' or 'worknotes'

the dynamic variables are inserted with ${variable} and the currently supported variables include
- analyst: Your full name  
- analystFN: Your first name  
- incident: The INC number  
- shortdesc: The short description  
- company: The name of the company  
- userFN: The first name of the affected user  
- companyPN: The service desk phone number  