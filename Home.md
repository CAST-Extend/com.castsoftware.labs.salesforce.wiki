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
   - [Sample graphical view in CAST Imaging](#graphical)
   - [Quality rules](#rules)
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
The source code for Salesforce  need to be delivered with the following file extensions:

|Source Code Type                   | Required Extension |  Mandatory/Optional | Comments   |
| --------------------------------- | ------------------ |  ------------------ | -------------   |
| Apex class files                  | *.cls              | Mandatory           | N/A   |
| Apex Trigger files                | *.trigger          | Mandatory           | N/A   |
| Visualforce Page files            | *.page             | Mandatory           | N/A   |
| Aura Component files              | *.cmp              | Mandatory           | N/A   |
| Lightning Web Component files     | *.component        | Mandatory           | N/A   |


<a name="analysis"></a>
## Analysis processing

### From CAST Management Studio   
Analyze your delivered application source code in the CAST Management Studio using a User Defined UA Job by Selecting Salesforce from the technology list.


### From Imaging Console   
Add the following lines in the `code-scanner-config.xml` file and restart Console services.

        <discoverer extensionId="com.castsoftware.labs.salesforce" dmtId="salesforcefilediscoverer"

                    fileExtensions=".cls;.CLS;.trigger;.TRIGGER;.page;.PAGE;.cmp;.CMP;.component;.COMPONENT;" label="Salesforce Files"/>

<a name="checks"></a>
## Checks to be performed upon analysis

Once the Extension has been used in the CAST AIP analysis/snapshot process, this sections describes the typical outputs, results that can be expected, depending on the extension type. It present, the typical outputs, objects and links in case of extension of technology coverage that can be displayed in CAST Enlighten


<a name="expect"></a>
# What results can you expect?

<a name="objects"></a>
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


<a name="links"></a>
# List of links between custom objects
| link type       | Caller type    | Callee type     | Comment                                                         | 
| ----------------|:---------------|:----------------|:----------------------------------------------------------------|
|callLink​|APEX Class​|APEX Method, APEX Property, APEX Class​|
|callLink​|APEX Interface​|APEX Method, APEX Property, APEX Class​|
|callLink​|APEX Method​|APEX Method, APEX Property, APEX Class​|
|inheritExtendLink​|APEX Class​|APEX Class, APEX Interface​|
|accessLink​|APEX Method​|APEX Class​|
|accessLink​|APEX Interface​|APEX Class​|
|accessLink​|APEX Class​|APEX Class​|
|callPerformLink​|APEX Class​|APEX Property, APEX SOQL/SOSL CRUD Operation, APEX Class​|
|callPerformLink​|APEX Interface|APEX Property, APEX SOQL/SOSL CRUD Operation, APEX Class​|
|callPerformLink​|APEX Method​|APEX Property, APEX SOQL/SOSL CRUD Operation, APEX Class​|
|callLink​|APEX Page​|APEXPageControllerLink, APEXPageStandardControllerLink​|
|callLink​|APEX Button​|APEX Method​|Methods of parent page controller class​|
|callLink​|APEXPageControllerLink​|APEX Method​|Methods of parent page controller class, if there is no corresponding button​|
|callLink​|APEXPageStandardControllerLink​|APEX Method​|Methods of parent page controller class, if there is no corresponding button​|
|callLink​|APEX Component​|APEX Method, APEX Property, APEX Class, APEX SOQL/SOSL CRUD Operation​|
​


<a name="linksother"></a>
# List of links with other  objects
| link type       | Caller type                 | Callee type     | Comment                  | 
| ----------------|:----------------------------|:----------------|:-------------------------|
|callLink​         |APEXTriggerConditionLink​     |SQL Table        ​|                          |
|callLink         ​|APEX SOQL/SOSL CRUD Operation​|SQL Table        ​|                          |
|useSelectLink    |APEXUseSelectLink            |SQL Table        |                          |
|useInsertLink    |APEXUseInsertLink            |SQL Table        |                          |
|useUpdateLink    |APEXUseUpdateLink            |SQL Table        |                          |
|useUpdateLink    |APEXUseDeleteLink            |SQL Table        |                          |


<a name="graphical"></a>
# Sample views in CAST Imaging
![Supported](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.salesforce/main/check.jpg)
![Supported](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.salesforce/main/checks.jpg)

<a name="rules"></a>
# Quality rules

## Sample violation in CAST Engineering Dashboard
![Supported](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.salesforce/main/QR.jpg)

## List of APEX quality rules by id
| Rule ID       | Rule Name    |  
| ----------------|:---------------|
|2059202|Avoid undocumented Classes, methods, or properties that are public or global  (APEX)|
|2059204|Avoid large classes - too many lines of code  (APEX)|
|2059206|Avoid Artifacts with too many parameters  (APEX)|
|2059208|Avoid large classes - too many public methods or attributes  (APEX)|
|2059210|Avoid large constructors - too many lines of code  (APEX)|
|2059212|Avoid large methods - too many lines of code  (APEX)|
|2059214|Avoid large types - too many lines of code  (APEX)|
|2059216|Avoid Artifacts with High Cyclomatic Complexity  (APEX)|
|2059218|Avoid large classes - too many fields  (APEX)|
|2059220|Avoid Artifacts with High Depth of Code - if..else statements  (APEX)|
|2059222|Avoid artifacts with high complexity (APEX)|
|2059224|Avoid SOQL queries inside loops  (APEX)|
|2059226|Avoid SOSL queries inside loops  (APEX)|
|2059228|Avoid DML Statements inside loops  (APEX)|
|2059230|Avoid directly accessing Trigger.old and Trigger.new  (APEX)|
|2059232|Avoid logic in triggers  (APEX)|
|2059234|Avoid using global modifier  (APEX)|
|2059236|Avoid non-existing annotations  (APEX)|
|2059238|Avoid hardcoding IDs  (APEX)|
|2059240|Class naming convention - case control  (APEX)|
|2059242|Methods naming convention - case control  (APEX)|
|2059244|Avoid Classes containing non-constructor methods with the same name as the class  (APEX)|
|2059246|Variables naming convention - case control  (APEX)|
|2059248|Apex unit test classes should have at least one System.assert() or assertEquals() or AssertNotEquals() call  (APEX)|
|2059250|Avoid using @isTest(seeAllData=true) in Apex unit tests  (APEX)|
|2059252|Avoid Apex classes that not declare a sharing model if DML or SOQL is used  (APEX)|
|2059254|Avoid Apex callouts not using encrypted communication channels  (APEX)|
|2059256|Avoid making DML operations in Apex class constructor/init method  (APEX)|
|2059258|Avoid Apex classes that redirect unsafely to a known location  (APEX)|
|2059260|Avoid Apex classes to be prone to SOQL Injection - escaping variables (CWE-89) (APEX)|
|2059262|Avoid Apex classes to be prone to XSS - escaping Strings (OWASP REF-584) (APEX)|
|2059264|Avoid Apex classes to be prone to XSS - escaping addError strings  (APEX)|
|2059266|Apex Crypto should use random IV/key  (APEX)|
|2059268|Validate CRUD permission before SOQL/DML operation  (APEX)|
|2059270|Avoid calling potentially dangerous method  (APEX)|
|2059272|Avoid hardcoded credentials  (APEX)|
|2059274|Avoid using if statements without curly braces  (APEX)|
|2059276|Avoid using while statements without curly braces  (APEX)|
|2059278|Avoid using if...else statements without curly braces  (APEX)|
|2059280|Avoid using for statements without curly braces  (APEX)|
|2059282|Avoid empty catch blocks  (APEX)|
|2059284|Avoid empty if statements  (APEX)|
|2059286|Avoid empty while statements  (APEX)|
|2059288|Avoid empty try or finally blocks  (APEX)|
|2059290|Avoid empty block statements  (APEX)|
|2059292|Use at most one statement per line  (APEX)|
|2059294|Test assert statement should make use of the message parameter  (APEX)|
|2059296|Test methods should have @isTest annotation  (APEX)|
|2059298|Specify logging level for debbugging (APEX)|
|2059300|Field declarations should be located before method declarations within a class (APEX)|
|2059302|Avoid calling VF action upon page load  (VF)|
|2059304|Avoid unescaped user controlled content in EL  (VF)|
|2059306|Avoid wrong encoding for styletags in Visualforce pages (VF)|
|2059308|Avoid wrong naming conventions for field declarations (APEX)|
|2059310|Avoid wrong naming conventions for parameters of methods declarations (APEX)|
|2059312|Avoid wrong naming conventions for local variables declarations (APEX)|
|2059314|Avoid wrong naming convention for properties declarations (APEX)|
|2059316|Avoid methods with high cognitive complexity (APEX)|
|2059318|Avoid access to private or protected Apex getters from Aura and Lightning Web Component (APEX)|
|2059320|Both public Boolean equals(Object obj) and public Integer hashCode() should be either overriden, or both not. (APEX)|
|2059322|Avoid test methods not residing in test classes (APEX)|
|2059324|Avoid debug statements when not necessary (APEX)|
|2059326|Avoid lazy loading DescribeSObjectResult on picklist fields (APEX)|
|2059328|Avoid operations in loops that may violate governor limits (APEX)|
|2059402|Avoid using hard-coded IP address   (APEX)|
|2059404|Avoid defining multiple triggers on the same database object  (APEX)|
|2059406|Avoid calling @Future methods inside loops  (APEX)|
|2059408|Avoid reassigning value to method parameters  (APEX)|
|2059410|Avoid autocomplete on input elements of type password  (VF)|
|2059412|Avoid using SOQL queries without  LIMIT or WHERE clause  (APEX)|
|2059414|Avoid calling sizeof in a SOQL statement  (APEX)|
|2059416|Avoid catching an exception of type Exception, RuntimeException, or NullPointerException  (APEX)|
|2059418|Avoid assigning null to a variable outside of its declaration  (APEX)|
|2059420|Avoid calling sendEmail in loops  (APEX)|
|2059422|Avoid using too low ActionPoller frequency values  (VF)|
|2059424|Avoid using formulas in SOQL WHERE clauses  (APEX)|
|2059426|Never exit a finally block with a return  (APEX)|


<a name="knownIssues"></a>
# Known issues

- none

<a name="limitations"></a>
# Limitations and potential enhancements

- Current link resolution and object modelisation does allow usage of KD use case with some limitations due to incomplete type resolution   
- There is no specific configuration (layers, icons) for CAST Imaging   
- Report Generator security templates are not compatible (as the APEX custom rules are not managed by Quality Standard Mapping, this weekly extension being focused on standard quality rules)   


<a name="rn"></a>
# Release Notes

## Version 1.0.x Release Notes (since 2018)
* Initial version created by CAST Italy and used by CAST customers for quality use cases   

## Version 1.0.0 Release Notes
* Initial version repackaged by Cast Labs Community   

## Version 1.0.1 Release Notes
* mapping of rules on ISO 5055  
