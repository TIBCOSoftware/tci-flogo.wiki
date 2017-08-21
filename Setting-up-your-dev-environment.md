## Setup
The Web-Integrator extension is a combination of User Interface code written using Typescript and Runtime code written using GO language. The project code is packaged in a zip file with a folder structure for respective code and resources. The compilation of the project code is done in two phases, one for GO language and the other for Typescript. After compilation the compiled contents in their respective folders are zipped up and the extension project is ready for upload to Web-Integrator.

## Development Tools
There are many tools and IDE's available that can help a Web Integrator
contribution developer get started. The recommended IDE's enable the
developer to write and debug Runtime code in GO Language and Designtime
code in Typescript.

  *  [Visual Studio Code](https://code.visualstudio.com)

        ![Visual Studio Code Screenshot](./images/vscode.png)
  *  [IntelliJ WebStorm](https://www.jetbrains.com/webstorm/)

        ![Intellij Webstorm Screenshot](./images/intellij.png)
### UI
For the UI code you can download the latest SDK version, found in the `releases` section of our repository (or with a direct link [here](https://github.com/TIBCOSoftware/tci/releases)). The WI Studio SDK (**_wi-studio-docs/index.html_**) tells you how to create and test extensions in a local environment.

### Runtime
To get started you'll need to checkout [flogo-lib](https://github.com/TIBCOSoftware/flogo-lib) and [flogo-contrib](https://github.com/TIBCOSoftware/flogo-contrib) from [Project Flogo](http://www.flogo.io/) and add them into your $GOPATH. The runtime API docs are available at:
* https://godoc.org/github.com/TIBCOSoftware/flogo-lib/core/activity
* https://godoc.org/github.com/TIBCOSoftware/flogo-lib/core/data
