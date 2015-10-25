The application [`euler`](../blob/master/src/MainWindow.cpp) allows to inspect Euler angles and quaternions of rotations.
It displays a simple interactive marker in rviz (on topic: `/euler/updates`).

1. Inspect the commits to learn about [creating interactive rviz markers](../commit/ad0ed25c25924bb15a2c27a3219d788014731ac4) and [interconnecting them to the app](../commit/104c86935015933091d5390f9f8b4776abcaeb13).
2. [Augment the marker display](https://github.com/rhaschke/lecture/blob/master/src/RotationControl.cpp#L124) with a frame (composed from three [arrows](http://wiki.ros.org/rviz/DisplayTypes/Marker)).
3. Modify the `MainWindow` class to update the orientation of frame1+2 (adding Euler angles)
and frame1*2 (correctly composing orientations by quaternion multiplication).
4. Analyse when orientations of frame1+2 and frame1*2 are identical.
5. Implement Quaternion slerp to perform interpolation between frame1 and frame2. To this end, clone and modify `main.cpp` and `MainWindow`, such that only two `RotationControl` instances are used. The interpolation should be performed continously, e.g. using a [QThread](http://doc.qt.io/qt-4.8/qthread.html).
6. Create a copy of `main.cpp` and `MainWindow` to display the same orientation with two different Euler angles. Interlink the corresponding instances of `RotationControl`.