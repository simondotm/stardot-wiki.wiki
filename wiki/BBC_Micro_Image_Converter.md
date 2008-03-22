---
title: BBC Micro Image Converter
permalink: wiki/BBC_Micro_Image_Converter/
layout: wiki
---

BBC Micro Image Converter
=========================

### License

This software is copyrighted
[freeware](http://en.wikipedia.org/wiki/Freeware) and can be used for
commercial or non-commercial purposes.

### Introduction

BBC Micro Image Converter was originally developed as a tool for
converting images from the BBC Micro screen dump format to BMP format.
After the release of BBC Micro Image Converter there was some interest
from people for a tool that could convert in the other direction, i.e.
from modern image formats to the BBC Micro.

Image2BBC (originally entitled Img2BBC) was developed initially as a
plug-in module for BBC Micro Image Converter, but soon became its own
entity as its feature set grew.

As of version 0.20 the two programs are now being amalgamated together,
although much work still needs to be done for them to be integrated
properly. Image2BBC is now under the BBC Micro Image Converter banner.

[Discuss BBC Micro Image
Converter](http://www.retrosoftware.co.uk/forum/viewforum.php?f=27)

Electron User Group Review of Image2BBC 0.7:
<http://www.acornelectron.co.uk/eug/revs/dreamland/r-imag.html>

### Downloads

![](Bbcimagecon020.png "Bbcimagecon020.png")

***BBC Micro Image Converter for Windows 0.20 beta***  
Latest "unofficial" release. See change log below.  
Fri Jun 15, 2007 1:42 pm:
<http://www.dfstudios.co.uk/temp/img2bbc/Image2BBC.zip>  

![](Bbcimagecon0772.png "Bbcimagecon0772.png")

***BBC Micro Image Converter for Windows 0.7.7.2 beta***  
Last official release. Only converts from BBC Micro screen dumps to
BMP.  
Thu Dec 29, 2005 11:46 am:
<http://www.dfstudios.co.uk/archives/BBCMicroImageConverter.zip>

***Slideshow DFS disk images*** Based on images that have been converted
using early, pre-0.8, releases of Image2BBC converter.  
Sat Feb 10, 2007 9:11 pm:
<http://www.dfstudios.co.uk/temp/img2bbc/gallery.zip>  
Fri Jan 05, 2007 9:30 am:
<http://www.dfstudios.co.uk/temp/img2bbc/converted_images.zip>

Just load either of the disk images into your favourite emulator and
press Shift-Break to run it.

### Sample Images

Some examples of images that have been converted from modern formats to
BBC screen dumps using BBC Micro Image Converter:

![](Cheetah.png "fig:Cheetah.png") ![](Seven.png "fig:Seven.png")  
![](Tmnt.png "fig:Tmnt.png") ![](Sth.png "fig:Sth.png")  

### Change Log

*BBC Micro Image Converter 0.20 Fri Jun 15, 2007 1:42 pm*  
Activated the import BBC screen function, although this is presently
unfinished. Renamed to BBC Micro Image Converter to reflect the BBC to
image conversion functionality and future Mode 7 'teletext' conversion
functionality. Reorganised the menus a bit. Added solarise function.

The import BBC screen function is still very buggy, primarily due to the
limitations of the current GUI (the new one isn't ready yet!). To import
an image you will need to set the screen mode to what you want first,
then the image will be imported at that screen mode. From there you can
treat the image more-or-less as normal.

*Image2BBC 0.14 Thu May 31, 2007 3:36 pm*  
Added a QVGA (320 x 240) resolution option and two more dithering
options. Reclassified Image2BBC as a beta release since it has been
publicly available for some time now.

*Image2BBC 0.13.2 Thu Mar 22, 2007 12:41 am*  
Minor bug fix (error in PPM loader).

*Image2BBC 0.13.1 Wed Mar 21, 2007 3:29 pm*  
Added support for Amiga image formats (\*.iff, \*.ilbm and \*.lbm),
Windows cursor images (\*.cur) and PPM files (currently untested). Minor
bug fix in the new image loaders

*Image2BBC 0.13 Wed Mar 21, 2007 12:50 am*  
Added support for GIF, WMF, EMF and ICO image formats (EMF currently
untested as I don't have any images in this format). Extended the image
file format filter to include .rle, .upi, .jfif and .jpe extensions.
Added the Shiau-Fan dithering method and a modified version of it. Added
some additional error checking. Fixed some bugs.

*Image2BBC 0.12 Fri Mar 16, 2007 4:08 pm*  
Started rewriting parts of the code to allow for easier porting to other
platforms. Completely rewritten dithering routines resulting in a
reduction in executable size. Added the false version of the
'Floyd-Steinberg' dithering algorithm. Modularised the code resulting in
a further reduction in executable size. Made some improvements to the
histogram function. Made some general improvements and enhancements. Bug
fixed a possible division by zero error in the Auto-Process Level
routine.

*Image2BBC 0.11 Sun Mar 04, 2007 11:22 pm*  
Added brightness, contrast and gamma controls. Also added a histogram
function. Some changes made to the user interface (e.g. changing of
'Retain Aspect Ratio' to 'Stretch Image'). A few 'under the bonnet'
refinements were also made.

Note that in the 'Brightness and Contrast' window I have not got around
to putting in the individual RGB channels yet. The only option at
present is the adjustment of all the channels simultaneously.

*Image2BBC 0.10 Sun Feb 25, 2007 8:30 pm*  
Added auto-process image function which can help to lighten and darken
images and can improve the colour as well. Also added image flip/rotate,
colour inversion and convert to greyscale functions. Some optimisations
were made to some of the dither routines. Removed the second
auto-palette function in preparation of a newer improved routine. Lots
of sections of the code have been rewritten and lots of bug fixes have
been made.

There have also been some modifications done to the GUI in preparation
for new features such as 'Brightness and Contrast...' and 'Show
Histrogram' under the 'Image' menu, but these are currently ghosted out.

*Image2BBC 0.9.1 Fri Feb 23, 2007 9:02 pm*  
Fixed the bug in the new image handling routines. The conversions are
now completed in lightning quick time! New engine uses direct memory
access to the images which is many times faster rather than working on
them using standard image routines. For even the most complex conversion
it is almost instantaneous rather than upto just over 6.5 seconds on my
system for the previous routines.

*Image2BBC 0.9 Thu Feb 22, 2007 10:24 pm*  
Added a basic toolbar and option to use NTSC screen resolutions (i.e. a
vertical resolution of 200 pixels instead of 256). Converted images can
now also be previewed at full screen. Facility to save converted images
as BMPs, JPEGs or PNGs in addition to BBC screen dumps. Some more
optimisations and general improvements in stability.

The image handling routines have been completely rewritten so that they
are a lot faster than previous versions. Unfortunately there is a bug in
them somewhere that mucks up the dithering algorithms so the new
routines have been left deactivated for now.

*Image2BBC 0.8.7 Wed Feb 21, 2007 1:37 pm*  
Fixed a couple of bugs that were introduced during the last update.
Removed some redundant code.

*Image2BBC 0.8.6 Wed Feb 21, 2007 12:24 pm*  
The bug with large images has now been fixed.

*Image2BBC 0.8.5 Wed Feb 21, 2007 11:46 am*  
The bug with the loading large images on some systems is still present.
Made some changes to try and fix this.

*Image2BBC 0.8.4 Wed Feb 21, 2007 10:47 am*  
Changed the behaviour of the zoomed preview so that you can click on the
image to close the window. Also made some changes to try and fix a bug
that causes large images to fail on some systems.

*Image2BBC 0.8.3 Tue Feb 20, 2007 6:42 pm*  
Added drag 'n' drop capability. Just drag the icon of a supported image
file onto the Image2BBC window and it should load automatically.

*Image2BBC 0.8.2 Tue Feb 20, 2007 1:25 pm*  
The screen resolution is now displayed above the converted image
preview. Made some optimisations so that the converter is now 4-5 times
faster than before! Some other minor changes made.

*Image2BBC 0.8.1 Sat Feb 17, 2007 6:54 pm*  
Fixed a minor bug.

*Image2BBC 0.8 Thu Feb 15, 2007 10:45 pm*  
New features include new dithering algorithms, dithering by serpentine
method, zoomed preview (useful for displaying Mode 0 conversions
properly) and optional aspect ratio correction. In addition to these
there have also been a lot of "under the bonnet" improvements and
optimisations including a better conversion engine. There have also been
a number of bug fixes.

*Image2BBC 0.7.1 Sat Feb 10, 2007 4:48 pm*  
The only change in this version is that it now creates .inf files when
an image is saved for use by programs such as BBC Explorer.

*Image2BBC 0.7 Fri Feb 09, 2007 3:02 pm*  
User can now select their own palette and have the choice of two
auto-palette routines. Added an option to enable/disable the smoothing
of scaled images. Before this was on by default, but some images (e.g.
screenshots of PC games with CGA graphics) look better with this off.

*Image2BBC 0.6 Sun Jan 14, 2007 3:21 am*  
First "unofficial" alpha release to the public. Added a graphical user
interface, although not fully functional yet. There are also a number of
things such as another method of the auto-palette routine that are not
currently accessible via the current GUI.

*Image2BBC 0.5 (Unreleased) Fri Jan 12, 2007 8:27 pm*  
Started to convert Image2BBC to work as a stand-alone product rather
than as a plug-in module for BBC Micro Image Converter.

*Image2BBC 0.4 (Unreleased) Mon Jan 08, 2007 11:38 am*  
Added some more dithering algorithms.

*Image2BBC 0.3 (Unreleased) Tue Jan 02, 2007 6:49 pm*  
Some refinements made to the conversion algorithm so that the resulting
images look a bit better.

*Image2BBC 0.2 (Unreleased) Mon Jan 01, 2007 2:40 pm*  
Got the dithering (Floyd-Steinberg only at the moment) working.

*Image2BBC 0.1 (Unreleased) Sun Dec 31, 2006 5:44 pm*  
Initial version intended as a plug-in module to BBC Micro Image
Converter which was mainly an experiment to test the image conversion
process. Does not yet do any dithering or saving as a BBC file.

*BBC Micro Image Converter 0.7.7.2 Thu Dec 29, 2005 11:46 am*  
First public beta release.
