# Welcome to the QuickstartApiSample wiki!

**Setting Up Java Development Environment**
* Install Java
* Install Eclipse
* Installing the Web Service Connector (WSDL-Based APIs)
* Download Developer WSDL Files (WSDL-Based APIs)
* Generating Java Stub Files (WSDL-Based APIs)

**Installing the Web Service Connector**
The Force.com Web Services Connector (WSC) is a high-performance runtime framework that makes
using WSDL-based Salesforce APIs easier.
To use the WSC framework you’ll need a working install of the Java JDK.  

1. Navigate to <http://mvnrepository.com/artifact/com.force.api/force-wsc> in your browser and download the WSC pre-built .jar file that matches the API version of Salesforce you’re using. If you can’t find a pre-built version of WSC that works with the API version you’re using, you can build the .jar file from source. Navigate to <https://github.com/forcedotcom/wsc> and follow the instructions on “Building WSC.”  
     
2. Save the WSC .jar file in a known location. You’ll use it to generate stub files with the WSDLs from your Salesforce organization.  
     
3. Depending on the version of WSC you are using, you may need to also download additional frameworks.
Download the following frameworks and extract and copy the framework .jar files to a location you’ll
remember.  
* Rhino JavaScript framework, available at
https://developer.mozilla.org/en-US/docs/Rhino/Download_Rhino  
* StringTemplate engine framework, available at http://www.stringtemplate.org/download.html