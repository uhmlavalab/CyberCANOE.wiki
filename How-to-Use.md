## Simulator Controls
The CyberCANOE package comes with a **Simulator** when you are not able to use Innovator or Destiny. The Simulator allows you control the wands with your keyboard.  
To access the **Simulator** help menu in game hit the **?** key. 

<a href="https://github.com/uhmlavalab/CyberCANOE/wiki/images/simulatorControls.png"><img src="https://github.com/uhmlavalab/CyberCANOE/wiki/images/simulatorControls.png"></a>

---
  
## Inspector Settings
#### CC_CANOE
The **CC_CANOE** script attached to the **CC_CANOE** game object allows you to change settings for the CyberCANOE API.

[[/images/canoeScript.png]]

- **Select Camera** 
  - Select which camera to use
- **Enable Stereo** 
  - Enable/Disable stereoscopic
- **Interaxial** 
  - Interpupillary distance in millimeters
- **Destiny Camera Index** 
  - Change view to different cameras of Destiny
- **Selected Wand** 
  - Sets the current active wand for the simulator
- **Wand Model** 
  - The wand model you wish to be visible
- **Movement Speed** 
  - Set the movement speed of the simulator controls (Only affects WASD key movement)
- **Rotational Speed** 
  - Set the rotation speed of the simulator controls (Only affects WASD key movement)
- **Show Screen** 
  -  Enable/Disable the visibility of the CyberCANOE's Screens.
- **Apply Gravity** 
  - Enable or disable gravity the Canoe/Player experiences. Does not affect other objects in the scene
- **Keyboard Controls** 
  - Enable/disable all keyboard controls to allow developers to utilize the keyboard in their own projects.
- **Click Here Before Building** 
  - Click this button before building your project for Innovator or Destiny. This ensures miscellaneous settings are correct

---

## Interfacing with the API

There are only two classes you have to directly interface with within your scripts.

 - #### CC_CANOE
   - **WandGameObject(Wand wand)**
     - Returns the GameObject of the specified Wand
   - **WandCollider(Wand wand)**
     - Returns the SphereCollider attached to the specified Wand
   - **HeadGameObject()**
     - Returns the GameObject of the head
   - **CanoeGameObject()**
     - Returns the GameObject of the CC_CANOE
   - **RandomRange(int min, int max)**
     - Random int between the range of min and max.
   - **RandomRange(float min, float max)**
     - Random float between the range of min and max.

 - #### CC_INPUT
   - **GetButtonPress(Wand wand, WandButton button)** 
     - Returns true if the 'button' is held down by the specified Wand. 
   - **GetButtonPress(Wand wand, WandButton button)** 
     - Returns true at the frame the 'button' starts to press down (not held down) by the specified Wand 
   - **GetButtonUp(Wand wand, WandButton button)** 
     - Returns true at the frame the 'button' starts to be released by the specified Wand
   - **GetAxis(Wand wand, WandAxis axis)** 
     - Returns a float number of the 'Axis' for the specified Wand. 

### The following are identifers/enumberators for interfacing with CC_INPUT

 - **Wand**
   - **Left** 
     - The left Wand of the CyberCANOE
   - **Right**
     - The right Wand of the CyberCANOE
 - **WandButton**
   - **X**
     - The Wand's 'X' button
   - **O**
     - The Wand's 'O' button
   - **Shoulder**
     - The Wand's 'shoulder' button
   - **Up**
     - The Wand's 'directional pad up' button
   - **Right**
     - The Wand's 'directional pad right' button
   - **Down**
     - The Wand's 'directional pad down' button
   - **Left**
     - The Wand's 'directional pad deft' button
 - **WandAxis**
   - **XAxis**
     - The Wand's joystick X axis
   - **YAxis**
     - The Wand's joystick Y axis
   - **Trigger**
     - The Wand's joystick trigger axis

#### Example script call: 
```c#
//This would return the World Position of the left wand as a Vector3.
CC_CANOE.WandTransform(Wand.Left).position;
```

```c#
//This would return true while the 'O' Button was held down on the right wand.
CC_INPUT.GetButtonPress(Wand.Right, WandButton.O);
```

---

## CCaux_Scripts 
These scripts are good places to see how the CyberCANOE API is interfaced with. Thye are located within the **CCaux_Scripts** folder (**Assets > CC_Assets > CCaux_Scripts**)
  + **CCaux_OmniNavigator.cs** 
    - Starts attached to the CC_CANOE prefab and allows you to move around the environment. This is just one example on how you can navigate within your scene.
  + **CCaux_Navigator.cs** 
    - Another navigational script you can attach to the CC_CANOE game object. The controls for this are similar to modern First Person Shootrs.
  + **CCaux_LineDrawer.cs** 
    - Attached to the **VRWorld_LineDrawer** gameObject in the example scene. This script allows you to paint ribbons in the example scene.
  + **CCaux_Grabber.cs** 
    - Attached to the **CC_WAND_LEFT** and **CC_WAND_RIGHT** gameObjects in the example scene. This script allows you to grab objects.


