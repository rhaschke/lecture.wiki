# Windows 10 installation

ROS can run [natively in Windows 10](http://wiki.ros.org/Installation/Windows) or within the linux subsystem.
As the latter approach provides an experience that is (nearly) identical to the Linux experience, I suggest that one.

The following instructions are based on this [initial blog post](https://janbernloehr.de/2017/06/10/ros-windows).

The Windows Subsystem for Linux (WSL) is a compatibility layer which allows to run Linux within Windows 10.

1. Follow these official instructions to install WSL:
	- In an _admin_ `PowerShell`, enable the WSL feature:

		`Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux`
	- Install Ubuntu Linux from the [Microsoft store](https://www.microsoft.com/store/apps/9N9TNGVNDL3Q).
	- [Initialize your newly install Linux](https://docs.microsoft.com/en-us/windows/wsl/initialize-distro), launching a Linux cmd prompt.

2. To run GUI applications, you need to install and start an X server on Windows. Most people suggest [`VcXsrc`](https://sourceforge.net/projects/vcxsrv/).

	To direct WSL applications to your server, configure the `DISPLAY` variable in your `.bashrc`:

	```echo "export DISPLAY=:0" >> ~/.bashrc```

	Finally, launch `VcXsrv` from the start menu. You can keep all default settings except `Native opengl`, which needs to be disabled.
	Otherwise applications such as rviz will not run as expected.
	![screen shot vcxsrv](vcxsrv.png)

2. Follow the [standard instructions to install ROS](http://wiki.ros.org/melodic/Installation/Ubuntu) in your Ubuntu subsystem:
	```
	sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
	sudo apt-key adv --keyserver 'hkp://keyserver.ubuntu.com:80' --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654
	sudo apt update
	sudo apt install ros-melodic-desktop
	sudo rosdep init
	rosdep update
	```

3. Configure your `.bashrc` to source the ROS environment by default:
	```
	echo "source /opt/ros/melodic/setup.bash" >> ~/.bashrc
	```
