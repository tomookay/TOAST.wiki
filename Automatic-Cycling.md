## About
It is possible to have an entire project with no Automatic Cycling logic. The machine can be manually controlled indefinitely with an operator performing the motions. When automatic cycling logic is written into the project, the Automatic Cycling state has to be started on the HMI with the "Start Auto Cycle" button on the right of the mode screen or the bottom footer buttons

![image](https://github.com/tommmooooooo/transline2003/assets/144595622/2d18e45f-9b2d-486a-9fe2-ee96fc612e04)

![image](https://github.com/tommmooooooo/transline2003/assets/144595622/2d7ae7d0-2ae0-4a62-9286-4f7e79aca09d)

Automatic Cycling can be stopped in the following ways;
* Using the Stop End of Cycle Request (SEOC). This will Stop the Auto Cycling when the station reaches its IsHome Status

 ![image](https://github.com/tommmooooooo/transline2003/assets/144595622/c7ec7a9b-1e7a-4515-825f-f771941b7889)

* Stop Immediately. This will stop the sequence, regardless of where it is.

 ![image](https://github.com/tommmooooooo/transline2003/assets/144595622/fadae415-950c-441e-a172-df6280edb42d)

* Single Cycle Mode will stop the Auto Cycling when the station reaches its Home Position

 ![image](https://github.com/tommmooooooo/transline2003/assets/144595622/e309ee9d-a13e-494c-99a2-f6972c96a1b2)



Depending on the requirements of the station and the process, it may be necessary to return the station to its Home position before starting Auto Cycling again, but this should be avoided.





