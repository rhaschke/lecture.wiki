The application [`euler`](../blob/master/src/MainWindow.cpp) allows to inspect Euler angles and quaternions of rotations.
It displays a simple interactive marker in rviz (on topic: `/euler/updates`).

Inspect the commits to learn about [creating interactive rviz markers](../commit/ad0ed25c25924bb15a2c27a3219d788014731ac4) and [interconnecting them to the app](../commit/104c86935015933091d5390f9f8b4776abcaeb13).

Modify the `MainWindow` class to update the orientation of frame1+2 (adding Euler angles)
and frame1*2 (correctly composing orientations by quaternion multiplication).

Analyse when orientations of frame1+2 and frame1*2 are identical.

Create a copy of `main.cpp` and `MainWindow` to display the same orientation with two different Euler angles. Interlink the corresponding instances of `RotationControl`.