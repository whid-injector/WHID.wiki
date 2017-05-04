# **Keyboard Layouts**

## How to Change Keyboard Layouts in WHID's Software and Wifi Ducky
It is very simple, you just need to copy-paste one of the locales from https://github.com/whid-injector/WHID/tree/master/tools/keyboard_layouts and replace _asciimap of Keyboard.cpp

Just follow this video and it will be clear ;]

https://youtu.be/DPYGKdBjZTw


It can also be automated (thanks @Bluearduino20):

https://www.youtube.com/watch?v=R4KqMYCCu4A

https://www.youtube.com/watch?v=gxE7GKLcC2w


***
**[Deprecated] Rubber Ducky against Non-English Environments**

http://akasakatonight.com/elkentaro/2016/09/07/multilingual-rubberducky-and-ducky-script/

It might work even without being Administrator...

    GUI r
    DELAY 500
    STRING cmd
    DELAY 500
    ENTER
    DELAY 1000
    STRING powershell New-WinUserLanguageList en-US
    DELAY 500
    ENTER
    STRING powershell Set-WinUserLanguageList -LanguageList en-US
    DELAY 500
    ENTER
    ENTER
    REM Place here your payload

Here below the original one:

    GUI r
    DELAY 500
    STRING powershell Start-process cmd -Verb runAs
    DELAY 500
    ENTER
    DELAY 2000
    ALT y
    DELAY 1000
    STRING powershell New-WinUserLanguageList en-US
    DELAY 500
    ENTER
    STRING powershell Set-WinUserLanguageList -LanguageList en-US
    DELAY 500
    ENTER
    ENTER
    REM Place here your payload
    DELAY 500
    STRING calc