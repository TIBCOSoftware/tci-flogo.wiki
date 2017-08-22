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

## Setting up Development Environment
First download the [GO language SDK](https://golang.org/dl/) and follow the instructions given to complete the installation and setting up the environment variables.

   * [OSX](https://golang.org/doc/install?download=go1.8.3.darwin-amd64.pkg)
   * [Windows](https://storage.googleapis.com/golang/go1.8.3.windows-amd64.msi)
   * [Linux](https://storage.googleapis.com/golang/go1.8.3.linux-amd64.tar.gz)

### Setup the Environment Variables <a name="environment"></a>
   * PATH - Should contain the folder where go lang compiler is installed , usually in Unix bases systems it is the */usr/local/go/bin*
   * GOROOT - This variable is set to point to the folder where GO language SDK is installed , which is same as above in */usr/local/go*
   * GOPATH - This is the workspace directory where the GO compiler finds its [projects based on project namespace](https://golang.org/doc/code.html).

```
    export GOROOT=/usr/local/go
    export PATH=$PATH:$GOROOT/bin
    export GOPATH=$HOME/<your workspace folder>
```

A sample Web-Integrator GO Lang project workspace folder will look like this

```
bin/
    hello                          # command executable
    outyet                         # command executable
pkg/
    linux_amd64/
        github.com/golang/example/
            stringutil.a           # package object
src/
    github.com/golang/example/
        .git/                      # Git repository metadata

	TIBCO/                                # namespace category
	    .git/                             # Git repository metadata
	    activity/                         # Type of extension i.e. activity or connector
	        concat/                       # Extension Activity Named folder
	            activity.go               # Extension Activity source
	            activity_test.go          # Extension Activity Go Test source
	            activity.module.ts        # ExtensionActivity UI module source
	            activity.ts               # Extension Activity UI source.
	            activity.json             # Extension Activity Model JSON
	github.com/TIBCOSoftware/flogo-lib/
	    # Files from the flogo-lib library
	github.com/TIBCOSoftware/flogo-contrib/
	    # Files from the flogo-contrib library

    golang.org/x/image/
        .git/                      # Git repository metadata
	bmp/
	    reader.go              # package source
	    writer.go              # package source
    ... (many more repositories and packages omitted) ...
```

## Setup Visual Studio Code

   * Insatll Go Extension - The extension can be installed from the
    **EXTENSIONS** marketplace in visual studio code.

        ![VSCode Go language Extension installation](./images/goextension-vscode-install.png)

   * For more information on the commands and information about IntelliSense visit [Go programming in VS Code](https://code.visualstudio.com/docs/languages/go)

   * Visual Studio Code uses the variables set in the [Envrionment variables](#environment) above

## Setup Intellij Webstorm

   * Install Go Plugin - The plugin can be downloaded from the
    **Preferences** dialog in Webstorm IDE

        ![Intellij Go language plugin installation](./images/goplugin-webstorm-install.png)

   * Setup Go Lang Plugin - The plugin can then be configured from the **Preferences** dialog

        ![Intellij Go language plugin configuration](./images/goplugin-webstorm-settings.png)
   * Set GOROOT - This should point to the folder set in the [GOROOT envrionment variable](#environment) above




### Runtime
To get started you'll need to checkout [flogo-lib](https://github.com/TIBCOSoftware/flogo-lib) and [flogo-contrib](https://github.com/TIBCOSoftware/flogo-contrib) from [Project Flogo](http://www.flogo.io/) and add them into your $GOPATH. The runtime API docs are available at:
    * https://godoc.org/github.com/TIBCOSoftware/flogo-lib/core/activity
    * https://godoc.org/github.com/TIBCOSoftware/flogo-lib/core/data
### UI
For the UI code you can download the latest SDK version, found in the `releases` section of our repository (or with a direct link [here](https://github.com/TIBCOSoftware/tci/releases)). The WI Studio SDK (**_wi-studio-docs/index.html_**) tells you how to create and test extensions in a local environment.


