Welcome to **piblock**!

Piblock is a fork of the jcblock call blocking program that I have modified.
I am running everything on a headless RaspberryPi 3 that is internet connected. I use the Sewell "Accelerator" USB modem and an iPhone 4 running an SSH client as a display.
I found I had to add a 4.7K ohm resister across the phone line's tip and ring to have the modem see the caller ID data. 

I have been experimenting with IBM Bluemix and have used it to add speech to the piblock program.The RaspberryPi 3 is attached via bluetooth to a small speaker and announces callers and, if applicable, their disposition.  
Using Node-Red it was simple to add an interface that monitors piblock calls.

Here is a sample of the voice output: [blacklisted caller](https://github.com/rodan123/piblock/blob/master/jcadmin-piblock/screenshots/temp.wav)

![Node-Red](https://github.com/rodan123/piblock/blob/master/jcadmin-piblock/screenshots/noderedl.png)

This wiki is rudimentary, at best. If there is any interest, I will try to expand it as time permits.

![iPhone](https://github.com/rodan123/piblock/blob/master/jcadmin-piblock/screenshots/piblock-iphone-1.jpg)
