# Installing RatTracker
RatTracker uses ClickOnce deployment. It may trigger SmartScreen warnings, and some types of Antivirus may claim that the application is unsafe. To bypass the SmartScreen warning, click "More information" and select the "Run anyways" button.
Some types of Antivirus also lock the file to scan it during the deployment process, which might cause an exception error. To avoid this problem, temporarily disable your antivirus while installing the program.
(It IS safe to do so; the sourcecode for RatTracker is visible here on GitHub, and it doesn't do anything funky to your system. Promise.)

# Reporting issues
You can report problems with RatTracker here on github, under the Issues tab. Please include as much information as possible about the error, and how to reproduce it. We may ask you for your RatTracker.log, which you can find in your Documents folder, under RatTracker\RatTracker.log.

# Troubleshooting installation issues
ClickOnce sometimes goes completely nutcakes, and refuses to run the application at all. There are a few steps you can try to resolve this:
* Disable your antivirus
* Clean out your OnlineAppCache by running the command _rundll32 dfshim CleanOnlineAppCache_
* Delete all files in _%userprofile%\Local Settings\Apps\2.0\_ and _%userprofile%\AppData\Local\Apps\2.0\_
