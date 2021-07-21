Welcome to the 2BRidingSlotAlert wiki!

***NOTE: All data stored in the JSON file is kept locally on your computer and should be kept private at all cost***

## loginCredentials

### username
This should contain your NRIC, which will be placed into the ID textfield on the bbdc login portal page.

Data type: string

example: _"S1234567A"_

### password
This should contain your password for login on bbdc login portal page

Data type: string

example: _"123456"_


## telegramCredentials

### telebotID
Place your telegram bot ID here, provided by telegram after creating a new bot

Data type: string

example: _"2514112:dNibBikh-NOnBBjkNJOJNOH"_

#### How to get telegram bot ID
1) Open telegram and search for @BotFather
2) Type "/newbot" and complete the process to set up a new bot
3) Copy the token and place it into credentials.json, under telebotID

### chatID
This contains your chat ID provided by telegram. It is to allow telegram to identify and enable sending of alerts to you.

Data type: string

example: _"623424142"_

#### How to get your chat ID
1) Open telegram and search for @RawDataBot
2) Copy your chatID and paste into credentials.json, under chatID


## generalSettings

### courseSlelctionRequired
This option is to tell the bot if it needs to select the correct course. Setting it to true is required if you took other courses from BBDC such as class 3/3A. If this is your first time with BBDC, set it to false. Currently it only clicks on confirm and proceeds to next page, might add on more options in the future.

Data type: boolean

example: _true_

* true - bot will select the default 2B course and proceed on
* false - bot will take it as no course selection page will appear

### checkNumberOfDaysInAdvance
This is the number of days in advance you would like the bot to check slot availability for you. Default will be 7 days in advance.

Data type: integer

example: _7_

### refreshTimeIntervalInSeconds
This is the number of seconds the bot will idle before refreshing the availability of slots. 

Data type: integer

example: _600_