Welcome to the com.castsoftware.labs.salesforce wiki!
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST Labs Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

***

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [Use cases](#usecases)
- [CAST AIP versions compatibility](#aipcompatibility)
- [Supported DBMS servers](#supporteddbms)
- [Configuration instructions](#configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#analysis)
   - [Checks to be performed upon analysis](#checks)
- [What results can you expect?](#expect)
   - [List of custom objects](#objects)
   - [List of links between custom objects](#links)
   - [List of links with other objects](#linksother)
   - [Sample graphical view in Enlighten](#graphical)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#limitations)
- [Release Notes](#rn)

<a name="introduction"></a>
# Introduction 
This is an extension for the Salesforce Language.

<a name="situation"></a>
# In what situation should you install this extension?
If your application contains SALESFORCE source code and you want to view these object types and their links with other objects, then you should install this extension.

<a name="usecases"></a>
# Use cases

This extension provides the following support:
* **Knowledge Discovery** : a green tick indicates that Knowledge Discovery with CAST Imaging is supported, as far as links accuracy permits
* **Function Points (transactions)**: a green tick indicates that OMG Function Point counting and Transaction Risk Index are supported
* **Sizing**: a green tick indicates that the quality model can measure technical sizes
* **Quality**: a green tick indicates that a minimum set of Quality Rules exists

| Knowledge Discovery | FP count  | Sizing | Quality |
|:-------------------:|:---------:|:------:|:-------:|
| ![](https://github.com/CAST-Extend/resourceALT/blob/master/error.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/error.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/error.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)| 

<a name="aipcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with all AIP versions from 8.3.3, and will be also in future versions.
It relies on UA and Extension SDK.   
Furthermore, it has been tested with:    
- CAST AIP 8.3.49  

<a name="supporteddbms"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS3 | CSS4 | PG on Linux|
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/error.png)    | 

<a name="configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of CAST analysis.


<a name="operation"></a>
# Operation instructions

* Download the extension from CAST Extension Downloader
  * The CAST Extension Downloader is provided along with the CAST Installation
* Install with CAST Server Manager
  * Installing an extension with new CAST Schemas
    * Launch CAST Server Manager from windows start menu and connect to the CAST Storage Service or commercial RDBMS that   is hosting your existing CAST schemas.
    * Click Schema Installation or Database Installation on the toolbar
    * Select either Application Analytics platform installation or Additional Analysis platform as per your requirements, then click Next.
    * If you have downloaded any extensions with the CAST Extension Downloader (i.e. you have extensions located in %PROGRAMDATA%\CAST\CAST\Extensions), you will see Select Extension to Install view
    * You now need to choose the Version you would like to install with CAST Server Manager. To do so use the drop down list in the Version column
    * Once extension is selected for installation, click the Next button to continue.
    * The CAST schema installation options will now be displayed.
    * Click to Proceed to start the installation.
    * On completion of the CAST schema installation process, your chosen extensions will also have been installed
* Installing an extension with existing CAST schemas
  * Launch CAST Server Manager from the Windows Start menu and connect to the CAST Storage Service or commercial RDBMS that is hosting your existing CAST schemas.
  * Existing CAST schemas are listed in the CAST Server Manager window - if they have been installed as a "combined" installation (i.e. all at the same time) then they will be grouped together. Schemas that have been installed separately, will be listed separately.
  * You must install the extensions to all the schemas used by your target Application
Simply right click the "combined group" schema and then select Manage Extensions, you will see Select Extension to Install view
  * You now need to choose the Version you would like to install with CAST Server Manager. To do so use the drop down list in the Version column
  * Once extension is selected for installation, click the Next button to continue
  * The CAST schema installation options will now be displayed
  * Click to Proceed to start the installation
  * On completion of the CAST schema installation process, your chosen extensions will also have been installed


<a name="preparation"></a>
## Source preparation and analysis configuration instructions

The following points indicate how to extract source code, give instructions for source code delivery, all elements that are to be given to a technology Subject Matter Expert who has access and authorizations to source code repositories:
The source code for Dart  need to be delivered with the following file extensions:

|Source Code Type                   | Required Extension |  Mandatory/Optional | Comments   |
| --------------------------------- | ----------------- |  ------------------ | -------------   |
| DART Source files           | *.dart   | Mandatory   | N/A   |



<a name="analysis"></a>
## Analysis processing

Analyze your delivered application source code in the CAST Management Studio using a User Defined UA Job by Selecting DART from the technology list.



Add the following lines in the code-scanner-config.xml file and restart console services.

        <discoverer extensionId="com.castsoftware.labs.salesforce" dmtId="salesforcefilediscoverer"

                    fileExtensions=".cls;.CLS;.trigger;.TRIGGER;.page;.PAGE;.cmp;.CMP;.component;.COMPONENT;" label="Salesforce Files"/>

<a name="checks"></a>

## Checks to be performed upon analysis

Once the Extension has been used in the CAST AIP analysis/snapshot process, this sections describes the typical outputs, results that can be expected, depending on the extension type. It present, the typical outputs, objects and links in case of extension of technology coverage that can be displayed in CAST Enlighten


<a name="expect"></a>
# What results can you expect?

The following objects will be displayed in CAST Enlighten.
|icon|Object ID   |Object Type   | Description |  
| ---| ----------------|:----------------|:----------------|
|<img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.salesforce/main/APEXPage.ico" alt="APEXPage" width="32" height="32"> |2060007|APEXPage||
|<img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.salesforce/main/APEXPageButton.ico" alt="APEXPageButton" width="32" height="32"> |2060008|APEXPageButton||
|<img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.salesforce/main/APEXTrigger.ico" alt="APEXTrigger" width="32" height="32"> |2060009|APEXTrigger||
|<img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.salesforce/main/APEXClass.ico" alt="APEXClass" width="32" height="32"> |2060010|APEXClass||
|<img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.salesforce/main/APEXInterface.ico" alt="APEXInterface" width="32" height="32"> |2060011|APEXInterface||
|<img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.salesforce/main/APEXMethod.ico" alt="APEXMethod" width="32" height="32"> |2060020|APEXMethod||
|<img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.salesforce/main/APEXProperty.ico" alt="APEXProperty" width="32" height="32"> |2060021|APEXProperty||
|<img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.salesforce/main/APEXUseSelectLink.ico" alt="APEXUseSelectLink" width="32" height="32"> |2060022|APEXUseSelectLink||
|<img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.salesforce/main/APEXUseInsertLink.ico" alt="APEXUseInsertLink" width="32" height="32"> |2060023|APEXUseInsertLink||
|<img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.salesforce/main/APEXUseUpdateLink.ico" alt="APEXUseUpdateLink" width="32" height="32"> |2060024|APEXUseUpdateLink||
|<img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.salesforce/main/APEXUseDeleteLink.ico" alt="APEXUseDeleteLink" width="32" height="32"> |2060025|APEXUseDeleteLink||
|<img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.salesforce/main/APEXSOSLLink.ico" alt="APEXSOSLLink" width="32" height="32"> |2060026|APEXSOSLLink||
|<img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.salesforce/main/APEXPageControllerLink.ico" alt="APEXPageControllerLink" width="32" height="32"> |2060027|APEXPageControllerLink||
|<img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.salesforce/main/APEXTriggerConditionLink.ico" alt="APEXTriggerConditionLink" width="32" height="32"> |2060028|APEXTriggerConditionLink||
|<img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.salesforce/main/APEXComponent.ico" alt="APEXComponent" width="32" height="32"> |2060029|APEXComponent||
|<img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.salesforce/main/APEXPageStandardControllerLink.ico" alt="APEXPageStandardControllerLink" width="32" height="32"> |2060030|APEXPageStandardControllerLink||


This translates to the following in CAST Enlighten: 

<a name="links"></a>
# List of links between custom objects
| link type       | Caller type    | Callee type     | Comment                                                         | 
| ----------------|:---------------|:----------------|:----------------------------------------------------------------|
|includeLink      |SourceFile	   |DARTFLUTTERClass| 																   |   
|  		          |          	   |DARTFLUTTERAbstractClass| |   
|  		          |          	   |DARTFLUTTERMethodFunction| |   
|  		          |          	   |DARTFLUTTERVariable| |   
|  		          |          	   |DARTFLUTTERUntVariable| |   
|  		          |          	   |DARTFLUTTERUntMethodFunction| |   
|inheritExtendLink|DARTFLUTTERClass|DARTFLUTTERClass| |   
|  		          |          |DARTFLUTTERAbstractClass| |   
|accessLink|DARTFLUTTERMethodFunction|DARTFLUTTERClass| |   
|  		   |DARTFLUTTERUntMethodFunction          |DARTFLUTTERAbstractClass| |   
|callLink|DARTFLUTTERClass|DARTFLUTTERClass|Some searches to super calls and deep references from |
|  		          |          	   ||methods to their children variables are suppressed to  |
|  		          |          	   ||improve performances. They can be reactivated by means of  |
|  		          |          	   ||flags in Python sources.|   
|  		 |DARTFLUTTERAbstractClass|DARTFLUTTERMethodFunction||   
|  		 |DARTFLUTTERMethodFunction|DARTFLUTTERVariable||   
|  		 |DARTFLUTTERUntMethodFunction|DARTFLUTTERUntVariable||   
|  		 |DARTFLUTTERWidget|DARTFLUTTERUntMethodFunction| |   
|  		 |DARTFLUTTERLambda|| |   

<a name="linksother"></a>
# List of links with other  objects


<a name="graphical"></a>
# Sample graphical view in Enlighten
![Supported](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.salesforce/main/check.jpg)
![Supported](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.salesforce/main/checks.jpg)

<a name="rules"></a>
# List of quality rules

![Supported](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.salesforce/main/QR.jpg)

| Rule ID       | Rule Name    |  
| ----------------|:---------------|
|2581102|Avoid initializers in abstract fields DARTFLUTTER|


<a name="knownIssues"></a>
# Known issues

- none

<a name="limitations"></a>
# Limitations and potential enhancements

- none

<a name="rn"></a>
# Release Notes

## Version 1.0.0 Release Notes
* Initial version created by Cast Labs Community.
