# Note about antiviruses false positives

The recent bad habit of windows defender and some other antiviruses to falsely claim any new release as "malicious"  makes really harder to distribute new versions : antivirus tends to falsely detect fresh SimHub version for a couple of hours then clears it. 

The issue tends to get amplified due the vast variety of telemetry reading methods included in SimHub (UDP, TCP, Shared memory, direct memory access, telemetry plugins injection, cryptography to access secured telemetry like GT7...)

Unfortunately this will get worse and worse, it's called _Reputation based_, _AI detection_ , _small developers bullying_ (... strike the useless mention), and to make it simple it consists to mark most fresh exe as "malicious" with various intimidating detection names.

Each new version is submitted prior to release to [Virustotal](https://www.virustotal.com/) (both zip and separate installer exe) as well as [Microsoft defender](https://www.microsoft.com/en-us/wdsi/filesubmission) to get it cleared.


The symptoms can be from the most obvious to more subtil, sometimes it will simply block the installer, but in some other cases it will block/delete the installed executable making SimHub unusable. 

## In case of false positives with Microsoft Defender

Since the installer is submitted to microsoft it gets always cleared within the day maximum.

In case you already got a false positive you will need to force update defender. Make sure to follow the microsoft instructions available here https://www.microsoft.com/en-us/wdsi/defenderupdates (see Trigger an update , this is really important to follow those command line instructions to clear any false positives cached by defender)

## In case of false positives with another antivirus

Do not hesitate to report it to your antivirus vendor so they can fix it.

You can find a rather complete false positive report procedures list per vendor here : https://www.av-comparatives.org/dealing-with-false-positives-reporting-issues-to-antivirus-vendors/

## I don't want to bypass my antivirus alert. In the wait what can I do ?

This is perfectly legitimate and I really deplore that those almost unavoidable false positives can put any doubts about the innocuity of SimHub. 

As a first step make sure to submit the false positive to your Antivirus vendor so they can fix it (see previous paragraph). 

In the wait you can access all the previous releases here https://github.com/SHWotever/SimHub/releases. Older releases are usually already cleared by most antiviruses



