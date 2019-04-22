# About Cisco™ 79XX Key IDs
The 7900 series line of telephones from Cisco™ includes a help or information button in the middle of the key cluster to the right of the telephone. When this key is pressed before another key, the telephone sends the ID back to the server (_Unity, Call Manager, or Asterisk_) to retrieve text from a help file, usually called TelecasterHelpText, and displays it across the status line of the telephone.

This listing of Key and Action IDs are to assist you in changing existing features or scripting new ones using XML. You may view a listing of XML commands and functions as well as a description and example for each at [this link](https://www.cisco.com/c/en/us/td/docs/voice_ip_comm/cuipph/all_models/xsi/8_5_1/xsi_dev_guide/xmlobjects.html#wp1083420), and for a listing of service and internal URIs [here](https://www.cisco.com/c/en/us/td/docs/voice_ip_comm/cuipph/all_models/xsi/9-1-1/CUIP_BK_P82B3B16_00_phones-services-application-development-notes/CUIP_BK_P82B3B16_00_phones-services-application-development-notes_chapter_0101.html#CUIP_RF_P990FDC6_00).

***

## Line Keys
For the 7970G, there are a total of 8 lighted line, feature and/or speed dial keys to the right of the screen. The Key/Action ID for these keys _**when used as line keys**_ are:

1. 8012
1. 8013
1. 8014
1. 8015
1. 8016
1. 8017
1. 8018
1. 8019

## Feature Keys
When keys are used for speed dialing, visual parking lot, feature activation, BLF status change (Available in Chan_SCCP-B for Asterisk and FreePBX [here](http://chan-sccp-b.sourceforge.net).

_Note: The key ID remains the same regardless of the state of the line._

1. 8125
1. 8126
1. 8127
1. 8128
1. 8129
1. 8130
1. 8131

To be completed.
4/22/19 KPC