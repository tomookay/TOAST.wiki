## About
The MotionRow is the core of the machine. Each element of a machine can be described as a motion

* Pneumatic/Hydraulic Cylinders
* Servo drives existing in a linear axis or spindle axis
* Electronic Devices, such as RFID readers
* Handshakes with external devices that perform a function

Every element can be described as being "Advanced" and its opposite function of "Returned". Further description of the device, e.g. a pneumatic cylinder driving a clamp can be advanced described as "Clamp" its returned function described as "Unclamp"

The PLC controls devices in the form of "Advanced" or "Returned" but custom text describing the logical function as "Clamp" or "Unclamp" can be entered

# General

## MotionRow Explanation
![image](https://github.com/tommmooooooo/transline2003/assets/144595622/53dec710-7e84-4fde-bb48-ab7e58f57800)

Each element of the motion is displayed as the motion row. From this view many status can be inferred as to the current station of the device performing the motion. On the above example for a clamp on a pneumatic cylinder, the following can be inferred

* There is no power on either side of the valve
* There is no feedback on either side of the mechanics, in terms of feedback switches.
* There is no manual request on either side of the motion
* The motion is not required to actuate for the next step in the process

As each Motion changes state on the machine, the indicators on the MotionRow will change to display that state

## Returned feedback switch with no Return actuator function
![image](https://github.com/tommmooooooo/transline2003/assets/144595622/433b6d78-7bab-4410-baf0-de5efc8b2a2b)

The motion is returned with a feedback switch, but there is no return actuation on a driving valve, e.g. pneumatic


## Returned feedback switch with Return actuator function

![image](https://github.com/tommmooooooo/transline2003/assets/144595622/24e0718b-07e5-476c-b07a-8b78176755de)

This is the typical state a motion will be in when no task is being performed by the motion. The valve for return and the feedback switch are both TRUE

## Returned feedback switch with Advance actuator function

![image](https://github.com/tommmooooooo/transline2003/assets/144595622/1a583f80-c6f8-4ee1-af18-1f797e81b31a)

This is the typical state a motion will be in when the cylinder is returned to its safe position, but either a manual or automatic request has started the motion to advance into the workpiece or next step in the process

## Advance feedback switch with Advance actuator function

![image](https://github.com/tommmooooooo/transline2003/assets/144595622/c97fbc10-9818-4e13-b032-5856346ad9ae)

This is the typical state a motion will be in when the cylinder is advanced into the workpiece. Depending on the actuator type, it may be required to keep the actuator TRUE to keep the Advanced motion (Clamped)

## Advance feedback switch with Return feedback switch

![image](https://github.com/tommmooooooo/transline2003/assets/144595622/64464d1a-ca34-497b-984d-53cfee2aba43)

This is a fault state with the machine in terms of sensor installation / alignment. Because of the visual feedback, this fault state is communicated to the human operator/setter

## Free Text value feedback

![image](https://github.com/tommmooooooo/transline2003/assets/144595622/0a7a29a3-c4e9-43c1-92d5-a7e5f8f6c5a0)

Each motion has a free text entry as %s to allow a value to be passed into the MotionRow. This could be a speed feedback in RPM, part type data from an RFID tag, temperature in C, fluid flow in liter/min, etc)

## Prompting for next step in process

![image](https://github.com/tommmooooooo/transline2003/assets/144595622/7198d92d-cb2a-4539-aa01-f6f0d7d8b9ef)

If the row is programmed to have a prompt for the motion side (Advance or Return), then the indicator will display as the next motion to be pressed or the next step to be taken in semi-automatic or automatic mode without user involvement

## Display of Interlock Satisfied

![image](https://github.com/tommmooooooo/transline2003/assets/144595622/8dfe19e5-3e65-4346-880e-6caf76f74646)

If the row's motion interlock is satisfied for the motion, i.e. The motion is safe to perform, then the interlock triangle will be lit. It is likely that the interlock and prompt will be lit at similar times for a given process, but the distinction is that the interlock will stop machine damage for a given set of motion configurations and the prompt will be for completing the process. For example, it is possible to re-drill a hole, endlessly without damage to the part or machine, but the coolant must be on for any use of the drill.

 
# Row Configuration

Each MotionRow can be configured to display part, or all of the elements within the row. This is performed by use of the enum in the input pin of the FB_HMI_Control FB.

![image](https://github.com/tomookay/transline2003/assets/144595622/e5342a53-550e-4cdd-912e-6e403d52e180)

Examples of Row usage

![image](https://github.com/tomookay/transline2003/assets/144595622/f9b29930-7ce7-4dfa-8a2c-8c4fd6e67b1b)

By listing rows in such a way, more complex motions and their complete status can be displayed that does not contain relevant elements if two rows were used, e.g.

* Cylinders with dual advance switches
* Servo drives moving to positions which are all advanced from .HOME
* Robot motions that do not have a returned position
* Motions with multiple positions that do not involve a move to returned
* proportional cylinders that have multiple positions
* Critical process values from a servo drive from a single motion, e.g. mm and kN can be displayed in a separate motion row as the motion

## Manual Axis Motion

It is possible to move each servo / NC axis configured in a given system by use of the manual axis screen.

![asdasda](https://github.com/tomookay/transline2003/assets/144595622/5631bae5-641f-4ff9-b616-462eba87ba14)

The axis, motion type, speeds, etc can be selected by the use of a special motionRow instance on the screen

The moveAbs/moveRel, moveJog will be connected to the NC logic for each drive elsewhere in the program

## Adding Text

It is possible to add text into the header comment and add the desired text for the MotionRow in the XML as below. The TOAST-ImportTool can then read the project and then create a new MotionRowText.TcTLO file that can be read by the XAE. In all MotionRow functions in the template, all the XML is pre-existing. Only the text has to be edited. Do not alter the Station Number or Motion Row Number from the intended station/Row. The <ManSeq> tags are non-functional currently.

![image](https://github.com/tomookay/TOAST/assets/144595622/f36ae327-256d-46ef-ac4c-796970a3b4b3)



