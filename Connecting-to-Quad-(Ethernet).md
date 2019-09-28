# Connecting to Quad (Ethernet)

## Ethernet:
1. Connect an ethernet cable between the quad and your computer  
![](https://github.com/cmu-quadcopter/wiki-photos/blob/master/StartQuad4.jpg)
2. Configure IP: Go to [this spreadsheet](https://docs.google.com/spreadsheets/d/1L6ZIkSBuG2rrW2nFRWOxJlAvK0LL87SY-ZD3bQavE3M/edit#gid=0) and pick a number and reserve it for yourself. All computers that connect to the quad by Ethernet need a unique number. We will henceforth call your number X in this article.
### Mac:
1. System Preferences->Network->Ethernet->Unlock
2. Configure: IPv4 Manually
3. Fill in as below, but get a different IP Address from others 10.0.0.X(check [this spreadsheet](https://docs.google.com/spreadsheets/d/1L6ZIkSBuG2rrW2nFRWOxJlAvK0LL87SY-ZD3bQavE3M/edit#gid=0) for your X)  
![](https://github.com/cmu-quadcopter/wiki-photos/blob/master/StartQuad5.png)
4. Then go to your linux terminal and follow the linux instructions below
### Windows:
1. Control Panel\Network and Internet\Network and Sharing Center\Change adapter settings
2. Right click on Ethernet, select properties
3. Select IPv4 in the list, change its properties
4. Set “use the following IP address”
5. Set IP address: get a different IP Address from others 10.0.0.X(check [this spreadsheet](https://docs.google.com/spreadsheets/d/1L6ZIkSBuG2rrW2nFRWOxJlAvK0LL87SY-ZD3bQavE3M/edit#gid=0) for your X)
6. Set subnet mask 255.255.255.0
7. Close all networking windows, clicking “ok” or “accept” whenever possible
8. Then go to your linux terminal and follow the linux instructions below
## Connect to Quad:
1. In Linux: 
```
>> ssh robot@10.0.0.1
>>Password: >> (check "connecting to the quad" google doc, or ask a team member)
```
2. Accept the key, if first time
![](https://github.com/cmu-quadcopter/wiki-photos/blob/master/StartQuad06.png)
3. Should see above if succesful

