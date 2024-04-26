Welcome to the com.castsoftware.uc.natsystem wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Supported Natstar and NS-DK versions](#SupportedNSL)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
   - [List of object types](#objects)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)
- [Release Notes](#RNs)

<a name="introduction"></a>
# Introduction 
This extension provides all tools (extractor, processor, UA Profile, UI configuration and custom quality model) for **Nat System's language NSL and IDEs Natstar and NS-DK**.   


<a name="situation"></a>
# In what situation should you install this extension?    
* When your application uses **NCL (**N**at System’s **C**ommand **L**anguage)** and built by **NS-DK** or **Natstar** IDEs.       
  

<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

Releases 0.6 to 0.9.1 are compatible with **AIP versions 6.3 to 7.0.x.**    
They are **_not compatible_** with AIP versions above 7.0.x.   
Releases 1.9.xx are candidate builds for **all AIP versions from 7.3.2** and above, including 8.3.x.   

<a name="SupportedDBMS"></a>
# Supported DBMS servers

Oracle and CSS.   

<a name="SupportedNSL"></a>
# Supported Natstar and NS-DK versions
| Natstar or NS-DK Version   | Supported   | Comment             |
| ---------------------      | ----------- |  ------------------ |
| Natstar & NS-DK 12.0       | Not tested  | Natstar extractor likely KO |
| Natstar & NS-DK 11.0       | Not tested  | Natstar extractor likely KO |
| Natstar & NS-DK 10.0       | Not tested  | Natstar extractor likely KO |
| Natstar & NS-DK 8.0        | Not tested  | Natstar extractor likely KO |
| Natstar & NS-DK 7.00       | Yes         |                     |
| Natstar & NS-DK 6.00       | Yes         |                     |
| NS-DK 5.2.1 (5.0 SP2)      | Yes         |                     |
| NS-DK 3.02                 | Yes         |                     |
| NS-DK 1.60                 | Yes         |                     |
| NS-DK 1.53                 | Yes         |                     |

<a name="Configuration"></a>
# Configuration instructions

no configuration required   

<a name="Operation"></a>
# Operation instructions

**Manage** the extension (ServMan) or **INCLUDE** the extension (AIP Console)     

The extension to download from **Download Manager** is the following:    
COPY IMAGE2

The extension to manage in **Server Manager** is the following:    
COPY IMAGE1

<a name="preparation"></a>
## Source preparation and analysis configuration instructions

### Source code delivery instructions  

#### Participating Database   
For the database part, follow the instructions found in SQL Analyzer documentation.   
It expects .sql files containing the DDL instructions (CREATE TABLE, ...) in order to create the database objects.   

#### NS-DK   
Provides all the source files of the application. The usual extensions are :

*.scr (Windows)    
*.ncl (Librairies)    
*.seg (Segments)    
*.const (Constantes)   
...

#### Natstar
Export the workspace using the Natstar development environment.   
The export must be complete in order to be imported in another environment.   
To insure the export is complete, create a new workspace, import the export, and verify the full application is present.    

### Source code preparation pre-requisites
The preprocessor is written in Java and delivered as a Launch4j executable. Launch4j is a cross-platform tool for wrapping Java applications distributed as jars in lightweight Windows native executables. It requires JRE 1.6.x installed on your workstation.   
JRE 1.8.x is not recognized, so JRE/JDK 1.6.x must be installed to have `TOOLS_for_NSDK\Utils\UParser\bin\CAST-UParser.exe` start properly.  
  
### Source code preparation - phase 1     
Provide the DDL (Database) in the form of .sql source files   
Run the preprocessor (NS-DK)   it will generate a set of .uax (and .src) files, for Universal Importer   
Run the extractor (Natstar)    it will generate a set of .uax (and .src) files, for Universal Importer   
Deliver resulting source code in CAST MS. 
Please note, `Console does not yet support Universal Importer` as of dec 2023. See limitations at [Console doc](https://doc.castsoftware.com/display/AIPCONSOLE/Current+constraints+and+limitations#Currentconstraintsandlimitations-Consoledoesnotsupportalltechnologiesalreadysupportedbylegacydeployments)     

### Checks to be performed upon preprocessing  
The following logs must checked against any XXX or YYY. ...
* NSDK-parsing-def-ncl.log  
* NSDK-parsing-def-scr.log  
* NSL-parsing-def-main.log  
* NSL-parsing-def-struct.log  
* NSL-parsing-projectlink.log  
* NSL-parsing-replace-src.log  

### Source code preparation - phase 2
Run the postprocessor `XXXXXXXXX.bat`in order to generate the .uaxdirectory file.        

### Analysis configuration - UI job creation
Deliver the source code.
The SQL UA job will be created automatically.
Create the Universal Importer job manually, pointing to the `.uaxdirectory file location.`
Add the project type : `NSLProject`.   
Create a manual (user-defined) dependency between client code (source = UI Analysis Unit) and SQL (target = SQL Analysis Unit).   

### Source code preparation - phase 2

<a name="Analysis"></a>
## Analysis processing


<a name="Checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the log described below:     
**Universal Importer log**     


<a name="expect"></a>
# What results can you expect?

Enlighten Graphical View
![Sample NSL Graphical View in Enlighten](https://github.com/CAST-Extend/com.castsoftware.uc.natsystem/blob/master/NSL%20custom%20objects%20GV.png)

Dashboard results

<< INSERT here a screen-shot of Dashboard test application main page>>

<a name="objects"></a>
## List of custom objects
| ID          | Custom object type    | 
| ------------|:----------------------|
|1668100|NSL_CLASS|
|1668101|NSL_ALIAS|
|1668102|NSL_KEYWORD|
|1668103|NSL_EXTERNAL|
|1668104|NSL_TARGET|
|1668105|NSL_VAR|
|1668106|NSL_OLD_SEGMENT|
|1668107|NSL_METHOD|
|1668108|NSL_METHOD_DEF|
|1668109|NSL_CONTROL_VAR|
|1668110|NSL_KEY|
|1668111|NSL_TYPEDEF|
|1668112|NSL_USER|
|1668113|NSL_LIBRARY|
|1668114|NSL_WINDOW_MODEL|
|1668115|NSL_MENU|
|1668116|NSL_PROJECT|
|1668117|NSL_PROCESS_MODEL|
|1668118|NSL_PROCESS|
|1668119|NSL_MESSAGE_IN|
|1668120|NSL_MESSAGE_OUT|
|1668121|NSL_SYNCHRO|
|1668122|NSL_DOMAIN|
|1668123|NSL_CONTROL_CLASS|
|1668124|NSL_CONTROL_MESSAGE|
|1668125|NSL_REPORT|
|1668126|NSL_PACKAGE|
|1668127|NSL_HTML|
|1668128|NSL_JAPPLET|
|1668129|NSL_EXTRES|
|1668130|NSL_JCLASS|
|1668131|NSL_WML|
|1668132|NSL_FUNCTION|
|1668133|NSL_INSTRUCTION|
|1668134|NSL_CONSTANT|
|1668135|NSL_GLOBAL|
|1668136|NSL_SEGMENT_NCL|
|1668137|NSL_WINDOW|
|1668138|NSL_TEMPLATE|
|1668139|NSL_POINTER|
|1668140|NSL_ICON|
|1668141|NSL_BITMAP|
|1668142|NSL_TEXT|
|1668143|NSL_PARAMETER|
|1668144|NSL_SEGMENT_FIELD|
|1668145|NSL_CONTROL|
|1668146|NSL_EVENT|
|1668147|NSL_SYNCHRO_SET|
|1668148|NSL_SYNCHRO_WHEN|
|1668149|NSL_LDATA_COLUMN|
|1668150|NSL_LDATA_WHERE_CLAUSE|
|1668151|NSL_MENU_ITEM|
|1668152|NSL_HTML_CONTROL|
|1668153|NSL_HTML_IMAGE|
|1668154|NSL_HTML_EVENT|
|1668155|NSL_SEGMENT_INDEX|
|1668156|NSL_HTML_PROPERTY|
|1668157|NSL_NSL|
|1668158|NSL_CRTL_BITMAP|
|1668159|NSL_CRTL_CHECKBOX|
|1668160|NSL_CRTL_COMBOBOX|
|1668161|NSL_CRTL_CBOX_W_ENTRYFIELD|
|1668162|NSL_CRTL_ENTRYFIELD|
|1668163|NSL_CRTL_GROUPBOX|
|1668164|NSL_CRTL_LISTBOX|
|1668165|NSL_CRTL_MENU|
|1668166|NSL_CRTL_MULTILINEEDIT|
|1668167|NSL_CRTL_PUSHBUTTON|
|1668168|NSL_CRTL_RADIOBUTTON|
|1668169|NSL_CRTL_STATICTEXT|
|1668170|NSL_CRTL_TEMPLATE|
|1668171|NSL_CRTL_MOD_OVERRIDE|
|1668172|NSL_CRTL_ICON|
|1668173|NSL_CRTL_UNKNOWN|
|1668200|NSDK_SourceFile|


<a name="rules"></a>
## List of quality rules
| ID          | Quality Rule name                                                                                       | 
| ------------|:--------------------------------------------------------------------------------------------------------|
|1668104|NSL: Avoid accessing database from Control through db_things|
|1668100|NSL: Avoid doing an Insert, Update or Delete without managing a transaction|
|1668102|NSL: Avoid using things_db_insert/ update or delete without managing a transaction|
|1668120|NSL: Avoid Artifacts with High Fan-In|
|1668122|NSL: Avoid Artifacts with High Fan-out|
|1668180|NSL: Avoid Artifacts with High Cyclomatic Complexity|
|1668200|NSL: Prefer declaring local segment variables instead of allocating|
|7810|Avoid Artifacts with a Complex SELECT Clause|
|7828|Avoid Artifacts with High RAW SQL Complexity|
|1668324|NSL: Avoid unreferenced Functions|
|1668322|NSL: Avoid unreferenced global Variable|
|1668326|NSL: Avoid unreferenced Instructions|
|1668320|NSL: Avoid unreferenced local Variable|
|1668442|NSL: Bitmap Naming convention|
|1668360|NSL: Class Naming convention|
|1668428|NSL: Constant Naming convention|
|1668424|NSL: Function Naming convention|
|1668430|NSL: Global Naming convention|
|1668440|NSL: Icon Naming convention|
|1668426|NSL: Instruction Naming convention|
|1668386|NSL: Library Naming convention|
|1668390|NSL: Menu Naming convention|
|1668376|NSL: Method Definition Naming convention|
|1668374|NSL: Method Naming convention|
|1668438|NSL: Pointer Naming convention|
|1668394|NSL: Process Model Naming convention|
|1668432|NSL: Segment Naming convention|
|1668436|NSL: Template Naming convention|
|1668444|NSL: Text Naming convention|
|1668382|NSL: TypeDef Naming convention|
|1668388|NSL: Window Model Naming convention|
|1668434|NSL: Window Naming convention|
|7784|Avoid Artifacts with lines longer than X characters|
|1668510|NSL: Avoid Artifact with a low comment/code ratio|
|1668512|NSL: Function must have description|
|1668516|NSL: Global variable must have description|
|1668520|NSL: Instruction must have description|
|1668514|NSL: Library must have description|
|1668518|NSL: Window must have description|
|1668530|NSL: Avoid using SQL queries inside a loop|
|1668540|NSL: Avoid instantiations inside loops|
|1668542|NSL: Avoid using hidden windows as memory area|
|1668544|NSL: Avoid using shared memory mecanism|
|7822|Avoid Artifacts with queries on more than 4 Tables|
|1668560|NSL: Avoid using SQL_EXECSTR|
|1668564|NSL: Prefer OPEN/CLOSETHECUSOR instead of OPEN/CLOSECURSOR|
|1668562|NSL: Prefer SELECT INTO then FETCH instead of SELECT then FETCH INTO|
|1668580|NSL: Avoid missing else in evaluate statements|
|1668582|NSL: Avoid using files without including error management|
|1668584|NSL: Avoid using SQL Statements without including error management|
|1668586|NSL: Avoid using things_db API without including error management|
|1668660|NSL: Avoid using Global Variables|
|1668680|NSL: Never hiding Global Variables|
|1668776|NSL: Avoid duplicated variable|
|1668762|NSL: Avoid local variables that are not initialized|
|1668774|NSL: Avoid Unexpected cast|
|1668764|NSL: Avoid using pointer as part of an expression|
|1668770|NSL: Never use Int as a pointer|
|1668778|NSL: New and Dispose must be in the same scope/area|
|1668760|NSL: Prefer declaring typed POINTER|
|1668744|NSL: Avoid using external APIs|
|1668740|NSL: Avoid using MOV|
|1668742|NSL: Never use FILL without SIZEOF|
|1668880|NSL: Avoid large Events - too many Lines of Code|
|1668882|NSL: Avoid large Functions, Instructions - too many Lines of Code|
|1668884|NSL: Avoid large Methods - too many Lines of Code|


<a name="KnownIssues"></a>
# Known issues

- none

<a name="Limitations"></a>
# Limitations and potential enhancements

- limited quality model:  62 custom rules, and 4 standard quality rules


<a name="RNs"></a>
## Release Notes

## Version V0.6 Release Notes
* First release in 2011 for AIP 7.0.9 - Oracle

## Version 0.9.1 Release Notes
* Private release, AIP 7.0.x - Oracle

## Version 0.9.2 Release Notes
* Public release, AIP 7.0.x - Oracle

## Version 1.9.1x Release Notes
* Repackaging as Nuget extension in 2019
* Migration to CSS
* Private releases, AIP 8.3.x - tests Nastar KO (need UA profile changes for .src parsing (UA inside UI).
* Test for NS-DK seems OK

## Version 1.9.13 Release Notes
* Automatic installation of metric tree fixed (only the scoped import was working in previous release, not the DDD in MNGT)   
* Language Pattern still KO for AIP 8.3.x. Consequence : Both NS-DL and Nastar analysis are KO on any release above 7.0.22, due the new RegExp engine introduced in AIP 7.1.0. The current regexp for parsing the .src referenced by some .uax is not compatible with the new RegExp engine :-(    
**The tentatives to adapt the UA profile have been unsucessful so far.   Let's keep trying...** 

## Version 2.0.0 Release Notes (future)   
* Fixing metric tree warnings for missing parameters : WIP   
* Fixing Natstar UI job error (.src parsing) : WIP   

   
