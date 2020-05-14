## Installation guide

This is a quick guide showing how to setup APM on an AEM instance.

### Prerequisites
The tool is delivered as a typical AEM (CRX) package, ready to be installed using [Package Manager](https://docs.adobe.com/content/help/en/experience-manager-65/administering/contentmanagement/package-manager.html#installing-packages). You need to download and install 2 packages:
* [cq-actions-msg-replication](https://github.com/Cognifide/APM/releases/latest)
* [apm](https://github.com/Cognifide/APM/releases/latest)

### Sanity check
In order to validate that the installation was successful:
* open [OSGi Felix Console](http://localhost:4502/system/console) and make sure the bundle foo/bar is active
* open [APM Dashboard](http://localhost:4502/apm.html) and verify if the UI loads fine

### AEM compatibility
The tool is heavily dependent on the AEM instance version. The main development version supports the latest AEM version released

| | AEM 6.3 | AEM 6.4 | AEM 6.5 |
| --- | :---: | :---: | :---: |
| APM 5.x.x | x | x | x |
| APM 4.x.x | x | x | x |
| APM 3.2.x |   | x | |
| APM 3.1.x |   | x | |
| APM 3.0.x |  x | | |
