**The plan is to  rewrite the sketch in order to be compatible with Rubberducky's Syntax though.**

<br>
<b>Writing a Payload:</b><br>
* For individual keypresses or combinations of key presses<br>
"Press:X" or "Press:X+Y" or "Press:X+Y+Z" and so forth.<br> (It expects DECIMAL Values for X,Y,Z,etc)<br>
[Example: "Press:131+114" would output KEY_LEFT_GUI(Windows_Key)+r thus launching the run prompt if connected to a Windows machine]<br>
* List of modifier keys(GUI,ALT,CTRL,ETC) at https://www.arduino.cc/en/Reference/KeyboardModifiers<br>
* ASCII table lookup at http://www.asciitable.com/<br>
<br>
To type out strings of text<br>
"Print:XYZ" Types out "XYZ"<br>
<br>
To type out strings of text followed by the ENTER Key<br>
"PrintLine:XYZ" Types out "XYZ" then presses enter<br>
<br>
To make a delay<br>
"Delay"<br>
--"Delay" would wait for X seconds(length of delay set in esp8266 sketch default=2000ms) before proceeding to next line in the payload<br>