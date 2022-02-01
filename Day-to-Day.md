What are the day to day activities of the touch table? For the most part, the touch table is pretty sustainable, but there are a few things to keep in mind.

**Turning it on:** Currently, this is the job of exhibits, who should turn on the touch table each morning.

**Starting the App:** Once the computer starts, a shell script starts that keeps the touch table app running. This means, if the app ever crashes or fails for whatever reason, the app will reopen after it is closed. This keeps visitors from playing around on the table. If you ever need to do work on the table, you can always connect a keyboard, press with "Windows" key and minimize the app to do any work you need to do or close the shell script.

**Logs:** This is the only real "maintenance" that needs to be done on the table. Whenever the app starts, a new log file is created and stored in the computers `Documents` folder. Usually, once a week I would take these files and move them to a shared folder. However, this folder is not in the Google Drive "Science Engagement..." directory. Instead, there is a separate folder titled "Evaluation," which contains a good bit of info used by external evaluators as well as a "Logs" folder ([https://drive.google.com/drive/folders/1g-zzXRFr9ojx8DA998sIo_QKHNWM13Lp?usp=sharing](https://drive.google.com/drive/folders/1g-zzXRFr9ojx8DA998sIo_QKHNWM13Lp?usp=sharing)), which is where the logs should be placed.  

_Note_: At some point, it's probably possible that the computer could get filled up with a ton of logs, so it's important to transfer these and delete them so they don't clog up the file system.

**Turning it off:** The touch table is set to turn off automatically at 4pm or 6pm (depending on the season). You should take a look at the Windows Task Scheduler to see what time the touch table is currently set to turn off at.

**Event Logs (Troubleshooting):** Sometimes, whenever Sentry sends me an error, I'll open the Windows Event Viewer, where I can see a list of every program running as well as those that have crashed. If the app crashed, you can go to Windows Logs -> Application, where you should find the app listed aside a red X which contains some information about the crash.