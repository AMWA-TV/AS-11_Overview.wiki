# AS-11 X2 Work In Progress (WIP) Example Files

:warning: **These are NOT reference files &ndash; they are simply _examples_ of one implementation of one particular revision of the Work In Progress AS-11 X2 Specification** :warning:

:arrow_down: Example files for [AMWA AS-11 X2](http://amwa.tv/projects/AS-11-X2.shtml) are available for [**download here**](https://myshare.box.com/as11x2examples). :arrow_down: 

Some other AMWA AS-11 rules based Specifications have a lot in common with AS-11 X2, so these files might be of use to developers working with, for instance, AS-11 X1, AS-11 X3 or AS-11 X4.

## Example File Naming

The names of the example files include the "release" version number of the relevant Specification that the file exemplifies (as well as a short version of the hash for the associated git commit).

## Reg-XML Representations of MXF Files

Reg-XML documents that represent each of the MXF example files are also available via the download link above. 

:information_source: _These are not "side car" XML files._ They are automatically generated from the MXF files and contain an XML-based representation of all the Header Metadata inside each MXF file. This XML format is called "Reg-XML" and is defined in [SMPTE ST 2001-1](https://doi.org/10.5594/SMPTE.SMPTEST2001-1.2015). :information_source:

***

### `AS11_X2_v1.1.0_0e12e32_Example_1.mxf`

:new: Example file updated on 1 Feb 2017 :new:

MD5: bf66262ef63f51e542f3c60a99426a21 

Uses Audio Layout Mode 1 (MCA labelling with Default Audio Layout A)
* 1st Sound Track: main program stereo (L,R)
* 2nd Sound Track: main program 5.1 (L,R,C,LFE,Ls,Rs)
* 3rd Sound Track: music and effects stereo (L,R)
* 4th Sound Track: music and effects 5.1 (L,C,R,Ls,Rs,LFE)

Note: the channel ordering within the music and effects Tracks follows the convention used in the cinema industry.

Uses MXF Indexing and Partitioning strategy for **CBE** Essence.

***

### `AS11_X2_v1.1.0_0e12e32_Example_2.mxf`

:new: Example file updated on 1 Feb 2017 :new:

MD5: db82c7563b1684f8ea7a83547ec37f6f 

Uses Audio Layout Mode 2 (Default Audio Layout A, **without MCA Labeling**)
* 1st Sound Track: main program stereo (L,R)
* 2nd Sound Track: main program 5.1 (L,R,C,LFE,Ls,Rs)

Uses MXF Indexing and Partitioning strategy for **CBE** Essence.

***

### `AS11_X2_v1.1.0_0e12e32_Example_3.mxf`

:new: Example file updated on 1 Feb 2017 :new:

MD5: 37c2ed96728f199a06aefb9b5b01226c 

Uses Audio Layout Mode 0 (MCA labelling present with **no Default Audio Layout**)
* 1st Sound Track: main program stereo (R,L)
* 2nd Sound Track: music and effects stereo (R,L)
* 3rd Sound Track: main program 5.1 (Ls,Rs,C,L,R,LFE)
* 4th Sound Track: music and effects 5.1 (Ls,Rs,C,L,R,LFE)

Note: the non-standard channel ordering is intended to exercise MCA Labeling implementations.

Uses MXF Indexing and Partitioning strategy for **CBE** Essence.

***

### `AS11_X2_v1.1.0_0e12e32_Example_10.mxf`

:new: Example file updated on 1 Feb 2017 :new:

MD5: e0a6c75d020744848fe617dc1e31725d 

Uses Audio Layout Mode 1 (MCA labelling with default layout A)
* 1st Sound Track: main program stereo (L,R)
* 2nd Sound Track: main program 5.1 (L,R,C,LFE,Ls,Rs)
* 3rd Sound Track: music and effects stereo (L,R)
* 4th Sound Track: music and effects 5.1 (L,R,C,LFE,Ls,Rs)

Includes RDD-6 Dolby audio metadata.

Note: the RDD-6 ANC SDID value is set to 4.

Uses MXF Indexing and Partitioning strategy for **CBE** Essence.

***

### `AS11_X2_v1.1.0_0e12e32_Example_11.mxf`

:new: Example file updated on 1 Feb 2017 :new:

MD5: 22f4b68aa14073a6ebd0d2ca5bcf2ced 

Uses Audio Layout Mode 1 (MCA labelling with default layout A)
* 1st Sound Track: main program stereo (L,R)
* 2nd Sound Track: main program 5.1 (L,R,C,LFE,Ls,Rs)
* 3rd Sound Track: music and effects stereo (L,R)
* 4th Sound Track: music and effects 5.1 (L,R,C,LFE,Ls,Rs)

Includes RDD-6 Dolby audio metadata.

Note: the RDD-6 ANC SDID value is set to 4.

Uses MXF Indexing and Partitioning strategy for **VBE** Essence with a new Partition every 1 minute of Essence.

***

