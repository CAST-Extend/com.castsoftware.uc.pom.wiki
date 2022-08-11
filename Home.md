Welcome to the com.castsoftware.uc.pom wiki!
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [Maven versions compatibility](#compatibility)
- [CAST AIP versions compatibility](#aipcompatibility)
- [Supported DBMS servers](#supporteddbms)
- [Configuration instructions](#configuration)
- [Operation instructions](#operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#analysis)
   - [Checks to be performed upon analysis](#checks)
- [What results can you expect?](#expect)
   - [List of custom objects](#objects)
   - [List of links between custom objects](#links)
   - [Sample graphical view in Enlighten](#graphical)
   - [List of quality rules](#rules)
- [Known issues](#knownissues)
- [Limitations and potential enhancements](#limitations)
- [Release Notes](#releasenotes)

<a name="introduction"></a>
# Introduction 
This extension is specialy designed for CAST Imaging to allow the user to know the owner of each component thanks its Maven project. After AIP analysis, and import, it requires some manual configuration in Neo4j.       

<a name="situation"></a>
# In what situation should you install this extension?
When your JEE application is built with Maven and you want to associate each component (class, method, ...) to its Maven project in order to assign ownership to the proper development team. This extension will **analyze these Maven pom/xmlsource files** and save a numbers of properties that will be used by Imaging to group components by their Maven project.    


<a name="compatibility"></a>
# Maven versions compatibility

This extension is compatible with following versions of Maven:

| Maven version    | Supported | Comment |
| -----------------|:---------:|:--------|
| Maven 3.1+       |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |   |
| Maven 3.0.x      |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |   |
| Maven 2          |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  | Not tested  |

<a name="aipcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with all AIP versions from 8.3.3 to 8.3.46, and will be also in future versions.
It relies on Universal Analyzer and Extension SDK.   

<a name="supporteddbms"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS 3 | CSS 4| PostgreSQL 10+ on Linux|
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 

<a name="configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of a Universal analysis.
Since it does not bring its own discoverer, AIA need to **add manually a new Analysis Unit**, for Universal Analyzer, and select POM language as well as root of source files.


![Manual AU configuration](https://github.com/CAST-Extend/com.castsoftware.uc.pom/blob/main/ConsoleConfig.PNG?raw=true)

<a name="operation"></a>
# Operation instructions

<a name="preparation"></a>
## Source preparation and analysis configuration instructions
none.        
Maven pom.xml files will be analyzed where they live.

<a name="analysis"></a>
## Analysis processing

Analysis will be conducted as follow:       
* The UA engine will run on the selected source code, and save POMProject objects in the Analysis Service.
  * This task produces a log file, accessible from Console, and important to check.             

Additional Tags and Links in Imaging
* Post-processing in Imaging can create tags for all java objects based on their corresponding project (POM: groupId.artifactId) and compute escalated links between the pom objects. To do so, a sample script is provided with the extension (cypher-queries.txt)
* Instructions to run the script
  * Replace APP_LABEL by the application's label in all the following queries
  * Run whole script in Neo4j browser (http://neo4j_server:7474)

<a name="checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described above:
  * Errors should be fixed.
  * Warning messages should be explained or fixed        

Following Warning messages are harmful in some case: you should investigate them         
> Warning	MODULMSG ; Job execution	some Traceback ?         


* Check Analysis Unit content
  * Check at least that the number of POMProject is equal with the DMT package content (number of pom.xml files)
In case of mismatch, there is likely a parsing error.
    
Sample AU content:

![Sample AU content with the create custom object type](https://github.com/CAST-Extend/com.castsoftware.uc.xquery/blob/master/XQuery%20AU%20content.png)

<a name="expect"></a>
# What results can you expect?

Custom objects will be created in Analysis Service as follow:

<a name="objects"></a>
## List of custom objects
| ID          | icon     | Custom object type    | 
| ------------|:--------:|:----------------------|
| 2124005     |<img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.pom/main/Configuration/Languages/POM/res/POMProject.ico" alt="POM Project" width="32" height="32"> |POM Project |

<a name="links"></a>
## List of links between custom objects

None     

<a name="graphicalimg"></a>
## Sample graphical view in CAST Imaging   

### POM Objects
![Screenshot1](https://github.com/CAST-Extend/com.castsoftware.uc.pom/blob/main/ImagingScreenshot1.PNG)

### POM Objects and their corresponding Java Objects
![Screenshot2](https://github.com/CAST-Extend/com.castsoftware.uc.pom/blob/main/ImagingScreenshot2.PNG)

### Tags generated by script
![Screenshot3](https://github.com/CAST-Extend/com.castsoftware.uc.pom/blob/main/ImagingScreenshot3.PNG)

### Escalated Links generated by script
![Screenshot4](https://github.com/CAST-Extend/com.castsoftware.uc.pom/blob/main/ImagingScreenshot4.PNG)

<a name="rules"></a>
## List of quality rules

None  


<a name="knownissues"></a>
# Known issues

- None known

<a name="limitations"></a>
# Limitations and potential enhancements

- None known  

<a name="releasenotes"></a>
# Extension versions Release Notes

## Version 1.0.2
Initial public version. Package initialization. Ready for use.   

## Version 1.0.3
FullName changed from groupdId.artifactId to groupdId:artifactId as per Maven standard

## Version 1.0.4
Technical changes (exception handling, logs, etc.)