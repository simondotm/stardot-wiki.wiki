---
title: SWIFT
permalink: wiki/SWIFT/
layout: wiki
---

SWIFT
=====

***A BBC Micro Integrated Development Environment, for Windows***

![](Swift2_5_ScreenShotThumb.gif "Swift2_5_ScreenShotThumb.gif")

[Click for larger
picture](http://www.retrosoftware.co.uk/wiki/index.php/Image:Swift2_5ScreenShot.gif)

### License

This software is copyrighted
[freeware](http://en.wikipedia.org/wiki/Freeware) and can be used for
commercial or non-commercial purposes.

### Introduction

Swift is a Project Management tool for handling [BBC
Micro](http://en.wikipedia.org/wiki/BBC_Micro) Machine Code.

These are its main features:

-   Project based (you can have many sources files in your project,
    assembler,sprite collections and raw binary data)
-   Built in code editor
-   Built in Sprite Editor with animation facility
-   Built in hex editor (for raw data files)
-   As many code,sprite and hex windows open as you wish
-   Multiple assemblers can be installed into Swift, although at present
    only the P65 is tested as working (and is the recommended install)
-   One click assembly (just click a button to get the assembler
    associated with your project to assemble the source) with all errors
    and reporting coming back into an error window within the IDE
-   Supports error throwback - double clicking an error opens the
    appropriate code window and highlights the line
-   All project items have their own properties and you can assign notes
    to them
-   Multiple emulators can be installed into Swift and each project you
    have can have a different emulator assigned to it (although only
    tested and guaranteed to work with BeebEm at present)
-   Assembled code can be written direct to a DFS disk image of your
    choice (which can be set for individual projects)
-   One Click Testing: you can click one button that will assemble your
    source code, write it to your projects DFS disk, auto launch the
    emulator you've chosen for this project, load the disk and, if
    required, make the emulator run your code ... all in one click from
    the IDE!
-   Assembler editor windows can be configured for background colour and
    font
-   Supports extra options for merging various files within your project
    together to produce one object file, yet allowing you to keep
    logical parts of your project in seperate files
-   Supports projects where code is placed in seperate areas of the
    BBC's memory, allowing them to be easily referenced from other code
    in your project via use of calling labels... no need to remember hex
    addresses anymore!
-   Search facility for both assembler source and binary files. Allowing
    searching of all files in project with an easy to access search
    results window
-   Code Limits: allows you to set warnings if your grows in size beyond
    a given memory address.

------------------------------------------------------------------------

### Download

<table style="width:10%;">
<colgroup>
<col width="2%" />
<col width="8%" />
</colgroup>
<thead>
<tr class="header">
<th><p>Date:</p></th>
<th><p>24-Mar-2008</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>Filename:</p></td>
<td><p><a href="Media:Swift_3_0_Beta_R1.zip" title="wikilink">Swift_3_0_Beta_R1.zip</a></p></td>
</tr>
<tr class="even">
<td><p>Filesize:</p></td>
<td><p>671kb</p></td>
</tr>
<tr class="odd">
<td><p>Release Notes: NOTE, this is a Beta version.</p></td>
<td><p>Changes:</p>
<ul>
<li>All bit mapped graphic modes supported</li>
<li>Sprite animations</li>
<li>Horizontal and Verical flips</li>
<li>Rotate</li>
<li>Sprites can now be dragged and dropped to change index in the data file</li>
</ul>
<p>Limitations:</p>
<ul>
<li>Sprite animations are not saved as Beeb data, user must note index numbers used if they want to implement on Beeb. As it's only a handful of bytes this not time consuming and allows user flexibility to implement animations however they wish on the Beeb side.</li>
</ul>
<ul>
<li>This is a Beta version, release candidate 1. This is because time is not available to thoroughly test all the new facilities with the various new modes added. All have been initially tested but not as extensively as Mode 2 sprites.</li>
</ul></td>
</tr>
</tbody>
</table>

<table style="width:10%;">
<colgroup>
<col width="2%" />
<col width="8%" />
</colgroup>
<thead>
<tr class="header">
<th><p>Date:</p></th>
<th><p>8-Mar-2008</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>Filename:</p></td>
<td><p><a href="Media:Swift-v2.5.zip" title="wikilink">Swift-v2.5.zip</a></p></td>
</tr>
<tr class="even">
<td><p>Filesize:</p></td>
<td><p>671kb</p></td>
</tr>
<tr class="odd">
<td><p>Release Notes:</p></td>
<td><p>Changes:</p>
<ul>
<li>Sprite Editor added</li>
<li>Data format for Sprite Collections included as PDF</li>
</ul>
<p>Limitations:</p>
<ul>
<li>Only supports Mode 2 with or without logical colour mask</li>
</ul></td>
</tr>
</tbody>
</table>

<table style="width:10%;">
<colgroup>
<col width="2%" />
<col width="8%" />
</colgroup>
<thead>
<tr class="header">
<th><p>Date:</p></th>
<th><p>1-Feb-2008</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>Filename:</p></td>
<td><p><a href="Media:Swift-V2.zip" title="wikilink">Swift-V2.zip</a></p></td>
</tr>
<tr class="even">
<td><p>Filesize:</p></td>
<td><p>610kb</p></td>
</tr>
<tr class="odd">
<td><p>Release Notes:</p></td>
<td><p>Changes:</p>
<ul>
<li>Project Manager control window
<ul>
<li>All files in project viewable and accessible from floating Project Manager window</li>
<li>New files can be added/linked to/copied and added via the Project Manager</li>
<li>All labels in source files are listed in Project Manager
<ul>
<li>After successful assembly labels will have address values</li>
<li>Double clicking labels takes you to that label in the source file</li>
</ul></li>
</ul></li>
<li>Print function for source code windows.</li>
<li>Support for BeebASM 0.6</li>
<li>Open Project item removed</li>
<li>Default editor colours changed for colours that show up well on a colour printer</li>
<li>Bugs fixed from previous version that prevented new items being added to new projects</li>
</ul></td>
</tr>
</tbody>
</table>

<table style="width:10%;">
<colgroup>
<col width="2%" />
<col width="8%" />
</colgroup>
<thead>
<tr class="header">
<th><p>Date:</p></th>
<th><p>1-Jan-2008</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>Filename:</p></td>
<td><p><a href="Media:Swift-v1.1.zip" title="wikilink">Swift-v1.1.zip</a></p></td>
</tr>
<tr class="even">
<td><p>Filesize:</p></td>
<td><p>544kb</p></td>
</tr>
<tr class="odd">
<td><p>Release Notes:</p></td>
<td><p>Changes:</p>
<ul>
<li>BeebASM profile added, can now handle projects written in BeebASM</li>
<li>Editor has had a major revamp and now has the following user settable options:
<ul>
<li>Line Numbers</li>
<li>Page width indicator (right margin indicator)</li>
<li>Tab amount (number of spaces inserted when tab pressed)</li>
<li>The colours and styles of the following elements can be set:
<ul>
<li>Comments</li>
<li>Instructions (i.e. LDA, STA)</li>
<li>Strings</li>
<li>Selections</li>
</ul></li>
</ul></li>
<li>Keys to indent blocks of text has changed from [CTRL]+[SHIFT] + (&gt; or &lt;) to [CTRL]+[SHIFT] + (I or U)</li>
<li>the undo limit previously was 1, now it's for practical purposes unlimited</li>
<li>[Bug-Fix] Swift could save files in the wrong place if many projects were opened and closed in one session.</li>
</ul></td>
</tr>
</tbody>
</table>

<table style="width:10%;">
<colgroup>
<col width="2%" />
<col width="8%" />
</colgroup>
<thead>
<tr class="header">
<th><p>Date:</p></th>
<th><p>15-Dec-2007</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>Filename:</p></td>
<td><p><a href="Media:Swift-v1.0.zip" title="wikilink">Swift-v1.0.zip</a></p></td>
</tr>
<tr class="even">
<td><p>Filesize:</p></td>
<td><p>470kb</p></td>
</tr>
<tr class="odd">
<td><p>Release Notes:</p></td>
<td><p>Changes:</p>
<ul>
<li>N/A (initial release).</li>
</ul></td>
</tr>
</tbody>
</table>

------------------------------------------------------------------------

### Additional Software

You must also install the following software applications/utilities,
which complement Swift:

-   **Python**
      
    <http://www.python.org/download/releases/2.5.1/python-2.5.1.msi>

    Just run the installer and select any default items.

<!-- -->

-   **P65 assembler**
      
    <http://hkn.berkeley.edu/~mcmartin/P65/py/P65-Ophis-0.7.2.tar.gz>

    Extract the files to a folder on your hard disk, perhaps C:\\P65. No
    further installation is required as Swift will handle the
    interaction between it and Python

<!-- -->

-   **BeebEm**
      
    <http://www.mikebuk.dsl.pipex.com/beebem>

------------------------------------------------------------------------

### Tutorials

Several tutorial videos are available to guide you through the Swift set
up and features of Swift.

It is recommended that you download the P65 assembler documentation from
<http://hkn.berkeley.edu/~mcmartin/P65> as the videos are not really a
tutorial in P65 6502 assembler; rather a tutorial in the use of Swift
(although some areas of P65 are highlighted).

-   **[FirstRun](/wiki/Media:SwiftFirstRun.zip "wikilink") (3.5mb zipped)**
      
    How to set up Swift when you run it for the very first time

<!-- -->

-   **[Tutorial 1](/wiki/Media:SwiftTutorial1.zip "wikilink") (10mb zipped)**
      
    Creating a new project.

    Assembling

    Running and auto booting your code in BeebEm

    Changing "General Settings" - text editor colours and fonts

<!-- -->

-   **[Tutorial 2](/wiki/Media:SwiftTutorial2.zip "wikilink") (16mb zipped)**
      
    Copying existings files into your project

    Searching files

    Aliases

<!-- -->

-   **[Tutorial 3](/wiki/Media:SwiftTutorial3.zip "wikilink") (15mb zipped)**
      
    Error Throwback

    Writing more modular code, the "require" pragma statement.

    Label clashes

<!-- -->

-   **[Tutorial 4](/wiki/Media:Swifttutorial4.zip "wikilink") (25mb zipped)**
      
    More on writing modular code using extra Swift facilities

    Curing variable name clashes

    The Swift "merge" facility

    Scattering code throughout the BBC's memory map

    Cross referencing labels in other project items and memory locations

    Raw data (binary) files and the Hex editor

    Creating user defined Boot files

    Setting code limits

<!-- -->

-   **[Tutorial 5](/wiki/Media:SwiftTutorial5.zip "wikilink") (21mb zipped)**
      
    Macros

    Limitations of the Swift "Merge" facility

<!-- -->

-   **[Tutorial 6](/wiki/Media:SwiftTutorial6.zip "wikilink") (22mb zipped)**
      
    Including Binary (raw data) files in a project

    Indeting code

<!-- -->

-   **[Tutorial 7](/wiki/Media:SwiftTutorial7.zip "wikilink") (23mb zipped)**
      
    New Project manager window in Swift Ver. 2.0

    Using label values in the BeebEm debugger

    Using Swift with BeebASM 0.6

<!-- -->

-   **[Tutorial 8](/wiki/Media:SwiftTutorial8.zip "wikilink") (23mb zipped)**
      
    Using the Sprite Editor

<!-- -->

-   **[Tutorial 9](/wiki/Media:SwiftTutorial9.zip "wikilink") (23mb zipped)**
      
    Using the animation facilities. Other new sprite editing additions.

------------------------------------------------------------------------

### Feedback

I would be very grateful for any feedback from users of Swift.

To contact me, please leave a message in the [appropriate
forum](http://www.retrosoftware.co.uk/forum/viewforum.php?f=16) on this
site or email me, Steve O'Leary, at **navalenigma AT hotmail.com**
