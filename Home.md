> [!WARNING]
> **The Online MXF Inspection Tool will not be available after the end of September 2025**
>
> [See below for more details](#online-mxf-inspection-tool)

# Overview of AS-11 Specifications

For an overview of AMWA AS-11 Specifications refer to the [AS-11 page on the AMWA website](https://www.amwa.tv/as-11)

# Explaining the new AS-11 Specifications

* [YouTube: Watch this AMWA AS-11 Webinar](https://youtu.be/B8i2m846Aag) from 13 May 2016: "Introducing the New Rules-Based Specifications"
* [Read this BBC R&D Blog Post](http://www.bbc.co.uk/rd/blog/2016-05-advancing-file-based-delivery-uhd-north-america-and-beyond): "Advancing File Based Delivery: UHD, North America & Beyond"
* Introduction to the new Rules-based approach [(download)](docs/New_Approach_to_Specification_Design_and_Publication.pdf)
* Technical Overview of the AS-11 family of Specifications [(download)](docs/Technical_Overview_of_AS-11_Specifications.pdf)
* _[Advanced / In depth]_ [Read this BBC R&D White Paper](http://www.bbc.co.uk/rd/publications/whitepaper319) on "Rules-Based Specifications: Modelling and Processing"

# AS-11 Specification Issues

See the [Issue Tracker](https://github.com/AMWA-TV/AS-11_Overview/issues) &ndash; this covers all AS-11 Specifications.

# Sample MXF Files

Sample files that exemplify the AS-11 Rules-based Specifications:

* [AS-11 UK DPP SD and HD](https://www.dropbox.com/sh/czutu7ntwvg7t6i/AADIvx8VCE5C6n_v9GZrhcpxa?st=4kttsiyc&dl=0)
* [AS-11 X1](https://www.dropbox.com/sh/ifq3qa7efkxfd0y/AABP5ldu_ETaZ7ueR0bypsxxa?dl=0)
* [AS-11 X2](as11-x2-sample-files)
* [AS-11 X7](as11-x7-sample-files)
* [AS-11 X8](as11-x8-sample-files)

Some other AMWA AS-11 Rules-based Specifications have a lot in common with AS-11 X1 & AS-11 X2, so these files might be of use to developers working with, for instance, AS-11 X3 or AS-11 X4 or AS-11 X9.

# Online MXF Inspection Tool

> [!WARNING]
> **The Online MXF Inspection Tool will not be available after the end of September 2025**

An [experimental online tool](https://as11.virt.ch.bbc.co.uk/) has been made available which will instantly convert all the Header Metadata details in an MXF file on your machine to XML (no need to upload the entire MXF file). If the MXF file is an AMWA AS-11 file (either original or new AS-11 Specification) then the "interesting" file details are shown in a "friendly" format alongside the XML.

Alternative tools:
* A [similar web tool is available on the SMPTE Metadata Registers website](https://registry.smpte-ra.org/apps/regxmldump/view/published/). This version does not have a "friendly" metadata view for AS-11 files.
* [Download the latest release of bmx](https://github.com/bbc/bmx/releases) and use the mxf2raw application. For example, in a Command Prompt or Terminal run `mxf2raw --as11 my_as11_file.mxf`
* MediaInfo is an open source tool that can extract AS-11 metadata and can be [downloaded](https://mediaarea.net/en/MediaInfo) or [run in the browser](https://mediaarea.net/MediaInfoOnline)
* Many other tools (including commercial media player and editing tools) can extract AS-11 metadata

# MXF Read / Write Implementation

The [bmx library and some of its tools](https://github.com/bbc/bmx) have been updated to support the AS-11 Rules-based Specifications. Refer to this for an example implementation as well as tools for reading and writing AS-11 MXF files.

# Getting in touch

If you discover a technical issue with an AS-11 Specification or this wiki please add an [Issue](https://github.com/AMWA-TV/AS-11_Overview/issues).