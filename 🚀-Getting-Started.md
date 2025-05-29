## ⚙️ Running the System on Windows

To test robot soccer strategies without real hardware, you'll use two components:

- **GrSim (the simulator)** – creates a virtual SSL field with simulated robots and ball physics.
    
- **Sysmic Robotics Engine** – acts as the AI/control system for your robots, making decisions and sending commands to the simulator.
    

These two programs work together: the **engine** decides what the robots should do, and **GrSim** shows the result on a virtual field.

## Download

### 1️⃣ Download and Open the Simulator (GrSim)

#### 📥 Download GrSim

1. Go to the following link and download the GrSim simulator:  
    👉 [Download GrSim (Google Drive)](https://drive.google.com/file/d/1K6fWLCL6y5pamJ-DDIGh9TXhBJw1YGt6/view?usp=drive_link)
    

#### 📂 Extract the Archive

2. Once the download is complete, locate the `.zip` file in your **Downloads** folder.
    
3. Right-click the file and choose **Extract All...**
    
4. Choose a destination folder (e.g., `C:\GrSim`) and complete the extraction.
    

#### ▶️ Launch GrSim

5. Open the extracted folder.
    
6. Navigate to the `release` subfolder.
    
7. Double-click **`grsim.exe`** to start the simulator.
    

> 💡 **Tip**: Right-click `grsim.exe` and select **Send to → Desktop (create shortcut)** for quicker access next time!

### 2️⃣ Download and Open the Engine

1. Go to the [GitHub Releases page](https://github.com/Sysmic-Robotics/engine/releases).    
2. Scroll down to the **Assets** section of the latest release.    
3. Click on **`build.zip`** to download the precompiled Windows build.
4. After the download finishes, right-click `build.zip` and choose **Extract All**.
5. Select a destination folder and finish the extraction.
6. Open the extracted `build` folder.
7. Double-click **`engine.exe`** to launch the Sysmic Robotics Engine.