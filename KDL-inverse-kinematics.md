Based on the skeleton in `ikkdl.cpp`, implement the inverse velocity kinematics of a robot such that the end effector will follow an interactive marker in rviz.
The skeleton provides:
- loading of the [`KDL::Tree`](http://www.orocos.org/wiki/main-page/kdl-wiki/user-manual/kinematic-chains/kinematic-chains-kdl-11x) from `robot_description`,
- extracting of the end effector link name
- creation of the corresponding linear `KDL::Chain`
- placing of the interactive marker at the end-effector (using forward kinematics)
In order to correctly work, a robot with at least 6 DoF is required. To this end, load e.g. the [PA10 robot description](https://github.com/ubi-agni/pa10_7c_description) into your ROS workspace.

Do the following:
- Have a look at the loading of the KDL:Tree and the KDL::Chain.
- Compute the twist generating the correction motion to move the end-effector to the marker pose.
- From this twist (better a fraction of 0.1 of its magnitude) compute the corresponding joint velocities
using the inverse Jacobian ([`KDL::ChainIkSolverVel_pinv`](http://docs.ros.org/melodic/api/orocos_kdl/html/classKDL_1_1ChainIkSolverVel__pinv.html)).
- Check for instabilities close to singularities, e.g. at the border of the workspace.
- Replace `KDL::ChainIkSolverVel_pinv` with [`ChainIkSolverVel_pinv_nso`](http://docs.ros.org/melodic/api/orocos_kdl/html/classKDL_1_1ChainIkSolverVel__pinv__nso.html).
Check the behaviour in singularities for different values of `eps`.