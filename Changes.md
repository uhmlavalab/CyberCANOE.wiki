### 1.13
- Added option to enable/disable keyboard simulator controls to allow users to have access to keyboard for their projects.
- New control scheme for CCaux_Navigator. Use this script for controls similar to a First Person Shooter.
- CCaux_OmniNavigator is set to be the default navigational controls on he CC_CANOE prefab.
- Navigation controls are set to default to Right Hand
- A bird model is attached as a cursor to the CCaux_OmniNavigator to help users understand control scheme. 
    - When the user pulls the trigger the wand's model will change to the bird model. Will reset to previous model after trigger is released.
- Changed CCaux_LineDrawer to be compatible with Unity 5.6.
- Fixed Destiny screen rotations. Before CC_DESTINY_SCREENS parent rotated -150', now set to 0 and all child screens have been fixed accordingly.
- Unity's Random class is currently not synced between nodes. Use the following methods for the time being.
```c#
//Returns an int value between min and max. Inclusive
CC_INPUT.RandomRange(int min, int max);

//Returns a float value between min and max. Exclusive
CC_INPUT.RandomRange(float min, float max);
```

### 1.12
- New CCaux_OmniNavigator control scheme script.