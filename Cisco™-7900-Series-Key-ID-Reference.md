# About Cisco™ 79XX Key IDs
The 7900 series line of telephones from Cisco™ includes a help or information button in the middle of the key cluster to the right of the telephone. When this key is pressed before another key, the telephone sends the ID back to the call manager to retrieve text from a help file, usually called "_TelecasterHelpText_", and displays it across the status line of the telephone.

This is a listing of IDs for all of the keys on the 79XX series of telephones so that you may script against them to provide for additional functionality. You can display helpful information about a key, function or feature like in the Cisco Call Manager platform or use the "Help" key like a shift or "feature key", essentially doubling the functionality of your telephone with a few lines of code!

### Examples:
* Pressing the "speaker" key by itself provides dialtone on, well--speakerphone. Pressing the help key **_and then_** the speaker key _could_ run a script allowing you to send a system-wide page.

* Pressing the speed dial key for a particular contact dials their office number, while pressing the help key before pressing the speed dial key dials an alternate number for that contact.

This listing of Key and Action IDs are to assist you in changing existing features or scripting new ones using XML. You may view a listing of XML commands and functions as well as a description and example for each at [this link](https://www.cisco.com/c/en/us/td/docs/voice_ip_comm/cuipph/all_models/xsi/8_5_1/xsi_dev_guide/xmlobjects.html#wp1083420), and for a listing of service and internal URIs [here](https://www.cisco.com/c/en/us/td/docs/voice_ip_comm/cuipph/all_models/xsi/9-1-1/CUIP_BK_P82B3B16_00_phones-services-application-development-notes/CUIP_BK_P82B3B16_00_phones-services-application-development-notes_chapter_0101.html#CUIP_RF_P990FDC6_00).

***

## Line Keys
On the CP-7970G, CP-7971G, and CP-7975G there are a total of 8 lighted line, feature and/or speed dial keys to the right of the screen. The Key/Action ID for these keys _**when used as line keys**_ are:

| Line Key | Key ID |
| :-- | :-- |
|1|8012|
|2|8013|
|3|8014|
|4|8015|
|5|8016|
|6|8017|
|7|8018|
|8|8019|

## Feature Keys
When keys are used for anything other than line or line pool access. Example: BLF, Speed Dial or Visual Parking Lot (Feature available in Chan_SCCP-B channel driver for Asterisk and FreePBX [here](http://chan-sccp-b.sourceforge.net)

_Note: The key ID remains the same regardless of the state of the line._

| Feature Key | Key ID |
| :-- | :-- |
|1|8125|
|2|8126|
|3|8127|
|4|8128|
|5|8129|
|6|8130|
|7|8131|
|8|8132|

## 79XX Softkeys (by Key ID)

| Softkey | Key ID |
| :-- | :-- |
| Redial  | 301  |
| New Call | 302 |
| Hold | 303 |
| Transfer | 304 |
| Call Forward, All | 305 |
| Call Forward, Busy | 306 |
| << | 308 |
| End Call | 309 |
| Conference | 313 |
| Park | 314 |
| DnD | 322 |
| Select | 324 |
| Private | 325 |
| DirTrfr | 327 |
| Dial | 2059 |
| More | 8086 |

## Function Cluster

| Function Key | Key ID |
| :-- | :-- |
| Messages | 5012 |
| Directories | 2012 |
| Applications | 3012 |
| Settings | 1012 |
| Help pressed twice | 4000 |
| Help pressed once | 4003 |

## Volume Rocker

| Direction | Key ID |
| :-- | :-- |
| Left (Vol Dn) | 9004 |
| Right (Vol Up) | 9003 |

## Audio Cluster

| Key | Key ID |
| :-- | :-- |
| Headset | 9000 |
| Mute | 9001 |
| Speaker | 9002 |

## Directional Navigation

| Direction | Key ID |
| :-- | :-- |
| Up and Down | 8087 |
| Right | 8165 |
| Left | 8164 |