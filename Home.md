Welcome to the com.castsoftware.uc.natsystem wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)
- [Release Notes](#RNs)

<a name="introduction"></a>
# Introduction 
This extension provides all tools (extractor, processor, UA Profile, UI configuration and custom quality model) for **Nat System languages Natstar and NS-DK**.   


<a name="situation"></a>
# In what situation should you install this extension?    
* When your application uses NS-DK or Natstar languages.       
  

<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

Releases 0.6 to 0.9.1 are compatible with **AIP versions 6.3 to 7.0.x.**    
They are **_not compatible_** with AIP versions above 7.0.x.    
Release 2.0.0 and above are compatible with **all AIP versions from 7.3.2** and above.    

<a name="SupportedDBMS"></a>
# Supported DBMS servers

Oracle and CSS.   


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

Run the extractor.
Run the preprocessor
Deliver source code

<a name="Analysis"></a>
## Analysis processing

Normal process 


<a name="Checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the log described below:     
**Universal Analyzer log**     


<a name="expect"></a>
# What results can you expect?

Enlighten Graphical View
Dashboard results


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

- none   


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
* Private releases, AIP 8.3.x - tests KO (need UA profile changes for .src parsing (UA inside UI).

## Version 2.0.0 Release Notes
* Migration to AIP 8.3.x

   
