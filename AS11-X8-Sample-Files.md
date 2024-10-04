# AMWA AS-11 X8 (NABA DPP HD (MPEG-2)) Work In Progress (WIP) Example Files

:warning: **These are NOT reference files &ndash; they are simply _examples_ of one implementation of one particular revision of the Work In Progress AS-11 X8 Specification** :warning:

:arrow_down: Example files for [AMWA AS-11 X8](https://amwa-tv.github.io/AS-11_X8/AMWA_AS_11_X8.html) are available for [**download here**](https://www.dropbox.com/sh/lpoetuui8u2582d/AAAuFlQhb_NoT6QVAVdwX7Fja?st=g5nlhg9s&dl=0). :arrow_down:

## AS-11 X8 Specification

Refer to the [AMWA AS-11 X8 website](https://amwa-tv.github.io/AS-11_X8/AMWA_AS_11_X8.html) for full details of the AS-11 X8 Specification.  

## Example File Naming

The term "WIP" in a file name is to highlight that the Specification is "Work In Progress" and is therefore subject to change.

The names of the example files include a short version of the hash for the git commit of the relevant Specification that the file exemplifies. This is in keeping with the idea that the Specification is evolving.

## Reg-XML Representations of MXF Files

Reg-XML documents that represent each of the MXF example files are also available in the "RegXML" directory. 

:information_source: _These are not "side car" XML files._ They are automatically generated from the MXF files and contain an XML-based representation of all the Header Metadata inside each MXF file. This XML format is called "Reg-XML" and is defined in [SMPTE ST 2001-1](https://doi.org/10.5594/SMPTE.SMPTEST2001-1.2015). :information_source:

## The Example Files

:warning: **These are NOT reference files &ndash; they are simply _examples_ of one implementation of one particular revision of the Work In Progress AS-11 X8 Specification** :warning:


***

### `AS11_X8_WIP_fc6c19f_Example_6.mxf`

:new: Example file updated on 1 Feb 2017 :new:

MD5: 7b757e5cefc7fce779adb06725f79dd5  
SHA1: 2766ac42ad5e61586b037d53f3d05e7af465913b  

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

### `AS11_X8_WIP_fc6c19f_Example_7.mxf`

:new: Example file updated on 1 Feb 2017 :new:

MD5: 6041a97fbd49d6934e46fb459e815665  
SHA1: a14e80163fdeb8a7359b388760f44dcb6745c555  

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

### `AS11_X8_WIP_fc6c19f_Example_8.mxf`

:new: Example file updated on 1 Feb 2017 :new:

MD5: 96dd2e7e29ce6552fb55dada66e96390  
SHA1: fd33c71dbaa21bebc3c8464c44c3a963a3c416e5  

This is almost identical to `AS11_X8_WIP_fc6c19f_Example_7.mxf`. It contains identical essence.

However, the file playout duration (Material Package duration) is only 447 frames rather than 508 frames (so 61 frames shorter). This is because the Material Package begins 31 frames later and ends 30 frames earlier. The content to be played out requires one frame of pre-charge and one frame of rollout &ndash; so, there are 59 frames stored in the MXF file which do not need to be referred to in order to play back the entire Material Package (it seems slightly unclear whether these should all be counted as part of the pre-charge and rollout for the Picture Track or not). The MXF file could be adjusted to remove these additional 59 frames. Indeed, some of these frames would _need_ to be removed from the beginning of the file for it to be acceptable to some XDCAM hardware players.

If played correctly:
* the file has a duration of 447 frames (00:00:14;27)
* the first frame has a timecode of 00:00:54;01
* the main programme content segment still begins at 00:01:00;02
* the first frame shows the number six with the yellow wiper having made its first step into the orange background

***