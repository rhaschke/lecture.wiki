# Windows 10 installation

ROS can run [natively in Windows 10](http://wiki.ros.org/Installation/Windows), as a [docker container](https://jack-kawell.com/2019/09/11/setting-up-ros-in-windows-through-docker), or within the linux subsystem.
As the latter approach provides an experience that is (nearly) identical to the Linux experience, I suggest that one.

The following instructions are based on this [blog post](https://jack-kawell.com/2020/06/12/ros-wsl2).

The Windows Subsystem for Linux (WSL2) is a thin virtual machine, which allows to run Linux within Windows 10.

1. Follow the instructions on [this page](https://www.omgubuntu.co.uk/how-to-install-wsl2-on-windows-10) to install WSL2 and Ubuntu 20.04 (Focal) therein. Note that there are different commands to execute for different versions of Windows 10 (1903/1909 vs. 2004). Please read the instructions carefully.  You can also follow the [official install instructions](https://docs.microsoft.com/de-de/windows/wsl/install-win10) but skip the first section on insider build...

1. To run GUI applications, you need to install and start an X server on Windows. Most people suggest [**`VcXsrc`**](https://sourceforge.net/projects/vcxsrv/).

	To direct WSL applications to your server, configure the `DISPLAY` variable in your `.bashrc` to point to the WSL nameserver:

	```bash
	echo "export DISPLAY=$(awk '/nameserver / {print $2; exit}' /etc/resolv.conf 2>/dev/null):0" >> ~/.bashrc
	echo "export LIBGL_ALWAYS_INDIRECT=0" >> ~/.bashrc  # required for OpenGL apps like rviz
	```

	Note that you can paste stuff from the clipboard into a Linux terminal via a right mouse button click.

	Finally, launch `VcXsrv` from the start menu. You can keep all default settings except `Native opengl`, which needs to be disabled.
	Otherwise, applications such as rviz will not run as expected.

	**Note:** You will also need to [open your firewall for `VcXsrv`](https://github.com/cascadium/wsl-windows-toolbar-launcher#firewall-rules) to accept connections from the WSL2 network.

	![screen shot vcxsrv](vcxsrv.png)

	To test your X server configuration, you could start an X11 application like this:
	```sh
	sudo apt install xterm  # Install the X11 application xterm
	xterm &  # This should open a terminal in a new window
	```
	If this shows an error like `xterm: Xt error: Can't open display: ...`, check that you have started your X server correctly.
	You also might want to check the actual display name used by the X server. To this end, hoover with your mouse over the X-server icon in the system tray:

	![screen shot system tray](systray.png)

	In the example, `ares:0.0` is shown. Try the following command then (replacing `ares:0.0` with your display name):
	```sh
	DISPLAY=ares:0.0 xterm
	```
	and if it works change the `DISPLAY` variable in your `.bashrc` accordingly.

1. Follow the [standard instructions to install ROS](http://wiki.ros.org/noetic/Installation/Ubuntu) in your Ubuntu subsystem:
	```sh
	sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
	sudo apt-key adv --keyserver 'hkp://keyserver.ubuntu.com:80' --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654
	sudo apt update
	sudo apt install ros-noetic-desktop ros-noetic-agni-tf-tools

	sudo apt install python3-rosdep
	sudo rosdep init
	rosdep update
	```

1. Configure your `.bashrc` to source the ROS environment by default:
	```sh
	echo "source /opt/ros/noetic/setup.bash" >> ~/.bashrc
	```

1. Test your installation:
	```sh
	roscore &  # This just outputs some logs in the console
	rviz  # This should open a visualization window
	```
