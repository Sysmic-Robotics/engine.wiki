Welcome to the CondorSSL: Engine — a low-level control software designed for the RoboCup Small Size League (SSL). Built with C++, Qt6, and Lua scripting, it serves as the core control and debugging for Sysmic Robotics' autonomous robot systems.

### 2. Install Dependencies

Ensure you have the following tools and libraries installed before building the project:

#### 🧰 Required Tools

- **CMake**: Version **≥ 3.3 and < 4.0** [cmake-3.31.8-windows-x86_64.msi](https://github.com/Kitware/CMake/releases/download/v3.31.8/cmake-3.31.8-windows-x86_64.msi)
    
- **MinGW** (Windows only): To compile the project using `g++`
    
- **Qt 6**: Must include the following components:
    
    - `QtSerialPort`
        
    - `QtWebSockets`
        

#### 🔧 Dependency Installation

##### On Windows:

- Install [**MSYS2**](https://www.msys2.org/) and use it to install `mingw-w64` toolchains.
    
- Download and install **Qt 6** from the official Qt installer. During installation, make sure to select:
    
    - `QtSerialPort`
        
    - `QtWebSockets`
        
- Download and install **CMake**.




