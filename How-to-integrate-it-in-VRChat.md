Documentation for XRShock intigration in Unity:
Remote Integration:
> 1:
> In the Avatar Parameters add the following bool Parameters:
> RemoteVisible
> RemoteActive

> 2:
> Add a Toggle to your Avatars Menu and add RemoteVisible ther as an Parameters

> 3:
> Drag the Remote Prefab into your Armature and Position it where you want it to be. 

> 4: Add the Component "VRCContactReceiver" to it.
> As Collision Tag you should put you FingerR in there (if you placed it on your Left Hand)
> As a Parameter you should add RemoteActive as Constant.

> 5:Create Animations
> We need:
> RemoteShow: enables Remote
> RemoteHide: disables Remote
> RemoteActivate: enables "enable_this"
> RemoteDeactivate : disable "enable_this"

> 6:
> In your FX Layer:
> Add the Parameters "RemoteActive" and "RemoteVisible"
> Add two layers named "RemoteVisible" and "RemoteActive" and set their weight to 1.

> In "RemoteVisible" , drag the Animations "RemoteShow" and "RemoteHide" in there.
> Make Transitions from "Any State" to both animations.
> Click on those Transitions and add the Condition "RemoteVisible" equals "true", for the the transition to "RemoteShow" 
> and "RemoteVisible" equals "false" for the the transition to "RemoteHide"

> In "RemoteActive" , drag the Animations "RemoteActivate" and "RemoteDeactivate" in there.
> Make Transitions from "Any State" to both animations.
> Click on those Transitions and add the Condition "RemoteActivate" equals "true", for the the transition to "RemoteShow" 
> and "RemoteActive" equals "false" for the the transition to "RemoteDeactivate"
