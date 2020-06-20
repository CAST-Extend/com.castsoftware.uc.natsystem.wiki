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

table TOBE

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

   
