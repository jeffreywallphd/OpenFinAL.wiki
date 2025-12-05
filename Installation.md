## **💻 OpenFinAL Software Installation Guide**

This guide is for anyone who wants to start using and contributing to the **OpenFinAL** software repository.

### **Table of Contents**

* [🚀 **Quick Install Instructions**](#quick-install-instructions)
* [📚 **Detailed Install Instructions**](#detailed-install-instructions)
* [🛠️ **Developer Note: Testing the Software**](https://github.com/jeffreywallphd/OpenFinAL/wiki/Installation#%EF%B8%8Fdeveloper-note-testing-the-software) 

---

## **🚀Quick-install-instructions**

If you are familiar with Git and Node.js, you can be up and running in minutes.

### **Step 1: Install Prerequisites**

1. **Install Git:** Ensure you have a version of Git installed appropriate for your operating system.  
   * **Windows Installer Link:** [https://git-scm.com/downloads/win](https://git-scm.com/downloads/win)  
   * **Verify Installation:** Open the **Command Prompt (CMD)** and type:

```
git --version
```
 
   * This should display the installed Git version. If it fails, try reinstalling Git.  
2. **Install Node.js:** Download and install the latest version, which includes npm (Node Package Manager).  
   * **Link:** [https://nodejs.org/en/download](https://nodejs.org/en/download)

### **Step 2: Clone & Configure**

Open your Command Prompt (CMD) application and follow these steps:

1. **Navigate to an Empty Folder:** Use the cd (change directory) command to enter the folder where you want to store the project.  
   * *Tip: Use dir to view contents, and cd .. to move up one folder.*  
2. **Clone the Repository:**

```
git clone https://github.com/jeffreywallphd/OpenFinAL.git
```

3. **Navigate to the Project Folder:**

```
cd OpenFinAL
```

4. **Create Configuration File:** Create a config folder and a default.json file inside it.  
   * **Folder Location:** /OpenFinAL/config/  
   * **File Name:** default.json  
5. **Add Configuration Content:** Open default.json in any text editor and paste the following content to select your default data providers:

```
{
   "StockGateway": "AlphaVantageStockGateway",
   "NewsGateway": "AlphaVantageNewsGateway",
   "ReportGateway": "SecAPIGateway",
   "RatioGateway": "AlphaVantageRatioGateway"
}
```

6. 

### **Step 3: Install Dependencies (Development)**

Run the following commands in your Command Prompt, inside the OpenFinAL folder:

1. **Install Project Dependencies:**

```
npm install
```

2. Install Development Dependencies:  
   (These tools, nodemon and concurrently, allow the application to automatically restart and update when you make code changes.)

```
npm install nodemon concurrently --save-dev
```

### **Step 4: Start the Application**

Run the following command to launch the software:

```
npm start
```

The application should open in an **Electron** window.

### **Step 5: Configure Data Providers**

1. Create a **user login** within the application.  
2. Go to the **Settings** section.  
3. Configure the environment by selecting your desired data APIs and entering any required API keys.

| Data Provider | Key Type | Link to Get Key |
| :---- | :---- | :---- |
| **AlphaVantage** | Free (or premium via academic access) | [https://www.alphavantage.co/support/\#api-key](https://www.alphavantage.co/support/#api-key) |
| **Financial Modeling Prep (FMP)** | Free | [https://site.financialmodelingprep.com/](https://site.financialmodelingprep.com/) |

---

## **📚Detailed Install Instructions**

This section provides a step-by-step guide for users who are new to programming and the command line.

### **Part A: Install Necessary Tools**

You will need three main pieces of software: **Git**, **Node.js**, and an **IDE** (Integrated Development Environment) to view and edit code.

#### **1\. Git**

**What it is:** A system that tracks changes to files and allows you to copy and contribute code to this GitHub project.

* **Windows Installer Link:** [https://git-scm.com/downloads/win](https://git-scm.com/downloads/win)  
* **Verify Installation:** After installation, open the **Command Prompt (CMD)** and type git \--version.

#### **2\. Integrated Development Environment (IDE)**

**What it is:** An advanced text editor that helps you manage, view, and edit the project's code files. It has built-in tools for Git and running terminal commands.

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
5. **Select a Location:** Choose an empty folder or a location that is easy for you to find again (e.g., your Desktop or a dedicated Projects folder).

**Option 2: Using GitHub Desktop**

1. Open GitHub Desktop.  
2. Click **File \> Clone repository**.  
3. Paste the repository URL.  
4. Select the **Local Path** (the folder where the repository will be stored). **Write down or remember this path.** The project will be cloned into a folder named **OpenFinAL** inside the path you select.

#### **2\. Navigate and Configure**

1. Open the **Terminal** in VS Code (Go to **View \> Terminal** from the top menu) or open the **Command Prompt (CMD)**.  
2. **Navigate to the OpenFinAL Folder:** You must point the terminal/CMD to the project folder using the **cd (change directory)** command.  
   * *If you are using CMD:* Use cd followed by the full path (e.g., cd C:\\Users\\YourName\\Documents\\OpenFinAL).  
     1. You can obtain your file path by locating the file and right clicking and selecting “Copy as path”  
   * *If you used VS Code to clone:* Use **File \> Open Folder** in VS Code to open the OpenFinAL folder directly. The terminal should automatically be in the correct location.  
3. **Create Configuration File:** Once inside the OpenFinAL folder, create a config folder and a file named default.json inside it.  
   * **Folder Location:** /OpenFinAL/config/  
   * **File Name:** default.json  
4. **Add Configuration Content:** Open default.json in your IDE or text editor and paste the following content:

```
{
   "StockGateway": "AlphaVantageStockGateway",
   "NewsGateway": "AlphaVantageNewsGateway",
   "ReportGateway": "SecAPIGateway",
   "RatioGateway": "AlphaVantageRatioGateway"
}
```

### **Part C: Install Dependencies and Run**

1. **Install Project Dependencies:** Run the following command in the terminal/CMD while you are in the OpenFinAL directory:

```
npm install
```

2. **Install Development Dependencies (Optional, Recommended):**

```
npm install nodemon concurrently --save-dev
```

3. **Start the Software:** Run the following command:

```
npm start
```

4. The application will launch in a desktop window.  
5. **Configure Data Providers:** After the application loads and you **create a user login**:  
   1. Click on Settings in the menu sidebar.  
   2. Select the data providers you want and enter API keys.

| Data Provider | Key Type | Link to Get Key |
| :---- | :---- | :---- |
| **AlphaVantage** | Free (or premium via academic access) | [https://www.alphavantage.co/support/\#api-key](https://www.alphavantage.co/support/#api-key) |
| **Financial Modeling Prep (FMP)** | Free | [https://site.financialmodelingprep.com/](https://site.financialmodelingprep.com/) |

---

## **🛠️Developer-note-testing-the-software**

To properly **test the software** and ensure you have a clean environment that accurately reflects the public repository:

1. **Delete** your local OpenFinAL folder.  
2. Perform a **fresh git clone** of the repository.  
3. Run **npm install** as normal.  
4. **Crucially:** Do not make any manual file changes (especially to the config folder) before running your tests. The software should be tested against a clean installation.