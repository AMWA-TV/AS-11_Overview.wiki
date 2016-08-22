# AMWA AS-11 X8 (NABA DPP HD (MPEG-2)) Work In Progress (WIP) Example Files

:warning: **These are NOT reference files &ndash; they are simply _examples_ of one implementation of one particular revision of the Work In Progress AS-11 X8 Specification** :warning:

:arrow_down: Example files for [AMWA AS-11 X8](http://amwa.tv/projects/AS-11-X8.shtml) are available for [download here](https://myshare.box.com/as11x8examples). :arrow_down:

## AS-11 X8 Specification

Refer to the [AMWA AS-11 X8 website](http://amwa.tv/projects/AS-11-X8.shtml) for full details of the AS-11 X8 Specification.  

## Example File Naming

The term "WIP" in a file name is to highlight that the Specification is "Work In Progress" and is therefore subject to change.

The names of the example files include a short version of the hash for the git commit of the relevant Specification that the file exemplifies. This is in keeping with the idea that the Specification is evolving.

## Reg-XML Representations of MXF Files

Reg-XML documents that represent each of the MXF example files are also available in the "RegXML" directory. 

:information_source: _These are not "side car" XML files._ They are automatically generated from the MXF files and contain an XML-based representation of all the Header Metadata inside each MXF file. This XML format is called "Reg-XML" and is defined in [SMPTE ST 2001-1](http://dx.doi.org/10.5594/SMPTE.ST2001-1.2013). :information_source:

## The Example Files

:warning: **These are NOT reference files &ndash; they are simply _examples_ of one implementation of one particular revision of the Work In Progress AS-11 X8 Specification** :warning:


***

### `AS11_X8_WIP_d1d40cf_Example_6.mxf`

_SHA1: d3a9002c1428f2106d13acf08026f69e4e508d27_

AS-11 X8 "Option 2a" meaning:
* 4:2:2P@HL
* 50 Mbit/s
* 720p/59.94
* 24-bit audio

A/V Content:
* The programme content is considered to be only in the segment where the video shows "Main Programme Here" -- this segment begins at 00:01:00;04 (_note the Drop Frame timecode_)
* There is only audio during the "programme content" segment: 5.1 (music) and stereo (tone)

No RDD 6 (Dolby Audio Metadata) included

No Closed Captions included


***

### `AS11_X8_WIP_d1d40cf_Example_7.mxf`

_SHA1: 9aec48c5bce9ef43fc9f34d1bc969cfc8358a300_

AS-11 X8 "Option 2b" meaning:
* 4:2:2P@HL
* 50 Mbit/s
* 1080i/29.97
* 24-bit audio

A/V Content:
* The programme content is considered to be only in the segment where the video shows "Main Programme Here" -- this segment begins at 00:01:00;02 (_note the Drop Frame timecode_)
* There is only audio during the "programme content" segment: 5.1 (music) and stereo (tone)

No RDD 6 (Dolby Audio Metadata) included

No Closed Captions included

***

### `AS11_X8_WIP_d1d40cf_Example_8.mxf`

_SHA1: 57b4d0c523a16c19d35510efb7beca5e13696787_

This is almost identical to AS11_X8_WIP_d1d40cf_Example_7.mxf. It contains identical essence.

However, the file playout duration (Material Package duration) is only 447 frames rather than 508 frames (so 61 frames shorter). This is because the Material Package begins 31 frames later and ends 30 frames earlier. The content to be played out requires one frame of pre-charge and one frame of rollout &ndash; so, there are 59 frames stored in the MXF file which do not need to be referred to in order to play back the entire Material Package (it seems slightly unclear whether these should all be counted as part of the pre-charge and rollout for the Picture Track or not). The MXF file could be adjusted to remove these additional 59 frames. Indeed, some of these frames would _need_ to be removed from the beginning of the file for it to be acceptable to some XDCAM hardware players.

If played correctly:
* the file has a duration of 447 frames (00:00:14;27)
* the first frame has a timecode of 00:00:54;01
* the main programme content segment still begins at 00:01:00;02
* the first frame shows the number six with the yellow wiper having made its first step into the orange background

