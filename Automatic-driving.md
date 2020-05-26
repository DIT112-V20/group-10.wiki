### The milestone for this page can be found [here.](https://github.com/DIT112-V20/group-10/milestone/9)
## _**Functional Requirements**_
### 1. The user should be able to turn on the automatic driving mode through the application.
* In the first page of the app, the user can choose between manual and automatic driving.
### 2. The user should be able to let the car drive forward and avoid objects automatically.
* Positioned at the front of the car, the LIDAR sensor detects when the car is in risk of driving into an object. If an object is detected, the car will automatically maneuver away from the object and change the direction of the heading.
### 3. The user should be able to switch from the automatic driving mode to the manual control through the application.
* The user can at any point switch from automatic driving to manual driving mode through the buttons of the first page.
#
## _**Non-functional Requirements**_
### 1. The automatic driving button should be intuitive by being clearly positioned and easy to use.
* Once the app is open, the button for automatic driving is visible by being positioned at the middle area of the screen with the font being a contrast color compared to the background.
### 2. The car shall switch from automatic driving to manual control within 3-5 secs from the moment the user touches the control button.
* Through a stable connectivity between the car's ESP32 board and the chosen Wi-Fi network, there should be no issues with successfully switching driving modes.