Welcome to the heat wiki!

Software: Very basic android app to send ssh commands to the openwrt router which then tells the servos (which are connected to the router via usb but are seen are serial devices) to move thus pushing the buttons. 

Hardware: 2 servos, arduino, & wr-703n running openwrt, kankun smart plug.Misc items e.g. cable ties. Cost: 70 bucks tops.

This photo is actually MarkII. MarkI involved soldering a serial connection on the digistat (so no servos involved) but when that failed no one except me could fix it and that doesn't scale. If MarkII fails, it can be de-coupled by a pair of scissors and operated manually.

Here is what it looks like:
[[https://github.com/romperstomper/servoserial/blob/master/heating.jpg|alt=heating]] 

The background is that I got a flyer through the door offering a new 'smart' digistat offering to remotely control heating/hot water. The cost was 300e with a recurring 12e per month(!) fee for connectivity (they were actually using sms gateways).
I thought I could do it a lot cheaper with no recurring fees.

MarkI: I got a small router with a usb port and used a usb-serial converter and soldered it to the digistat. Then used ssh to the router (scripts are in the repo) to control the heating. worked fine until it didn't (serial connection on digistat stopped working).

MarkII: Realized that the unit still worked when the buttons were manually pressed so I decided to do some physical computing. I added an arduino to the router via usb and wired 2 servo to the arduino. When I had all that working I could ssh into the router, tell the router to send a signal to /dev/ttyACM0 (the serial connection the arduino was connected to). I had written code on the arduino to constantly listen to the serial port and depending on the signal that came in, the arduino then moved the servos (arduino is particularly useful for analog devices e.g. servos that communicate via PCM). 

Worth noting that once this was in place I began to rely on it and if it stopped working (wifi bridge between heating router and main router say) it became annoying. So I used the principles that we live by in SRE - 'without monitoring you have no service' and built monitoring for the heating. My main router runs a test ssh to the heating router every 1m. If it can't connect 3 times in a row then it remotely reboots the heating router via kankun smartplug. If it doesn't come online after that I get an email to go and investigate it. 
