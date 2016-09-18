Jet Set Miner
=============

### Licence

[GNU GPLv3 license](http://en.wikipedia.org/wiki/GNU_General_Public_License)

### Introduction

*Jet Set Miner* is a 'highly original' platform game originally coded for the C64 for the 2003 Minigame competition (under the name of *Plat 3064*) and subsequently ported to the BBC Micro / Electron and, in 2011, also to the Acorn Atom.

Due to the size limitations of the competition, the game is a bit 'lightweight'. However, it can very easily be expanded should anyone wish to work on it.

*Features*

-   Very small size (current binary is under 4k)
-   Fully working game engine
-   Four levels (though this can be \_very\_ easily expanded - the average level size is 65 bytes)

[Discuss *Jet Set Miner*](http://www.retrosoftware.co.uk/forum/viewforum.php?f=82)

### Platforms

#### Commodore 64

***Original by Tom Walker***

##### Downloads

[`Plat` `3064` `C64` `binary` `and` `c64asm` `assembler` `source` `code`](/wiki/Media:Plat_3064.zip "wikilink")

##### Port Details

The first version of the game which was submitted to the 2003 Minigame competition under the name of *Plat 3064* but is now known as *Jet Set Miner*. Beware when playing the third level - when traversing the top-most platforms, the height of jumps are limited which makes negotiating them much harder.

##### Screenshots

<table>
<tbody>
<tr class="odd">
<td><p><img src="Plat3064Screenshot.png" title="fig:Plat 3064 first level, Posted: Jun 21, 2009" alt="Plat 3064 first level, Posted: Jun 21, 2009" width="320" /><br />
<strong>Plat 3064 first level</strong><br />
<em>Posted: Jun 21, 2009</em></p></td>
<td><p><img src="Plat3064Screenshot2.png" title="fig:Plat 3064 second level, Posted: Aug 21, 2011" alt="Plat 3064 second level, Posted: Aug 21, 2011" width="320" /><br />
<strong>Plat 3064 second level</strong><br />
<em>Posted: Aug 21, 2011</em></p></td>
</tr>
<tr class="even">
<td><p><img src="Plat3064Screenshot3.png" title="fig:Plat 3064 third level, Posted: Aug 21, 2011" alt="Plat 3064 third level, Posted: Aug 21, 2011" width="320" /><br />
<strong>Plat 3064 third level</strong><br />
<em>Posted: Aug 21, 2011</em></p></td>
<td><p><img src="Plat3064Screenshot4.png" title="fig:Plat 3064 fourth level, Posted: Aug 21, 2011" alt="Plat 3064 fourth level, Posted: Aug 21, 2011" width="320" /><br />
<strong>Plat 3064 fourth level</strong><br />
<em>Posted: Aug 21, 2011</em></p></td>
</tr>
</tbody>
</table>

#### BBC Micro / Electron

***Port by Tom Walker, with contributions from Murray C / MurrayCakaMuzer***

##### Downloads

[`Jet` `Set` `Miner` `BBC` `Micro/Electron` `disc` `image` `and` `P65` `assembler` `source` `code`](/wiki/Media:Jet_Set_Miner.zip "wikilink")
[`Updated` `Jet` `Set` `Miner` `BBC` `Micro/Electron` `disc` `image` `and` `P65` `assembler` `source` `code` `by` `MurrayCakaMuzer`](/wiki/Media:Jet_Set_Miner-MurrayCakaMuzer.zip "wikilink")

##### Port Details

*Features*

-   The Acorn port is totally OS legal, so should work on almost anything
-   With some modifications, the Acorn port will run on a 16k Model A

Updates to the BBC Micro / Electron port by Murray C (MurrayCakaMuzer) [in August 2009](http://www.retrosoftware.co.uk/forum/viewtopic.php?f=19&t=310&p=2899):

-   fixed the bug when returning to the title screen on game over (previously it would crash, since the initial setup routines were being repeated without interrupts being disabled. I added a new label after the initialisation of things like the replacement event routine, etc and modified the jump)
-   made the game wait for fire to be released on the title screen, so that you don't jump first thing
-   added sound effects for jumping and falling (similar to the ones in Jet Set Willy)
-   implemented much more efficient, and smaller, screen clear routine

##### Screenshots

<table>
<tbody>
<tr class="odd">
<td><p><img src="JetSetMinerLoadingScreen.png" title="fig:Loading screen, Posted: Jul 30, 2011" alt="Loading screen, Posted: Jul 30, 2011" width="256" /><br />
<strong>Loading screen</strong><br />
<em>Posted: Jul 30, 2011</em></p></td>
<td><p><img src="JetSetMinerScreenshot1.png" title="fig:First level, Posted: Jun 21, 2009" alt="First level, Posted: Jun 21, 2009" width="256" /><br />
<strong>First level</strong><br />
<em>Posted: Jun 21, 2009</em></p></td>
<td><p><img src="JetSetMinerScreenshot2.png" title="fig:Second level, Posted: Jun 21, 2009" alt="Second level, Posted: Jun 21, 2009" width="256" /><br />
<strong>Second level</strong><br />
<em>Posted: Jun 21, 2009</em></p></td>
</tr>
<tr class="even">
<td><p><img src="JetSetMinerScreenshot3.png" title="fig:Third level, Posted: Jul 30, 2011" alt="Third level, Posted: Jul 30, 2011" width="256" /><br />
<strong>Third level</strong><br />
<em>Posted: Jul 30, 2011</em></p></td>
<td><p><img src="JetSetMinerScreenshot4.png" title="fig:Fourth level, Posted: Aug 21, 2011" alt="Fourth level, Posted: Aug 21, 2011" width="256" /><br />
<strong>Fourth level</strong><br />
<em>Posted: Aug 21, 2011</em></p></td>
</tr>
</tbody>
</table>

#### Atom

***Port by Kees van Oss***

##### System Requirements

-   Standard unexpanded Acorn Atom
-   12 KB RAM (\#2900-\#3C00)
-   6 KB video RAM (\#8000-\#97FF)
-   VIA

##### Downloads

[`Jet` `Set` `Miner` `Acorn` `Atom` `disc/tape` `images` `and` `2500AD` `cross` `compiler` `6502` `version` `assembler` `source` `code`](/wiki/Media:Atom_Jet_Set_Miner.zip "wikilink")

##### Port Details

A new port of *Jet Set Miner* to the Acorn Atom, complete with a fully-functioning, all-new level editor was first showcased at the [In Da 80s](http://inda80s.cgeu.info/) show in Manchester, July 2011. It runs on a standard unexpanded Atom and does not need any extra ROM or hardware. The code is not optimal due to 1 on 1 conversion. The sprite routine is not flicker-free and has room for improvement.

##### Screenshots

<table>
<tbody>
<tr class="odd">
<td><p><img src="AtomicJetSetMiner1.png" title="fig:Atom Jet Set Miner Title Screen, Posted: Jul 14, 2011" alt="Atom Jet Set Miner Title Screen, Posted: Jul 14, 2011" /><br />
<strong>Atom Jet Set Miner Title Screen</strong><br />
<em>Posted: Jul 14, 2011</em><br />
</p></td>
<td><p><img src="AtomicJetSetMiner2.png" title="fig:Atom Jet Set Miner Colour Level 1 screen, Posted: Jul 14, 2011" alt="Atom Jet Set Miner Colour Level 1 screen, Posted: Jul 14, 2011" /><br />
<strong>Atom Jet Set Miner Colour Level 1 screen</strong><br />
<em>Posted: Jul 14, 2011</em><br />
</p></td>
<td><p><img src="AtomicJetSetMiner3.png" title="fig:Atom Jet Set Miner Colour Level 2 screen, Posted: Jul 14, 2011" alt="Atom Jet Set Miner Colour Level 2 screen, Posted: Jul 14, 2011" /><br />
<strong>Atom Jet Set Miner Colour Level 2 screen</strong><br />
<em>Posted: Jul 14, 2011</em><br />
</p></td>
</tr>
<tr class="even">
<td><p><img src="AtomicJetSetMiner4.png" title="fig:Atom Jet Set Miner Colour Level 3 screen, Posted: Jul 14, 2011" alt="Atom Jet Set Miner Colour Level 3 screen, Posted: Jul 14, 2011" /><br />
<strong>Atom Jet Set Miner Colour Level 3 screen</strong><br />
<em>Posted: Jul 14, 2011</em><br />
</p></td>
<td><p><img src="AtomicJetSetMiner8.png" title="fig:Atom Jet Set Miner Colour Level 4 screen, Posted: Aug 18, 2011" alt="Atom Jet Set Miner Colour Level 4 screen, Posted: Aug 18, 2011" /><br />
<strong>Atom Jet Set Miner Colour Level 4 screen</strong><br />
<em>Posted: Aug 18, 2011</em><br />
</p></td>
<td><p><img src="AtomicJetSetMiner5.png" title="fig:Atom Jet Set Miner Monochrome Level 1 screen, Posted: Aug 18, 2011" alt="Atom Jet Set Miner Monochrome Level 1 screen, Posted: Aug 18, 2011" /><br />
<strong>Atom Jet Set Miner Mono Level 1 screen</strong><br />
<em>Posted: Aug 18, 2011</em><br />
</p></td>
</tr>
<tr class="odd">
<td><p><img src="AtomicJetSetMiner6.png" title="fig:Atom Jet Set Miner Monochrome Level 2 screen, Posted: Aug 18, 2011" alt="Atom Jet Set Miner Monochrome Level 2 screen, Posted: Aug 18, 2011" /><br />
<strong>Atom Jet Set Miner Mono Level 2 screen</strong><br />
<em>Posted: Aug 18, 2011</em><br />
</p></td>
<td><p><img src="AtomicJetSetMiner7.png" title="fig:Atom Jet Set Miner Monochrome Level 3 screen, Posted: Aug 18, 2011" alt="Atom Jet Set Miner Monochrome Level 3 screen, Posted: Aug 18, 2011" /><br />
<strong>Atom Jet Set Miner Mono Level 3 screen</strong><br />
<em>Posted: Aug 18, 2011</em><br />
</p></td>
<td><p><img src="AtomicJetSetMiner9.png" title="fig:Atom Jet Set Miner Monochrome Level 4 screen, Posted: Aug 18, 2011" alt="Atom Jet Set Miner Monochrome Level 4 screen, Posted: Aug 18, 2011" /><br />
<strong>Atom Jet Set Miner Mono Level 4 screen</strong><br />
<em>Posted: Aug 18, 2011</em><br />
</p></td>
</tr>
<tr class="even">
<td><p><img src="AtomicJetSetMinerEditor.png" title="fig:Atom Jet Set Miner Editor screen, Posted: Jul 14, 2011" alt="Atom Jet Set Miner Editor screen, Posted: Jul 14, 2011" /><br />
<strong>Atom Jet Set Miner Editor screen</strong><br />
<em>Posted: Jul 14, 2011</em><br />
</p></td>
<td><p><br />
</p></td>
</tr>
</tbody>
</table>


