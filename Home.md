## OpenUI5 Walkthrough Tutorial Using VS Code

The OpenUI5 Walkthrough tutorial is located [here](https://openui5.hana.ondemand.com/#docs/guide/3da5f4be63264db99f2e5b04c5e853db.html)

Rather than using the SAP IDE the project was created on my dev pc using VS Code.

### Download code

* Download/clone this repo to a folder on your dev pc; the application code is in the _/webapp_ folder

* Download the OpenUI5 Runtime .zip file (http://openui5.org/download.html) into the _/webapp_ folder and extract it (click NO when it tries to overwrite the Index.html file). This will create a _webapp/resources_ folder which contain the OpenUI5 library.

### Set up Localhost

You need a local web server (localhost) to run the application on your dev pc; I have used a node.js webserver called [lite-server](https://www.npmjs.com/package/lite-server) which is based on [BrowserSync](https://www.browsersync.io/).

To set up lite-server (assuming node.js and npm are already installed):

* Open a terminal (in VS Code Ctrl+') and cd to the /webapp folder then enter the command:

`npm install lite-server --save-dev`

* Run lite-server and start up your application by entering the following command in the terminal:

`npm start`

* The application should then open in Chrome.

### Set up lite-server to auto refresh browser when you edit in VS Code 

To get lite-server to auto refresh as you make changes to code you need to update the VS Code settings as follows:
* From VS Code _File_ menu select_ Preferences->User Settings_ which opens a _settings.json_ file
* Add "files.autoSave" and "files.autoSaveDelay" to the _settings.json_ file as follows:

`// Place your settings in this file to overwrite the default settings`

`{`

    `"files.autoSave": "afterDelay",`
    `"files.autoSaveDelay": 1000,`
    `"terminal.integrated.shell.windows": "C:\\Program Files\\Git\\bin\\bash.exe"`
`}`

Note, the setting "terminal.integrated.shell.windows" sets the terminal in VS Code as git bash instead of windows cmd which is just down to preference.

Now when you update the code in VS Code the browser should refresh automatically.

Note, two files are included in this repo which configure lite-server:

* _package.json_ - this configures the npm start command to run lite-server with the config file (bs-config.json)
* _.lite_server/bs-config.json_ - this identifies the OpenUI5 file extensions and is needed to trigger a reload of the application whenever a file with one of these extensions is modified.

### Accessing Northwind OData Service

In step 26 of the tutorial the application is set to access the Northwind OData server. However because of [Same-origin policy](https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy) you need to access the service via a proxy (in the SAP Web IDE it is done by defining destinations). With VS Code I used the online proxy cors-anywhere.herokuapp.com (i.e. just prefix the service uri with https://cors-anywhere.herokuapp.com/ and it should work).

So the definition of the Northwind datasource in the manifest.json files looks like this:

        "dataSources": {
            "invoiceRemote": {
                "uri": "https://cors-anywhere.herokuapp.com/services.odata.org/Northwind/Northwind.svc/",
                "type": "OData",
                "settings": {
                "odataVersion": "2.0"
                }
            }
        }