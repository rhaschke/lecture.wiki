The application [`euler`](../tree/master/src/euler) allows to inspect Euler angles and quaternions of rotations.
It displays a simple [interactive marker in rviz](http://wiki.ros.org/rviz/Tutorials/Interactive%20Markers%3A%20Getting%20Started) (on namespace: `/euler`).

* Download and compile the `lecture` repository as explained [here](ROS2-Introduction#setup-your-ROS-workspace).  
  Note that C++ is a compiled language. For changes to take any effect, you need to recompile the source code!  
  To this end, run `colcon build` in the root folder of your ROS workspace.  
  Running `colcon build --symlink-install` will install symbolic links to your source files instead of copying them, which allows to see changes immediately to non-compiled files (`.py` or `.launch`) without the need to rebuild.
* Source your workspace: `source ~/ros/install/setup.bash`.
* Launch `rviz2` and the `euler` binary: `ros2 launch lecture euler.launch.xml`.
* Ensure that the `fixed frame` of `rviz` is set to `world` (instead of `map` which is the default usually).

1. Inspect the commits (e.g. using [`github`](../commits) or [`qgit`](https://packages.ubuntu.com/noble/qgit)) to learn about [creating interactive rviz markers](../commit/ad0ed25c25924bb15a2c27a3219d788014731ac4) and [interconnecting them to the app](../commit/104c86935015933091d5390f9f8b4776abcaeb13). There is also a [tutorial on interactive markers](http://wiki.ros.org/rviz/Tutorials/Interactive%20Markers%3A%20Writing%20a%20Simple%20Interactive%20Marker%20Server).  
For a basic introduction to C++ consider one of the many tutorials on the web, for example [this one](https://cplusplus.com/doc/tutorial).
2. [Augment the marker display](https://github.com/rhaschke/lecture/blob/master/src/euler/RotationControl.cpp#L132) with a frame (composed from three [arrows](http://wiki.ros.org/rviz/DisplayTypes/Marker)).
3. Modify the `MainWindow` class to update the orientation of `frame1+2` (adding Euler angles)
and `frame1*2` (correctly composing orientations by quaternion multiplication). To this end, [`connect`](https://doc.qt.io/qt-5/signalsandslots.html) the `valueChanged()` signal of `frame1` and `frame2` widgets to a new `slot` method that computes the corresponding results and updates the other widget's orientation values.
4. Analyze and describe when orientations of `frame1+2` and `frame1*2` are identical.
5. Implement Quaternion slerp to perform interpolation between `frame1` and `frame2` (see quaternion slides of lectures). To this end, augment an additional `RotationControl` widget to the `MainWindow` class, to visualize the interpolation result. The interpolation should be performed continuously, e.g. using a [QTimer](http://doc.qt.io/qt-5/qtimer.html).
6. Augment `MainWindow` with another `RotationControl` instance to display the same orientation as `frame1`, but using a different set of Euler axes. Interlink the corresponding instances of `RotationControl` by their signal `valueChanged` and the slot `setValue`. Analyze how the Euler angles of two different sets of axes are related to each other.