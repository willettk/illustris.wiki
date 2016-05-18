### Some information on how the background images for Illustris are chosen and generated (emails between Kyle and Greg). 

An issue related to the Illustris images has been coming up in our research group recently, and we were hoping to ask a couple of questions. Melanie Beck (cc-ed) is a PhD student at Minnesota, and has done a lot of work comparing visual classifications to non-parametric morphological measurements (similar to Jen Lotz's work). She's currently trying to run her image processing code on the Illustris FITS files; however, we're running into a few problems in reliably extracting sources. These mostly seem to be driven by non-uniform background counts, both for multiple camera angles of a particular galaxy and for different images across the sample. 

We've read both Torrey+15 and Snyder+15 carefully several times at this point, which have been extremely useful. What I think we don't understand is how the SDSS backgrounds were added to the stellar mocks. Specifically, we need more details on how the pixel counts change between the SUNRISE output and the GZ images; are individual pixel counts simply added together? Is there any kind of scaling? Different treatment of "foreground" vs. "background" objects? Additional shot noise? And how are the SDSS positions selected; is it truly random, or is there any avoidance of bright stars or objects near the field center?

Any information would be extremely helpful, both for running Melanie's code and documenting everything for a future paper. Thanks again - we really appreciate anything you can tell us. 

----

A few responses below.  I’m excited to hear about Melanie’s work on this topic.  I am still working with Jen Lotz on these simulations and I would love to hear how Melanie's work progresses.

I probably wouldn’t be able to dig into the Illustris-GZ data right away, but I would be keen to take a look at it or grab a copy once you all are satisfied with it, for the purposes of helping with its interpretation.
…


> An issue related to the Illustris images has been coming up in our research group recently, and we were hoping to ask a couple of questions. Melanie Beck (cc-ed) is a PhD student at Minnesota, and has done a lot of work comparing visual classifications to non-parametric morphological measurements (similar to Jen Lotz's work). She's currently trying to run her image processing code on the Illustris FITS files; however, we're running into a few problems in reliably extracting sources. These mostly seem to be driven by non-uniform background counts, both for multiple camera angles of a particular galaxy and for different images across the sample.

What exactly do you mean by non-uniform background counts?  I.e., is it an order-of-magnitude difference between different backgrounds or something smaller?   Also, I can’t remember, is there a set with different galaxies (or cameras) with the *same* background ?  Are those noise characteristics also confusing?
…


> We've read both Torrey+15 and Snyder+15 carefully several times at this point, which have been extremely useful. What I think we don't understand is how the SDSS backgrounds were added to the stellar mocks. Specifically, we need more details on how the pixel counts change between the SUNRISE output and the GZ images; are individual pixel counts simply added together? Is there any kind of scaling? Different treatment of "foreground" vs. "background" objects? Additional shot noise? And how are the SDSS positions selected; is it truly random, or is there any avoidance of bright stars or objects near the field center?

The individual pixel values of the Sunrise output and SDSS mosaics were simply added together in the same units.  This was after correctly matching the pixel sizes.  I believe there were no other noise scalings or additional shot noise introduced.  If there was additional shot noise, it was likely a trivial (undetectable) amount.

Foreground and background objects are treated the same.

The positions I believe are “semi-random” within a particular large field that I selected.  I downloaded the mosaic using an SDSS web tool, and I believe we can definitely track down those images if you want to check their properties.   I think Paul did write in a simple procedure to avoid bright stars and other artifacts.

One thing that comes to mind is that massive Illustris galaxies tend to have a significant stellar “halo”, which might alter the background levels you infer.  Is there a dependence of the noise phenomenon on stellar mass ?