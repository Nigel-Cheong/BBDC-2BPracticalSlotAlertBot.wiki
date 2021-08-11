NOTE: 
- Ensure you have Python 3 and the necessary libraries installed before proceeding.<br>
- All data keyed in will be stored locally on your device in credentials.json

***

When running "start.py" for the first time, the console will prompt you for some input:

`Enter your BBDC login ID`: Enter your ID which you would use to use to log into the portal. **eg.Your NRIC**<br>
`Enter your BBDC password`: Enter your password which you would use to log into the portal.<br>
`Enter your telegram bot ID (Case Sensitive)`: Paste your newly create telegram bot HTTP API token here. Refer to wiki [here](https://github.com/C-Nigel/BBDC-2BPracticalSlotAlertBot/wiki/Creating-a-new-telegram-bot) to create a new telegram bot.

Once Completed, The bot will start logging into the Portal and retrieving available slots.

### Troubleshoot:

- If `Attempting to connect to your device` keeps appearing, make sure that your newly created telegram bot has been initalized by sending `/start`
- You may manually edit credentials.json manually where necessary if details needs to be changed
