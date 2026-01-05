## **💻 OpenFinAL Software Installation Guide**

This guide is for anyone who wants to start using and contributing to the **OpenFinAL** software repository.

### **Table of Contents**

* [🚀 **Quick Install Instructions**](#quick-install-instructions)
* [📚 **Detailed Install Instructions**](#detailed-install-instructions)
* [🏍 **Install the Sidecar Software Supports**](#sidecar-install-instructions)
* [🛠️ **Developer Note: Testing the Software**](https://github.com/jeffreywallphd/OpenFinAL/wiki/Installation#%EF%B8%8Fdeveloper-note-testing-the-software) 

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

3. **Install/Prepare your Favorite IDE:** If you wish, prepare your favorite IDE (e.g., VSCode) with plugins for nodeJS and Electron (not required). Most good IDE's won't require custom configuration.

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
| Data Provider | Key Type | Link to Get Key |
| :---- | :---- | :---- |
| **AlphaVantage** | Free (or premium via academic access) | [https://www.alphavantage.co/support/\#api-key](https://www.alphavantage.co/support/#api-key) |
| **Financial Modeling Prep (FMP)** | Free | [https://site.financialmodelingprep.com/](https://site.financialmodelingprep.com/) |
| **OpenAI** | Free (or paid) | [https://openai.com/api/](https://openai.com/api/) |

6. **Use the Software:** Once you create a user and set up the data providers, you should be able to see and use the different features of the software.
---

## **🏍Sidecar Install Instructions**
This is not currently a required step, but will be in later updates. Although following these instructions will not break the application, these steps are currently unnecessary. 

The software uses a sidecar pattern to load and use non-nodeJS requirements into the software. The name comes from the motorcycle sidecar that rides alongside a motorcycle. At the moment, the software comes bundled with a version of the graph database neo4j and a specific version of java to support neo4j. 

## **🛠️Developer-note-testing-the-software**

To properly **test the software** and ensure you have a clean environment that accurately reflects the public repository:

1. **Delete** your local OpenFinAL folder.  
2. Perform a **fresh git clone** of the repository.  
3. Run **npm install** as normal.  
4. **Crucially:** Do not make any manual file changes (especially to the config folder) before running your tests. The software should be tested against a clean installation.