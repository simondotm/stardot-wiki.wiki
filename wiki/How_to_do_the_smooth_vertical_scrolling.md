---
title: How to do the smooth vertical scrolling
permalink: wiki/How_to_do_the_smooth_vertical_scrolling/
layout: wiki
---

*[Sample Code Library](/wiki/SampleCodeLibrary "wikilink") &gt; Line by line
vertical scrolling on the Beeb*

Line by line vertical scrolling on the Beeb
===========================================

I thought I'd write up a little bit about the technique I use to get the
line-by-line vertical scrolling out of the Beeb, drawing from articles
I'd previously written to the Beeb mailing list. Hopefully, it will be
useful to anyone else wanting similar features in their games.

There are two aspects to this technique: so-called "vertical rupture"
and manipulating the "total vertical adjust" register to actually move
the screen by scanline amounts. I'll cover them one at a time.

Vertical rupture
----------------

"Vertical rupture" is the name someone in the Amstrad CPC scene coined
for the technique whereby one TV frame contains more than 1 CRTC cycle,
allowing us to "split" the screen into separate blocks. Each block can
have its start address set independently of the others, meaning that, if
we wish, we can hardware scroll parts of the screen whilst leaving other
parts stationary.

In order to achieve the smooth scrolling effect, we will need to use
this vertical rupture technique. However, let's not run before we can
walk! First of all, let's try and set up a simple "ruptured" screen to
demonstrate this effect in action. Later, I'll show how we can add in
the smooth scrolling.

Suppose we want to set up a simple screen rupture - MODE 2, top 16 lines
hardware scrolled, bottom 16 lines stationary. Because the top part of
the screen is scrolling, we need to make this use the bottom range of
screen addresses (i.e. &5800..&7FFF), as we need to benefit from the
hardware screen wrap-around at &8000. Note that it will be necessary to
prod the addressable latch at &FE40 to specify a 10k screen.

The bottom half of the screen is stationary, so we use the rupture
technique and set up the bottom half's start address to be &3000. So
effectively, the two halves of the screen are mapped the other way
round, but the truth is that we could split the screen any number of
times in a frame, and set each block's address to be whatever we wanted
- linear address space? PAH!

Here's how we would do this:

-   First note that there are 39 character rows in a PAL screen.

<!-- -->

-   Next note that in normal MODE 2, we have VSync set to occur at line
    34 (value in R7)

<!-- -->

-   This means that from the point of VSync we have 5 character rows
    left of the CRTC cycle - **remember this!** It is important
    later on....

Then, we would implement rupture as follows:

-   Wait for VSync interrupt!

<!-- -->

-   As we know, this happens towards the end of the CRTC cycle. TV
    flyback will have started, and the TV is ready to start the new
    physical frame shortly. So the beginning of the next CRTC cycle
    represents the top of the new frame.

<!-- -->

-   Immediately set up R12/R13 with the hardware scroll start address
    for the "top" screen. This is cached by the CRTC and will be used
    when it starts its new cycle.

<!-- -->

-   Now we must wait until the new CRTC cycle has started. We already
    know this to take 5 character rows (remember?!).

> 5 character rows  
> = 40 (5\*8) scanlines  
> = 2560 (40\*64) 1MHz clock ticks

-   So we wait for AT LEAST 2560 clock ticks... to cater for differing
    tolerances in clock speeds and CRTCs, we wait for a while longer
    than this, as we only care that we are rastering somewhere within
    the new CRTC cycle. As I've mentioned in the past, the timing
    required is not actually all that delicate.

<!-- -->

-   We are now into a new CRTC cycle. The CRTC has taken its internal
    address pointer from R12/R13 and is currently refreshing the screen
    from somewhere between &5800 and &8000 (whatever we specified - we
    are choosing this address for our scrolling after all!)

Next we do a few cunning things:

-   We set R4 to 15, specifying a total CRTC cycle length of 16 rows.

<!-- -->

-   We set R7 to anything greater than 15. This ensures that VSync will
    NEVER be generated during this cycle. This is what we want, as we
    know from the PAL standard that we must have 39 rows in a refresh,
    and generating VSync every 16 rows will clearly cause the TV to
    barf! Let's set R7 to 255 just to make a point :)

<!-- -->

-   We set R6 to 16: this ensures that we see all the rows of this CRTC
    cycle; this is what we want - they are all valid after all. Of
    course we could equally set R6 to anything higher than 16; it won't
    display any more because there are only 16 rows in the whole CRTC
    cycle!

Note that setting R4, R6 and R7 *during* the cycle they are controlling
works OK, as the CRTC doesn't pre-cache them (as it does with R12/R13);
they are simply read each time round its internal loop as it needs them.

Now here's the more cunning bit:

-   We set R12/R13 to look at &3000. As we know, the CRTC has already
    cached its internal address pointer from R12/R13 this update and
    changing them mid-update won't affect its screen address pointer.
    However, as we know, this update is only going to last 16 rows, at
    which point its cycle will start all over again, and its screen
    address pointer will be re-cached, this time using the NEW values in
    R12/R13, i.e. &3000!

<!-- -->

-   Now we need to wait for the new CRTC cycle to begin - this will of
    course be in 16 character rows time from the last cycle:

> 16 character rows  
> = 128 (16\*8) scanlines  
> = 8192 (128\*64) 1MHz clock ticks

-   At this point, the TV will be starting to rasterise the physical
    bottom half of the screen, and the CRTC will be sending screen data
    from addresses &3000 onwards to the TV.

The trick now is to restore normal conditions again. We have 23 more
rows left in the PAL refresh to make up. So:

-   We set R4 to 22 to give us 23 rows.

<!-- -->

-   We set R6 to 16 to ensure that we only plot 16 rows.

<!-- -->

-   We set R7 such that VSync is generated at the *same point relative
    to the end of the CRTC cycle as a normal MODE 2 refresh*. As we
    remembered earlier (you remember?), we had 5 rows left following
    a VSync. So, if we set R7 to (23-5)=18, we get the VSync in the
    same place.

And that's pretty much it! The VSync generated then takes us back to the
beginning of this loop, upon which we do the same thing all over again.

![](Rupture1.png "Rupture1.png")

*To do:* how can I upload a small .ssd file to the wiki with this demo
on it?

Using vertical rupture to produce smooth scrolling
--------------------------------------------------

*to be written...*

------------------------------------------------------------------------

[Richtw](/wiki/User%3ARichtw "wikilink") 15:40, 11 January 2008 (UTC)
