<h1 align="center">B R Automation Studio - PLC and HMI Engineering IDE on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-3fb950?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-7e57c2?style=flat" alt="Version 2026"></p>

<p align="center"><i>B R Automation Studio - B&R controller programming, HMI design, motion configuration, drive setup</i></p>

<p align="center"><img src="./assets/cover.png" alt="B R Automation Studio on Windows, reference page banner" width="100%"></p>

<h2 align="center">⚙️ Windows Install Guide</h2>

<p align="center">
  <a href="https://bear-craft-node.github.io/b-r-automation-studio/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About B R Automation Studio

B R Automation Studio is the Windows engineering environment from B&R Industrial Automation for programming and configuring controllers, drives, and HMI panels. It combines IEC 61131-3 languages, motion and safety configuration, visualization design, and project diagnostics in one IDE tied to B&R hardware targets.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit (1809 or later) | Windows 11 64-bit |
| CPU | Dual-core x64, 2 GHz | Quad-core x64, 3 GHz or faster |
| RAM | 8 GB | 16 GB or more |
| Network | Ethernet adapter for controller connection | Dedicated NIC for POWERLINK/EtherCAT segments |
| Storage | 20 GB free on system drive | SSD with 40 GB free for projects and archives |
| Product | Automation Runtime matching AS version | Target with Automation Runtime >= project version |

## Recipes

### Recipe 1: Create a project for an X20 controller

Start a new project bound to the correct CPU and Automation Runtime version.

1. Open Automation Studio and choose File > New Project.
2. Enter a project name, pick a folder, then click Next.
3. Select the target hardware from the list and confirm the Automation Runtime version.
4. Choose the programming language template and click Finish.

**Gotcha:** The selected Automation Runtime version must be flashable on the physical CPU, otherwise the transfer fails with a version mismatch.

### Recipe 2: Add a POWERLINK interface and configure nodes

Wire the fieldbus network and assign node numbers to connected devices.

1. In the Physical View, right-click the CPU and choose Add Interface, then POWERLINK.
2. Set the interface to Managing Node and accept the default cycle time or adjust it.
3. Right-click the POWERLINK node and choose Scan to detect connected devices, or add nodes manually.
4. Assign each node a unique station number and confirm the mapping.

**Gotcha:** Duplicate station numbers silently break the network; the scan highlights them only after a full re-scan.

### Recipe 3: Write a structured text task for cyclic logic

Add a program, bind it to a task class, and compile it.

1. Right-click the Logical View and choose Add > Program, then name it.
2. Select Structured Text as the language and open the editor.
3. Declare inputs, outputs, and local variables in the declaration section.
4. Right-click the CPU configuration, open Task Class, and assign the program to the cyclic task.
5. Press F7 to build and check for errors in the Output window.

**Gotcha:** A program that is not assigned to a task class compiles cleanly but never executes on the controller.

### Recipe 4: Build an HMI page and bind variables

Create a visualization screen and link it to PLC variables.

1. Right-click the Logical View and choose Add > Visualization.
2. Drag a button and a numeric field from the toolbox onto the page.
3. Open the property grid and bind each widget to a PLC variable path.
4. Set the start page in the visualization properties and assign the visualization to the CPU.
5. Build the project and download to the target to test interaction.

**Gotcha:** Variable paths use the full instance path, so a renamed program or task breaks bindings silently at runtime.

### Recipe 5: Configure an axis and run a test move
​
Set up a motion axis with drive parameters and jog it from the test panel.

1. In the Physical View, add the drive and motor to the axis under the CPU.
2. Open the axis configuration and enter gear ratio, units, and software limits.
3. Double-click the axis and open the Test tab in the configuration window.
4. Enable the controller and use the jog buttons to verify direction and scaling.

**Gotcha:** The drive must be in the correct controller mode before jog works; a pending error on the drive blocks all test moves.

### Recipe 6: Archive a project and transfer it to another PC

Package the full project, including settings, into a single archive.

1. Choose Project > Save Project As Archive and pick a destination folder.
2. Select whether to include all project files and confirm the archive name.
3. On the target machine, choose Project > Open Project from Archive.
4. Verify the Automation Runtime version and build the restored project.

**Gotcha:** Archives do not carry library licenses or third-party installs; those must be present on the target PC before build succeeds.

## FAQ

### How do I transfer a project to a physical controller?
​
Open the Online menu, pick Transfer, then select the target node and confirm. The controller must be reachable over Ethernet and the Automation Runtime version must be compatible with the project.

### What is the difference between the Physical View and the Logical View?
​
The Physical View models hardware: CPU, interfaces, drives, and panels. The Logical View holds software structure: programs, tasks, and visualizations. Both views must stay consistent for a download to succeed.

### Can I simulate a project without hardware?

Yes, Automation Studio includes a simulation target that runs Automation Runtime in software on the PC. Select the simulation target in the project and download to it for logic testing; fieldbus and motion behavior is limited.

### Why does a download fail with a "target not responding" error?

Most often the IP address changed or the controller is in a different subnet than the PC. Confirm the subnet, check the controller's status LEDs, and use the Online > Settings dialog to rediscover the node.

## Notes

B&R, Automation Studio, Automation Runtime, POWERLINK, and X20 are trademarks of B&R Industrial Automation GmbH. This page is an independent usage guide and is not affiliated with or endorsed by B&R. Feature availability and dialog names depend on the installed Automation Studio version.

<!-- m:7e85a588b8 -->
