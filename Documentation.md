This Wiki page provides an overview of the different forms of documentation that exist for the Open FinAL project. 

# Architectural Documentation
The core of the software follows the Clean Architecture designed by Robert C. Martin. The Clean Architecture is a variant of the Onion Architecture, in which dependencies between software layers point inward as depicted in the layered circle in the figure below. The inner Entity layer represents the core entities and associated business rules that govern the entities. The Entity layer has no other dependencies. The Interactor layer contains application-specific business rules and depends on entities to complete the logic. The Technology Adapter layer represents interfaces and adapters that allow for highly adaptable software. The Technology Implementation layer represents actual frameworks (e.g., React) and drivers (e.g., MySQL database driver) that allow interactors and entities concrete implementation through the adapters.

![CleanArchitecture](https://github.com/user-attachments/assets/385fdd31-9b95-46d6-a8a1-d7501dfa99d2)

## User Interface Architecture
In the software, the user interface (UI) is primarily contained in the [View](https://github.com/jeffreywallphd/OpenFinAL/tree/main/open-fin-al/src/View) folder. The software relies on the [Electron framework](https://www.electronjs.org/) to allow software to run cross-platform. Electron utilizes a Chromium browser to run HTML, Javascript (nodeJS), and CSS on multiple OS platforms. In addition to the Electron framework, the software uses [React](https://react.dev/) to create an interactive user experience. The jsx files in the View folder contain React logic that users engage with. These interactive elements trigger calls to Interactors.

The other files that run the UI include the [index.html](https://github.com/jeffreywallphd/OpenFinAL/blob/main/open-fin-al/src/index.html) that contains the base HTML logic. The index.html file calls the React [App](https://github.com/jeffreywallphd/OpenFinAL/blob/main/open-fin-al/src/View/App.jsx). The styling for the user interface is contained primarily in the [index.css](https://github.com/jeffreywallphd/OpenFinAL/blob/main/open-fin-al/src/index.css) file. The core Electron logic that runs the Chromium browser is included in the [main.js](https://github.com/jeffreywallphd/OpenFinAL/blob/main/open-fin-al/src/main.js) file for the core Electron app logic, the [preload.js](https://github.com/jeffreywallphd/OpenFinAL/blob/main/open-fin-al/src/preload.js) file that contains bridging logic to connect the main Electron app to the React logic in the View folder. The [renderer.js](https://github.com/jeffreywallphd/OpenFinAL/blob/main/open-fin-al/src/renderer.js) file instantiates the React App.   


# Feature Technical Documentation
The following pages outline core and peripheral features of Open FinAL:
1. Core Feature Documentation
   * AI Model Documentation
2. Peripheral Documentation
   * [Dark Mode Feature](https://github.com/jeffreywallphd/OpenFinAL/tree/main/documentation/code_related/frontend/darkmode)
   * Recharts for Data Visualization (TODO: Create) 

# Product Management Documentation
The following Wiki pages outline management support for the Open FinAL project:

# Technical Guides and Reports
The following are technology guides and reports examined by contributors:
* [Style Guide](https://github.com/jeffreywallphd/OpenFinAL/blob/main/documentation/non_technical/style%20guide/style_guide.md) - style guidelines for the UI and branding of Open FinAL