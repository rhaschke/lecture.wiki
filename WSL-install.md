# Windows 10/11 installation

ROS can run [natively in Windows 10/11](http://wiki.ros.org/Installation/Windows), as a [docker container](https://jack-kawell.com/2019/09/11/setting-up-ros-in-windows-through-docker), or within [WSL](https://docs.microsoft.com/windows/wsl).  
As the latter approach provides an experience that is (nearly) identical to the Linux experience, I suggest that one.

The Windows Subsystem for Linux (WSL2) allows to install and run a Linux distro(s) within Windows 10/11.  
Linux apps are seamlessly integrated into Windows, consuming resources as required (and not being restricted to dedicated CPU cores as with usual VM solutions).

1. Follow the [official installation instructions](https://docs.microsoft.com/windows/wsl/install) to install WSL2 and Ubuntu 20.04 (Focal).  
Note that there are [different install instructions for older versions of Windows 10](https://docs.microsoft.com/windows/wsl/install-manual).
	<details>
	<summary>Advanced configuration</summary>
	
	WSL2 employs Windows' virtualization capabilities to run an [open-source linux kernel (patched by Microsoft)](https://github.com/microsoft/WSL2-Linux-Kernel).  
	The distribution is installed into a virtual disk, located in `%LOCALAPPDATA%\Packages\distribution\LocalState\ext4.vhdx` by default.

	**Share a Linux installation between different users.**
	1. Relocate the virtual disk file to a shared location:
		```sh
		wsl -l                                                 # list your available distros
		wsl --export Ubuntu %TMP%\ubuntu-wsl.tar               # export filesystem as tarball
		wsl --unregister Ubuntu                                # deinstall distro, removing ext4.vhdx
		wsl --import Ubuntu W:\ubuntu-wsl %TMP%\ubuntu-wsl.tar # import tarball to custom location W:\ubuntu-wsl
		wsl -l
		```
		**Note**:  You can also edit the location of the virtual disk file in the registry and just move it around instead of exporting + importing. See next step.
	2. Copy the WSL registry entry between users:
		- First, ensure that WSL is not running: `wsl --shutdown`
		- Linux distros are stored in the user registry: `Computer\HKEY_CURRENT_USER\SOFTWARE\Microsoft\Windows\CurrentVersion\Lxss`
		- Open `regedit`, locate this entry, find the linux distro you want to share, and export the corresponding registry structure.
		- In the other user's login, import the registry file.

	**Enable ssh into WSL**  
	Essentially, your WSL is a separate virtual machine, having its own IP address. Hence, there are two options to ssh into your WSL machine:
	- Run an ssh server in Windows and forward any traffic to the WSL machine and its ssh server, described [here](https://www.hanselman.com/blog/how-to-ssh-into-wsl2-on-windows-10-from-an-external-machine).
	- Directly run a WSL bash when `ssh`ing into your Windows machine, described [here](https://www.hanselman.com/blog/the-easy-way-how-to-ssh-into-bash-and-wsl2-on-windows-10-from-an-external-machine) as follows:
		```sh
		Add-WindowsCapability -Online -Name OpenSSH.Server  # Install ssh server in Windows
		Set-Service -Name sshd -StartupType 'Automatic'     # Automatically start sshd service
		# Configure bash.exe as your default ssh shell
		New-ItemProperty -Path "HKLM:\SOFTWARE\OpenSSH" -Name DefaultShell -Value "C:\WINDOWS\System32\bash.exe" -PropertyType String -Force
		```
	</details>


1. To run GUI applications, Windows needs to run an X server. Latest versions of WSL2 already provide a seemless GUI integration.
	<details>
	<summary>For older releases follow these hidden instructions.</summary>
	Most people suggest [**`VcXsrc`**](https://sourceforge.net/projects/vcxsrv/).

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
	</details>

1. Follow the [standard instructions to install ROS](http://wiki.ros.org/noetic/Installation/Ubuntu) in your Ubuntu subsystem:
	```sh
	sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
	curl -s https://raw.githubusercontent.com/ros/rosdistro/master/ros.asc | sudo apt-key add -
	sudo apt update
	sudo apt install ros-<distro>-desktop ros-<distro>-agni-tf-tools

	sudo apt install python3-rosdep python3-catkin-tools
	sudo rosdep init
	rosdep update
	```

1. Configure your `.bashrc` to source the ROS environment by default:
	```sh
	echo "source /opt/ros/<distro>/setup.bash" >> ~/.bashrc
	```

1. Test your installation:
	```sh
	roscore &  # This just outputs some logs in the console
	rviz  # This should open a visualization window
	```

1. I suggest using [Visual Studio Code](https://code.visualstudio.com/) for development (in a WSL environment and in general).  
   It provides an [extension to access your WSL environment](https://code.visualstudio.com/docs/remote/wsl).