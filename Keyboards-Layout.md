**At the moment only the US layout is supported on WHID software.**
**(Not sure about WiFi Ducky though).**

However... some tricks exist:

**- Rubber Ducky against Non-English Environments**

http://akasakatonight.com/elkentaro/2016/09/07/multilingual-rubberducky-and-ducky-script/

`REM Open an admin command prompt `

`GUI r`

`DELAY 500`

`STRING powershell Start-Process cmd -Verb runAs`

`ENTER`

`DELAY 2000`

`ALT y`

`DELAY 1000`

`STRING powershell New-WinUserLanguageList en-US`

`ENTER`

`DELAY 500`

`STRING powershell Set-WinUserLanguageList -LanguageList en-US`

`DELAY 500`

`ENTER`

`ENTER`
