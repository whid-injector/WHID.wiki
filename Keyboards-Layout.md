**At the moment only the US layout is supported on WHID software.**
**(Not sure about WiFi Ducky though).**

However... some tricks exist:

**- Rubber Ducky against Non-English Environments**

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
