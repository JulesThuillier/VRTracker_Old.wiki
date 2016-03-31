*This page will explain how the calibration sequence works and help you go through your first calibration.*

You can find complementary informations in video here :

[![Calibration video](http://img.youtube.com/vi/LpB0AteUH7A/0.jpg)](http://www.youtube.com/watch?v=LpB0AteUH7A "Calibration video")

## How does it works ?
The goal of the calibration is to determine the real position and orientation of each camera in the real world. This is done by each 2D point recorded by the cameras to a real word position (in 3D). When each camera has at least 4 sets of 2D points associated to real world positions, an algorithm can determine the camera position and orientation.

During the calibration, you will have to put a Tag at different known real world 3D positions, and send that know position to the Gateway.

## Step by step
- First everything has to be connected together (cameras to the gateway).
- Then turn a **Tag on**, a wait for its color to be blue (blue mean it is correctly connected)
- **Connect** your computer to "VR Tracker Gateway" wifi
- **Open** the [Calibration page](http://julesthuillier.com/vrtracker/calibration/) (your Gateway must be connected to internet, or you can load this page while being connected to internet, and then connect to the Gateway Wifi)
- Click **"Connect"** (if you are using your computer as a Gateway, you have to change the IP to your computer's IP)
- In the message log, you will see the **list of camera detected**. Make sure they are all detected
- The **Tag** should have turn **Orange**

**Now you will have to iterate the following sequence until all cameras have seen at least 4 points.**

- **Move the Tag** to a know real world position
- Enter that **position in X Y Z fields** (Z is height). The position usually is given in cm, but if you give the position in inches, then it will output in inches !

![Position claibration](http://julesthuillier.com/vrtracker/wp-content/uploads/2016/03/Capture-d’écran-2016-03-31-à-16.57.05.png)

- **Click** "Add new calibration point"
- The **Tag** color will change to **Red** for 1 second while the **cameras detect** the 2D positions

Once you have recorded enough calibration points (minimum is 4 per camera but more is better for a good quality), simply click **"End"**

You will see in the message log the **real world position of each camera** calculated. You can check if the values seems correct.

Now your system is **fully calibrated !** You can start tracking !

