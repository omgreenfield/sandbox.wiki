Windows doesn't have standard SSL certs on the system, so every time you go to Twitter or Google or something, you have to manually accept the SSL cert. Ruby doesn't do that for you, so you have to convince Windows to stfu and accept these sites as safe.

How to do:

Download the .pem file from here: http://curl.haxx.se/ca/cacert.pem
Put it in a permanent location on your computer. Your ruby folder is fine (e.g. C:\ruby)
Add the Windows environment variable SSL_CERT_FILE
Window+Pause
Advanced Settings
Environment Variables
Make sure you're adding it in the bottom box. The top box is for user variables. The bottom is for computer-wide variables
Set the value equal to the location you put the cert (e.g. "C:\ruby\cacert.pem" without quotes)
Restart your computer
If you don't want to restart your computer, you can just type SSL_CERT_FILE=c:\ruby\cacert.pem in the terminal that you are running rails s from, but this is temporary and will stop working when you close your terminal.