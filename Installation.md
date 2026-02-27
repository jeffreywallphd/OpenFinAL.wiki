## **💻 OpenFinAL Software Installation Guide**

This guide is for anyone who wants to start using and contributing to the **OpenFinAL** software repository.

### **Table of Contents**

* [🚀 **Quick Install Instructions**](#quick-install-instructions)
* [📚 **Detailed Install Instructions**](#detailed-install-instructions)
* [🏍 **Install the Sidecar Software Supports**](#sidecar-install-instructions)
* [🛠️ **Developer Note: Testing the Software**](https://github.com/jeffreywallphd/OpenFinAL/wiki/Installation#%EF%B8%8Fdeveloper-note-testing-the-software) 

---
## Installation Walkthrough Videos

### OpenFinAL Install Video
[Installation Video Windows](https://www.youtube.com/watch?v=xX1QtMej2xs&pp=0gcJCZQKAYcqIYzv)

### SideCar Installation Video


---

## **🚀Quick-install-instructions**

If you are familiar with Git and Node.js, you can be up and running in minutes.

### **Step 1: Install Prerequisites**

1. **Install Git:** Ensure you have a version of Git installed appropriate for your operating system. For example: 
   * **Windows Installer Link:** [https://git-scm.com/downloads/win](https://git-scm.com/downloads/win)
   * **Mac and Linux:** Mac and Linux often come preinstalled with git, which is accessed through the terminal
   * **Verify the installation:** for example:

```
git --version
```
 
2. **Install Node.js:** Download and install the latest version, which includes npm (Node Package Manager).  
   * **Link:** [https://nodejs.org/en/download](https://nodejs.org/en/download)

3. **Install and Prepare VSCode:** Install VSCode from the [official Microsoft distribution service](https://code.visualstudio.com/) or through [Ninite](https://ninite.com/). You may also optionally install plugins with plugins for nodeJS and Electron (not required). Most other IDEs (i.e. Webstorm) will also function without requiring custom configuration.

### **Step 2: Clone the Repository**
Use git or your favorite IDE to clone the repository. For example:

```
git clone https://github.com/jeffreywallphd/OpenFinAL.git
```

You can now Navigate to the Project Folder:

```
cd OpenFinAL/open-fin-al
```

### **Step 3: Install nodeJS Dependencies**

1. **Within the Project Folder (i.e., OpenFinAL/open-fin-al/), run**

```
npm install
```

### **Step 3.1: Install the Sidecar Software**
The software does not currently use the graph database Neo4j, but it will in a future version. Neo4j will be bundled with the software using the sidecar pattern. If you are unfamiliar with the sidecar pattern, please see the [🏍 **Install the Sidecar Software Supports**](#sidecar-install-instructions) section of this page. The sidecar currently supports Windows systems, but not Mac/Linux. If you are familiar with the sidecar pattern and downloading binaries, do the following:
1. Download the 2025 Windows Community Neo4j binaries at: https://neo4j.com/deployment-center/?gdb-selfmanaged&community
2. Download the JDK 25 compressed archive version of Java at: https://www.oracle.com/java/technologies/downloads/#jdk25-windows
3. Unzip the binaries. 
4. Move the contents of the binaries (i.e., the bin folder and all other folders and files) into OpenFinAL/open-fin-al/resources/neo4j-win and OpenFinAL/open-fin-al/resources/jre-win
5. With the binaries in place, you can move to the next step and start the application.

### **Step 4: Start the Application**

Within the Project Folder (i.e., OpenFinAL/open-fin-al/), run the following command to launch the software:

```
npm start
```

The application should open in an **Electron** window.

### **Step 5: Configure The Software**
To configure the software, you will need to:
* Create a **user login** within the application.  
* Go to the **Settings** section of the application and enter data provider information. If not configured, it should take you to the Settings page automatically.  

| Data Provider | Key Type | Link to Get Key |
| :---- | :---- | :---- |
| **AlphaVantage** | Free (or premium via academic access) | [https://www.alphavantage.co/support/\#api-key](https://www.alphavantage.co/support/#api-key) |
| **Financial Modeling Prep (FMP)** | Free | [https://site.financialmodelingprep.com/](https://site.financialmodelingprep.com/) |
| **OpenAI** | Free (or paid) | [https://openai.com/api/](https://openai.com/api/) |

---

## **📚Detailed Install Instructions**

This section provides a step-by-step guide for users who are new to programming and the command line.

### **Part A: Install Necessary Tools**

You will need three main software tools to start contributing to OpenFinAL: **Git**, **Node.js**, and an **IDE** (Integrated Development Environment) to view and edit code.

#### **1\. Git**

**What it is:** A system that tracks changes to files and allows you to copy and contribute code to this GitHub project.

* **Windows Installer Link:** [https://git-scm.com/downloads/win](https://git-scm.com/downloads/win)
* **Mac/Linux: Mac and Linux often come pre-installed with git, which can be accessed through the Terminal**  
* **Verify Installation:** After installation, open **GitBash** or **command line (CMD)** on Windows or the Terminal on Mac/Linux and type git \--version.

#### **2\. Integrated Development Environment (IDE)**

**What it is:** An advanced text editor that helps you manage, view, and edit the project's code files. It also has built-in tools for Git and running terminal commands. You can either use GitBash/CMD/Terminal to run git commands, or use the IDE's graphical version control tools to manage the changes you make to the software.

* **Recommendation: VS Code** (Available for all major operating systems).  
  * **Link:** [https://code.visualstudio.com/download](https://code.visualstudio.com/download)

#### **3\. Node.js**

**What it is:** The runtime environment that allows this JavaScript application to run. Installing it also gives you **npm** (Node Package Manager), which is used to download required code libraries and start the software.

* **The current build of OpenFinAL relies on version 22 LTS of Node.js Please ensure that you select this version upon installation.**
* **Link:** [https://nodejs.org/en/download](https://nodejs.org/en/download)

### **Part B: Set Up the Project Environment**

The repository URL you need is: https://github.com/jeffreywallphd/OpenFinAL.git

#### **1\. Clone the Repository and Note the Location**

"Cloning" copies the project code from GitHub to your computer. **It is crucial to know where this folder is saved on your computer.** The folder will be named **OpenFinAL**.

**Option 1: Using VS Code**

1. Open VS Code.  
2. Click the **Source Control icon** (three interconnected circles) on the left sidebar.  
3. Click the **Clone Repository** button.  
4. Paste the repository URL: https://github.com/jeffreywallphd/OpenFinAL.git  
5. **Select a Location:** Choose an empty folder or a location that is easy for you to find again (e.g., your Desktop or a dedicated Projects folder). The project files will be stored in this location.

**Option 2: Using GitHub Desktop**

1. Open GitHub Desktop.  
2. Click **File \> Clone repository**.  
3. Paste the repository URL.  
4. Select the **Local Path** (the folder where the repository will be stored). **Write down or remember this path.** The project will be cloned into a folder named **OpenFinAL** inside the path you select.

#### **2\. Navigate and Configure**

1. Open the **Terminal** in VS Code (Go to **View \> Terminal** from the top menu) or open the **Windows Command Prompt (CMD) or GitBash** or Mac/Linux Terminal.  
2. **Navigate to the OpenFinAL Folder:** You must point the terminal/CMD to the project folder using the **cd (change directory)** command.  
   * *If you are using CMD:* Use cd followed by the full path (e.g., cd C:\\Users\\YourName\\Documents\\OpenFinAL).  
     1. You can obtain your file path by locating the file and right clicking and selecting “Copy as path”  
   * *If you used VS Code to clone:* Use **File \> Open Folder** in VS Code to open the OpenFinAL folder directly. The terminal should automatically be in the correct location.  

### **Part B2: Install the Sidecar Software**
The current version of the software does not require a Neo4j database, but a future version will. You can follow the instructions in the [🏍 **Install the Sidecar Software Supports**](#sidecar-install-instructions) section of this document to install Neo4j. However, it is not currently required for OpenFinAL to work correctly. 

### **Part C: Install NodeJS Dependencies and Run the Software**

1. **Install the nodeJS Project Dependencies:** Run the following command in the Terminal/CMD/Gitbash while you are in the OpenFinAL directory:

```
npm install
```

2. **Start the Software:** Run the following command:

```
npm start
```

4. The application will launch in a desktop window.  
5. **Configure Data Providers:** After the application loads, you will **configure data providers** and **create a user login**:  
   1. Click on Settings in the menu sidebar. If not configured, it should take you to the Settings page automatically. 
   2. Select the data providers you want and enter API keys.

[Watch The Sidecar Installation Video Instead](https://github.com/jeffreywallphd/OpenFinAL/wiki/Installation#sidecar-installation-video-optional)

<!-- NTS: ADD A CONFIGURATION SCREENSHOT HERE -->
<!-- NTS:  -->

| Data Provider | Key Type | Link to Get Key |
| :---- | :---- | :---- |
| **AlphaVantage** | Free (or premium via academic access) | [https://www.alphavantage.co/support/\#api-key](https://www.alphavantage.co/support/#api-key) |
| **Financial Modeling Prep (FMP)** | Free | [https://site.financialmodelingprep.com/](https://site.financialmodelingprep.com/) |
| **OpenAI** | Free (or paid) | [https://openai.com/api/](https://openai.com/api/) |

6. **Use the Software:** Once you create a user and set up the data providers, you should be able to see and use the different features of the software.
---

## **🏍Sidecar Install Instructions**
This is not currently a required step, but will be in later updates. Although following these instructions will not break the application, these steps are currently unnecessary. 

The software uses a sidecar pattern to load and use non-nodeJS requirements that OpenFinAL relies on. The name sidecar comes from the motorcycle sidecar that rides alongside a motorcycle. The software sidecar represents tools that are peripheral, but connected to the main codebase. The software will come bundled with a version of the graph database Neo4j and a specific version of Java to support Neo4j. At the time of this writing, the sidecar is only compatible with Windows systems. Sidecar configurations for Mac/Linux need to be created.

To prepare the Windows sidecar in your development environment, you will need to do the following after cloning OpenFinAL:
1. **Download Neo4j Binaries:** Visit https://neo4j.com/deployment-center/?gdb-selfmanaged&community and download the Neo4j Community Windows Executable. It should be a zip file.
2. **Download Java Binaries:** Visit https://www.oracle.com/java/technologies/downloads/#jdk25-windows and download the JDK 25 for Windows (x64 Compressed Archive)
3. Unzip the download files.
4. Create the following folders in the OpenFinAL application within the OpenFinAL/open-fin-al/resources/ folder:
   * neo4j-win
   * jre-win
   * When finished you should see these two folders inside of OpenFinAL/open-fin-al/resources/ 
   * If the resources folder doesn't exist, just create that first
4. Once the neo4j-win and jre-win folders exist, do the following for both Neo4j and Java: 
   * Navigate the unzipped folder structure until you enter the folder that contains the bin/ folder and a series of other folders and files.
   * Copy the contents of the folder (i.e., the bin folder and all of the other folders and files)
   * Paste the files into the respective OpenFinAL/open-fin-al/resources/ folder (i.e., the neo4j copied files into neo4j-win folder; and the java copied files into the jre-win folder.)
5. If you copied all of the files to the specified file locations, the sidecar should function properly when you start the application. 

## **🛠️Developer-note-testing-the-software**

If you are jumping back and forth between branches of the repository, it is good to clean your npm install and reinstall the nodeJS dependencies each time you move branches. Some branches may have different dependencies. To do this, run the following command within the Project Folder:

```
npm run clean
```

Then run the following again:

```
npm install
```

Although the "npm run clean" command clears important files and dependencies for a clean install, it does not capture every possible difference that may exist between your system and the repository. To properly **test the software** and ensure you have a clean environment that accurately reflects the public repository you can do the following after you make sure your changes are pushed to GitHub to the remote version of your branch:

1. **Delete** your local OpenFinAL folder. Only do this if you have pushed your branch to GitHub. Otherwise, you will delete all of your unsaved work. 
2. Perform a **fresh git clone** of the repository.
3. Switch to your branch (e.g., git checkout [your_branch_name]).  
4. Run **npm install** and **npm start** as normal.  

## **Logged Issues and Solutions**

#### git not recognized as command, VSCode terminal output
1. Ensure that you have Git properly installed.
2. Completely shut down and re-launch VSCode

#### npm not recognized as cmdlet
Run this command in PowerShell to give your Windows user account the ability to run scripts.
```
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
```

#### npm install, npm packages not recognized (notably sql-lite), VSCode terminal output
The npm packages utilized by OpenFinAL depends on version 22 LTS of Node.js. Previous installation instructions did not specify versioning.
1. Completely uninstall Node.js to ensure a clean install.
2. Navigate to the [Node.js installation website](https://nodejs.org/en/download).
3. Click the version number box. It will open a drop-down. Select version 22 LTS and install.
4. Attempt to re-run *npm install*.
