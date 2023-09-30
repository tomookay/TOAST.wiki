In a machine, the following Modes and Cycle types exist

## Manual Mode
![image](https://github.com/tommmooooooo/transline2003/assets/144595622/47133e75-478a-4f6c-9e2a-d7572987937d)

In this mode, any motion in the station can be advanced or returned. The motions are subject to the programmed interlocks. All motions can be performed manually in the correct order to test the motion to perform the entire process of the station.

## Automatic Mode
![image](https://github.com/tommmooooooo/transline2003/assets/144595622/9e898bcf-cb2b-480a-9473-b080da26071f)

In this mode, all the motions that exist as a manual motion will be automatically advanced or returned as part of the programmed sequence to active the status "PART_COMPLETE" 

## Semiautomatic Mode
![image](https://github.com/tommmooooooo/transline2003/assets/144595622/b31237b5-8aea-4a24-ac7c-a44e7f3faf35)

This mode is similar to manual mode, however the prompts on the MotionRow will be displayed to perform the next motion in the sequence. The operator will press each motion in turn to active "PART_COMPLETE"

## Dry Cycle
![image](https://github.com/tommmooooooo/transline2003/assets/144595622/c51f32cf-e146-4bf0-9c3c-e608925c965b)

Dry Cycle is a way of bypassing any "PART_PRESENT" sensors to allow a Manual/Semi-Auto/Automatic mode to be processed without the presence of parts

## Continuous Cycle
![image](https://github.com/tommmooooooo/transline2003/assets/144595622/3dceb360-df96-482b-8217-eb4f937710f6)

Continuous Cycle is a modifier of Automatic Cycle when Auto Cycling to endlessly perform a process, when new parts are entered into the machine

## Single Cycle
![image](https://github.com/tommmooooooo/transline2003/assets/144595622/b0265ad7-919d-4bb3-b96e-17a145eceaa3)

Single Cycle is a modifier of Automatic Cycle when Auto Cycling to perform a single cycle. The Automatic Cycle's "Cycling" state will be FALSE when the Station has reached HOME
