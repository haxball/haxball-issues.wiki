If you are having problems connecting to rooms try the following things

### Run WebRTC Diagnostics:
[https://www.haxball.com/webrtcdiagnostics](https://www.haxball.com/webrtcdiagnostics)

This page will run a set of diagnostic tests regarding WebRTC, the expected results are:
* Srflx candidates found: YES
* Host candidates found: YES
* Symmetric NAT found: NO

Users that have Symmetric NAT will be unable to join rooms hosted by other users that also have Symmetric NAT. This is a router problem.

### Disabling adblockers and all extensions
Some ad blockers or extensions will prevent webrtc from connecting, see if disabling the ad blocker fixes the problem.

### Try with a different browser
If you normally use Chrome, try installing Firefox and trying with that. If you use Firefox then try installing Chrome.

### Enable DMZ in your router
If your router has Symmetric NAT then DMZ could improve the situation, for that you will need to set up your computer to have a static ip address in your local area network and then configure your router to enable DMZ and point it to your static ip address.