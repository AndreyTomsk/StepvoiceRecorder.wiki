Stepvoice recorder supports **/record** and **/close** command line parameters. You can use it with standard windows scheduler. Assuming you have 64-bit windows and program is installed in a default folder. All actions are performed in windows console:

### Creating tasks - start recording at 18:00, end at 18:10

_schtasks /create /sc once /st 18:00 /tn SvRecRecord /tr "C:\Program Files (x86)\Stepvoice Recorder\SvRec.exe /record" /f_

_schtasks /create /sc once /st 18:10 /tn SvRecClose  /tr "C:\Program Files (x86)\Stepvoice Recorder\SvRec.exe /stop" /f_

### Getting task status

_schtasks /query /tn SvRecRecord_

_schtasks /query /tn SvRecClose_



### Removing tasks

_schtasks /delete /tn SvRecRecord /f_

_schtasks /delete /tn SvRecClose  /f_

Note: program uses last selected device(s) for recording.
