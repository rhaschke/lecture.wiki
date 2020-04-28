The application [`euler`](../tree/master/src/euler) allows to inspect Euler angles and quaternions of rotations.
It displays a simple interactive marker in rviz (on topic: `/euler/updates`).

* Download and compile the `lecture` repository as explained [here](ROS-Introduction#catkin-tools).
* Source your `devel space`: `source ~/ros/devel/setup.bash`.
* Launch `rviz` and the `euler` binary: `roslaunch lecture euler.launch`.
* Ensure that the `fixed frame` of `rviz` is set to `world` (instead of `map` which is the default usually).

1. Inspect the commits (e.g. using `qgit`) to learn about [creating interactive rviz markers](../commit/ad0ed25c25924bb15a2c27a3219d788014731ac4) and [interconnecting them to the app](../commit/104c86935015933091d5390f9f8b4776abcaeb13).
2. [Augment the marker display](https://github.com/rhaschke/lecture/blob/master/src/euler/RotationControl.cpp#L124) with a frame (composed from three [arrows](http://wiki.ros.org/rviz/DisplayTypes/Marker)).
3. Modify the `MainWindow` class to update the orientation of frame1+2 (adding Euler angles)
and frame1*2 (correctly composing orientations by quaternion multiplication).
4. Analyze when orientations of frame1+2 and frame1*2 are identical.
5. Implement Quaternion slerp to perform interpolation between frame1 and frame2. To this end, augment an additional `RotationControl` to `MainWindow` class, to visualize the interpolation result. The interpolation should be performed continuously, e.g. using a [QTimer](http://doc.qt.io/qt-5/qtimer.html) or [QThread](http://doc.qt.io/qt-5/qthread.html).
6. Augment `MainWindow` with another `RotationControl` instance to display the same orientation as frame1, but using a different set of Euler axes. Interlink the corresponding instances of `RotationControl` by their signal `valueChanged` and the slot `setValue`. Analyze how the Euler angles are connected.