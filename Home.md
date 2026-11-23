Welcome to the com.castsoftware.labs.dyl280 wiki!
> Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST Labs Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.

The extension is published under GNU LGPL v3 open source license

# Table of content

- [Introduction](#introduction)
- [In what situation should you install this extension?](#in-what-situation-should-you-install-this-extension)
  * [Use Cases](#use-cases)
- [CAST AIP versions compatibility](#cast-aip-versions-compatibility)
- [Supported DBMS servers](#supported-dbms-servers)
- [Configuration instructions](#configuration-instructions)
- [Operation instructions](#operation-instructions)
  * [Source preparation and analysis configuration instructions](#source-preparation-and-analysis-configuration-instructions)
  * [Source Preprocessing](#preprocessing)
  * [Analysis processing](#analysis-processing)
  * [Checks to be performed upon analysis](#checks-to-be-performed-upon-analysis)
- [What results can you expect?](#what-results-can-you-expect)
  * [List of custom objects](#list-of-custom-objects)
  * [List of links between custom objects](#list-of-links-between-custom-objects)
  * [Sample graphical view in Enlighten](#sample-graphical-view-in-enlighten)
  * [List of quality rules](#list-of-quality-rules)
- [Known issues](#known-issues)
- [Limitations and potential enhancements](#limitations-and-potential-enhancements)
- [Release Notes](#release-notes)

# Introduction

This extension adds support for **Vision DYL280** source code (`.dyl280` files). DYL280 sources are fixed-format in which programs call one another through the `CALL` macro. 

It modelizes the main artifacts as follows:

- DYL280 Program
- Call to DYL280 Program (unresolved call target)


# In what situation should you install this extension?

Install this extension when your application contains Vision DYL280 source members and you need to see DYL280 programs and the calls between them in CAST Imaging.

## Use cases

This extension provides the following support:

- **Knowledge Discovery**: a green tick indicates that Impact Analysis within Enlighten is supported, as far as links accuracy permits.
- **Function Points (transactions)**: a green tick indicates that OMG Function Point counting and Transaction Risk Index are supported.
- **Sizing**: a green tick indicates that the quality model can measure technical sizes.
- **Quality**: a green tick indicates that a minimum set of Quality Rules exists.

| Knowledge Discovery | FP count | Sizing | Quality |
| --- | --- | --- | --- |
| ✅ | ❌ | ❌ | ❌ |

# CAST AIP versions compatibility

This extension is compatible with the following releases :  

| CAST AIP Core release                                | Support    |
| ---------------------------------------------------- | ---------- |
| CAST Application Intelligence Platform (AIP) 8.3.x   | ✅        | 
| CAST Imaging Core 8.4.x                              | ✅        | 

# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS3 | CSS4 | PG on Linux |
| ---------------------- | ---- | ---- | ----------- |
| All supported releases | ✅  | ✅   | ✅          |

# Configuration instructions

Define the AU by creating a User Defined UA Job and selecting **DYL280** from the technology list.

# Operation instructions

## Source preparation and analysis configuration instructions

Deliver each DYL280 program as a separate file with the following extension:

| Source Type | Required Extension | Mandatory/Optional |
| --- | --- | --- |
| DYL280 program source | `.dyl280` | Mandatory |


Create manually a **single Analysis Unit** with the DYL280 technology and select the **root** folder containing the `.dyl280` files in the Deploy folder.

## Preprocessing

Preprocessing runs automatically at the start of the application analysis. No manual action is required.

At the end of preprocessing the following statistics are logged:

```
 Statistics for AIA
*****************************************************************
 Number of Source files Scanned <n>
 Number of Source files Updated <n>
*****************************************************************
```

## Analysis processing

Analyze your delivered application source code in the console using the User Defined UA Job with the DYL280 technology selected.

For each `.dyl280` file, the analyzer:

- Creates a **DYL280 Program** object named after the `BEGIN_PROGRAM(<name>)` tag (or after the file name if the tag is missing), bookmarked on the whole program.
One Call to DYL280 Program object is created per distinct called program name across the whole analysis, and all callers are linked to it.

## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:

- Check the logs described above:
  * Errors should be fixed

- Check the analysis statistics at the end of the analysis log:

```
 Statistics for AIA
*****************************************************************
 Number of Source files Scanned <n>
 Number of Links Created <n>
 Total DYL280 Program Objects Created  -- > <n>
*****************************************************************
```

- Check Analysis Unit content:
  * The number of DYL280 Program objects should match the number of `.dyl280` files delivered (empty files excepted).

# What results can you expect?

Custom objects and links will be created in the Analysis Service as follows:

## List of custom objects

| Custom object type | Internal type | Source |
| --- | --- | --- |
| DYL280 Program | `DYL280Program` | One per `.dyl280` file |
| Call to DYL280 Program | `CallTo_program` | One per distinct program name called through `CALL` |

## List of links between custom objects

| Link type | Caller type | Callee type | Source | Meaning |
| --- | --- | --- | --- | --- |
| callLink | DYL280 Program | Call to DYL280 Program | `CALL 'NAME'` / `CALL "NAME"` | The program calls the named program |

## Sample graphical view 

![Links](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.vision.dly280/refs/heads/main/flow.jpg)

## List of quality rules

None at this time.

# Known issues

None

# Limitations and potential enhancements
None 
# Release Notes

## Version 1.0.0

Initial version created by Labs Community
