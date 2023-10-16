## About

Each message section in the project has 1000 messages of length 255 char.

The text of the messages is recorded as text lists in the XAE.

![image](https://github.com/tomookay/transline2003/assets/144595622/f799660c-04b2-4728-9004-1e50c7b0f97a)

The use of text lists allows the use of multiple languages, so the ASCII/Unicode text is recorded and translated outside of the PLC environment, in this case in XML. 

![image](https://github.com/tomookay/transline2003/assets/144595622/06727911-afb6-4daf-b088-ccf2d6b5ecc2)

More Languages can be added, but the LanguageLocation ENUM (line location within the XML) would have to be altered if multiple are used, outside the consideration of the ENUM

![image](https://github.com/tomookay/transline2003/assets/144595622/d003d56f-78c0-467c-add0-129bb79d2499)

All of the messages present in the XAE are copied to the PLC on the activation of a project. If the PLC is not connected to the XAE, they will have to be copied across manually to the XAR

![image](https://github.com/tomookay/transline2003/assets/144595622/8d83c7f2-17b8-40bb-89a4-86b746a21f1e)



## Messages

Each station from 1-6 contains the following message types
* Alarms - 
A message to stop the auto cycle process and semi auto advance processes 
* Warning -
A message that does not stop the process, but will be an issue if not resolved
* Prompts -
A message that displays the current state of the station. This is normally what current action is performed AND the expected next motion

All messages are pre-populated and can be entered in an ad-hoc basis

![image](https://github.com/tomookay/transline2003/assets/144595622/200fbb02-340a-421b-adf7-bafbddbbe488)

Each motion, within each station pre-presumes each group of alarm and prompt messages for timeout messages for that station and row.

![image](https://github.com/tomookay/transline2003/assets/144595622/dd30231d-6b7c-453b-b2ed-f7d37a2ed3c8)

This means that for each of the standard five fault messages,
1. Failed to Advance
2. Failed to Return
3. Lost Advance Switch
4. Lost Return Switch
5. Switch Fault (both switches ON)

-are already programmed within each stations group of messages, and no action is required to enable the messages, with the exception of entering the message text.

## PLC Reading Messages

The PLC reads the messages from the XML on the C:\ of the PLC. This will be read on the firstscan bit of the PlcInfoTask1.FirstCycle from the PLC datatype

![image](https://github.com/tomookay/transline2003/assets/144595622/36466725-9bf2-4712-a652-15e6c58ad6f5)



