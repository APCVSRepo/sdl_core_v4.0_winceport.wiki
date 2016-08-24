## Environment Configuration
* OS: Windows7<br>
Note: This wiki is build on windows7 32-bit system, for 64-bit system, please download corresponding software.
* Install [CMake](https://cmake.org/files/v3.4/cmake-3.4.1-win32-x86.exe)<br>
Note: If ask you about adding to the Path environment variable. Press `Yes`, or set Path environment variable manually.
* Install [Python](https://www.python.org/ftp/python/2.7.7/python-2.7.7.msi)
* Install [Visual Studio 2008](https://www.microsoft.com/en-us/download/details.aspx?id=7873)
* Install WinCE SDK.<br>
Please contact your head unit OEM to offer correlative SDK.

## Build
* Clone SmartDeviceLink reporsitory or directly download zip archive file.<br>
  clone command: ```git clone https://github.com/APCVSRepo/sdl_core_v4.0_winceport.git ```
* Open windows command prompt(cmd.exe) or run other Unix style bash on windows such as git Bash 
* Go to directory of cloned repository
* Make a new build directory and go to build directory<br>
Suggest make build directory in same level of source code directory in order to keep source code clean
* Run CMake command:<br>
`cmake -G "Visual Studio 9 2008 'INSTALLED WINCE SDK NAME'" -DCMAKE_BUILD_TYPE="Release" -DCMAKE_SYSTEM_NAME=WindowsCE -DPROJECT_SDK_NAME="xxx" /Path/to/source/code`<br>
For example: if installed WinCE SDK name is CHSINT SDK For WinCE 6.0 (ARMV4I), no special PROJECT_SDK_NAME, then run commands as<br>
`cmake -G "Visual Studio 9 2008 CHSINT SDK For WinCE 6.0 (ARMV4I)" -DCMAKE_BUILD_TYPE="Release" -DCMAKE_SYSTEM_NAME=WindowsCE /Path/to/source/code`
Note:<br> 
    + `"INSTALLED WINCE SDK NAME"` string must be replaced by your specified WinCE SDK name which was just installed in Environment Configuration step.<br>
    + `CMAKE_BUILD_TYPE` variable default value is "debug", should be specified if need "Release" type<br> 
      **Note:**<br>
      if you are in debugging, you may need to add command ```-DBUILD_TEST=ON, -DENABLE_LOG=ON``` at the end to enable Unit testing function and log print function, they are set to OFF in default.
    + `PROJECT_SDK_NAME` variable mostly don't need, if this variable is absent, it means to use libusb to realize USB function in code. Otherwise, it can specify the customized code for USB connection without libusb library, in this situation, you are required to modify the codes in sdl core and change CMakeListst.txt to let build steps success(such as iAP).<br> 
    + `BUILD_TARGET_LIBRARY` variable is used for generating dynamic library, should add this variable BUILD_TARGET_LIBRARY=ON.
* After CMake configuration and generation both done, there will have a smartDeviceLinkCore.sln file, open it with Visual Studio 2008
* Set smartDeviceLink project as startup, choose right value in configuration manager corresponding with CMake_BUILD_TYPE value and CMAKE_WINCE_SDK value.
* Find the ALL_BUILD project, right click and then choose "Build" to build, waiting build is finished. Find the INSTALL project, right click and then choose "Build" to build, waiting build is finished.
* After building done, the executable file will be located in %BUILD_DIR%\bin

## Run
* Configure the file smartdevicelink.ini, it's located src/appMain/smartDeviceLink.ini
  + set `LaunchHMI = false`, because WinCE Head Unit doesn't support Web HMI
  + set `ServerPort`, which should match with HMI socket port
  + set `LogsEnable = false`, this will improve system efficiency
  + set `HeartBeatTimeout`, here value should be set according to your system performance, you may try to set value bigger than 15000
  + set `StartStreamRetry`, there have two numbers divide by a comma, the first value is a number of retries, the second value is the time interval between two retries. you may try to set value bigger than 15000
  + set `StopStreamingTimeout`, the timeout in milliseconds for mobile to stop streaming or end up sessions, you may try to set value bigger than 10000
  + set `VideoDataStoppedTimeout`, the timeout in milliseconds to suspend video data streaming if no data received from mobile, you may try to set value bigger than 15000
* Copy all files in %BUILD_DIR%\bin directory that generated in Build steps to WinCE Head Unit
* Run smartDeviceLink.exe file