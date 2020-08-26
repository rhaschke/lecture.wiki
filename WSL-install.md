# Windows 10 installation

ROS can run [natively in Windows 10](http://wiki.ros.org/Installation/Windows), as a [docker container](https://jack-kawell.com/2019/09/11/setting-up-ros-in-windows-through-docker), or within the linux subsystem.
As the latter approach provides an experience that is (nearly) identical to the Linux experience, I suggest that one.

The following instructions are based on this [blog post](https://jack-kawell.com/2020/06/12/ros-wsl2).

The Windows Subsystem for Linux (WSL2) is a thin virtual machine, which allows to run Linux within Windows 10.

1. Follow these [official instructions to install WSL2](https://docs.microsoft.com/de-de/windows/wsl/install-win10): (in future it will be as easy as [`wsl --install`](https://devblogs.microsoft.com/commandline/the-windows-subsystem-for-linux-build-2020-summary/#wsl-install))
	- In an _admin_ `PowerShell`, enable the WSL feature:

		`Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux`
	- This just enables WSL1. To also enable WSL2, also enable the `VirtualMachinePlatform` feature in the `PowerShell`:

		`Enable-WindowsOptionalFeature -Online -FeatureName VirtualMachinePlatform`

	- You then need to restart your machine to finish the WSL install.
    - To set WSL2 as the default for all newly created Linux distros, execute the following command in a `PowerShell`:

		`wsl --set-default-version 2`

	- Install Ubuntu Linux from the [Microsoft store](https://www.microsoft.com/store/apps/9N9TNGVNDL3Q).
	- [Initialize your newly installed Linux](https://docs.microsoft.com/en-us/windows/wsl/initialize-distro), launching a Linux cmd prompt.

1. To run GUI applications, you need to install and start an X server on Windows. Most people suggest [`VcXsrc`](https://sourceforge.net/projects/vcxsrv/).

	To direct WSL applications to your server, configure the `DISPLAY` variable in your `.bashrc` to point to the WSL nameserver:

	```bash
	echo "export DISPLAY=$(awk '/nameserver / {print $2; exit}' /etc/resolv.conf 2>/dev/null):0" >> ~/.bashrc
	echo "export LIBGL_ALWAYS_INDIRECT=0" >> ~/.bashrc  # required for OpenGL apps like rviz
	```

	Finally, launch `VcXsrv` from the start menu. You can keep all default settings except `Native opengl`, which needs to be disabled.
	Otherwise applications such as rviz will not run as expected.  
	**Note:** You will also need to [open your firewall for `VcXsrv`](https://github.com/cascadium/wsl-windows-toolbar-launcher#firewall-rules) to accept connections from the WSL2 network.
	![screen shot vcxsrv](vcxsrv.png)

1. Follow the [standard instructions to install ROS](http://wiki.ros.org/melodic/Installation/Ubuntu) in your Ubuntu subsystem:
	```
	sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
	sudo apt-key adv --keyserver 'hkp://keyserver.ubuntu.com:80' --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654
	sudo apt update
	sudo apt install ros-melodic-desktop
	sudo rosdep init
	rosdep update
	```

1. Configure your `.bashrc` to source the ROS environment by default:
	```
	echo "source /opt/ros/melodic/setup.bash" >> ~/.bashrc
	```
