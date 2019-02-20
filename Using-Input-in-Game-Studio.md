# Using input in Game Studio
This a quick guide on how to use input inside of the Game Studio engine.

### Enums

Game Studio provides several enums to refer to different types of controller input, regardless of platform and/or controller vendor.

Here are listed all of the different enums, detailing what their intended controller type is and giving vendor specific examples to indentify which button the vendor/platform agnostic button compares to. 

#### Joystick Buttons
The joystic buttons enum allows you to specify joystick buttons independently of the user's controller brand.

`enum JoystickButtons`

* TopFaceButton

Refers to the button found on the top of the joystick's four button wheel, for XBox controllers this is the X button and for PS4 controllers this is the triangle button.

* RightFaceButton

Refers to the button found on the right of the joystick's four button wheel, for XBox controllers this is the B button and for PS4 controllers this is the circle button.

* BottomFaceButton

Refers to the button found on the bottom of the joystick's four button wheel, for XBox controllers this is the A button and for PS4 controllers this is the X button.

* LeftFaceButton

Refers to the button found on the left of the joystick's four button wheel, for XBox controllers this is the X button and for PS4 controllers this is the square button.

